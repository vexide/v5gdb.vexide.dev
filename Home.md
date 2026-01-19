Welcome to the v5gdb user manual! This guide will help you set up a debugger for your VEX V5 project.

## Disclaimer

v5gdb is alpha software, so details are subject to change. Currently, v5gdb only supports Rust (e.g. vexide) programs, but it is being developed in a framework-independent way that will allow us to add support for C/C++ (e.g. PROS and VEXcode) later.

Additionally, v5gdb is currently only compatible with the following Git release of vexide:

```toml
[dependencies.vexide]
git = "https://github.com/vexide/vexide.git"
branch = "refactor/abort-stack"
```

## Project setup

Start by adding v5gdb to your project.

```shell
cargo add --git https://github.com/vexide/v5gdb v5gdb
```

To enable debugging support, add the following line somewhere in your program, preferably near the beginning. Currently you'll need to also disable the vexide banner since this is currently causing some issues with the debug console.

```rs
use v5gdb::{debugger::V5Debugger, transport::StdioTransport};

#[vexide::main(banner(enabled = false))]
async fn main(peripherals: Peripherals) {
    v5gdb::install(V5Debugger::new(StdioTransport::new()));
    
    // ...rest...
}
```

> [!TIP]
> Your program should only `install` a debugger if you plan to actually debug it with GDB. When a debugger is installed,
> v5gdb changes the formatting of `print`s and serial writes so it can tell them apart from its debugger
> messages, which might make them seem confusing or hard to read.

Finally, if you've enabled Link Time Optimization for the build profile you plan to debug in, you will need to disable it. `v5gdb` does not support debugging programs that have LTO enabled.

## Debugger setup

You'll need to install some system dependencies.

| Platform                                     | Command                                                |
|----------------------------------------------|--------------------------------------------------------|
| macOS                                        | `brew install gdb`                                     |
| Ubuntu                                       | `apt install gdb-multiarch gcc pkg-config libudev-dev` |
| Fedora                                       | `dnf install gdb gcc systemd-devel`                    |
| Windows, via [msys2](https://www.msys2.org/) | `pacman -S mingw-w64-ucrt-x86_64-gdb`                  |
| (Other)                                      | Let us know what works for you                         |

Additionally, install the `v5gdb` command line interface. This is a support program that helps GDB connect to your VEX V5 brain.

```
cargo install --git https://github.com/vexide/v5gdb v5gdb-cli
```

## Usage

To start the debug console, place a manual breakpoint somewhere in your code after enabling the debugger. This is the only breakpoint you will have to place at build-time.

```rs
use v5gdb::{debugger::V5Debugger, transport::StdioTransport};

#[vexide::main]
async fn main(peripherals: Peripherals) {
    v5gdb::install(V5Debugger::new(StdioTransport::new()));
    
    // ...setup...

    v5gdb::breakpoint();

   // ...rest...
}
```

Upload your program (do not use `--release`):

```
cargo v5 upload
```

When your program reaches the breakpoint, it will pause execution. At this point, you can now start the debug console by running the `v5gdb` command in your terminal.

You will need to specify the path name of the executable ELF file you are running on the V5. Generally, this path is of the form:

- `./target/armv7a-vex-v5/debug/[PROGRAM_NAME]`

```shell
$ v5gdb ./target/armv7a-vex-v5/debug/my_program

GNU gdb (GDB) 16.3
Copyright (C) 2024 Free Software Foundation, Inc.
Reading symbols from ./target/armv7a-vex-v5/debug/my_program...
Remote debugging using :35537
0x0383435c in v5gdb::breakpoint () at src/lib.rs:70
70              asm!("bkpt", options(nostack, nomem, preserves_flags));
(gdb)
```

> [!TIP]
> You cannot run `v5gdb` at the same time as commands like `pros`, `cargo v5`, or `vexcom`.

After entering the debug console, type `finish` to exit the `breakpoint` function. You are now free to debug your program.

Here are some common GDB commands you may find helpful:

- `layout src` will show you what code is currently running.
  After running the above command, focus cmd will let you use the up and down arrow keys to quickly select a previous command.
- `break fib` will set a breakpoint on a function named "fib", and `break main.rs:15` will put a breakpoint on line 15 of `main.rs`.
- `step` will step execution forward by an single line of code.
- `next` will step execution forward by an single line of code, and "jump over" function calls.
- `monitor help` will show the special commands specific to the vexide debugger. These are mostly for debugging the debugger itself.
- `cont` will exit the debug console and continue execution as normal. The debug console session will resume if a breakpoint is hit.
- `quit` will quit the debugger.
- `info locals` will show you the values of all the variables in the current function.
- `info args` will show you the values of all the parameters passed to the current function.
- `info frame` tells you what function is currently running and what file/line number you're on.
- `backtrace` tells you what function called the current function, and what function called that one, and so on.
- `print` can be used to print out certain variables or call functions, like this:
  - Call a function: `print my_crate::calculate_number(30, 100, 4)`
  - Print a variable or expression: `print kp * error`
- `finish` will skip to the end of the current function.


## Considerations

If you try to debug a program that was built in release mode, you might find it act more unpredictable because of the optimizations made by the compiler. Worse, if you have LTO enabled, you may find that v5gdb has trouble hooking into certain events like program exits and prints. To avoid these issues, we recommend debugging programs built in dev mode without optimizations turned on.