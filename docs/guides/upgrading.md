# Upgrading darshana

What a consumer bumping its darshana dep needs to know, release by release.
The short answer for every 1.x release so far: **no code change is
required.** The API has been frozen since v1.0.0
([ADR 0003](../adr/0003-v1-api-freeze.md)), so a patch or minor bump cannot
rename, re-arity or re-contract a public symbol, change a constant's value, or
change the bytes an emitter writes. The one exception is a fix that makes the code
do what its documentation already said; 1.8.1's `tty_title` is the only one so far
that changed emitted bytes. What a release *can* change is packaging,
the recommended way to use the API, and what you no longer have to write
yourself. Those are the notes below.

Each note says what changed for you and what you can now drop. The full record
of every release is the [CHANGELOG](../../CHANGELOG.md).

## How to bump

Move the tag in your manifest and re-resolve:

```
[deps.darshana]
git     = "https://github.com/MacCracken/darshana.git"
tag     = "1.8.1"
modules = ["dist/darshana.cyr"]
```

```sh
cyrius deps
```

then rebuild and run your own suite. A consumer that resolves darshana by
`path` reads the working tree, not the tag, so it picks up the bundle as soon as
the tree changes; one that vendors `dist/darshana.cyr` by copy re-copies it.

## 1.8.1

**No code change and no new symbol.** Every emitter sends the same bytes, with one
exception: `tty_title` sends none to the Linux console. The toolchain a build
needs is the same as for 1.8.0. 1.8.1 makes the code do what its docstrings
already said in six places:

| Call | Through 1.8.0 | Now |
|---|---|---|
| `tty_echo_off` on Linux | when more than 4095 bytes were waiting (a paste), the rest stayed and became the secret | all waiting input is discarded |
| `tty_cooked()` from a signal handler that lands inside `tty_raw` or `tty_echo_off` | could find nothing to restore and leave the terminal raw | restores it. If the handler returns, the call then makes its change again, so tear down after it |
| `tty_read_signal` on Linux, on a file, a pipe or a terminal with 128 bytes to read | those bytes as a signal number | -1, unless the first four bytes happen to hold a number from 1 to 64 (the bytes are consumed either way) |
| `tty_read_signal` on AGNOS, on anything but a signalfd | its first bytes as a signal number, or 0 | -1, and nothing is read (agnos ≥ 1.57.13) |
| `tty_echo_off` on AGNOS while a program that ran yours already had the echo off | your exit turned the echo back on under it | it stays off |
| `tty_title` with fd 1 on a Linux virtual console | sent the title, and a character such as `ś` or `Л` in it could start a control sequence there | sends nothing and answers 0; that console has no title ([ADR 0011](../adr/0011-no-title-on-the-linux-console.md)) |

`tty_sanitize_buf`, `tty_has_ctl` and `tty_sgr_strip_buf` take plain text eight
bytes at a time, with the same output: about a fifth to a quarter of the
instructions on 4 KB of ASCII.

Check these in your own code; the docstrings now say them:

- **A title can still reach the Linux console by two ways darshana cannot see**:
  through ssh, script(1) or a multiplexer, where fd 1 is a pty, and through
  `tty_title_buf`, which only fills your buffer. Where the text is not yours and
  `TERM` is `linux`, send no title.
- **A repeat of `tty_echo_off` on the same fd discards nothing.** Before a second
  prompt ("Repeat password:"), call `tty_flush_input(fd)`.
- **Ctrl-C and Ctrl-\ still work at a `tty_echo_off` prompt**, and end your
  process with the echo off unless you route SIGINT and SIGQUIT.
- **From the background these calls can stop your process** (SIGTTOU):
  `tty_raw`, `tty_raw_nonblock`, `tty_echo_off`, `tty_flush_input` and
  `tty_cooked`. If your program can be moved to the background, skip the teardown's
  `tty_cooked()` when `tcgetpgrp(fd)` succeeds and is not `getpgrp()`
  ([ADR 0002](../adr/0002-state-restore-posture.md)).
- **`tty_close_signalfd` may be called once per fd.** A second call closes
  whatever has been given that number since. The example said every teardown
  step could be repeated; that was wrong for this one.

## 1.8.0

⚠ **An AGNOS build needs cyrius 6.7.22 or later.** The AGNOS arm now calls the
stdlib's `sys_chan_winsz` and `sys_chan_winsz_px`, which arrived in 6.7.22.
Under 6.7.21 an AGNOS build that calls `tty_winsize`, `tty_winsize_or` or
`tty_winsize_px` fails with `undefined function 'sys_chan_winsz'`; one that
calls none of them builds, with that warning. Linux builds compile none of the AGNOS arm: their floor is
still 6.7.2, and a build on 1.8.0 is byte-identical to one on 1.7.1.

