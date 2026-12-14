[Portfolio](https://github.com/osirisnasbre)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Liquid Glass for Discord

I use Discord through Equibop on Linux. This project began with Translucence and grew into a monochrome theme for the parts of the client I use most often. It covers the main chat, forum threads, calls, embedded media, search fields and the window around them. A second part of the project looks at what happens to rendering when the message list changes, a plugin animates or a video fills the screen.

The design problem shows up in a busy conversation. Someone replies to an earlier post, another person tags you, a file arrives and the channel keeps moving. The wallpaper and panels should stay visually quiet while the connections between messages remain easy to follow. I kept most surfaces within a narrow range of grays and gave a few interactions their own distinct signals.

<table>
<tr>
<td width="33%" valign="top"><strong>Environment</strong><br>Equibop on Linux</td>
<td width="33%" valign="top"><strong>Focus</strong><br>Discord theme</td>
<td width="33%" valign="top"><strong>Highlight</strong><br>Layered glass surfaces</td>
</tr>
</table>

<p align="center">
  <img src="assets/previews/theme-panel.png" width="520" alt="Equibop theme settings with frosted controls, a search field and two theme cards">
</p>

*The settings panel in Equibop. The action buttons, search field and theme cards sit on the same blurred background.*

<details>
<summary><strong>Contents</strong></summary>

1. [Implementation](#implementation)
1. [Following a reply through a busy channel](#following-a-reply-through-a-busy-channel)
1. [What happens when a panel moves](#what-happens-when-a-panel-moves)
1. [The window and its edges](#the-window-and-its-edges)
1. [Choosing where to spend rendering time](#choosing-where-to-spend-rendering-time)
1. [Looking beyond the stylesheet](#looking-beyond-the-stylesheet)
1. [Compatibility and maintenance](#compatibility-and-maintenance)

</details>

## Implementation

| Technology | Role |
| --- | --- |
| CSS | The main stylesheet defines the glass surfaces and typography. A separate QuickCSS rule isolates the animated cursor companion to limit repainting. |
| Equibop and JSON | Client settings and plugin overrides control which optional effects run alongside the theme. |
| Chromium launch flags | The Linux configuration selects the graphics backend and requests reduced motion at startup. |

## Following a reply through a busy channel

A curved line connects each reply with the reference to its source. I restored that line in translucent white and made it brighter on hover. A mention keeps its own color. Those two cues answer different questions. The line tells me which message a person is responding to. The mention tells me whether I am being addressed directly.

This separation matters when a reply includes a mention. If both cues used an identical bright treatment, the connector could compete with the name. If the line disappeared until hover, I would have to move the pointer across the conversation to work out its structure. Keeping a faint line visible gives the conversation a readable shape before I interact with it.

Forums posed a related problem. A selected thread needs to remain identifiable when the pointer has moved elsewhere. The base theme's selection rule had stopped matching some of the cards. I updated the selectors for the different card layouts so the open thread keeps the selection color. New posts use a small monochrome badge. A thread can therefore be both new and selected without the two states depending on the same background change.

## What happens when a panel moves

| Voice call controls | Profile actions |
| --- | --- |
| ![Two versions of the microphone, screen sharing and disconnect buttons](assets/previews/call-controls.png) | ![Two versions of the app, message and menu buttons](assets/previews/profile-actions.png) |

These close-ups compare two passes on the same controls. Look at the outline around the microphone and the amount of background visible through the profile buttons.

The chat attached to a call can sit beside the main content or appear in a floating panel. Thread conversations can also occupy different parts of the window. I treated the docked view as part of the larger frosted surface and gave floating views the visual treatment used by popovers. The difference makes the edge of a movable panel easier to locate.

The same idea carries through the process of sharing a file. When I drag a file over the client, a translucent drop area appears with monochrome icons. Once the message arrives, its attachment uses the same family of surfaces as audio cards, voice invitations and text previews. The preview can have a footer with its own controls, so the styling has to cover both the content and its lower edge.

| Interaction | Detail I wanted to preserve |
| --- | --- |
| Hover over a reply | The connector brightens while the mention keeps its color. |
| Open a forum post | Selection remains visible after the pointer leaves. |
| Move a chat into a floating view | Its boundary separates it from the content underneath. |
| Open an invitation or attachment | The card shares the surrounding radius and shadow treatment. |
| Enter full-screen video | The outer margin disappears from all four sides. |

Search fields are another repeated element. Direct messages, channel search, the friends view and the emoji, GIF, sticker and soundboard pickers each have their own markup. I brought these controls toward the same rounded rectangle with an eight-pixel radius. The consistent shape makes it easier to recognize where to type even when the content around the field changes.

### A different job for each radius

The search in the quick switcher is a useful exception to the eight-pixel rule. Pressing **Ctrl+K** opens a dedicated floating surface with a ten-pixel corner radius on its search control. The field occupies a different proportion of the available space from the compact search inside a sidebar. Giving it the extra two pixels keeps its corners in proportion with the surrounding panel. The window controls sit at the opposite end of the scale with a six-pixel radius on their shorter targets.

A good way to inspect the family of shapes is to start in direct messages, open the quick switcher and then use a channel's search field. Watch the corners at the point where the field meets its parent surface. A search control with a square background underneath a rounded wrapper will give itself away here. Moving focus into the field and then away again also catches differences in how the parent paints the focused state.

### One attachment, several surfaces

An audio attachment and a text preview pose different problems for the same theme. The audio card has playback controls that need to stand apart from the message background. A text preview can put a long body directly above a small footer. If both pieces receive a complete rounded outline, their meeting point acquires two small gaps. If only the body gets a background, the footer can look like part of the next message.

I use shared values for card color, radius and shadow across the different attachment families. That gives me a common starting point while keeping the selectors for each layout separate. It also makes the outer shape a useful clue when an update breaks a selector. If the audio attachment still looks right and the text footer changes, I can inspect the footer's markup before touching any of the shared values.

A voice invitation adds another variation. The invitation can be part of a message, while the action to invite someone can open a temporary panel over the conversation. The first belongs to the sequence of cards in the channel. The second needs enough visual separation to read as a layer above it. Applying the same frosted material at two different depths keeps that distinction visible.

## The window and its edges

The ordinary chat layout has an even margin on all four sides. A stream that has entered full screen should use that space for the picture. The theme checks both the client's own full-screen state and the browser's full-screen selector. Covering both paths matters because the application can change its layout internally without every view entering full screen in the same way.

The window controls use compact white glyphs inside rounded targets measuring 34 by 24 pixels. Minimize and maximize pick up a translucent highlight when hovered. The close button turns translucent red. I kept that stronger feedback for a control that can interrupt the current conversation.

## Choosing where to spend rendering time

The wallpaper began as a 3300 × 1884 JPEG. I prepared a 1920 × 1096 WebP version and a second version with the blur already applied. The large background layers can reuse that softened image while Discord redraws messages and controls above it. This removes a full-window backdrop filter from a part of the application that changes frequently.

The wallpaper lives on its own background layer. I removed fixed background attachment from the theme and used simpler shading for frequently triggered hover effects. Moving the pointer from one item to another only needs to communicate which item is under it. A small change in the surface color provides that feedback without asking the client to blur the content beneath each hovered item.

The stylesheet includes the base CSS locally. That gives the adaptation a specific version of the rules to work against. I removed a global text shadow and replaced broad relationship checks near the application root with more direct selectors where possible. A search field, for example, can respond to focus within its own container. There is little reason to make a remote ancestor inspect a large part of the interface for that interaction.

### Deciding what changes with a message

The cost of a rule depends partly on where it applies. A long chat has many copies of a message row. Inserting an attachment into one of them can change that row's height, move later messages and bring other content into view. A rule that asks the root of the application to inspect its descendants adds a much broader question to that local change.

I removed those relationship checks from the outer application layers. The search controls use specific selectors and can rely on focus inside the field for local feedback. Message rows use CSS containment for layout and style. Side panels use style containment on its own. The distinction leaves the layout of a sidebar free to participate in the wider window, while each message has a clearer boundary for its internal layout. A taller attachment can still move the rows beneath it.

A similar decision applies to the shadow around a glass surface. The light direction in this design stays fixed. Computing its appearance repeatedly from trigonometric functions and color mixing gives the same answer for the same settings. The theme stores the resulting shadow directly. The tradeoff is that a change in lighting direction now calls for a new value. For a surface with a fixed appearance, that is an acceptable place to spend the calculation.

### Where the wallpaper comes from

The theme and the local QuickCSS layer work together. QuickCSS supplies the wallpaper, refraction, smooth corner shapes and dividers. The main stylesheet controls the client components that sit on those surfaces. Seeing the familiar card shapes with an unexpected background is therefore a reason to check whether the local overrides loaded. A missing highlight on one forum layout points to a different part of the project.

The prepared wallpaper also sets a boundary on what the blur can represent. It captures the softened background artwork. It cannot reproduce a moving video or a newly opened window inside that image. I reserve it for surfaces where the wallpaper is the intended source of color. That keeps the large background predictable while chat activity changes in front of it.

## Looking beyond the stylesheet

I used Chromium Perfetto and the V8 CPU Profiler to look at rendering activity and JavaScript work alongside the theme. An animated overlay can keep producing frames while the chat itself is quiet. A plugin can also perform work on the main thread that looks, from the user's perspective, like a slow visual effect.

One example was the animated cursor companion. I isolated its layer, limited its animation to twelve frames per second and disabled free roaming in the tested setup. Another involved banners. Keeping their animation enabled avoided a path that serialized a canvas on the main thread. These examples are why I kept the plugin settings alongside the visual changes. A comparison between two stylesheets would miss work induced by the rest of the client.

### Separating a quiet chat from a busy renderer

A useful comparison begins with an open channel and no pointer movement. I would record a short trace, move the pointer over the same few rows, then repeat with a banner visible. This separates work that continues during an idle period from work that follows a particular interaction. Keeping the channel and the window dimensions fixed matters because a different amount of visible content can change the comparison on its own.

In Perfetto the timing of a burst helps narrow the question. Repeated activity at a steady cadence is a reason to inspect animations. A burst tied to the arrival of a message suggests looking at layout and painting. The V8 profile can then help identify the JavaScript functions active during the same interaction. That is where a canvas export performed by a plugin becomes easier to distinguish from a CSS effect.

I would repeat the sequence with one setting changed at a time. For the cursor companion, the interesting comparison is a quiet channel with and without its independent movement. For banners, I would compare the work around appearance and disappearance as well as the frames in between. An animation switch can change how an image is prepared, so measuring only the period when it is already visible can miss the expensive part.

The graphics configuration adds another variable. The setup used GPU rasterization and the GL path through ANGLE on an AMD Polaris system. These options describe the machine behind the investigation. The same stylesheet can run on a desktop with a different display backend or graphics stack. I would repeat the comparison there before drawing conclusions about which setting helped.

## Compatibility and maintenance

The tested configuration combines the theme, Equibop's local CSS overrides, graphics settings and plugin preferences. The Linux graphics setup used the X11 backend for compatibility with the driver available during testing. The desktop environment and graphics driver both matter when interpreting results, and I make no claim of a particular frame-rate improvement on other machines.

After an update, I would start with a reply containing a mention, a forum selection, a floating call chat and a full-screen stream. Those interactions depend on more than a single background color. Together they exercise the relationships between elements, transitions between layouts and the boundaries of the window. They also expose the kinds of selector changes that previously required repairs.

### A quick check in Settings

Opening Settings changes the frame around the conversation. The system bar moves into a floating card, and its controls need to stay within that card as the window changes size. I check the close target at both a narrow width and a maximized width. The icon should remain centered in its target and the translucent red hover should stay inside the rounded boundary. A glyph can look correctly placed even while the clickable region extends past the edge.

I also open the settings search and move focus into it from the keyboard. This checks the field's focused appearance independently of pointer hover. Returning to the main window and opening the emoji picker gives me a second search surface under very different constraints. If both have lost their shape, I inspect the shared search styling. If only the picker changed, I start with its own element and the selector used to reach it.

**Tools** · Equibop, CSS, WebP, Chromium Perfetto and the V8 CPU Profiler
