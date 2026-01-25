This chapter discusses how to add v5gdb to a C++ project using PROS.

> [!Caution]
> By default, PROS uses the `.bss` section as the stack. This will corrupt v5gdb's memory. Until they fix this,
> you must edit the PROS linker script to set a dedicated stack.
>
> Here is an example modification to `v5-common.ld` that may work for you:
>
> ```diff
>  /* Generate Stack and Heap definitions */
>
> + .stack (NOLOAD) : {
> +    . = ALIGN(16);
> +    __stack_start = .;
> +    . = ORIGIN(HEAP);
> +    __stack = .;
> +    __stack_end = .;
> + } > RAM
>
>  .heap (NOLOAD) : {
>     . = ALIGN(16);
>     _heap = .;
>     HeapBase = .;
>     _heap_start = .;
>     . += _HEAP_SIZE;
>     _heap_end = .;
>     HeapLimit = .;
>  } > HEAP
> ```
>
> Additionally, v5gdb has not been well-tested with PROS's preemptive multitasking architecture.


## Building v5gdb

You will need to separately compile the v5gdb library before you can use it in your C++ project. v5gdb is a Rust project, so you'll need to install Rust as well as these system dependencies:

| Platform                                     | What to install                                                |
|----------------------------------------------|--------------------------------------------------------|
| macOS                                        | Install [Rust](https://rustup.rs) and `xcode-select --install`                                     |
| Ubuntu                                       | Install [Rust](https://rustup.rs) and `apt install gcc pkg-config libudev-dev` |
| Fedora                                       | Install [Rust](https://rustup.rs) and `dnf install gcc systemd-devel`                    |
| Windows | Install [Rust](https://rustup.rs) and [Visual Studio](https://rust-lang.github.io/rustup/installation/windows-msvc.html#msvc-prerequisites)                  |
| (Other)                                      | Let us know what works for you                         |

Additionally, install the `v5gdb` command line interface using the command below. This is a support program that helps GDB connect to your VEX V5 brain.

```
cargo install --git=https://github.com/vexide/v5gdb v5gdb-cli
```

Now, clone the v5gdb repository and build the library for inclusion in your C++ program:

```
git clone https://github.com/vexide/v5gdb
cd v5gdb
cargo build --target=armv7a-vex-v5 -p=v5gdb-ffi -r
```

After building, copy the file `./target/armv7a-vex-v5/release/libv5gdb.a` into the `firmware` directory of your PROS project. Also, copy the file `./ffi/v5gdb.h` into the `include` directory of your PROS project.

## Project setup

To enable debugging support, add the following lines to your `initialize` function, preferably near the beginning

```cpp
#include "v5gdb.h"

void initialize() {
	v5gdb::install(v5gdb::StdioTransport());
    // ...rest...
}
```

It's okay to install a debugger even if you aren't sure whether you'll be using v5gdb - the debugger's features only activate when you first hit a breakpoint.

### Debugger setup

Install GDB using one of the following commands:

| Platform                                     | Command                                                |
|----------------------------------------------|--------------------------------------------------------|
| CLion IDE (any platform)                     | (None, it's built-in!)                                 |
| macOS                                        | `brew install gdb`                                     |
| Ubuntu                                       | `apt install gdb-multiarch` |
| Fedora                                       | `dnf install gdb`                    |
| Windows, via [msys2](https://www.msys2.org/) | `pacman -S mingw-w64-ucrt-x86_64-gdb`                  |
| (Other)                                      | Let us know what works for you                         |

## Usage

To enter the debug console, place a manual breakpoint somewhere in your code. This is the only breakpoint you will have to place at build-time.

```rs
#include "v5gdb.h"

void initialize() {
	v5gdb::install(v5gdb::StdioTransport());

    // ...setup...

    v5gdb::breakpoint();

    // ...rest...
}
```

Upload your program:

```
pros mu
```

When your program reaches the breakpoint, it will pause execution. At this point, you can now view the debug console by running the `v5gdb` command in your terminal.

You will need to specify the path name of the executable ELF file you are running on the V5. Generally, this path is of the form:

- `./bin/hot.package.elf` and `./bin/cold.package.elf`,
- or `./bin/monolith.elf`.

```shell
$ v5gdb ./bin/hot.package.elf ./bin/cold.package.elf

GNU gdb (GDB) 16.3
Copyright (C) 2024 Free Software Foundation, Inc.
Reading symbols from ./bin/hot.package.elf...
add symbol table from file "./bin/cold.package.elf"
(y or n) y
Reading symbols from ./bin/cold.package.elf...
Remote debugging using :35537
initialize () at src/main.cpp:19
19              printf("Hello world\n");
(gdb)
```

> [!TIP]
> You cannot run `v5gdb` at the same time as commands like `pros`, `cargo v5`, or `vexcom`.
