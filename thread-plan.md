# Email Threading Robustness — Improvement Plan

## Background

NeoMutt keeps two parallel data structures that describe the same conversation:

- `struct Email` — the message itself (`email/email.h`)
- `struct MuttThread` — a node in the thread tree (`email/thread.h`)

They reference each other:

```diagram
╭──────────────╮   Email.thread    ╭──────────────────╮
│    Email     │──────────────────▶│    MuttThread    │
│  .thread ────┼───────────────────│    .message ─────┼──╮
│              │◀──────────────────│    .parent       │  │
╰──────▲───────╯   Thread.message  │    .child        │  │
       │                           │    .next/.prev   │  │
       ╰───────────────────────────┼─── (points back) │◀─╯
                                   ╰──────────────────╯
```

The `MuttThread` tree is owned by a `struct ThreadsContext` (`mutt_thread.h`),
which lives on the `MailboxView`:

```c
struct ThreadsContext
{
  struct MailboxView *mailbox_view; ///< Current mailbox
  struct MuttThread  *tree;         ///< Top of thread tree
  struct HashTable   *hash;         ///< "message-id" -> MuttThread (owns the nodes)
  enum EmailSortType  c_sort;
  enum EmailSortType  c_sort_aux;
};
```

The nodes are allocated in `mutt_sort_threads()` and freed by the hash-table
destructor (`thread_hash_destructor` → `FREE`) when `mutt_hash_free(&tctx->hash)`
runs. `Email.thread` is a **raw, unmanaged back-pointer** into memory owned by a
completely different object.

### The core problem

Because the two structures have independent lifetimes and no single owner
enforces the invariant, they can drift out of sync. The invariant that *should*
always hold is:

> For any Email `e` that is part of the current thread tree,
> `e->thread != NULL` **and** `e->thread->message == e`,
> and `e->thread` points into the live `ThreadsContext` for `e`'s mailbox.

Every crash in this area is a violation of that invariant — usually a **dangling
`Email.thread`** left behind when the tree is torn down or rebuilt while some
Email still points into the freed nodes.

The bug already fixed (`mutt_clear_threads()` bailing out of its clearing loop on
the first `NULL` hole in `m->emails[]`, then freeing all nodes) is one instance
of this class. The improvements below aim to make the whole class of bugs
impossible or at least cheaply detectable, rather than patching instances one at
a time.

---

## Guiding principles

1. **One structure should own the invariant.** Raw cross-pointers with no owner
   are the root cause. Freeing a node must, by construction, also invalidate the
   back-pointer — not rely on a separate loop remembering to do so.
2. **Fail safe, not silent.** Where full ownership is too invasive, make stale
   pointers *cheaply detectable* so consumers degrade gracefully instead of
   dereferencing freed memory.
3. **Localise access.** Today `e->thread` is read directly from ~dozens of call
   sites. Fewer, validated access points make the invariant enforceable.
4. **Ship incrementally.** Each phase below is independently valuable and can be
   landed and released on its own. Later phases assume earlier ones but do not
   require them.

---

## Phase 1 — Debug-time invariant checking (low risk, high signal)

**Goal:** catch desyncs at their source during development and in debug builds,
before they turn into a user crash weeks later in an unrelated code path.

### 1.1 Promote `thread_check_integrity()`

`thread_check_integrity()` already exists in `mutt_thread.c` but is only called
from `mutt_draw_tree()`, and only *repairs* the `message->thread == thread`
half of the invariant. Extend and reuse it:

- Also verify structural links (`child->parent == node`,
  `next->prev == node`, no cycles via a bounded visit count).
- Add an assertion mode (`ASSERT` under `DEBUG`) so integrity failures are loud
  in test/debug builds but self-heal in release builds.

### 1.2 Run it after every tree mutation

Wrap the end of these operations with a debug-only integrity pass:

- `mutt_sort_threads()` (after a rebuild)
- `mutt_clear_threads()` (assert the tree is empty and all
  `m->emails[i]->thread == NULL` afterwards)
