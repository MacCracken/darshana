# darshana — Current State

> **A snapshot of where the project is.** Refreshed every release, and replaced
> rather than appended to. What changed and when → [`CHANGELOG.md`](../../CHANGELOG.md).
> Rules and process → [`CLAUDE.md`](../../CLAUDE.md). What is left →
> [`roadmap.md`](roadmap.md). Why → [`../adr/`](../adr/).

## Version

**1.8.1** (2026-12-24). Stable; the API has been frozen since v1.0.0
([ADR 0003](../adr/0003-v1-api-freeze.md)). 1.8.1 is a hardening pass
([audit](../audit/2026-12-24-audit.md)): six places where the code did less than
its docstring said, tests and gates that could not fail, faster scanning of plain
text, and one copy of the signalfd functions. It adds no symbol and moves no
emitted byte, except that `tty_title` sends the Linux console nothing
([ADR 0011](../adr/0011-no-title-on-the-linux-console.md)). 1.8.0 made the AGNOS `tty_winsize`
and `tty_winsize_px` answer with a terminal emulator window's own size
([ADR 0010](../adr/0010-agnos-window-size.md)). 1.7.1 moved to cyrius 6.7.24 and made the live AGNOS suite a CI
gate, 1.7.0 added `tty_winsize_px`
([ADR 0009](../adr/0009-winsize-pixels.md), for kii's Sixel lane), 1.6.0
`tty_isatty_is_per_fd()` ([ADR 0008](../adr/0008-isatty-scope-probe.md), for
darshini), 1.5.0 the real AGNOS arms of `tty_echo_off`, `tty_flush_input` and
`tty_isatty` ([ADR 0007](../adr/0007-agnos-console-mode-and-fd-kind.md)), and
1.4.0 the SGR scanner. Two AGNOS items on the roadmap wait on the agnos kernel.

## Toolchain

| | |
|---|---|
| Pin | cyrius **6.7.24** (`cyrius.cyml [package].cyrius`, the latest release; CI installs from it) |
| Bundle floor | Linux: cyrius **≥ 6.7.2**, because the bundle uses `const`. AGNOS: **≥ 6.7.22** since 1.8.0, for the stdlib's `sys_chan_winsz` / `sys_chan_winsz_px` (6.7.11 from 1.5.0 to 1.7.1). 1.8.1 uses nothing newer. Measured for 1.8.0 with a consumer that includes the bundle and calls the modes, winsize and signalfd functions: Linux (x86_64 and aarch64) fails under 6.7.1 and builds under 6.7.2, 6.7.11, 6.7.21, 6.7.22 and 6.7.24; AGNOS fails under 6.7.11 and 6.7.21 (`undefined function 'sys_chan_winsz'`) and builds under 6.7.22 and 6.7.24 |
| `lib/` | 25 modules, 937,911 bytes, each byte-identical to the pinned snapshot. It is output: rebuild with `rm -rf lib/ && cyrius deps` |
| `cyrius.lock` | committed; `cyrius deps --verify` checks it. A vendored file outside the declared footprint is named by `cyrius deps` and kept (cyrius 6.7.12); `rm lib/<file> && cyrius deps` drops it and its lock row (6.7.13) |
| aarch64 | `cyrius build --aarch64` / `cyrius test --aarch64` work on a stock install, which ships `cycc_aarch64`. Run under `qemu-aarch64`, or on real hardware with `ssh pi` (Raspberry Pi 4, Linux 7.0) |
| CI runner | one job per platform since 1.8.1 (Linux x86_64, Linux aarch64, AGNOS), plus the security and docs jobs. Every job in `ci.yml` and `release.yml` runs on `ubuntu-26.04` (since 1.3.1), where `qemu-user` ships the static `qemu-aarch64`. The `agnos-live` gate has passed there since 1.7.1, emulated, in about 10 s |
| CI actions | `actions/checkout` v7.0.1, `actions/upload-artifact` v7.0.2, `actions/download-artifact` v8.0.2, `softprops/action-gh-release` v3.0.3, each pinned by commit SHA |

`cyrius build -v` names the compiler it resolved. The driver dispatches to the
**pinned** version's `cycc`, whatever `~/.cyrius/current` says.

## Surface

**58 public functions and 62 constants**, all frozen. ADR 0003 lists 29 + 37 from
v1.0 and 54 added since, each frozen from the release that added it. They are
listed in machine-readable form in `scripts/smoke.sh` (`required_syms` /
`required_flags`), checked against the bundle in both directions, and against
ADR 0003's tables.

| Module | Lines | Concern |
|---|---:|---|
| `src/termios.cyr` | 1,333 | the bundle's front matter: naming, the five return buckets, the module map. Termios modes — `tty_raw`, `tty_raw_nonblock`, `tty_echo_off` — sharing one save slot, plus `tty_cooked` / `tty_forget`; `tty_flush_input`; `tty_winsize` / `_or` / `_px` (ADR 0009, ADR 0010); `tty_isatty` and `tty_isatty_is_per_fd` (ADR 0008); the signalfd trio (`tty_open_signalfd` and `tty_close_signalfd` one copy for both platforms since 1.8.1); `TIO_*` / `TTY_SIGMASK_*` |
| `src/ansi.cyr` | 863 | alt screen, clear, cursor visibility and save/restore, SGR (16 / 256 / truecolor; `TTY_FG_*` / `TTY_BG_*` / `TTY_SGR_*`; `tty_sgr_list`), mouse and paste modes, OSC title (none to a Linux virtual console, ADR 0011) and clipboard; reading SGR in text, `tty_sgr_len` / `tty_sgr_strip_buf` (ADR 0006). The scanner is pure |
| `src/cursor.cyr` | 182 | `tty_dec_buf`, `tty_move` / `_buf`, `tty_cursor_up` / `_down`, scroll region |
| `src/sanitize.cyr` | 206 | `tty_sanitize_buf`, `tty_has_ctl` (ADR 0004). Pure |
| `src/main.cyr` | 29 | in-tree entry that includes all four; not in the bundle |
| `dist/darshana.cyr` | 2,604 | the bundle: 2,584 module lines plus 20 that `distlib` adds (header, `# Requires`, separators) |
| `dist/darshana.deps` | 4 | sidecar: 2 stdlib leaves, `syscalls` and `io`, derived by `distlib`'s compile-verify |

**Platforms.** Linux on x86_64 and aarch64, and AGNOS. Every syscall-touching
function has a peer in each target gate, or one copy after both where the calls
have the same names on each (`tty_open_signalfd`, `tty_close_signalfd`), enforced by `scripts/platform-gate.sh`'s
peer rule. `src/` issues no raw `syscall(`: every kernel call is a stdlib wrapper,
and `src/`'s syscall allowlist is empty. On AGNOS, since 1.5.0 (ADR 0007), on
agnos 1.57.13 and later:

| Call | AGNOS answer | Notes |
|---|---|---|
| `tty_isatty(fd)` | about `fd`: 1 for the console and a terminal emulator's `#97` channel, 0 otherwise | fd_kind#111. Before 1.57.13, and under mirshi before 1.12.1: about the console, as through 1.4.0 |
| `tty_isatty_is_per_fd()` | 1 | since 1.6.0 (ADR 0008). 0 before 1.57.13 and under mirshi before 1.12.1, where `tty_isatty` answers about the console. Always 1 on Linux |
| `tty_winsize(fd, …)`, `tty_winsize_or` | the window's grid when `fd` is a terminal emulator's channel with a size set; the console's grid for every other `fd` | since 1.8.0 (ADR 0010), on agnos 1.57.17 and later, `chan_op#97`. Before that, and on an unsized window, the console's grid (winsize#60). puka 0.7.3 sets no size yet |
| `tty_winsize_px(fd, …)` | the same grid, and the window's pixels if the emulator gave them | 0 × 0, "not reported", otherwise: always on the console, whose pixel size agnos has no call for |
| `tty_echo_off`, `tty_flush_input` | 0 on the console | console_mode#110 (`CM_FLUSH`, then `CM_NOECHO` if it is clear; `CM_FLUSH` alone). -1 on a channel (the emulator runs its own echo), on anything else, before 1.57.13 and under mirshi before 1.12.1 |
| `tty_cooked`, `tty_forget` | 0 | restore the console's echo state from before / free the slot with no call |
| `tty_raw`, `tty_raw_nonblock` | -1 | no termios; raw keyboard input is out of scope (roadmap) |
| `TTY_SIGMASK_WINCH` signalfd | reads 28 when the window's size changes, pixels included | from agnos 1.57.17, run by `tests/agnos_live.cyr`. The console's own post, from 1.57.13, is agnos's to prove (its tty-smoke T7); darshana has not run it. mirshi raises neither |
| `TTY_SIGMASK_PIPE` signalfd | never fires | agnos has no SIGPIPE |
| `tty_read_signal(fd)` | the signal; 0 when none waits; -1 when `fd` is not a signalfd | the last since 1.8.1, on 1.57.13 and later, with nothing read. An older kernel cannot say what `fd` is |

The arms ask once per process whether the kernel has the two calls
(`console_mode#110`'s query), and keep the answer; `tty_isatty_is_per_fd()` is
that answer. Under mirshi 1.13.1 the arms and the signalfd trio answer as on the
kernel (run 2026-12-24, on a pty and with stdin from `/dev/null`), except that a
host signal ends the program instead of reaching a signalfd.

## Tests

| Suite | Assertions | Covers | Run |
|---|---:|---|---|
| `tests/darshana.tcyr` | 463 | the pure surface, constant values, exact bytes, rejections, the SGR scanner's contract edges, every byte value and character at every offset of a sanitizer word, no read past `len` (against a closed page), signalfds: close-on-exec and blocking, two at once, and `tty_read_signal` on what is not one | `cyrius test` |
| `tests/pty.tcyr` | 183 | a real pseudo-terminal, also as fd 0: every mode, restore byte-for-byte, every mode switch, a second fd refused across modes, flush, hangup and `tty_forget`, fd aliasing, fd-1 escape capture, five emitters that write once, and where `tty_clipboard_set` splits, a 6,000-byte paste before a password prompt, the save slot when a signal handler leaves or enters a mode before, during or after TCSETS, the window size and its pixel fields read back | `cyrius test` |
| `tests/identity.tcyr` | 33 | every `_buf` composer over its whole domain inside guard regions; the SGR scanner against independent references, chunked against whole; **20 frozen digests** | `cyrius test` |
| `tests/agnos.tcyr` | 51 | the AGNOS arm's constants, the stdlib values it relies on, the winsize decode, and every path that makes no syscall (out-of-range fds, the old-kernel answers, `tty_isatty_is_per_fd` from either cached answer, the slot) | `cyrius build --agnos` then run it on the Linux host |
| `tests/agnos_live.cyr` | 154 | the AGNOS arm on a real agnos kernel: `tty_isatty_is_per_fd` making the real query, `tty_isatty` per fd, echo-off and its slot, flush, a #97 channel endpoint, winsize and `tty_winsize_px` on the console and inside a terminal emulator's window (unsized, sized, resized under a reader), a WINCH signalfd in that window, a signalfd reading a self-sent SIGINT, the rollback of a refused signalfd, keys typed on a USB keyboard before each flush, and echo-off shared with a child or taken after another reader | `bash scripts/ci.sh agnos-live` (QEMU) |

**730 on x86_64; 679 on aarch64** (the AGNOS suite is x86_64-hosted), plus 154
on agnos. All green at 1.8.1 on x86_64, under `CYRIUS_DCE=1`, under
qemu-aarch64, on a Raspberry Pi 4 (Linux 7.0), and on agnos 1.58.2 in QEMU.
The totals are pinned in `scripts/ci.sh`, and the live suite's in
`scripts/agnos-live.sh`. They no longer depend on what stdin is (through 1.8.0
the unit suite asserted more on a terminal).

A digest that moves means a frozen byte moved. The digests freeze:
- since v1.0.0: the RGB, 256, SGR, reset and dec composers; the fixed, SGR, RGB
  and move emitters; the relative moves;
- since 1.2.0: `tty_bg_256_buf`, `tty_sanitize_buf`;
- since 1.3.0: `tty_clear_to_eol_buf`, `tty_move_buf`, `tty_sgr_list_buf`,
  `tty_title_buf`, `tty_clipboard_buf`, and the 1.3.0 emitters;
- since 1.4.0: `tty_sgr_len` / `tty_sgr_strip_buf`, over every answer and every
  whole strip of the identity suite's inputs.

1.5.0 and later added none: the AGNOS arms, `tty_isatty_is_per_fd` and
`tty_winsize_px` emit no bytes.

## Gates

`bash scripts/ci.sh all` runs exactly what CI runs: 16 gates.
- toolchain, deps (`--verify`), smoke-binary, lint (with `cyrius fmt --check`);
- unit, pty, identity, examples (the no-TTY path, and the real TTY path under
  `script(1)`, ended by a key and by SIGTERM), agnos, aarch64;
- agnos-live: the released agnos 1.58.2 and gnoboot 0.10.0, pinned by SHA-256 in
  `scripts/agnos-live.sh`, emulated in QEMU. It needs `qemu-system-x86_64`, OVMF,
  parted and mtools, and the network until both images are in `build/agnos-pins/`;
- project-smoke, distlib-drift, dce, security, docs.

Each suite's total is pinned, a `SKIP` is fatal under CI, and any build warning is
fatal.

| Script | Enforces |
|---|---|
| `scripts/smoke.sh` | dist drift for both artifacts; the surface in both directions and against ADR 0003; stack-buffer budgets (19 buffers); `programs/surface.cyr` naming every symbol with its arguments, which the smoke-binary, agnos and aarch64 gates then compile; docstrings (every public fn states its return, every `_buf` its byte budget, every constant is documented) |
| `scripts/syscall-audit.sh` | `src/` issues no raw syscall; called wrappers come from an allowlist of 12; no syscall number written as a literal anywhere — `syscall(1, …)` included — and no locally declared number, in any form, outside an arch gate; no `asm` in `src/` or the examples. Has `--self-test` |
| `scripts/platform-gate.sh` | Linux ioctl tokens only inside the Linux gate, agnos-only wrappers only inside the AGNOS gate (positional, corpus-wide); every platform peer has one definition per gate and none outside, and no public function is in one gate alone (the peer rule). Has `--self-test` |

## Dependencies

darshana's own footprint is `[deps].stdlib = ["syscalls", "alloc", "io",
"assert"]` (`assert` is for the tests). Consumers resolve only the sidecar's two
leaves; the bundle's `# Requires` block includes them.

### Upstream gaps

Found while working on darshana; each belongs to its owner.

| Owner | Gap | Filed |
|---|---|---|
| mirshi | a signal from the host (a terminal Ctrl-C, a host `kill`) ends the program instead of reaching its signalfd | mirshi `docs/development/roadmap.md` § 1.15.x |

Every other gap darshana filed is closed upstream; each record is in its owner's
`docs/development/issues/archived/`:
- **mirshi 1.12.1 and 1.12.2** added `console_mode#110` and `fd_kind#111`, and
  closed the other four signal-band defects: delivery through a signalfd, the
  `read#5` record, the slot leak on close, and the `sigprocmask` edges (in
  mirshi's CHANGELOG).
- **agnos 1.57.13** closed all three: a console grid change now raises SIGWINCH,
  `console_mode#110` gives ring 3 echo-off and an input flush, and `fd_kind#111`
  says what an fd is. darshana's AGNOS arms use them since 1.5.0 (ADR 0007).
- **cyrius 6.7.11 – 6.7.14** closed all nine: the agnos negative-fd socket alias
  (6.7.11); the `sys_ioctl` comment, the removed leaf `deps` kept, the
  `lib sync --dry-run` output, the stale `commit` lock row (now reported, by
  design still accepted), the `distlib` transitive leaf, `cyrfmt --check` (the
  2-or-4 continuation contract kept, `audit` now agrees), and the epoll event
  reader (6.7.12); the DCE losing-body callees (6.7.14).

## Consumers

Nine. Versions, pins and darshana tags read from each consumer's manifest (and
thoth's vendored bundle) on 2026-12-24, and the calls each makes from its code
the same day. Seven are on darshana **1.7.0**, kii among them, which asked for
it; anuenue and darshini are on **1.6.0**. thoth is on cyrius 6.7.24, the rest
on 6.7.18. None is on 1.7.1 or later yet, and none has to change its code. All
nine have an AGNOS target, so the eight on 6.7.18 should move to cyrius 6.7.22 or
later before they take 1.8.0 or 1.8.1, and each one's roadmap says so: the six that call
`tty_winsize` do not build for AGNOS otherwise, and agora and jalwa build with a
warning.

| Consumer | Version | darshana | cyrius | Uses |
|---|---|---|---|---|
| [chakshu](https://github.com/MacCracken/chakshu) | 0.12.1 | 1.7.0 | 6.7.18 | raw/cooked, alt screen, clear, cursor, `tty_move`, `tty_winsize_or`, `tty_flush_input`, `tty_isatty` with `tty_isatty_is_per_fd`; an EXIT\|PIPE and a WINCH signalfd read by `tty_read_signal`; `tty_sanitize_buf` on process names, cmdlines, logs and model output; `tty_sgr*` / `TTY_FG_*` / `TTY_SGR_*` |
| [anuenue](https://github.com/MacCracken/anuenue) | 1.5.2 | 1.6.0 | 6.7.18 | `tty_fg_rgb_buf` / `tty_fg_256_buf` / `tty_sgr_reset_buf` behind its own escape table (kept: re-measured faster in 256/16-color); an EXIT signalfd via `tty_open_signalfd` / `tty_read_signal` / `tty_close_signalfd`; `tty_isatty`, `tty_winsize`; `tty_sanitize_buf`; cursor up / hide / show |
| [cyim](https://github.com/MacCracken/cyim) | 1.13.2 | 1.7.0 | 6.7.18 | the donor: raw/cooked, alt screen, clear, `tty_move`, `tty_winsize`; a WINCH and a PIPE signalfd via `tty_read_signal`; `tty_fg_256_buf`, `tty_sgr*`; `tty_sanitize_buf` on paths, messages and picker rows (its buffer view keeps caret notation) |
| [kii](https://github.com/MacCracken/kii) | 2.7.0 | 1.7.0 | 6.7.18 | `tty_winsize` on fd 1 to fit the terminal; every escape it writes, from `tty_sgr_buf`, `tty_fg_256_buf` / `tty_bg_256_buf`, `tty_fg_rgb_buf` / `tty_bg_rgb_buf` and `tty_sgr_reset_buf`; `tty_has_ctl` (`TTY_SANITIZE_UTF8`, `TTY_KEEP_*`) as its filename check. Its Sixel lane measures the cell with `tty_winsize_px` (ADR 0009) |
| [bannermanor](https://github.com/MacCracken/bannermanor) | 1.10.0 | 1.7.0 | 6.7.18 | `tty_sgr_buf` / `tty_sgr_reset_buf` + `TTY_FG_*`; `tty_winsize` for the terminal width (the real AGNOS console grid since 1.2.0) |
| [darshini](https://github.com/MacCracken/darshini) | 1.8.3 | 1.6.0 | 6.7.18 | `tty_sgr_buf` / `tty_sgr_reset_buf` + `TTY_FG_*`; `tty_winsize` (Linux), `tty_isatty` with `tty_isatty_is_per_fd` (ADR 0008); `tty_sanitize_buf` on every filename it echoes, `tty_has_ctl` |
| [agora](https://github.com/MacCracken/agora) | 1.13.2 | 1.7.0 | 6.7.18 | `tty_sgr_buf` / `tty_sgr_reset_buf` + `TTY_FG_*`; `tty_sanitize_buf` on all user text it sends. Its shutdown signalfd is its own, not darshana's |
| [thoth](https://github.com/MacCracken/thoth) | 0.63.2 | 1.7.0 (copied) | 6.7.24 | `tty_raw`, `tty_raw_nonblock`, `tty_cooked`, `tty_flush_input`, `tty_isatty`, `tty_winsize`, `tty_move_buf`, a signalfd. Public surface only: it no longer calls the private `_tty_apply_raw_flags` |
| [jalwa](https://github.com/MacCracken/jalwa) | 1.5.2 | 1.7.0 | 6.7.18 | raw/cooked, alt screen, clear, cursor, isatty |

AGNOS sizing differs between them, from when `tty_winsize` there could only
describe the console. bannermanor asks `sys_fd_kind(1) == FDK_CONSOLE` itself and
gives a window no colour and no width cut; its roadmap waited on 1.8.0 to change
that. darshini lays its grid out from `tty_winsize` on a kernel where `tty_isatty`
is about the fd, and chakshu, cyim, kii, anuenue and thoth take the answer as it
comes, so those six get a window's own size from the bump alone, once the
emulator sets one.

## Known limits, true today

- **One termios save slot per process.** Modes switch on its fd; any other fd is
  refused until `tty_cooked()` or `tty_forget()` (architecture note 001).
- **The emitters do not check write(2).** A SIGPIPE on a vanished reader kills the
  process unless it is ignored or routed through `TTY_SIGMASK_PIPE`. The teardown
  order in ADR 0002 puts `tty_cooked()` first for that reason.
- **`tio_load32` / `tio_store32` bounds-check nothing**, deliberately (ADR 0003).
- **No capability negotiation.** darshana emits vt100/xterm sequences
  unconditionally (architecture note 002), but for `tty_title` on the Linux
  console (ADR 0011).

## Release process

1. `bash scripts/ci.sh all` — every gate, x86_64 and qemu-aarch64.
2. On the Pi: build `programs/smoke.cyr`, `tests/darshana.tcyr`, `tests/pty.tcyr`
   and `tests/identity.tcyr` with `cyrius build --aarch64`, `scp` them to the Pi,
   run them, and diff the identity digests against x86_64's.
3. When agnos or gnoboot has released since the pin, move `PIN_AGNOS` /
   `PIN_GNOBOOT` and their SHA-256 in `scripts/agnos-live.sh` to the new
   release. For a kernel that is not released, `bash scripts/agnos-live.sh`
   boots the sibling `../agnos` and `../gnoboot` builds, or `AGNOS_KERNEL` /
   `GNOBOOT_EFI`. Exit 2 is VOID: nothing was measured, so it is not a pass.
4. Bump `VERSION`, move `tag = ` in `docs/examples/raw_loop.cyr` and
   `docs/guides/upgrading.md` to it, add the matching `## [X.Y.Z]` CHANGELOG
   section (moving `[Unreleased]` into it), refresh this file, and run
   `cyrius distlib`. Then `bash scripts/ci.sh docs`.
5. Tag `X.Y.Z`. `.github/workflows/release.yml` gates on CI, verifies the version
   against the tag and the committed dist against a fresh one, and publishes the bundle, the package and
   `SHA256SUMS`.
