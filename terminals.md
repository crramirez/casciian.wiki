Terminal Features
=================

Casciian can use the following features of a terminal if available:

* Mouse clicks.

* Mouse motion, including dragging and resizing windows.

* 24-bit ("true color") RGB.

Terminals
---------

Most popular terminals can run Casciian, but a few might not support
all of Casciian's features.  The table below lists the terminals last
tested against Casciian:

| Terminal            | Environment        | Mouse Click | Mouse Cursor | Images  |
|---------------------|--------------------|-------------|--------------|---------|
| xterm               | X11                | yes         | yes          | yes(7)  |
| jexer               | CLI, X11, Windows  | yes         | yes          | yes     |
| casciian            | CLI                | yes         | yes          | yes(11) |
| wezterm             | X11, Windows, Mac  | yes         | yes          | yes     |
| foot                | Wayland            | yes         | yes          | yes     |
| contour             | X11                | yes         | yes          | yes     |
| mlterm              | X11                | yes         | yes          | yes     |
| RLogin              | Windows            | yes         | yes          | yes     |
| st-sx               | X11                | yes         | yes          | yes     |
| xterm.js(8)         | Web                | yes         | yes          | yes     |
| Windows Terminal(6) | Windows            | yes         | yes          | yes     |
| alacritty           | X11                | yes         | yes          | no      |
| Windows Console     | Windows            | yes         | yes          | no      |
| mintty              | Windows            | yes         | yes          | no(9)   |
| ghostty             | X11                | yes         | yes          | no      |
| warp                | Wayland            | yes         | yes          | no      |
| gnome-terminal      | X11, Wayland       | yes         | yes          | no      |
| terminator          | X11, Wayland       | yes         | yes          | no      |
| iTerm2              | Mac                | yes         | yes          | no(5)   |
| kitty               | X11                | yes         | yes          | no      |
| konsole             | X11                | yes         | yes          | no(11)  |
| lcxterm             | CLI, Linux console | yes         | yes          | no      |
| putty               | X11, Windows       | yes         | yes          | no(2)   |
| rio                 | X11, Windows, Mac  | yes         | yes          | no(11)  |
| rxvt-unicode        | X11                | yes         | yes          | no(2)   |
| xfce4-terminal      | X11                | yes         | yes          | no      |
| zutty               | X11                | yes         | yes          | no      |
| yakuake             | X11                | yes         | yes          | no(11)  |
| screen              | CLI                | yes(1)      | yes(1)       | no(2)   |
| tmux                | CLI                | yes(1)      | yes(1)       | no      |
| zellij              | CLI                | yes         | yes          | no(10)  |
| qodem(3)            | CLI, Linux console | yes         | yes(4)       | no      |
| DomTerm             | Web                | yes         | no           | no(11)  |
| darktile            | X11                | yes         | no           | no(5)   |
| qodem-x11           | X11                | yes         | no           | no      |
| yaft                | Linux console (FB) | no          | no           | yes     |
| Linux               | Linux console      | no          | no           | no(2)   |
| MacTerm             | Mac                | no          | no           | no(2)   |

1 - Requires mouse support from host terminal.

2 - Also fails to filter out sixel data, leaving garbage on screen.

3 - Latest in repository.

3b - Latest in repository, using graphics PR branch.

4 - Requires TERM=xterm-1003 before starting.

5 - Sixel images can crash terminal.

6 - Windows Terminal 1.22 Preview, released on August 27, 2024.

7 - Run xterm with: `xterm -xrm "XTerm*decTerminalID: vt340" -xrm "XTerm*allowWindowOps: true"`

8 - Using jerch's xterm-addon-image.

9 - Terminal has sixel support, but doesn't announce it.

10 - zellij supports sixel, but Casciian's output can overwhelm it,
resulting in it becoming unresponsive to user input.

11 - Terminal has sixel support, but shows artifacts.

[More info](https://www.arewesixelyet.com/)

Terminal Widgets
----------------

The table below lists embeddable widgets tested against Casciian recently:

| Terminal                | Language   | Mouse Click | Mouse Cursor | Link                                                                         |
|-------------------------|------------|-------------|--------------|------------------------------------------------------------------------------|
| jexer (ECMA48)          | Java       | yes         | yes          | https://gitlab.com/AutumnMeowMeow/jexer                                      |
| upp-components Terminal | C++        | yes         | yes          | https://github.com/ismail-yilmaz/upp-components/tree/master/CtrlLib/Terminal |
| xterm.js(2)             | TypeScript | yes         | yes          | https://xtermjs.org                                                          |
| gowid                   | Go         | yes         | yes          | https://github.com/gcla/gowid                                                |
| urwid                   | Python     | no          | no           | https://github.com/urwid/urwid                                               |
| JediTerm                | Java       | yes         | no           | https://github.com/JetBrains/jediterm                                        |