- expunge / `mview_clean()` compaction
- `mutt_link_threads()` / `mutt_break_thread()`

Gate the whole thing behind a compile-time flag (e.g. `#ifdef DEBUG`) so there
is zero cost in release builds.

### 1.3 Add unit tests

There is currently no `test/thread/` coverage for `mutt_clear_threads()` or
`mutt_messages_in_thread()`. Add tests that:

- build a small mailbox + thread tree,
- poke a `NULL` hole into the middle of `m->emails[]`,
- call `mutt_clear_threads()`,
- assert every surviving Email has `thread == NULL` (regression test for the
  fixed bug),
- call `mutt_messages_in_thread()` on a malformed/partial tree and assert it
  returns `1` instead of crashing.

**Deliverables:** extended `thread_check_integrity()`, debug hooks, new tests.
**Risk:** very low — no release-build behaviour change.

---

## Phase 2 — Generation/epoch stamping (cheap staleness detection)

**Goal:** let any consumer cheaply reject a stale `Email.thread` without
dereferencing it, closing the window that Phase 1 only *detects*.

### 2.1 Add a generation counter

```c
struct ThreadsContext
{
  ...
  uint32_t generation;   ///< Bumped on every rebuild/teardown
};

struct Email
{
  ...
  struct MuttThread *thread;
  uint32_t thread_generation; ///< generation of tctx when .thread was set
};
```

- `mutt_sort_threads()` bumps `tctx->generation` and stamps each Email's
  `thread_generation` when it assigns `e->thread`.
- `mutt_clear_threads()` bumps `tctx->generation` (so every previously-stamped
  Email is now stale by definition).

### 2.2 Validate on access

A consumer that holds an Email possibly across a rebuild (the pager's
`shared->email` is the canonical example) can check:

```c
if (!e->thread || e->thread_generation != mv->threads->generation)
  return 1; // stale — do not dereference
```

This is an integer compare, not a pointer dereference, so it is safe even when
`e->thread` points at freed/unmapped memory.

### 2.3 Where to apply

- `mutt_messages_in_thread()` — the actual crash site; gains a cheap early-out.
- `email_thread_number()` / `email_thread_count()` in
  `index/expando_index.c`.
- Any other reader that can outlive a rebuild.

**Deliverables:** two new fields, stamping in sort/clear, validation in the
thread expando readers.
**Risk:** low — additive fields; validation only makes an existing check
stronger. Main cost is auditing which readers need the guard.
**Caveat:** this detects staleness but does **not** stop the pointer from
dangling; it is a safety net, not a cure. Phase 3/4 address the root cause.

---

## Phase 3 — Encapsulate access behind accessors

**Goal:** shrink the surface area so the invariant is enforced in one place, and
make Phases 2 and 4 mechanical rather than a scattered audit.

### 3.1 Introduce accessors

Replace direct `e->thread` reads with:

```c
struct MuttThread *email_thread_get(const struct Email *e);
// returns e->thread only if it is valid for the current context,
// else NULL (uses the Phase 2 generation check internally)
```

and a setter used only by the threading code:

```c
void email_thread_set(struct Email *e, struct MuttThread *t, uint32_t gen);
```

### 3.2 Mechanical migration

- Find all readers: `rg -n "->thread\b"` across the tree.
- Convert view/GUI/expando readers to the accessor.
- Keep the raw field writable only within `mutt_thread.c`.

### 3.3 Benefit

Once all access is funnelled through `email_thread_get()`, the generation check
(Phase 2) and any future ownership rule (Phase 4) apply everywhere for free, and
new call sites cannot accidentally read a raw dangling pointer.

**Deliverables:** accessor pair, migration of readers, field made "private" by
convention (comment / naming).
**Risk:** medium — touches many files, but each change is trivial and covered by
Phase 1 tests.

---

