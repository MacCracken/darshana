# ADR 0002 — Termios state-restore is a consumer responsibility

**Status**: Accepted (amended for v0.7.0, v1.1.4 and v1.8.1 — see Amendments)
**Date**: 2026-05-20
**Deciders**: project owner

## Context

darshana's `tty_raw(fd)` ioctls the terminal into raw mode and stashes
the prior cooked-mode termios in a module-global (`_tty_saved[60]`,
`_tty_in_raw`). A consumer that takes the terminal raw and then exits
without restoring it leaves the user's shell broken: no echo, no line
editing, Ctrl-C delivered as a literal byte. The same hazard applies
to leaving the alt-screen entered (`tty_alt_enter`) or the cursor
hidden (`tty_cursor_hide`).

The v1.0 release criterion explicitly calls this out:

> Security posture documented — termios state-restore guarantees on
> every exit path (including SIGINT/SIGTERM/panic)

The question is **who owns the guarantee** — darshana or the consumer
that's holding the terminal.

Three plausible designs were on the table:

1. **darshana installs the exit/signal handlers itself.** Library
   calls an internal `tty_install_atexit` from `tty_raw`, registers
   `SIGINT`/`SIGTERM`/`SIGHUP` handlers (or an `atexit` callback) that
   call `tty_cooked(0)` + `tty_alt_leave()` + `tty_cursor_show()`. The
   consumer gets restoration "for free."
2. **darshana provides the primitive; consumers wire teardown.**
   Library exposes `tty_open_signalfd(mask)` and the module-globals
   needed for any consumer-installed handler to reach
   `tty_cooked(0)`. The consumer composes its own exit / signal /
   panic paths against those primitives.
3. **darshana ships a `tty_guard(fp)` wrapper.** Library takes a
   function pointer to the consumer's main loop, brackets it with raw
   + alt + hide on entry and cooked + leave + show on return —
   including from a signal-fd-driven exit. RAII-shaped at the library
   surface.

Option (1) collides with CLAUDE.md's domain rule "Don't grow into a
TUI framework" and with the cyim donor's existing wiring (cyim
already installs its own exit path; doubling up is a regression).
Option (3) is interesting but commits darshana to a control-flow
shape (callback) that cyim and chakshu don't currently want — both
own their main loops and want darshana below, not around, that loop.

## Decision

**darshana provides the primitives; consumers own the teardown
guarantee.** State-restore is not a darshana responsibility; it's a
contract darshana enables.

What darshana provides:

- **Module-global saved state.** `_tty_saved[60]`, `_tty_in_raw`, and
  `_tty_raw_fd` in `src/termios.cyr` are reachable from any
  consumer-installed signal handler or panic path — no state-threading
  required to call `tty_cooked()` from outside the raw-mode entry point.
- **Idempotent restore.** `tty_cooked()` (zero-arg as of v0.7.0) is a
  no-op if not in raw, so consumers can call it unconditionally from
  multiple exit paths (atexit, SIGINT handler, panic) without
  double-restore failure. Single-raw-fd model: darshana tracks exactly
  one raw fd (`_tty_raw_fd`); `tty_cooked()` restores onto it, and a
  second `tty_raw` on a *different* fd while still raw is refused (-1).
- **`tty_open_signalfd(sigmask)` + `TTY_SIGMASK_EXIT`.** The
  recommended path for HUP/INT/TERM cleanup. Returns a signalfd the
  consumer's main loop reads; the consumer drains the signal and
  invokes its teardown sequence. No `rt_sigaction` / sa_restorer
  trampoline trap — pure syscall.
- **Documented teardown sequence.** Restore in this order so the
  terminal is in a sane state when the shell prompt returns (reordered
  in v1.1.4 — see Amendments):
  1. `tty_cooked()`      — line discipline restored FIRST (zero-arg as of
     v0.7.0; restores the fd `tty_raw` saved). Everything after it is a
     write to fd 1, and any of those can kill the process (SIGPIPE when
     fd 1 is a pipe whose reader has gone), so the step that matters
     most must not wait behind them. None of the escapes below contains
     a `\n`, so restoring output processing first changes no byte.
  2. `tty_cursor_show()` — cursor visible
  3. `tty_alt_leave()`   — primary screen restored
  4. `tty_sgr_reset()`   — colors back to default (if `tty_sgr` was used),
     after the alt-screen leave so it lands on the screen the user keeps
  5. `tty_close_signalfd(fd, mask)` — LAST, if a signalfd was opened:
     close it and unblock the signals (v0.7.0; without it the
     `SIG_BLOCK` installed by `tty_open_signalfd` persists after exit).
     The unblock delivers any signal that arrived but was never read,
     with its default action — for `TTY_SIGMASK_EXIT`, termination — so
     it must come after the terminal is restored.