**On Linux, nothing changed.** On AGNOS, inside a terminal emulator's window,
two calls stop answering for the console
([ADR 0010](../adr/0010-agnos-window-size.md)):

| `fd` on AGNOS | `tty_winsize`, `tty_winsize_or` | `tty_winsize_px` also gives |
|---|---|---|
| a terminal emulator's channel whose size is set (agnos ≥ 1.57.17) | that window's rows and columns; the console's grid through 1.7.1 | the window's pixels, or 0 × 0 if the emulator gave none |
| anything else | the console's grid, as before | 0 × 0, as before |

A `TTY_SIGMASK_WINCH` signalfd in such a window reads 28 when its size changes,
pixels included. Call `tty_winsize` again then, as on Linux.

What you can drop: a gate that ignores `tty_winsize` on AGNOS when stdout is a
channel, once the emulator you run under sets its size.

What stays:
- **puka 0.7.3 does not set a size yet**, so inside it both calls still give the
  console's grid. Nothing in your code has to change when it starts to.
- A 0 from `tty_winsize` still does not show that `fd` is a terminal on AGNOS: a
  file or a pipe gets the console's grid. Ask `tty_isatty`.

## 1.7.1

**No code change, no behavior change, and no toolchain move required.** 1.7.1
moves darshana's own toolchain to cyrius 6.7.24 and adds tests. Only comments
and the `# Version:` line differ in the bundle, so a build on it is
byte-identical to one on 1.7.0. The floor is the same: cyrius 6.7.2 on Linux,
6.7.11 for an AGNOS build.

If you run your AGNOS build under mirshi, mirshi 1.12.2 or later now answers
darshana's calls as the agnos kernel does, signalfds included. One difference
is left: a signal from the host (a terminal Ctrl-C, a host `kill`) ends the
program instead of reaching its signalfd, so your teardown does not run.

## 1.7.0

**No code change**: the release only adds one function, and every answer and
byte darshana already gave is unchanged. The floor is unchanged too: cyrius
6.7.2 on Linux, 6.7.11 for an AGNOS build.

`tty_winsize_px(fd, &rows, &cols, &xpix, &ypix)` is `tty_winsize` with the
window's pixel size, from the same TIOCGWINSZ read
([ADR 0009](../adr/0009-winsize-pixels.md)). It returns 0 or -1 as
`tty_winsize` does, and writes nothing on -1.

| Platform | pixels |
|---|---|
| Linux | what the terminal side stored with TIOCSWINSZ: the window's size on terminals that report it, 0 on many others and on a pty sized by rows and columns alone |
| AGNOS | 0 × 0 always: winsize#60 gives the grid alone |

A 0 in either pixel field means none was reported. Check all four before
dividing:

```cyrius
var cell_w = 10;                  # your own default
var cell_h = 20;
var r = 0; var c = 0; var xp = 0; var yp = 0;
if (tty_winsize_px(1, &r, &c, &xp, &yp) == 0) {
    if (r > 0 && c > 0 && xp > 0 && yp > 0) {
        cell_w = xp / c;
        cell_h = yp / r;
    }
}
```

What you can drop: an ioctl of your own made to read the pixel fields.

## 1.6.0

**No code change**: the release only adds one function, and every answer and
byte darshana already gave is unchanged. The floor is unchanged too: cyrius
6.7.2 on Linux, 6.7.11 for an AGNOS build.

`tty_isatty_is_per_fd()` says whether `tty_isatty(fd)` answers about `fd`
([ADR 0008](../adr/0008-isatty-scope-probe.md)):

| Platform | `tty_isatty_is_per_fd()` | so a 1 from `tty_isatty(fd)` means |
|---|---|---|
| Linux | 1, always | `fd` is a terminal |
| agnos ≥ 1.57.13 | 1 | `fd` is the console or a terminal emulator's channel |
| agnos < 1.57.13, mirshi < 1.12.1 | 0 | only that the console is up: `fd` may be a file or a pipe |

What you can drop: an AGNOS workaround that keeps colour or other escapes off
because `tty_isatty` could not say what `fd` was, or a `sys_fd_kind` call of
your own made for that reason. Gate decoration on both calls:

```cyrius
var decorate = 0;
if (tty_isatty_is_per_fd() == 1) {
    if (tty_isatty(1) == 1) { decorate = 1; }
}
```

What stays:
- A safety control that should fail closed, such as sanitizing names before
  they reach the screen, can keep reading `tty_isatty` alone. On an old kernel
  it then also sanitizes output going to a file, which is the safe direction.
