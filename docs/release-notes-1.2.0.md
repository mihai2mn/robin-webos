# Robin 1.2.0 release notes

Robin is a web browser for LG webOS TVs, based on Wren 0.3.3 by sostk
([upstream](https://github.com/sostk/webos-wpe-browser)). Tested on one LG CX with webOS 5.3 (rooted).

Versions: Robin 1.2.0, based on Wren 0.3.3, WPE WebKit 2.54.3 with patches 0001 to 0032 ([patches.md](patches.md)).

1.2.0 focuses on keeping multi-tab browsing and long video feeds inside the TV's memory budget, plus two new Settings
actions.

## What's new

- **Smarter background tab memory management.** When you switch away from a tab, Robin pauses its media and immediately
  releases paused non-MSE videos in that tab. The memory guard also discards the oldest inactive background tab earlier
  (at 60% of the web process limit, or after 15 minutes idle when the web process is above 250 MB) instead of waiting
  until memory is nearly gone.
- **Off-screen feed videos unload automatically.** Paused non-MSE videos in feeds (including larger player cards with
  controls) are unloaded once scrolled far off screen and restored automatically when you scroll back.
- **Free memory button in Settings.** Settings → Privacy and security → **Free memory** unloads all inactive background
  tabs on demand and shows how many were freed.
- **Check for updates in Settings.** Settings → About Robin → **Check for updates** opens the GitHub releases page
  directly in Robin.

## Known limits

The known limits of 1.1.2 still apply ([release-notes-1.1.1.md](release-notes-1.1.1.md), [README.md](../README.md#limits)).

## Upgrading

Install over 1.1.2, 1.1.1, 1.1.0 or 1.0.0; bookmarks, history, settings and the ad blocker's lists stay.
