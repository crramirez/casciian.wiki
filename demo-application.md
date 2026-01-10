Demo Application
================

The official demos are located in the `demo` package.  Screenshots from parts of the demos are [over here.](https://casciian.sourceforge.io/screenshots.html)  This document outlines what each demo demonstrates.

Demo1 - Comprehensive Widget Showcase
--------------------------------------

Demo1 is the primary demonstration of Casciian's capabilities and serves as the default main class for the project.

**Features:**
* Runs locally using the XTERM backend
* Showcases the full suite of Casciian widgets and features including:
  - Message boxes and modal dialogs
  - Text fields, input controls, and password fields
  - Radio buttons and checkboxes
  - Text editor (TEditorWindow)
  - Tables (TTableWindow) and tree views
  - Terminal emulator windows
  - Color theme and desktop style editors
  - Progress bars and timers
  - Exception dialog

**Usage:**
```bash
java -jar casciian-full.jar
# or with default settings (no enhanced visuals):
java -jar casciian-full.jar --defaults
```

Demo2 - Telnet Server
----------------------

Demo2 demonstrates Casciian's network capabilities by serving the UI over TCP.

**Features:**
* Multi-user telnet server implementation
* Each client gets their own DemoApplication instance
* Displays connection information (terminal type, username, language)
* Shows how to build multi-user terminal applications

**Usage:**
```bash
java -cp casciian-full.jar demo.Demo2 [port]
# Connect with: telnet localhost [port]
```

Demo3 - Custom I/O Streams
---------------------------

Demo3 demonstrates using separate Reader/Writer streams with custom encoding.

**Features:**
* Uses IBM437 character encoding for input/output
* Shows how to integrate Casciian with custom I/O streams
* Connected directly to System.in/System.out

**Note:** This demo operates with System.in/out not in raw mode, which may cause unexpected behavior. It serves as an example of stream integration rather than optimal usage.

Demo4 - TDesktop and Window Management
---------------------------------------

Demo4 focuses on desktop and window management APIs.

**Features:**
* TDesktop API demonstrations
* Window manipulation (show/hide, maximize/restore)
* Focus-follows-mouse (FFM) functionality
* Custom desktop background with hatch pattern option
* Windows without close boxes
* Desktop buttons and widgets

Demo7 - BoxLayoutManager
-------------------------

Demo7 showcases Casciian's layout management system.

**Features:**
* BoxLayoutManager with horizontal and vertical orientations
* TPanel widgets with various border styles ("round", "singleVdoubleH")
* Custom panel titles and title directions
* Nested layouts demonstrating responsive behavior
* Window resizing with automatic layout adjustments

**See Also:** [BoxLayoutManager documentation](layout-box)

Demo8 - MultiBackend and MultiScreen
-------------------------------------

Demo8 demonstrates advanced multi-user capabilities.

**Features:**
* MultiBackend and MultiScreen functionality
* Headless application with multiple telnet connections
* All users share the same DemoApplication instance
* Dynamic connection handling
* Demonstrates building shared, collaborative terminal applications

**Usage:**
```bash
java -cp casciian-full.jar demo.Demo8 [port]
# Multiple users can connect simultaneously via telnet
```