## Phase 4 — Lifecycle coupling / single ownership (the real cure)

**Goal:** make it *structurally impossible* for `Email.thread` to dangle, so the
generation check becomes a belt-and-braces backstop rather than the primary
defence.

Two complementary options; 4A is the smaller, safer step and is recommended
first.

### 4A. Null the back-pointer at the point of free

Route **all** `MuttThread` frees through a single helper that clears the
back-pointer first:

```c
static void thread_node_free(struct MuttThread **ptr)
{
  struct MuttThread *t = *ptr;
  if (t->message && t->message->thread == t)
    t->message->thread = NULL;   // never leave a dangling pointer
  FREE(ptr);
}
```

- Make `thread_hash_destructor` call this helper.
- Because the node clears its own Email's pointer as it dies, a `NULL` hole in
  `m->emails[]` (the original bug) can no longer strand a live Email with a
  dangling pointer — the clearing no longer depends on iterating the array at
  all.

This effectively moves the invariant from "a separate loop must remember to
clear pointers" to "freeing a node clears its own pointer", which is far harder
to get wrong.

### 4B. Couple Email and Thread lifetimes at the GC boundary

Currently expunged Emails go through `mailbox_gc_add()` /
`mailbox_gc_run()` → `email_free()` in `core/mailbox.c`, independently of the
thread tree. Make the coupling explicit:

- In `email_free()` (or a dedicated `email_detach_thread()` called from it),
  unlink the Email from its `MuttThread` node (`unlink_message()`), so a
  freed Email is never referenced by the tree and vice-versa.
- Audit `mview_clean()`'s expunge branch (the `else` that calls
  `mailbox_gc_add()` and sets `m->emails[i] = NULL`) to detach the thread node
  there too, keeping the tree consistent between the expunge and the next
  re-thread.

### 4C. (Stretch) Make holes impossible

The original bug exploited the "holes only ever appear at the end of
`m->emails[]`" assumption. Either:

- guarantee compaction (no interior `NULL`s) after every expunge, and assert it;
  **or**
- make every consumer explicitly hole-tolerant (`continue`, not `break`) and
  document the array as "may contain interior NULLs".

Pick one and enforce it consistently — the danger today is that the code is
split between both assumptions.

**Deliverables:** `thread_node_free()` helper, GC/expunge detachment, a decided
and enforced policy on array holes.
**Risk:** medium-high — touches the free path and the expunge path, which are
central. Must be landed with Phase 1 integrity checks and tests active.

---

## Suggested sequencing

```diagram
Phase 1 ──▶ Phase 2 ──▶ Phase 3 ──▶ Phase 4A ──▶ Phase 4B ──▶ Phase 4C
(detect)   (detect     (localise    (cure at     (cure at     (remove the
           cheaply)    access)      free)        GC/expunge)  hole hazard)
```

- **Phase 1** first: it makes every later phase safe to develop by turning
  silent desyncs into loud test failures.
- **Phases 2–3** give immediate crash protection with low blast radius and can
  ship before the deeper lifecycle work.
- **Phase 4** removes the root cause; do it last, on top of the safety net.

Each phase is releasable on its own. If only one further change is made, it
should be **Phase 4A** (null-on-free), as it is the smallest change that removes
the largest source of dangling pointers.

---

## Non-goals

- Rewriting threading into a single merged structure (Email owning its own tree
  node inline). This would be the "cleanest" design but is a very large,
  high-risk change with no incremental path; the phased plan above achieves the
  same safety without a rewrite.
- Changing the on-disk / header-cache representation. All work here is runtime
  glue only.

---

## Verification for every phase

- `make` clean build with no new warnings.
- `test/neomutt-test` green, including the new `test/thread/` cases.
- Manual repro of the original crash scenario (large mailbox + sidebar, open a
  message in the pager with a thread expando in `$pager_format` after an
  expunge) no longer crashes.
- Debug builds run the Phase 1 integrity checks without firing assertions during
  normal use.