What darshana does **not** do:

- No `atexit()` registration on `tty_raw` entry.
- No signal handler installation. (`tty_open_signalfd` blocks the
  signals and routes them to an fd, but it does not bind a callback.)
- No panic hook. Cyrius panics are the consumer's problem; if a
  consumer wants restore-on-panic, it wraps its entry point.
- No bracketing `tty_guard(fp)` wrapper. Adding one was considered
  and rejected (see Alternatives).

## Consequences

**Positive**

- Stays a primitives library. The "Don't grow into a TUI framework"
  domain rule (CLAUDE.md) is preserved without exception.
- Consumers keep full control of their main loop / exit dispatch.
  cyim's existing teardown wiring (Phase 4 migration) needs zero
  shape change to adopt darshana.
- Module-global saved state + idempotent restore are the minimum
  primitives needed to make consumer-side restore *reliable*. A
  consumer that does the simplest possible thing — `atexit { tty_cooked();
  tty_alt_leave(); tty_cursor_show(); }` plus a signalfd loop on
  `TTY_SIGMASK_EXIT` — is fully covered in raw mode. (At a `tty_echo_off`
  prompt the terminal still turns Ctrl-\ into SIGQUIT, which that mask
  does not hold: see the v1.8.1 amendment.)
- No hidden ordering between darshana's `atexit` and the consumer's
  `atexit`. Hidden ordering is exactly the kind of bug that bites at
  3am.

**Negative**

- A naïve consumer that calls `tty_raw(0)` and exits via `return`
  from `main()` without teardown will leave the terminal broken.
  darshana cannot save them from this; the README + this ADR are the
  only safety net. The donor cyim already does the right thing, and
  the chakshu render loop does too, so the worst case in practice is
  the consumer that grew from a snippet.
- "Did the consumer wire all the restore calls in the right order?"
  is a question darshana can't answer at compile time. A future
  `darshana lint`-style helper could grep consumer source for the
  pattern, but that's out of scope for v0.4.0.

**Neutral**

- A future `tty_guard(fp)` higher-order wrapper could land as a
  sibling helper *without* superseding this ADR — the primitive
  layer (this ADR) is the floor, not the ceiling. If chakshu's
  render loop or a future consumer wants RAII shape, build it on
  top.

## Alternatives considered

**Install handlers from `tty_raw`.** Rejected. Hidden ordering
between darshana's atexit and the consumer's atexit is a footgun;
silently double-installing signal handlers when the consumer already
has its own is worse. CLAUDE.md "no FFI / libc / ncurses" doesn't
forbid this directly, but the "primitives, not framework" rule does.

**`tty_guard(fp)` callback wrapper.** Rejected (for now). cyim and
chakshu both own their main loops; neither wants to invert control
to a darshana-supplied scaffold. Reconsider when a third consumer
materializes with a different shape (e.g., a one-shot CLI like
bannermanor that wants RAII-style coloring — though bannermanor M5
ended up not needing this because color is the only thing it touches).

**Document via `docs/architecture/state-restore.md` instead of an
ADR.** Rejected — this is a *decision* (we chose the primitive shape
over the framework shape), not a constraint of the code. ADRs are
the right home for decisions; architecture docs explain what's true
once a decision has been made.

## Amendments

**2026-06-10 (v0.7.0).** The state-restore primitives were reshaped
during the pre-v1.0 hardening sweep, *without* changing this ADR's core
decision (primitives, not framework; the consumer owns teardown):

