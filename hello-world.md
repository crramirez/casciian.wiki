Hello World For Casciian
========================

The following code below is all that is needed to create a basic
application:

```Java
import casciian.TApplication;

public class MyApplication extends TApplication {

    public MyApplication() throws Exception {
        super(BackendType.XTERM);

        // Create standard menus for Tool, File, and Window.
        addToolMenu();
        addFileMenu();
        addWindowMenu();
    }

    public static void main(String [] args) throws Exception {
        MyApplication app = new MyApplication();
        app.run();
    }
}
```

Compile it with 'javac -cp path/to/casciian.jar MyApplication.java', and run it with 'java -cp path/to/casciian.jar:. MyApplication' .  (You can use your IDE to pull casciian from Maven, and just drop the code above into a new class called MyApplication.)

This will create an application with three menus:

![hello_world_1](uploads/27d9bc85bed2467ef16fe791ed33639c/hello_world_1.png)

The tools menu (with the hamburger icon on left) has items for repainting the desktop, opening an image file, and changing the font:

![hello_world_2](uploads/7e9a3256a3d12e7fe2d2dfa6ff09a1c9/hello_world_2.png)

The file menu has options for spawning a terminal window and exiting.  It is important to have some means of exiting your application, especially for the Xterm backend.  (The Swing backend will automatically exit if you close the frame.)

You can use File-->OS Shell to spawn a terminal.  The terminal itself is a good one: it can pass vttest, handles keyboard and mouse, and can even run Casciian inside.  Here is shot of the vttest SGR colors screen:

![hello_world_5](uploads/18388519fab6fbbe6df8567c264fc57f/hello_world_5.png)

Here is another shot where the host xterm window was made large enough for two terminal windows side-by-side, Midnight Commander running on the left terminal and the Casciian demo application running on the right:

![hello_world_6](uploads/92364f5e4f95828cdc99dd0e722579f6/hello_world_6.png)

When you are ready to exit, select File --> Exit, or press Alt-X.  This brings up a system-modal message box for confirmation:

![hello_world_7](uploads/e26e201333c14a8f85016a618788141e/hello_world_7.png)

Commentary
----------

This example has MyApplication subclass TApplication, and call some functions to add menus in its constructor.  One could also just create TApplication directly, and call the functions on it:

```Java
import casciian.TApplication;

public class HelloWorld {

    public static void main(String [] args) throws Exception {
        TApplication app = new TApplication(TApplication.BackendType.XTERM);
        app.addToolMenu();
        app.addFileMenu();
        app.addWindowMenu();
        app.run();
    }
}
```

Backend Types
-------------

Casciian supports multiple backend types for different environments:

* **BackendType.XTERM** - For terminal emulators (xterm, gnome-terminal, iTerm2, etc.). Recommended for command-line usage.
* **BackendType.SWING** - Uses Java Swing for a graphical window. Ideal for GUI environments or development/debugging.
* **BackendType.ECMA48** - Generic ECMA-48/ANSI terminal support (similar to XTERM).

Troubleshooting
---------------

### Terminal not displaying correctly

If the interface looks garbled or characters don't display properly:

1. **Check terminal compatibility** - See the [supported terminals](terminals) list. Most modern terminals work well, but some may have limited support.

2. **Terminal size detection** - Ensure your terminal properly reports its size. Try resizing the window after starting the application.

3. **UTF-8 encoding** - Casciian requires UTF-8 support. Set your terminal and shell to UTF-8:
   ```bash
   export LANG=en_US.UTF-8
   export LC_ALL=en_US.UTF-8
   ```

4. **True color support** - For best visual experience, use a terminal that supports 24-bit RGB color (true color). Most modern terminals support this.

### Mouse not working

1. **Mouse reporting** - Casciian requires mouse reporting support (SGR mode 1006 or UTF-8 mode 1005). See the [terminals documentation](terminals) for compatible terminals.

2. **Terminal multiplexers** - If using `screen` or `tmux`, ensure the host terminal supports mouse reporting and it's enabled in the multiplexer.

3. **Linux console** - Raw Linux console doesn't support mouse. Use [LCXterm](https://gitlab.com/AutumnMeowMeow/lcxterm) or [Qodem](http://qodem.sourceforge.net) with [GPM](https://github.com/telmich/gpm).

### Application won't exit cleanly

* Always include File menu with Exit option (`addFileMenu()`) or implement your own exit mechanism.
* Press **Alt-X** to trigger the exit confirmation dialog.
* The Swing backend automatically exits when you close the window.
* For XTERM backend, you may need to use Ctrl-C as a last resort if the application hangs.

### Windows-specific issues

On Windows, use one of these terminals for best results:
* Windows Terminal (recommended)
* mintty (included with Git Bash, Cygwin, MSYS2)
* PuTTY
* RLogin

The standard Command Prompt (cmd.exe) has limited support for ANSI escape sequences.

Next Steps
----------

* Explore the [widget gallery](Home#widget-gallery) to see available UI components
* Learn about [layout managers](layout-box) for responsive layouts
* Read the [high-level design](high-level-design) to understand Casciian's architecture
* Check out the [demo applications](demo-application) for more complex examples

