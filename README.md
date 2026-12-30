# SeleniumBase 4.60.5 — Cloudflare Turnstile / headless2 CDP patch

Patch set for **SeleniumBase 4.60.5** that makes `solve_captcha()` work against
the Turnstile changes Cloudflare rolled out around 14–24 December 2026.

The required patch is `patches/01-turnstile-headless2.patch`. Everything else
(`no-xvfb`, hardening, mycdp) is optional and can be applied independently.

## What changed in Cloudflare Turnstile

- The widget moved into a **closed shadow root**: the iframe is inside
  `<template shadowrootmode="closed">`, and the checkbox is in another closed
  shadow root inside the iframe. The light DOM only exposes an ~896×68 wrapper
  (often 0 px), so `querySelector` / SeleniumBase cannot see the real widget.
- **Bare press/release is ignored.** The new widget requires a pointer trail to
  the click point (~24 steps) and a sequential `mousePressed` → hold (~50–120 ms)
  → `mouseReleased` with `buttons=0`. SeleniumBase 4.47.3 and 4.60.5 both send a
  parallel press+release at the element center with `buttons=1`.
- The checkbox can render **10–17 s late** ("Verifying…").
- Verification runs via background POSTs to `/fo/…`, and the page can reload
  **~15–18 s after the click** before clearing. Reloading too early cancels the
  check.
- The challenge requires `Critical-CH: Sec-CH-UA-Arch/Bitness/Full-Version-List`.
  SeleniumBase's `--user-agent` override in `headless2` zeroes them unless full
  `UserAgentMetadata` is sent through CDP.
- Production sitekeys also evaluate browser/IP/GPU, unlike test keys that accept
  any click.

## Patch layout

### Required — Turnstile / headless2

[`patches/01-turnstile-headless2.patch`](patches/01-turnstile-headless2.patch)

- `undetected/cdp_driver/element.py` — `mouse_click_with_offset_async()` is
  replaced with a humanized Bézier/min-jerk pointer trail and sequential
  `mousePressed` → hold → `mouseReleased(buttons=0)`, returning `False` when the
  element has no position.
- `core/sb_cdp.py` — `solve_captcha()`, `click_captcha()` and
  `gui_click_captcha()` preserve the real boolean result; `click_with_offset()`
  returns the click result; `__click_captcha()` returns `False` when no click was
  sent.
- `undetected/cdp_driver/tab.py` — `headless2` skips SeleniumBase's automatic
  `solve_captcha()` in `Tab.get()` so the caller's solver owns clicks.
- `undetected/cdp_driver/browser.py` — `headless2` resolves the UA before the
  first navigation so CDP builds full `UserAgentMetadata` (restores high-entropy
  Client Hints); also enables the headless screen work-area inset and
  notification prompt.
- `undetected/cdp_driver/connection.py` — native Chrome brand order
  (`Google Chrome → Not/A)Brand → Chromium`) and empty Linux
  `Sec-CH-UA-Platform-Version`.

### Optional — native headless without Xvfb

[`patches/02-optional-no-xvfb.patch`](patches/02-optional-no-xvfb.patch)

Enables running `headless2` without Xvfb using `SB_NO_XVFB=1`:

- `fixtures/base_case.py`, `plugins/selenium_plugin.py`,
  `undetected/cdp_driver/cdp_util.py`, `core/sb_cdp.py` — opt out of Xvfb when
  `SB_NO_XVFB=1`.
- `core/browser_launcher.py` — skips the temporary UA-probe Chrome with
  `SB_NO_XVFB=1`, and avoids trying `pip install pyautogui` when there is no
  display (same in `core/sb_cdp.py`).

Only apply this if you run native `headless2` without an X server.

### Optional — hardening

[`patches/03-optional-hardening.patch`](patches/03-optional-hardening.patch)

- `undetected/cdp_driver/connection.py` — bounds CDP commands with
  `SB_CDP_CMD_TIMEOUT_S` (default 45 s) and removes a dead `except KeyError`.
- `undetected/__init__.py`, `undetected/cdp_driver/browser.py` — kill leftover
  Chrome child processes on quit/stop.

### Optional — mycdp

[`patches/04-optional-mycdp-inspector.patch`](patches/04-optional-mycdp-inspector.patch)

Eager-imports `inspector` in mycdp 1.4.x so renderer crash/Detached events are
registered instead of raising `KeyError` in the CDP listener loop.

## Apply

From the `site-packages` directory of the environment where SeleniumBase is
installed:

```bash
cd "$(python -c 'import site; print(site.getsitepackages()[0])')"

# required
git apply --ignore-whitespace /path/to/patches/01-turnstile-headless2.patch

# optional, choose what you need
git apply --ignore-whitespace /path/to/patches/02-optional-no-xvfb.patch
git apply --ignore-whitespace /path/to/patches/03-optional-hardening.patch
git apply --ignore-whitespace /path/to/patches/04-optional-mycdp-inspector.patch
```

SeleniumBase 4.60.5 wheel files use CRLF line endings, hence
`git apply --ignore-whitespace` (or convert files to LF and use `patch -p1`).

## Notes

- Tested by applying to clean `seleniumbase==4.60.5` and `mycdp==1.4.3`.
- `SB_NO_XVFB=1` only does something when the optional no-xvfb patch is applied.
  `SB_CDP_CMD_TIMEOUT_S` only does something when the optional hardening patch is
  applied.
- `solve_captcha()` returns `True` when a click was delivered, not when Cloudflare
  has finished clearing the challenge — verify the page state separately and allow
  time for the post-click reload.
- This patch covers the SeleniumBase side. If the Turnstile checkbox sits inside a
  cross-origin iframe / closed shadow root, locate the real checkbox with CDP
  (`DOM.getDocument(pierce=True)` on the iframe target, `DOM.getBoxModel`) and send
  the patched click at those coordinates rather than relying solely on light-DOM
  selectors.
- GPU passthrough / WebGL support is recommended for production challenges.
