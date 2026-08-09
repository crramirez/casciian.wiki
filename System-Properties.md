This document outlines the system properties that can be set to customize Casciian.

## Table of Contents

1. [Global Application Settings](#global-application-settings)
2. [Visual Effects and Rendering](#visual-effects-and-rendering)
3. [ECMA48 Terminal Backend](#ecma48-terminal-backend)
4. [Terminal Window (TTerminal)](#terminal-window-tterminal)
5. [Text Editor (TEditor)](#text-editor-teditor)
6. [Window Styles (TWindow)](#window-styles-twindow)
7. [Widget Styles](#widget-styles)

---

## Global Application Settings

| Property                                                     | Default | Description                                                                                      |
|--------------------------------------------------------------|---------|--------------------------------------------------------------------------------------------------|
| [casciian.hideMenuBar](#casciianhidemenubar)                 | false   | Hide the pull-down menu                                                                          |
| [casciian.hideStatusBar](#casciianhidestatusbar)             | false   | Hide the status bar                                                                              |
| [casciian.hideMouseWhenTyping](#casciianhidemousewhentyping) | false   | Hide mouse on keystroke everywhere                                                               |
| [casciian.textMouse](#casciiantextmouse)                     | false   | Show text mouse pointer                                                                          |
| [casciian.menuIcons](#casciianmenuicons)                     | false   | Show icons at the left of the label if it was defined. It is usually an emoticon                 |
| [casciian.menuIconsOffset](#casciianmenuiconsoffset)         | 3       | Spaces to move the label to the right to accommodate the icons                                   |
| [casciian.useJline](#casciianusejline)                       | false   | Use the JLine library for raw/cooked mode instead of relying on stty commands (non-Windows only) |
| [casciian.useTerminalPalette](#casciianuseterminalpalette)   | false   | Use the terminal's native palette instead of CGA colors                                          |

## Visual Effects and Rendering

| Property                                                       | Default | Description                                                                                        |
|----------------------------------------------------------------|---------|----------------------------------------------------------------------------------------------------|
| [casciian.animations](#casciiananimations)                     | false   | Enable high-speed animations in widgets and window open/close effects                              |
| [casciian.translucence](#casciiantranslucence)                 | false   | Alpha-blend windows during drawing to achieve glass-like translucence effect (requires 24-bit RGB) |
| [casciian.shadowOpacity](#casciianshadowopacity)               | 60      | Shadow opacity percentage (0-100); 0 = no shadow, 100 = fully black shadow                         |
| [casciian.textBlink](#casciiantextblink)                       | true    | Allow blinking text                                                                                |
| [casciian.blinkMillis](#casciianblinkmillis)                   | 500     | Blinking interval in milliseconds                                                                  |
| [casciian.blinkDimPercent](#casciianblinkdimpercent)           | 80      | Percent to dim when blinking text is invisible (0 = no blink, 100 = invisible)                     |
| [casciian.disablePreTransform](#casciiandisablepretransform)   | false   | Block pre-transform cell effects (like gradients)                                                  |
| [casciian.disablePostTransform](#casciiandisableposttransform) | false   | Block post-transform cell effects (like mouse cursor glow)                                         |
| [casciian.effect.windowOpen](#casciianeffectwindowopen)        | none    | Animation for opening new windows                                                                  |
| [casciian.effect.windowClose](#casciianeffectwindowclose)      | none    | Animation for closing windows                                                                      |

## ECMA48 Terminal Backend

### Color Palette

| Property                                                                       | Default | Description                      |
|--------------------------------------------------------------------------------|---------|----------------------------------|
| [casciian.ECMA48.color0](#color-palette-casciianecma48color0-through-color15)  | #000000 | ECMA48: color for black          |
| [casciian.ECMA48.color1](#color-palette-casciianecma48color0-through-color15)  | #aa0000 | ECMA48: color for red            |
| [casciian.ECMA48.color2](#color-palette-casciianecma48color0-through-color15)  | #00aa00 | ECMA48: color for green          |
| [casciian.ECMA48.color3](#color-palette-casciianecma48color0-through-color15)  | #aa5500 | ECMA48: color for yellow         |
| [casciian.ECMA48.color4](#color-palette-casciianecma48color0-through-color15)  | #0000aa | ECMA48: color for blue           |
| [casciian.ECMA48.color5](#color-palette-casciianecma48color0-through-color15)  | #aa00aa | ECMA48: color for magenta        |
| [casciian.ECMA48.color6](#color-palette-casciianecma48color0-through-color15)  | #00aaaa | ECMA48: color for cyan           |
| [casciian.ECMA48.color7](#color-palette-casciianecma48color0-through-color15)  | #aaaaaa | ECMA48: color for white          |
| [casciian.ECMA48.color8](#color-palette-casciianecma48color0-through-color15)  | #555555 | ECMA48: color for black + bold   |
| [casciian.ECMA48.color9](#color-palette-casciianecma48color0-through-color15)  | #ff5555 | ECMA48: color for red + bold     |
| [casciian.ECMA48.color10](#color-palette-casciianecma48color0-through-color15) | #55ff55 | ECMA48: color for green + bold   |
| [casciian.ECMA48.color11](#color-palette-casciianecma48color0-through-color15) | #ffff55 | ECMA48: color for yellow + bold  |
| [casciian.ECMA48.color12](#color-palette-casciianecma48color0-through-color15) | #5555ff | ECMA48: color for blue + bold    |
| [casciian.ECMA48.color13](#color-palette-casciianecma48color0-through-color15) | #ff55ff | ECMA48: color for magenta + bold |
| [casciian.ECMA48.color14](#color-palette-casciianecma48color0-through-color15) | #55ffff | ECMA48: color for cyan + bold    |
| [casciian.ECMA48.color15](#color-palette-casciianecma48color0-through-color15) | #ffffff | ECMA48: color for white + bold   |

### ECMA48 Settings

| Property                                                          | Default | Description                                                  |
|-------------------------------------------------------------------|---------|--------------------------------------------------------------|
| [casciian.ECMA48.modifyOtherKeys](#casciianecma48modifyotherkeys) | false   | Enable detection of Ctrl-Enter, Ctrl-Tab, Ctrl-Shift-A, etc. |
| [casciian.ECMA48.kittyKeyboard](#casciianecma48kittykeyboard)     | true    | Request Kitty keyboard protocol (CSI u) for disambiguated keys |
| [casciian.ECMA48.rgbColor](#casciianecma48rgbcolor)               | false   | Emit 24-bit RGB for system colors                            |
| [casciian.ECMA48.paletteColor](#casciianecma48palettecolor)       | false   | Emit 256-color palette sequences for system colors           |
| [casciian.treatBoldAsBright](#casciiantreatboldasbright)          | false   | Render bold attribute using bright color palette             |
| [casciian.ECMA48.imageFallbackDisplayMode](#casciianecma48imagefallbackdisplaymode) | halves  | Fallback image mode when sixel/Casciian image protocol is unavailable |
| [casciian.ECMA48.textBlink](#casciianecma48textblink)             | auto    | Control blinking text behavior (off/soft/hard/auto)          |

## Terminal Window (TTerminal)

| Property                                                                        | Default      | Description                                                    |
|---------------------------------------------------------------------------------|--------------|----------------------------------------------------------------|
| [casciian.TTerminal.shell](#casciiantterminalshell)                             |              | Command to use for the terminal shell                          |
| [casciian.TTerminal.TERM](#casciiantterminalterm)                               | host TERM env variable or xterm-256color | TERM environment variable value                                |
| [casciian.TTerminal.closeOnExit](#casciiantterminalcloseonexit)                 | false        | Close the terminal window when the shell exits                 |
| [casciian.TTerminal.hideMouseWhenTyping](#casciiantterminalhidemousewhentyping) | true         | Hide mouse on keystroke in terminal windows                    |
| [casciian.TTerminal.opacity](#casciiantterminalopacity)                         | 95           | Terminal window opacity (10 - 100)                             |
| [casciian.TTerminal.scrollbackMax](#casciiantterminalscrollbackmax)             | 2000         | Number of lines in scrollback buffer (0 = unlimited)           |
| [casciian.TTerminal.cmdHack](#casciiantterminalcmdhack)                         | true         | For Windows, append Ctrl-J after Enter                         |
| [casciian.TTerminal.ptypipe](#casciiantterminalptypipe)                         | auto         | Use 'ptypipe' for the terminal shell to enable window resizing |
| [casciian.TTerminal.setsid](#casciiantterminalsetsid)                           | true         | Run 'setsid script' for terminal shell (non-Windows/Mac)       |

## Text Editor (TEditor)

| Property                                                                    | Default | Description                                    |
|-----------------------------------------------------------------------------|---------|------------------------------------------------|
| [casciian.TEditor.autoWrap](#casciianteditorautowrap)                       | false   | Automatically wrap text to the margin          |
| [casciian.TEditor.hideMouseWhenTyping](#casciianteditorhidemousewhentyping) | true    | Hide mouse on keystroke in text editor windows |
| [casciian.TEditor.margin](#casciianteditormargin)                           | 0       | Right column margin to highlight               |

## Window Styles (TWindow)

| Property                                                                        | Default | Description                          |
|---------------------------------------------------------------------------------|---------|--------------------------------------|
| [casciian.TWindow.borderStyleForeground](#casciiantwindowborderstyleforeground) | double  | Window border style when foreground  |
| [casciian.TWindow.borderStyleInactive](#casciiantwindowborderstyleinactive)     | single  | Window border style when inactive    |
| [casciian.TWindow.borderStyleModal](#casciiantwindowborderstylemodal)           | double  | Window border style when modal       |
| [casciian.TWindow.borderStyleMoving](#casciiantwindowborderstylemoving)         | single  | Window border style when being moved |
| [casciian.TWindow.opacity](#casciiantwindowopacity)                             | 95      | Default window opacity (10 - 100)    |

## Widget Styles

| Property                                                                                   | Default        | Description                     |
|--------------------------------------------------------------------------------------------|----------------|---------------------------------|
| [casciian.TButton.style](#casciiantbuttonstyle)                                            | square         | Button style                    |
| [casciian.TMenu.borderStyle](#casciiantmenuborderstyle)                                    | single         | Menu border style               |
| [casciian.TMenu.opacity](#casciiantmenuopacity)                                            | 95             | Menu window opacity (10 - 100)  |
| [casciian.TPanel.borderStyle](#casciiantpanelborderstyle)                                  | none           | TPanel border style             |
| [casciian.TRadioGroup.borderStyle](#casciiantradiogroupborderstyle)                        | singleVdoubleH | Radio group border style        |
| [casciian.TEditColorTheme.borderStyle](#casciianteditcolorthemeborderstyle)                | double         | Color theme window border style |
| [casciian.TEditColorTheme.options.borderStyle](#casciianteditcolorthemeoptionsborderstyle) | single         | Interior boxes border style     |
| [casciian.controls.padding](#casciiancontrolspadding)                                      | none           | extra left/right padding of controls (single, none) |
---

# Detailed Property Descriptions

## Global Application Settings

### casciian.hideMenuBar

Used by casciian.TApplication.  If true, do not display the pull-down
menu on the top row.  Menu keyboard accelerators will still work.
Default: false.

### casciian.hideStatusBar

Used by casciian.TApplication.  If true, do not display the status bar on
the bottom row.  Status bar keyboard accelerators will still work.
Default: false.

### casciian.hideMouseWhenTyping

Used by casciian.TApplication.  If true, suppress the text-based mouse
pointer after a user presses a key.  Mouse motion will restore the
pointer.  Default: false.

### casciian.textMouse

Used by casciian.TApplication.  If true, display a text-based mouse
pointer, otherwise do not.  Default: false.

### casciian.menuIcons

Used by casciian.TApplication.  If true, show icons at the left of menu
labels if defined. Icons are usually emoticons.  Default: false.

### casciian.menuIconsOffset

Used by casciian.TApplication.  Number of spaces to move the label to
the right to accommodate icons when casciian.menuIcons is enabled.
Valid range: 0-5 (values outside this range will be clamped).
Default: 3.

### casciian.useJline

Used by casciian.backend.ECMA48Terminal.  On non-Windows platforms, when
this property is true, use the JLine library for raw/cooked mode instead
of relying on stty commands.

On Windows, JLine is always used for proper Unicode support (for example,
when the terminal streams are managed by JLine), regardless of the value
of this property. In other words, this property only has an effect on
non-Windows systems.

Default: false (use stty commands on Unix-like systems; always use JLine
on Windows).

### casciian.useTerminalPalette

Used by casciian.backend.ECMA48Terminal.  When set to true, Casciian will
use the terminal's native palette instead of CGA colors.  Default: false.

## Visual Effects and Rendering

### casciian.animations

Used by casciian.TApplication.  If true, allow high-speed animations in
Casciian widgets that support it (currently TButton, TCheckBox, TField,
and TRadioButton), and window open/close effects.  Note that most
animations require 24-bit RGB ("truecolor") support from the terminal.
Default: false.

### casciian.translucence

Used by casciian.TApplication.  If true, alpha-blend windows during
drawing to achieve a glass-like translucence effect.  Note that this
requires 24-bit RGB ("truecolor") support from the terminal.  Default:
false.

### casciian.shadowOpacity

Used by casciian.TApplication.  The opacity percentage (0-100) of window
shadows.  A value of 0 means no shadow, and 100 means fully black shadow
even when translucence is false. Set to 0 to disable shadows completely.
Valid range: 0-100 (values outside this range will be clamped).
Default: 60.

### casciian.textBlink

Used by casciian.backend.ECMA48Terminal.  If true, blinking text may
blink.  If false, blinking text will always be visible without actually
blinking.  Default: true.

### casciian.blinkMillis

Used by casciian.backend.ECMA48Terminal.  The number of milliseconds to
wait before switching the blink from visible to invisible.  If 0,
blinking is disabled.
Valid range: 0-500 (values outside this range will be clamped).
Default: 500.

### casciian.blinkDimPercent

Used by casciian.backend.ECMA48Terminal.  The percent of "dimming" to
do when blinking text is invisible.  0 means no blinking; 100 means
the foreground color matches the background color (like CGA/EGA/VGA
hardware).  Values less than 100 require 24-bit RGB ("truecolor")
support from the terminal to look correct.
Valid range: 0-100 (values outside this range will be clamped).
Default: 80.

### casciian.disablePreTransform

Used by casciian.backend rendering pipeline.  When set to true, blocks
pre-transform cell effects such as gradients.  Default: false.

### casciian.disablePostTransform

Used by casciian.backend rendering pipeline.  When set to true, blocks
post-transform cell effects such as mouse cursor glow.  Default: false.

### casciian.effect.windowOpen

Used by casciian.TApplication.  An optional animation shown when opening
new windows.  Default: none.

Value can be one of the following:

| Value     | Description                                          |
|-----------|------------------------------------------------------|
| none      | No animation                                         |
| fade      | Fade the window by changing its opacity              |
| burn      | Cover the window area with a plasma fire-type effect |
| wipeUp    | Sweep the window contents from bottom-to-top         |
| wipeDown  | Sweep the window contents from top-to-bottom         |
| wipeLeft  | Sweep the window contents from right-to-left         |
| wipeRight | Sweep the window contents from left-to-right         |

### casciian.effect.windowClose

Used by casciian.TApplication.  An optional animation shown when a window
is closed.  See casciian.effect.windowOpen for the available values.
Default: none.

## ECMA48 Terminal Backend

### Color Palette (casciian.ECMA48.color0 through color15)

Used by casciian.backend.ECMA48Terminal.  These properties define the
16-color palette used for terminal display.  Colors 0-7 are the standard
colors (black, red, green, yellow, blue, magenta, cyan, white), while
colors 8-15 are their bold/bright variants.  All values are specified in
hexadecimal RGB format (e.g., #000000 for black).

### casciian.ECMA48.modifyOtherKeys

Used by casciian.backend.ECMA48Terminal.  If true, enable the
"modifyOtherKeys" feature of Xterm to detect things like Ctrl-Enter,
Ctrl-Tab, Ctrl-Shift-A, and so on.  Default: false.

### casciian.ECMA48.kittyKeyboard

Used by casciian.backend.ECMA48Terminal.  If true, request the Kitty
keyboard protocol (CSI u) so key sequences are reported unambiguously
(for example, Ctrl-I vs Tab).  Terminals that do not support this
protocol usually ignore the request.  Default: true.

### casciian.ECMA48.rgbColor

Used by casciian.backend.ECMA48Terminal.  If true, emit T.416-style RGB
colors for normal system colors.  This is expensive in bandwidth, and
potentially terrible looking for non-xterms.  Default: false.

### casciian.ECMA48.paletteColor

Used by casciian.backend.ECMA48Terminal.  If true, emit 256-color
palette sequences (SGR 38;5;n / 48;5;n) for the normal 16 system
colors instead of plain palette numbers.  Default: false.

### casciian.treatBoldAsBright

Used by casciian.backend.ECMA48Terminal.  If true, render the bold
attribute using the bright color palette (legacy behavior).  If false,
emit a real SGR bold and let the terminal decide how to display it.
Default: false.

### casciian.ECMA48.imageFallbackDisplayMode

Used by casciian.backend.ECMA48Terminal.  Controls fallback rendering
for images when sixel or Casciian image protocol is unavailable.

Value can be one of the following:

| Value  | Description                           |
|--------|---------------------------------------|
| halves | Use upper/lower half-block rendering  |
| solid  | Use solid block-style fallback        |

Invalid values are treated as `halves`.  Default: halves.

### casciian.ECMA48.textBlink

Used by casciian.backend.ECMA48Terminal.  Controls whether text specified
with the blinking attribute will never actually blink, be simulated
without sending the blink attribute to the host terminal, or allow the
blink attribute to be sent to the host terminal.  (Overridden by
casciian.textBlink.)

Value can be one of the following:

| Value | Description                                                        |
|-------|--------------------------------------------------------------------|
| off   | Do not blink text at all                                           |
| soft  | Simulate blinking without sending blink attribute to host terminal |
| hard  | Send blink attribute to host terminal                              |
| auto  | Choose soft or hard based on terminal identification               |

Default: auto.

## Terminal Window (TTerminal)

These properties apply to terminal-window widgets (`TTerminal` / `TTerminalWindow`).
If you are using Casciian releases where terminal support is distributed as
the optional `casciian-terminal-component` artifact, include that dependency
to use these settings.

### casciian.TTerminal.shell

Used by casciian.TTerminalWindow.  If set, use this value to spawn the
shell.  If not set, the following commands are used based on the value
of the os.name system property:

| os.name starts with | Command used for terminal shell |
|---------------------|---------------------------------|
| Windows             | cmd.exe                         |
| Mac                 | script -q -F /dev/null          |
| Anything else       | script -fqe /dev/null           |

Default: "" (empty, use automatic selection)

### casciian.TTerminal.TERM

Used by casciian.TTerminalWindow.  The value to use for the TERM
environment variable.  Default: host TERM environment variable if set,
otherwise xterm-256color.

### casciian.TTerminal.closeOnExit

Used by casciian.TTerminalWindow.  If true, close the window when the
spawned shell exits.  Default: false.

### casciian.TTerminal.hideMouseWhenTyping

Used by casciian.TTerminalWindow.  If true, suppress the text-based mouse
pointer after a user presses a key within a terminal window.  Mouse
motion will restore the pointer.  Default: true.

### casciian.TTerminal.opacity

Used by casciian.TTerminalWindow.  The opacity to set for new terminal
windows.  A value of 0 will make the window entirely invisible; a
value of 100 will be fully opaque (no alpha-blending the area
underneath it).
Valid range: 10-100 (values outside this range will be clamped).
Default: 95.

### casciian.TTerminal.scrollbackMax

Used by casciian.TTerminalWindow.  The number of lines in the scrollback
(offscreen) buffer.  If 0, scrollback is unlimited.  Default: 2000.

### casciian.TTerminal.cmdHack

Used by casciian.TTerminalWindow.  If true, append a line feed (Ctrl-J,
hex 0x0a) after every enter/return keystroke (carriage return, Ctrl-M,
hex 0x0d).  This is needed for cmd.exe, but might not be for other
shells.  Default: true.

### casciian.TTerminal.ptypipe

Used by casciian.TTerminalWindow.  If 'true', or if 'auto' and 'ptypipe'
is on the PATH, then spawn shell using the 'ptypipe' utility rather
than 'script'.  This permits terminals to resize with the window.
ptypipe is a separate C language utility, available at
https://gitlab.com/AutumnMeowMeow/ptypipe.  Default: auto.

When casciian.TTerminal.ptypipe is true, and casciian.TTerminal.shell is not
set, then the command used for the terminal shell is
`ptypipe /bin/bash --login`

### casciian.TTerminal.setsid

Used by casciian.TTerminalWindow.  If true, and os.name does not start
with "Windows" or "Mac", spawn shell using the 'setsid' utility to run
'script'.  This runs 'script' in a new process group, permitting
closing the terminal window without crashing the JVM.  Default: true.

When casciian.TTerminal.setsid is true, and casciian.TTerminal.shell is not
set, and os.name does not start with "Windows" or "Mac", then the
command used for the terminal shell is `setsid script -fqe /dev/null`

## Text Editor (TEditor)

### casciian.TEditor.autoWrap

Used by casciian.TEditorWindow.  If true, automatically wrap the text to
fit inside the margin.  Default: false.

### casciian.TEditor.hideMouseWhenTyping

Used by casciian.TEditorWindow.  If true, suppress the text-based mouse
pointer after a user presses a key within a text editor window.  Mouse
motion will restore the pointer.  Default: true.

### casciian.TEditor.margin

Used by casciian.TEditorWindow.  If a positive integer, highlight the
column in the text editor window.  Default: 0.

## Window Styles (TWindow)

### casciian.TWindow.borderStyleForeground

Used by casciian.TWindow.  The glyphs to be used for the window border
and corners when it is the foreground window, not modal or being
moved/resized.  Default: double.

Value can be one of the following:

| Value          | Description                                                                         |
|----------------|-------------------------------------------------------------------------------------|
| default        | Default for widget                                                                  |
| none           | No border                                                                           |
| single         | Single-line border with sharp corners                                               |
| double         | Double-line border with sharp corners                                               |
| singleVdoubleH | Single-line border on the vertical sections, double-line on the horizontal sections |
| singleHdoubleV | Double-line border on the vertical sections, single-line on the horizontal sections |
| round          | Single-line border with rounded corners                                             |

### casciian.TWindow.borderStyleInactive

Used by casciian.TWindow.  The glyphs to be used for the window border
and corners when it is not the foreground window.  See
casciian.TWindow.borderStyleForeground for the available values.
Default: single.

### casciian.TWindow.borderStyleModal

Used by casciian.TWindow.  The glyphs to be used for the window border
and corners when it is a foreground modal window.  See
casciian.TWindow.borderStyleForeground for the available values.
Default: double.

### casciian.TWindow.borderStyleMoving

Used by casciian.TWindow.  The glyphs to be used for the window border
and corners when it is being moved/resized.  See
casciian.TWindow.borderStyleForeground for the available values.
Default: single.

### casciian.TWindow.opacity

Used by casciian.TWindow.  The opacity to set for new windows, in
general.  A value of 0 will make the window entirely invisible; a
value of 100 will be fully opaque (no alpha-blending the area
underneath it).
Valid range: 10-100 (values outside this range will be clamped).
Default: 95.

## Widget Styles

### casciian.TButton.style

Used by casciian.TButton.  The style to draw the button ends and shadow.
Default: square.

Value can be one of the following:

| Value  | Description  |
|--------|--------------|
| square | Square edges |

### casciian.TMenu.borderStyle

Used by casciian.TMenu.  The glyphs to be used for a menu window border
and corners.  See casciian.TWindow.borderStyleForeground for the
available values.  Default: single.

### casciian.TMenu.opacity

Used by casciian.TMenu.  The opacity to set for menus.  A value of 0 will
make the menu entirely invisible; a value of 100 will be fully opaque
(no alpha-blending the area underneath it).
Valid range: 10-100 (values outside this range will be clamped).
Default: 95.

### casciian.TPanel.borderStyle

Used by casciian.TPanel.  The glyphs to be used for a drawn border and
corners.  See casciian.TWindow.borderStyleForeground for the available
values.  Default: none.

### casciian.TRadioGroup.borderStyle

Used by casciian.TRadioGroup.  The glyphs to be used for the box border
and corners around the radio button options.  See
casciian.TWindow.borderStyleForeground for the available values.
Default: singleVdoubleH.

### casciian.TEditColorTheme.borderStyle

Used by casciian.TEditColorThemeWindow.  The glyphs to be used for the
color theme editor window border and corners.  See
casciian.TWindow.borderStyleForeground for the available values.
Default: double.

### casciian.TEditColorTheme.options.borderStyle

Used by casciian.TEditColorThemeWindow.  The glyphs to be used for the
color theme editor interior boxes border and corners.  See
casciian.TWindow.borderStyleForeground for the available values.
Default: single.

### casciian.controls.padding

Named style that controls the extra left/right padding of text and selection controls.
    Supported values:
      * `single` &mdash; reserves one blank cell on the left and right of
        `TField`, `TPasswordField`, `TCheckBox`, `TRadioButton`, `TList`
        (and subclasses such as `TDirectoryList`), and `TTreeView`,
        matching the Turbo Vision visual style.
      * `none` &mdash; renders controls without the extra padding (classic
        Casciian look).
    Like the border styles and `casciian.TButton.style`, this property can
    be changed at runtime from the Desktop Styles dialog under the
    "Controls Padding" selector.  Push buttons (`TButton`), `TEditor`,
    `TLabel`, `TText`, `TCalendar`, scrollbars, and `TProgressBar` are
    intentionally excluded and never receive this padding.
Default: none