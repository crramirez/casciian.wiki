Casciian - Java Text User Interface Library
===========================================

Casciian is a text-based windowing system loosely reminiscent of
Borland's [Turbo Vision](http://en.wikipedia.org/wiki/Turbo_Vision)
system.  Casciian works on command-line [Xterm-like
terminals](terminals).



Getting Started
---------------

### Installation

**Maven:**
```xml
<dependency>
    <groupId>io.github.crramirez</groupId>
    <artifactId>casciian</artifactId>
    <version><!-- latest version --></version>
</dependency>
```

**Gradle:**
```gradle
implementation 'io.github.crramirez:casciian:<!-- latest version -->'
```

**Direct JAR:**
Download the latest release from the project repository and add it to your classpath.

### Quick Start

See the [Hello World](hello-world) example for a minimal working application, or run the demo to see stock widgets and effects:

```bash
java -jar casciian-demo.jar
```

On Windows, you may need native access enabled:

```bash
java --enable-native-access=ALL-UNNAMED -jar casciian-demo.jar
```



Documentation
-------------

* Writing Casciian applications:
  - Casciian's [high-level design.](high-level-design)
  - Casciian [java.lang.System properties.](System-Properties)
  - Optional modules:
    - `casciian-java-desktop` for `java.desktop` / ImageIO-based image decoding.
    - `casciian-terminal-component` for embedded shell terminals (`TTerminalWindow`).
* Xterm backend:
  - [Supported terminals.](terminals)
  - [Other Casciian-specific escape sequences.](casciian-sequences)
* [Known limitations.](limitations)



Examples
--------

* [Hello World.](hello-world)
* The [official demo.](demo-application)



Widget Gallery
--------------

* [TButton](widget-tbutton)
* [TCalendar](widget-tcalendar)
* [TCheckBox](widget-tcheckbox)
* [TComboBox](widget-tcombobox)
* [TDirectoryList](widget-tdirectorylist)
* [TEditColorThemeWindow](widget-teditcolorthemewindow)
* [TEditDesktopStyleWindow](widget-teditdesktopstylewindow)
* [TEditor](widget-teditorwidget)
* [TEditorWindow](widget-teditorwindow)
* [TExceptionDialog](widget-texceptiondialog)
* [TField](widget-tfield)
* [TFileOpenBox](widget-tfileopenbox)
* [THelpWindow](widget-thelpwindow)
* [THScroller](widget-thscroller)
* [TInputBox](widget-tinputbox)
* [TLabel](widget-tlabel)
* [TList](widget-tlist)
* [TMessageBox](widget-tmessagebox)
* [TPanel](widget-tpanel)
* [TPasswordField](widget-tpasswordfield)
* [TProgressBar](widget-tprogressbar)
* [TRadioGroup](widget-tradiogroup)
* [TScrollableWidget](widget-tscrollablewidget)
* [TScrollableWindow](widget-tscrollablewindow)
* [TSpinner](widget-tspinner)
* [TSplitPane](widget-tsplitpane)
* [TStatusBar](widget-tstatusbar)
* [TTable](widget-ttablewidget)
* [TTableWindow](widget-ttablewindow)
* [TTerminalInformationWindow](widget-tterminalinformationwindow)
* [TTerminal](widget-tterminalwidget)
* [TTerminalWindow](widget-tterminalwindow)
* [TText](widget-ttext)
* [TTextAnsi](widget-ttextansi)
* [TTreeView](widget-ttreeview)
* [TVScroller](widget-tvscroller)
* [TWindow](widget-twindow)


Optional Layout Managers
------------------------

Casciian defaults to absolute positioning of elements within a window.
However, additional layout managers that will respond correctly to
window resizing events are available:

* [BoxLayoutManager](layout-box)
* [StretchLayoutManager](layout-stretch)
