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
- Linux
- <code>ani-cli</code>, <code>bash</code>, and <code>curl</code> installed for the same user that runs Kodi and available on <code>PATH</code>
- Kodi's <code>inputstream.adaptive</code> add-on for adaptive HLS streams (install it from Kodi's official add-on repository if Kodi does not install it automatically)

### Install the required Linux software

On Arch Linux, CachyOS, and other Arch-based distributions, install the required packages with:

<pre><code>yay -S ani-cli
sudo pacman -S --needed bash curl</code></pre>

The <code>ani-cli</code> project documents other installation methods in its <a href="https://github.com/pystardust/ani-cli#installation">official installation instructions</a>. Install <code>ani-cli</code>, <code>bash</code>, and <code>curl</code> using the package manager or supported install method for your distribution.

After installation, confirm that Kodi's user can run <code>ani-cli</code>, <code>bash</code>, and <code>curl</code> from a terminal. If Kodi was launched from a desktop shortcut, restart Kodi after installing software so it picks up an updated <code>PATH</code>. This add-on depends on the external <code>ani-cli</code> command; installing the Kodi add-on alone does not install it.

## Install in Kodi

1. Complete the Linux software setup above.
2. Add the <a href="https://neonlightning.github.io/repo/">NeonLightning Kodi Repository</a> in Kodi using <b>File Manager → Add source</b>.
3. Install the repository ZIP from <b>Add-ons → Install from zip file</b>.
4. Install <b>ani-cli Couch</b> from <b>Add-ons → Install from repository → NeonLightning Repository → Video add-ons</b>.

The central repository keeps the installable Kodi package and catalog. This repository contains the add-on source.

## Simkl

Connect Simkl from Playback and Simkl settings using the device code shown by Kodi. Scrobbling, resume behavior, progress update interval, rewind threshold, and watched threshold are configurable there. No separate Simkl Kodi add-on is required.

## Data

Saved searches, generated playback files, and Simkl authorization tokens are stored in the add-on's Kodi profile.
