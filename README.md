[Portfolio](https://github.com/osirisnasbre)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Liquid Glass for Discord

A monochrome theme for Discord in Equibop on Linux. I started with Translucence and reworked the conversation view, media surfaces and window layout around a smoked-glass palette.

## Following a conversation

A curved line connects each reply to its source message. Hovering makes the connection brighter, while mentions keep their own color. File previews, audio cards and voice invitations use the same frosted surface.

The window has an even margin around the chat. In full-screen video and streams, that margin disappears so the picture can use the entire display.

## Where the blur happens

The background uses a WebP wallpaper blurred in advance. Frequently changing elements use simpler shading for hover feedback. I used Chromium Perfetto and the V8 CPU Profiler to inspect rendering and plugin activity on the tested Linux setup.

**Tools** · Equibop, CSS, WebP and Chromium profiling tools