- `tty_cooked(fd)` → `tty_cooked()` (zero-arg). The fd parameter
  advertised a per-fd restore the single saved-state slot can't deliver
  (`tty_raw(A)` + `tty_cooked(B)` would have written A's state onto B).
  `tty_raw` now records the owning fd in `_tty_raw_fd`, `tty_cooked()`
  restores onto it, and a second concurrent `tty_raw` on a different fd
  is refused (-1) rather than silently stranding the first fd in raw.
- `tty_close_signalfd(fd, sigmask)` added as the teardown counterpart
  to `tty_open_signalfd`. The open call's `SIG_BLOCK` is otherwise
  irreversible within darshana (closing the fd alone does not unblock);
  the new primitive closes the fd and unblocks the signals in its mask
  (it does not restore a saved mask), and is the last step of the
  teardown sequence above.

Both are breaking signature changes, taken pre-freeze precisely because
the frozen v1.0 surface should not advertise a capability the data
model can't deliver, nor freeze an open primitive without its teardown
counterpart. Blast radius was one mechanical edit each in cyim/chakshu
(both already called `tty_cooked(0)`).

**2026-10-12 (v1.1.4).** The documented teardown sequence was reordered
and three hazards written down. The core decision is unchanged — darshana
still provides the primitives and the consumer owns the teardown — but the
sequence this ADR recommended could itself strand the terminal:

- **`tty_cooked()` moved from step 4 to step 1.** Steps 1-3 were fd-1
  writes whose result darshana never checks. When fd 1 is a pipe whose
  reader has gone (`prog | head -c 1`), the first of them raises SIGPIPE,
  whose default action kills the process before `tty_cooked()` runs.
  Measured in the 1.1.4 audit on a real pty: in the old order the process
  died of signal 13 with `ICANON` and `ECHO` still clear; with
  `tty_cooked()` first it still died, but the terminal was restored.
  Interactive bash can mask this by restoring tty state after a job dies of
  a signal; `sh -c`, scripts, non-shell parents and `ssh host cmd` do not.
- **`tty_close_signalfd` is pinned LAST, and the reason is stated.** A
  signal that arrives but is never read stays pending through the close,
  and the unblock delivers it with its default action. `tests/darshana.tcyr`
  now proves the pending delivery.
- **Live signalfds need disjoint masks.** Close unblocks every bit it is
  handed, so closing one of two signalfds that share a signal deafens the
  other. (The `tty_close_signalfd` docstring had claimed the scheme
  "composes" without that condition.)
- **The block is inherited by children.** `SIG_BLOCK` survives fork and
  execve; `SFD_CLOEXEC` covers only the fd. A consumer that spawns a pager,
  editor or shell while a signalfd is live must unblock in the child.

**2026-12-24 (v1.8.1).** Two more hazards written down, and one closed. The
decision and the sequence are unchanged.

- **From a background process group, the sequence can stop the process.** The
  kernel answers a terminal mode change there with SIGTTOU, whose default stops
  the caller inside the ioctl. A TUI whose shell has taken the terminal back
  and which then gets SIGTERM stops in `tty_cooked()` and never exits. thoth
  found this for itself in 0.63.2. A consumer that can be in the background
  when it tears down calls `tcgetpgrp(fd)` first, and skips `tty_cooked()` if
  that succeeds and is not `getpgrp()`: by then the terminal's mode is the
  shell's. (If it fails, `fd` is not the controlling terminal, no SIGTTOU is
  sent, and `tty_cooked()` should run.)
  darshana does not block SIGTTOU itself, because that would write its saved
  state over the shell's live terminal.
- **A `tty_echo_off` prompt needs SIGQUIT in the mask too.** Raw mode turns the
  terminal's signal keys off; echo-off leaves them on, since the user is still
  editing a line. Ctrl-C and Ctrl-\ at the prompt end the process with the
  echo off unless SIGINT and SIGQUIT are routed first, for instance through a
  signalfd on `TTY_SIGMASK_EXIT | 0x4` on Linux.
- **The handler gap is closed.** This ADR says `tty_cooked()` can be called from
  a consumer's signal handler. Through 1.8.0 a handler that ran between the
  mode change and the flag that records it found the slot free, did nothing,
  and left the terminal raw. The slot is now taken before the terminal changes,
  and if a handler entered or left a mode and returned, the change is made
  again: when the call answers 0, the terminal and the slot agree. So a handler
  that returns has not ended raw mode; the program tears down after it.

## References

- The v1.0 release criteria (closed at v1.0.0; recorded in
  [`CHANGELOG.md`](../../CHANGELOG.md) — the roadmap is forward-facing only)
- CLAUDE.md domain rule: "Don't grow into a TUI framework."
- `src/termios.cyr` — `_tty_saved`, `_tty_in_raw`, `_tty_raw_fd`,
  `tty_raw`, `tty_cooked`, `tty_open_signalfd`, `tty_close_signalfd`
- `src/ansi.cyr` — `tty_alt_enter/leave`, `tty_cursor_hide/show`,
  `tty_sgr_reset`
- Donor restore wiring: `cyim/src/main.cyr` (the consumer pattern
  this ADR codifies as the recommended shape)
