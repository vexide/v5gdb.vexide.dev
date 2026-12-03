# Common GDB commands

These are some GDB commands you may find helpful when debugging in the terminal. Type them at the `(gdb)` prompt.

- `layout src` will show you what code is currently running. After running it, `focus cmd` will let you use the up and down arrow keys to quickly select a previous command.
- `break opcontrol` will set a breakpoint on a function named `opcontrol`, and `break main.cpp:15` will put a breakpoint on line 15 of `main.cpp`.
- `delete` removes all breakpoints.
- `step` will step execution forward by a single line of code.
- `next` will step execution forward by a single line of code, and "jump over" function calls.
- `monitor help` will show the [special commands](monitor-commands.md) specific to the V5 debugger.
- `cont` will exit the debug console and continue execution as normal. The debug console session will resume if a breakpoint is hit.
- `quit` will quit the debugger.
- `info locals` will show you the values of all the variables in the current function.
- `info args` will show you the values of all the parameters passed to the current function.
- `info frame` tells you what function is currently running and what file/line number you're on.
- `backtrace` tells you what function called the current function, and what function called that one, and so on.
- `print` can be used to print out certain variables or call functions, like this:
    - Print a variable or expression: `print kp * error`
    - Call a function (C++): `print calculate_number(30, 100, 4)`
    - Call a function (Rust): `print my_crate::calculate_number(30, 100, 4)`
- `finish` will skip to the end of the current function.