- The probe says nothing about `tty_winsize`. Through 1.7.1 that reports the
  console's grid on AGNOS whatever `fd` is, so inside a terminal emulator (puka)
  it is the console's size, not the window's.
- Under mirshi before 1.12.1 the first of `tty_isatty` and `tty_isatty_is_per_fd` to
  run prints the one `mirshi: ENOSYS agnos#110 -> -1` line, as in 1.5.0. They
  share one probe, so asking both prints no second line.

## 1.5.0

⚠ **An AGNOS build needs cyrius 6.7.11 or later.** The AGNOS arm now calls the
stdlib's `sys_console_mode` and `sys_fd_kind`, which arrived in 6.7.11. Under
6.7.10 an AGNOS build of the bundle fails with `undefined variable
'FDK_CONSOLE'`. Linux builds compile none of the AGNOS arm, and their floor is
still 6.7.2.

**On Linux, nothing changed.** On AGNOS, from agnos 1.57.13, three calls do
what their Linux twins do ([ADR 0007](../adr/0007-agnos-console-mode-and-fd-kind.md)):

| Call | Through 1.4.0 on AGNOS | From 1.5.0 on agnos ≥ 1.57.13 |
|---|---|---|
| `tty_isatty(fd)` | 1 whenever the console was up, whatever `fd` was | about `fd`: 1 for the console and for a terminal emulator's channel (puka), 0 for a file, a pipe and everything else |
| `tty_echo_off(fd)` | -1 always | on the console: echo off and typeahead discarded; `tty_cooked()` restores. Print the newline yourself |
| `tty_flush_input(fd)` | -1 always | on the console: typeahead discarded |

What you can drop: a workaround for the console-wide `tty_isatty`, such as
sizing to the AGNOS console even when stdout is redirected, or keeping
decoration off on AGNOS because a redirected file got escapes.

What stays:
- On a terminal emulator's channel, `tty_echo_off` and `tty_flush_input` are
  still -1. The emulator runs its own echo, and agnos gives darshana no call
  to reach it.
- `tty_echo_off` takes the same single slot as on Linux: another fd while it
  is held is refused, even another fd on the console.
- On a kernel older than 1.57.13, and under mirshi before 1.12.1, every call
  gives its 1.4.0 answer. Such a mirshi prints one
  `mirshi: ENOSYS agnos#110 -> -1` line per process, when darshana first asks.
- An `fd` outside [0, 0x7FFFFFFF] is refused before any call, so on an old
  kernel `tty_isatty` of such an fd is now 0.

From agnos 1.57.13 the kernel also posts SIGWINCH to a `TTY_SIGMASK_WINCH`
signalfd when the console grid changes (agnos's record; darshana has not run
it), so polling `tty_winsize` is no longer the only way there.

## 1.4.0

**No code change**: the release only adds two functions, and every byte
darshana already emitted is unchanged. The floor is still cyrius 6.7.2.

What you can drop:

