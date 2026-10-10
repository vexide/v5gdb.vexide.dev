v5gdb has a command line interface that can decode messages received from the debugger over a USB connection to your V5 brain. This CLI is intended for use with the `StdioTransport`; if you make a custom transport, you will have to make your own alternative.

## Usage

The arguments to v5gdb are the ELF files that describe the program which is currently running on the brain. All frameworks for the VEX V5 output these files as part of their build process, but they are placed in varying locations. See the Getting Started guide for your framework for more information.

Example usage:

```sh
# PROS
v5gdb ./bin/monolith.elf
v5gdb ./bin/hot.package.bin ./bin/cold.package.bin

# vexide
v5gdb ./target/armv7a-vex-v5/release/your_program_name

# VEXcode
v5gdb ./build/your_program_name.elf
```

## TCP Server mode

By default, v5gdb CLI opens directly into the `gdb` command-line REPL interface. If you'd like to use a custom GDB frontend, you can disable this behavior by specifying the `--tcp` flag, which makes v5gdb CLI run headless (similarly to `gdbserver`).

```sh
v5gdb --tcp=localhost:35537
```

When the `--tcp` flag is specified, v5gdb will start a TCP server and wait for a connection on the specified address and port. You can connect to it from a GDB frontend like this:

```
$ gdb -ex "target remote :35537" bin/monolith.elf
Reading symbols from bin/monolith.elf...
Remote debugging using :35537
(gdb)
```

You may have noticed that the above example has the same effect as just running `v5gdb` normally. However, you might find it more useful to use TCP Server mode to integrate v5gdb with your IDE or code editor to set up graphical debugging.

In TCP Server mode, logs and other serial output from the program you are debugging will appear under the `v5gdb` command instead of being interleaved with your GDB session.
