v5gdb includes some extensions to GDB that allow you to control some unique aspects of the V5 brain. These extensions are accessible as subcommands of the "monitor" command (which can be typed as "mon" for short.)

### Competition control

You can use v5gdb to inspect or override the robot's competition state using the `monitor comp` command. This can be useful for testing how your robot would function in different modes outside of a real competition. 

Competition state overrides do not have any effect on the restrictions imposed by VEXos when your robot is autonomous or disabled. For instance, if the competition state is actually "autonomous" but is overridden to "opcontrol", your code will not receive new data from controllers. Alternatively, if a robot is actually in the "opcontrol" state but is overridden to "disabled," it will still be able to move motors.

**`monitor comp`**:

Running the command without any arguments will show you the current competition state and any overrides you have set.

**`monitor comp driver | auton | disabled`**:

Override the current competition mode by specifying `driver` (or `opcontrol`), `auton`, or `disabled`.

**`monitor comp none | fc | switch`**:

Override the current competition system by specifying `none` for disconnected, `fc` for field control, or `switch` for competition switch.

**`monitor comp real`**:

Remove any overrides that you have set by specifying `real`.

### Motor control

You can use the `monitor stop` command to quickly stop all motors attached to your robot.