| If you hand-wrote | Use |
|---|---|
| a check for whether the bytes at an ESC are a complete SGR (anuenue's `_sgr_len`) | `tty_sgr_len(buf, s, n, max)`: the length (> 0), 0 for not an SGR, -1 when the buffer ends first. Pass `max` 128 to match `tty_sgr_strip_buf` |
| stripping SGR colour codes from text, in place (anuenue's `anuenue_sgr_strip`) | `tty_sgr_strip_buf(buf, n, final, out_held)`, with `final` 0 for a chunk of a stream and 1 for complete input. Prepend the held tail to the next chunk |

From anuenue's stand-in, three things differ (ADR 0006):
- `tty_sgr_len` answers 0, not -1, when the byte at `s` is not an ESC, and when
  `s < 0`, `s >= n` or `max < 3`;
- `tty_sgr_strip_buf` rejects a `final` other than 0 or 1, and a negative `n`,
  with -1 and writes nothing. The stand-in took any nonzero `final` as 1;
- darshana counts nothing. `tty_sgr_strip_buf`'s result says how many bytes
  went, not how many sequences; a caller that reports the number of SGRs it
  removed (anuenue's `-v`) counts them with `tty_sgr_len` in its own loop.

Stripped text still carries every other escape, so it is no safer for a
terminal than it was. Pass it through `tty_sanitize_buf` afterwards when the
text is untrusted.

## 1.3.1

**No code change, no behavior change, and no toolchain move required.** 1.3.1
moves darshana's own toolchain to cyrius 6.7.18 and its CI to Ubuntu 26.04. The
bundle's code is byte-identical to 1.3.0's (only its `# Version:` line moved), so
every byte it emits is unchanged, its stdlib requirements are still `syscalls`
and `io`, and its floor is still cyrius 6.7.2. It is built and tested on 6.7.18.

## 1.3.0

**Move your cyrius pin to 6.7.2 or later first.** The bundle now declares private
constants with `const`, which cyrius gained in 6.7.2. Under 6.7.1 and earlier, and
so under every 6.6.x pin, it fails to compile with `expected '=', got
identifier`. 1.3.0 is built and tested on 6.7.9. A consumer that resolves darshana
by `path` gets this on its next `cyrius deps`, not at its next bump.

Apart from the toolchain, **no code change**: the release only adds symbols, and
every byte darshana already emitted is unchanged.

What you can drop:

| If you hand-wrote | Use |
|---|---|
| `TCFLSH` / `TCIFLUSH` before a confirmation prompt | `tty_flush_input(fd)` |
| clearing ECHO for a password prompt | `tty_echo_off(fd)`. It clears ECHO and ECHONL, keeps line editing, and discards typeahead; restore with `tty_cooked()`. It takes the same slot as `tty_raw`: on the fd that holds it, either call switches modes, and one `tty_cooked()` restores the state from before the first. Print the newline yourself after reading the line |
| `ESC 7` / `ESC 8` | `tty_cursor_save()` / `tty_cursor_restore()` |
| `CSI top;bot r` and its reset | `tty_scroll_region(top, bot)` / `tty_scroll_region_reset()`. Both also home the cursor |
| `CSI ?1000h CSI ?1006h` and the reverse | `tty_mouse_enable()` / `tty_mouse_disable()` |
| `CSI ?2004h` / `CSI ?2004l` | `tty_paste_enable()` / `tty_paste_disable()` |
| an OSC 0 title, with or without your own scrubbing | `tty_title(s, len)` (up to 256 bytes) or `tty_title_buf`. The title is sanitized for you, except that the Linux console (`TERM=linux`), which has no title, lets some characters break out of one. `tty_title` sends it nothing when it is on fd 1 (1.8.1); with `tty_title_buf`, or over ssh, that check is yours |
| OSC 52 with your own base64 | `tty_clipboard_set(src, len)` (any length, streamed) or `tty_clipboard_buf`. Not on the agnos console, which has no clipboard and prints what is past 3066 bytes of input |
| `CSI row;col H` or `CSI K` into a frame buffer | `tty_move_buf` / `tty_clear_to_eol_buf` |
| SGR background codes 40–47 / 100–107 as literals | `TTY_BG_*` |
| building `CSI a;b;c m` yourself | `tty_sgr_list_buf(buf, pos, codes, n)` or `tty_sgr_list(codes, n)`, with `codes` an i64 array of 1–16 codes |
| a "does this string contain controls" check | `tty_has_ctl(src, len, mode, keep)`, which answers 1 exactly when `tty_sanitize_buf` would change the input. `TTY_KEEP_TAB \| TTY_KEEP_LF` gives kii's rule |
| clearing darshana's `_tty_in_raw` after a hangup | `tty_forget()`, only after a `tty_cooked()` that returned -1 |

`TTY_SIGMASK_PIPE` routes SIGPIPE through a signalfd, so a write to a vanished
reader returns EPIPE instead of killing your process. Give it its own signalfd or
OR it into another; the three masks are disjoint.

On **AGNOS**, `tty_echo_off` and `tty_flush_input` return -1. The agnos console
echoes every key and cannot discard typeahead, so there is nothing for them to call.
A password typed at the agnos console is visible whatever your program does; both
gaps are filed with agnos. `TTY_SIGMASK_PIPE`'s signalfd never fires there, because
agnos has no SIGPIPE.

## 1.2.1

**No code change, and no behavior change.** darshana's own syscalls now go
through the stdlib's wrappers — `sys_write` for every escape emitter, and on
AGNOS `sys_winsize`, `sys_sigprocmask` and `sys_signalfd` — and every byte it
emits is unchanged. The bundle's stdlib requirements (`syscalls`, `io`) are
unchanged too.

## 1.2.0

**No code change.** Additive only, and every byte darshana already emitted is
unchanged (its identity digests are identical to 1.1.4's).

What you can drop:

| If you hand-wrote | Use |
|---|---|
| a control-byte scrubber for untrusted text | `tty_sanitize_buf(buf, pos, src, len, mode, keep)` — choose `TTY_SANITIZE_UTF8` or `TTY_SANITIZE_LATIN1` by the terminal you write to; `TTY_KEEP_TAB` / `TTY_KEEP_LF` keep those bytes; ESC is never kept ([ADR 0004](../adr/0004-output-sanitization.md)) |
| a read of the 128-byte `signalfd_siginfo` | `tty_read_signal(fd)` — the signal number, **0** when nothing is pending on a non-blocking fd, -1 on error |
| a guard against a 0 × 0 window size | `tty_winsize_or(fd, &rows, &cols, def_rows, def_cols)` — always returns 0; the defaults are yours |
| a VMIN / VTIME patch after `tty_raw` | `tty_raw_nonblock(fd)` — same raw slot, same `tty_cooked()` restore; on the fd that holds the slot, `tty_raw` and `tty_raw_nonblock` switch between each other |
| the 256-color background sequence | `tty_bg_256_buf` |
| SGR 1 / 2 / 4 / 7 as literals | `TTY_SGR_BOLD`, `TTY_SGR_DIM`, `TTY_SGR_UNDERLINE`, `TTY_SGR_REVERSE` |

A call to the private `_tty_apply_raw_flags` still works, but it is not frozen
and `tty_raw_nonblock` is the supported route to the same mode.

On **AGNOS**, two things you might otherwise discover the hard way:

- **A `TTY_SIGMASK_WINCH` signalfd never fires.** The agnos kernel does not
  raise SIGWINCH, though a live modeset can change the console grid. Poll
  `tty_winsize` (or `tty_winsize_or`) instead. Filed with agnos.
- **Under mirshi before 1.12.2, a darshana signalfd receives nothing.** That
  mirshi delivers only unblocked signals through a signalfd, and the fd blocks
  the signals it watches. The same binary on the agnos kernel is unaffected.

## 1.1.4

**No code change**, but the recommended teardown changed. If your exit path
follows the old order, reorder it to
[ADR 0002](../adr/0002-state-restore-posture.md)'s amended sequence:

1. `tty_cooked()` — **first**;
2. `tty_cursor_show()`;
3. `tty_alt_leave()`;
4. `tty_sgr_reset()`, if you set colors;
5. `tty_close_signalfd(fd, mask)` — **last**, if you opened a signalfd.

`tty_cooked()` moved to the front because steps 2–4 are writes to fd 1, and
when fd 1 is a pipe whose reader has gone (`prog | head -c 1`) the first of them
raises SIGPIPE and kills the process — in the old order, with the terminal
still raw. `tty_close_signalfd` goes last because its unblock delivers any
signal that arrived but was never read, with that signal's default action.

Two hazards 1.1.4 wrote down are not new — they hold for every earlier
release too:

- **Signalfds that are open at the same time need disjoint masks.** Closing one
  unblocks its mask, and so silences any other fd watching the same signal.
- **A child spawned while a signalfd is open inherits its signal block**, across
  `fork` and `execve`. Close the signalfd, or unblock in the child, before you
  exec something that expects those signals.

And one fix:

- **An fd outside [0, 0x7FFFFFFF] is now rejected** with -1. The kernel reads
  an fd as 32 bits, so such a number used to alias a real descriptor —
  `tty_close_signalfd(fd + 2^32, …)` closed `fd`.

## 1.1.3

**No code change**, and no `src/` line changed. Packaging only:

- **`dist/darshana.deps` lists two stdlib leaves, `syscalls` and `io`**, down
  from six. The four that left (`alloc`, `assert`, `vec`, `args`) were
  darshana's own build footprint, not the bundle's. If your build was relying
  on darshana's sidecar to supply one of them, declare it in your own
  `[deps].stdlib`.
- **`dist/darshana.cyr` starts with a `# Requires` block** that includes
  `lib/syscalls.cyr` and `lib/io.cyr`, so the bundle compiles with no other
  stdlib include. Includes are once-only by literal path, so a consumer that
  already includes them pays nothing.
- The bundle still builds under a cyrius **6.6.2** pin.

## 1.1.0 – 1.1.2

**No code change, and no behavior change.** 1.1.0 is an internal refactor with
byte-identical output; 1.1.1 added the `args` leaf to the sidecar (removed again
in 1.1.3, above); 1.1.2 is documentation and the cyrius 6.6.2 toolchain bump.

## 1.0.1 – 1.0.2

**No code change.** Two fixes in 1.0.2 make behavior match what was already
documented:

- **A failed `tty_open_signalfd` restores the signal mask it found.** Before,
  its rollback unblocked the whole requested mask — including signals an
  earlier, still-open signalfd had blocked, which silenced that fd.
- **`tty_close_signalfd` returns -1 on failure**, as documented, instead of a
  raw `-errno`.

1.0.1 added the `vec` leaf to the sidecar (removed again in 1.1.3).
