# 0010 — 1.8.0 answers with a terminal emulator's own window size on AGNOS

**Status**: Accepted
**Date**: 2026-12-24
**Deciders**: project owner

## Context

On Linux `tty_winsize(fd)` asks the terminal `fd` is on, so a program in a
terminal emulator gets that window's size. On AGNOS it has read winsize#60
since v0.8.0. That call takes no fd and answers the framebuffer console's grid,
so a program in puka's 80 × 24 window laid itself out for the console, which is
128 columns wide in darshana's QEMU runs. ADR 0008 and ADR 0009 both recorded this as a limit.

agnos 1.57.17 closed the gap on the kernel's side. A terminal emulator hands its
child a `#97` channel as stdio, and the channel now carries a window size: the
emulator sets it (`CH_WINSZ_SET`), a program in the window reads it
(`CH_WINSZ_GET`, cells or pixels), and a size that changes posts SIGWINCH (28)
to the window's programs that watch for it. The stdlib wraps the reads as
`sys_chan_winsz` and `sys_chan_winsz_px` from cyrius 6.7.22.

The kernel answers "no size" in several cases a caller cannot tell apart: the
channel is not a terminal, the emulator never set a size, or (as a different
negative) the kernel predates the op. The first two matter today: puka 0.7.3
does not set a size yet.

## Decision

**On AGNOS, `tty_winsize(fd)` and `tty_winsize_px(fd, …)` answer with the window
`fd` is on when `fd` is a channel whose emulator set a size. In every other case
they answer as they did in 1.7.1: the console's grid, 0 × 0 pixels, and -1 when
the console is not up.** No symbol is added. This is an AGNOS arm that becomes
real because agnos grew the mechanism, which the roadmap lists as always
eligible, as 1.5.0's arms were ([ADR 0007](0007-agnos-console-mode-and-fd-kind.md)).

**An unsized window keeps the console's grid, not -1.** -1 would be the more
exact answer. But chakshu exits with "no framebuffer console" when
`tty_winsize(0)` is -1, so under a puka that sets no size it would stop working
on this bump. The old answer is wrong in the way it already was, and it becomes
right by itself once the emulator sets a size.

**The channel is asked only when fd_kind#111 calls `fd` a channel**, and that
only on a kernel that has the call, through the once-per-process probe
`tty_isatty` already uses. An emulator without `#97` (mirshi) is never sent it.

**`tty_winsize_px` never pairs one window's cells with another's pixels.** ADR
0009 promises four values from one window. Linux gives them in one read; agnos
takes two calls, and a resize can land between them. So the grid is read again
after the pixels. If it moved, the new grid is returned with 0 × 0, the existing
"not reported" answer, rather than looping until the size holds still.

`tty_isatty` is unchanged. It still counts every channel, a display channel
included.

## Consequences

**Positive**

- A program in a terminal emulator's window gets that window's size, in cells
  and in pixels, from the call it already makes. `tty_winsize_or` gets it too,
  since it is built on `tty_winsize`.
- `TTY_SIGMASK_WINCH` works inside such a window: its signalfd reads 28 when the
  size changes, pixels included, and nothing when the same size is set again.
- `tests/agnos_live.cyr` runs all of it on a real agnos kernel, playing the
  emulator and spawning itself as the program in the window. One test resizes
  the window while the program reads it without a pause. With the re-read no
  answer mixed two windows; without it, 24 did over 100 resizes.

**Negative**

- **An AGNOS build needs cyrius 6.7.22 or later**, up from 6.7.11. (One that
  never calls `tty_winsize` still builds, with a warning.) The Linux floor stays
  6.7.2.
- On AGNOS `tty_winsize` makes two system calls where it made one, and
  `tty_winsize_px` on a window makes four. The first call in a process that has
  not used `tty_isatty` also makes the probe.
- Nothing distinguishes a window's size from the console's stand-in. A caller
  that must know can ask `sys_chan_winsz(fd)` itself.

**Neutral**

- Nothing changes inside puka until puka sets a size.
- The re-read cannot see a window resized away and back between two calls. The
  pair would then be a mixed one, until the SIGWINCH that follows.
- The console still reports no pixel size: agnos has no call for it.

## Alternatives considered

- **Answer -1 for an unsized window.** Matches a failing TIOCGWINSZ, and stops
  chakshu from starting in today's puka.
- **Answer 0 × 0 for an unsized window**, as a Linux pty with no size does.
  `tty_winsize_or` would then use its defaults, which is right for puka's 80 ×
  24. But bannermanor and darshini would each take another path than the one
  they run today, for a window that is about to report its real size anyway.
- **A new function, `tty_winsize_window(fd)`.** It would leave the wrong answer
  in the call every consumer already makes.
- **Skip fd_kind#111 and send every fd to `sys_chan_winsz`.** The kernel would
  answer the same. mirshi would print an `ENOSYS agnos#97` line in every
  consumer that sizes itself.
- **Retry the two-call read until it is stable.** It needs a bound, and what to
  answer at the bound is the same "not reported".
