# ani-cli Couch for Kodi

ani-cli Couch is a Kodi video add-on for searching, browsing, and watching anime with ani-cli. It uses Kodi's interface and player and includes optional Simkl scrobbling and progress tracking.

## Features

- Search anime and browse episodes
- Save and clear search results
- Play through Kodi with configurable quality and subtitle downloads
- Continue from local playback history
- Resume Simkl playback progress
- Scrobble playback events to Simkl
- Mark episodes watched, reset progress, or unwatch them from the episode context menu

## Requirements

- Kodi 21 or later
- ani-cli, bash, and curl available on Linux
- Kodi's inputstream.adaptive add-on for adaptive HLS streams

## Install in Kodi

Add the NeonLightning Kodi repository in Kodi using the File Manager source https://neonlightning.github.io/repo/, install its repository ZIP, then install ani-cli Couch from Add-ons > Install from repository > NeonLightning Repository.

The central repository keeps the installable Kodi package and catalog. This repository contains the add-on source.

## Simkl

Connect Simkl from Playback and Simkl settings using the device code shown by Kodi. Scrobbling, resume behavior, progress update interval, rewind threshold, and watched threshold are configurable there. No separate Simkl Kodi add-on is required.

## Data

Saved searches, generated playback files, and Simkl authorization tokens are stored in the add-on's Kodi profile.
