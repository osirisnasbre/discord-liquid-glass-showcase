[Portfolio](https://github.com/osirisnasbre)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Liquid Glass for Discord

A monochrome theme for Discord in Equibop on Linux. I started with Translucence and reworked the conversation view, media surfaces and window layout around a smoked-glass palette.

## Following a conversation

In a busy channel, several replies can arrive between a message and the person answering it. A curved translucent line connects the reply to its source. Hovering makes the line brighter, while mentions retain their own color so a direct reference remains easy to spot.

I carried that treatment into the smaller views that appear during a conversation.

| Interaction | Visual feedback |
| --- | --- |
| Open a forum thread | The selected card takes on the selection color. New posts use a monochrome badge. |
| Drag a file into chat | A frosted drop area appears with monochrome icons. |
| Inspect an attachment or voice invitation | File previews, audio cards and invite popovers share the same background treatment. |
| Enter full-screen video or a stream | The outer margin disappears so the picture can use the entire display. |

Search fields use the same rounded shape across direct messages, channels and media pickers. The window buttons have compact white glyphs, with translucent red reserved for hovering over the close control.

## Keeping frequently updated surfaces light

Discord updates the message list as people type, send files and move between channels. I converted the original wallpaper to WebP and prepared a blurred copy for the largest background layers. This removes the need to apply a full-window blur whenever the foreground changes.

The theme bundles the base stylesheet locally. I removed a global text shadow, simplified selectors and used lighter shading for frequently triggered hover states. I also isolated an animated cursor overlay and adjusted plugin settings while inspecting rendering and main-thread activity with Chromium Perfetto and the V8 CPU Profiler.

## Compatibility

The styling depends on Discord's current interface structure. Forum selection and reply connectors are examples of details that needed updated selectors. The performance settings reflect the Linux graphics configuration and plugins used during testing, so other setups may behave differently.

**Tools** · Equibop, CSS, WebP and Chromium profiling tools
