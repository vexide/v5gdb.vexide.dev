# v5gdb: VEX V5 Debugger

v5gdb is a debugger for VEX V5 robots. It lets you pause your program in any function, set breakpoints, step through code line by line, and view or change any variable while your program runs on the brain.

v5gdb runs directly on your V5 brain and connects to [GDB](https://en.wikipedia.org/wiki/GNU_Debugger) (or another compatible debugger, like VS Code) on your computer over the same USB cable you upload programs with. It is developed by the [vexide](https://vexide.dev) team, and its source code is available [on GitHub](https://github.com/vexide/v5gdb).

![v5gdb running in VS Code](assets/debugging_vscode.png)

## Getting Started

Choose your language and framework to get started:

<div class="framework-picker">
  <a href="guide/installation-rust.html">
    <img src="assets/vexide.svg" alt="vexide logo">
    <span><strong>vexide</strong>Installation and setup for Rust projects</span>
  </a>
  <a href="guide/installation-cpp.html">
    <span class="pros-logo" role="img" aria-label="PROS logo"></span>
    <span><strong>PROS</strong>Installation and setup for C++ projects</span>
  </a>
</div>

If you haven't used a debugger before, read [Your first debugging session (C++)](guide/first-debugging-session-cpp.md) for a tutorial. Once you've set up v5gdb in your project, you can optionally configure it to [connect with VS Code](guide/vscode.md). You may also find this [list of common GDB commands](reference/gdb-commands.md) to be a useful reference while you get used to debugging in the terminal.

If something isn't working, see [Troubleshooting](guide/troubleshooting.md).

## Features

- Set breakpoints and step through your code line by line.
- Pause the program anywhere by pressing Ctrl-C, including in infinite loops without sleeps.
- Read and change variables, function arguments, globals, registers, and memory.
- In PROS, each FreeRTOS task shows up as its own thread.
- Robot-specific [monitor commands](reference/monitor-commands.md): stop all motors (or stop them automatically whenever the program pauses), switch competition modes without a field controller, and check the status of connected devices, the battery, and the controller.
- No extra hardware required: it just uses the same USB cable you upload programs with.
- Your program's terminal output still shows up while you debug.
- Works with any debugger that supports the GDB remote protocol, including GDB, LLDB, VS Code, and CLion. See [TCP Server mode](reference/cli.md#--tcp-addr-tcp-server-mode) for using one other than GDB.

## Supported frameworks

v5gdb supports [vexide](https://vexide.dev) (Rust) and [PROS](https://pros.cs.purdue.edu) (C++) programs. The VEXcode framework is not supported at this time.

For both frameworks, it's easy to set up v5gdb. You'll only need to add one line of code to your
program, and your existing code won't need to be changed.

```rs
// vexide
v5gdb::install(V5Debugger::stdio().stop_motors_on_break(true));
```

```cpp
// PROS
v5gdb::install({.stop_motors_on_break = true});
```

## Reference guides

- [Command-line interface](reference/cli.md): all `v5gdb` command-line flags and options.
- [Common GDB Commands](reference/gdb-commands.md): "cheat sheet" of common GDB commands.
- [Monitor Commands](reference/monitor-commands.md): all extra GDB commands added by v5gdb.

### Advanced reference topics

Most users won't need to read these pages, but they can be useful if you're doing something advanced or want to understand how v5gdb works.

- [Transports](reference/transports.md): how to customize the way v5gdb talks to your computer.
- [Internals](reference/internals.md): how v5gdb works under the hood.

## Links

- [Source code](https://github.com/vexide/v5gdb)
- [Releases and changelogs](https://github.com/vexide/v5gdb/releases)
- [Issue tracker](https://github.com/vexide/v5gdb/issues)
- [Source for this website](https://github.com/vexide/v5gdb.vexide.dev)

## Support

If you have questions about v5gdb, let us know in our [Discord server](https://discord.gg/d4uazRf2Nh). We are happy to help with any issues!
