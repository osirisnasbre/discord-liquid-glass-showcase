[Portfolio](https://github.com/osirisnasbre)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Liquid Glass for Discord

**Technology** · Equibop, Linux, CSS, WebP, Chromium Perfetto

## Overview

This adaptation of the Translucence theme uses smoked glass across Discord in Equibop. A curved line connects each reply to its source message and brightens on hover. Mentions keep their color so they stand out in a busy conversation.

File previews, voice invitations and audio cards share the same frosted background. Even margins frame the chat window and disappear when a video or stream enters full screen.

## Design challenge

Chat surfaces change constantly as messages arrive and the pointer moves between controls. Applying live blur to the entire window adds work to each update. The theme uses a wallpaper blurred in advance and simpler shading for frequently triggered hover effects. Performance profiling with Chromium Perfetto helped check the rendering cost alongside active plugins.

## Why there is no download

The tested setup combines a customized theme with Equibop graphics settings and adjustments to individual plugins. Those settings depend on the local graphics driver and plugin selection, so this showcase omits the configuration bundle.

---

**Project showcase** · This repository contains only the project description. The source and release files are private.
