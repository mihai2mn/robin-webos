# Robin 1.1.2 release notes

Robin is a web browser for LG webOS TVs, based on Wren 0.3.3 by sostk
([upstream](https://github.com/sostk/webos-wpe-browser)). Tested on one LG CX with webOS 5.3 (rooted).

Versions: Robin 1.1.2, based on Wren 0.3.3, WPE WebKit 2.54.3 with patches 0001 to 0032 ([patches.md](patches.md)).

1.1.2 fixes two fullscreen video issues. Speed and memory use are the same as 1.1.1.

## Fixes

- **Portrait videos keep their shape.** A video on LG's hardware video plane was stretched to fill its player box, so a
  portrait clip inside a wide player (both in the page and in fullscreen) was squished. It is now letterboxed or
  pillarboxed inside the box to match its real aspect ratio.
- **The toolbar hides in fullscreen in windows opened by a page.** A page opened with `window.open` reports fullscreen,
  scroll and edge messages through its opener's channel, so fullscreen was credited to the opener's tab and the toolbar
  stayed over the video. Messages from an opener now route to the active tab when that tab was opened from it.

## How it was checked

On the CX:

- A 720×1280 portrait clip in a 1000×564 player box and in fullscreen: the video plane placed it at 476×831 in the
  player and 608×1080 in fullscreen, keeping its shape.
- Unit tests covering portrait, fullscreen portrait, 4:3, 21:9 and 1920×1088 aspect ratios all passed.
- A player opened via `window.open` entering fullscreen: the UI hid the toolbar and resized the view to 1920×1080.

## Known limits

The known limits of 1.1.1 still apply ([release-notes-1.1.1.md](release-notes-1.1.1.md), [README.md](../README.md#limits)).

## Upgrading

Install over 1.1.1, 1.1.0 or 1.0.0; bookmarks, history, settings and the ad blocker's lists stay.
