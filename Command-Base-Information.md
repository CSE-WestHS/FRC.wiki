# This is the page for all things for the command base program in WPLIBJ java

[What command-based programming is](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html)
# How command based programming works
## Overview
Command-based programming works by creating subsystems that can do simple actions. These subsystems then are used in the command side of the command-based system to perform more complex actions. The commands are sent through a command scheduler to run in the robot to have it perform that action.
## [Subsystems](https://docs.wpilib.org/en/stable/docs/software/commandbased/subsystems.html)

A subsystem is a basic part of your robot. For example, could be a drive train or an intake. A subsystem hides its parts (motors, sensors, etc) from the rest of the robot so that those parts can only be accessed through the subsystem. 

Subsystems also serve as the backbone for resource management in the command scheduler. The commands can ask for a specific subsystem to be used, and subsystems can only be used for one command at a time. Subsystems can have default commands in them that are used while no other command is using that subsystem.

Note: all subsystems created using the command base will extend the SubsystemBase class. This class allows the subsystem to be used with commands and the command scheduler.

## [Commands](https://docs.wpilib.org/en/stable/docs/software/commandbased/commands.html)

Commands are the "complex actions" formed by combining multiple methods defined in your subsystems. A command has 3 states while being run through the command scheduler: initializing, executing, and ending. You can tell the command what to do during each state by calling and overriding the `initialize()`, `execute()`, and `end()` commands. Commands take in subsystems by saying that they are required to run the command. A command can require multiple subsystems. A subsystem can only be used to run one command at a time, that is to say, a subsystem can not be accessed to run multiple commands at once. If you try to use a command that requires a subsystem that is in use, either the new command will not run or the old one will be interrupted.

The structure of a command is as follows:
* The constructor method calls in the subsystem that it needs by passing it in as a parameter and then through the add requirements(subsystem) method
* The `initialize()` method is called once when the command starts. It can be used to run things that only need to be run once per command schedule as well as run things to start up the command
* The `execute()` method makes up the bulk of what your command will do. This method is repeatedly called until the command is finished. It is used for the part of your command that needs to be constantly updated.
* The `end()` method is called when your command ends, whether it finishes normally or is interrupted.
* A command also needs a condition to meet to finish running. The `isFinished()` function is used to say whether a command is done running. This boolean command runs after execution and when it turns true, the `end()` function is called. yes, you can just return true or false to have it run once or never stop running.

## [Command Groups](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-groups.html)
Command groups are similar to commands, but instead of passing in subsystems, it passes in other commands. This, as the name implies, group commands together. You can use this to organize and make your code cleaner and easier to read. Command groups are themselves commands too, meaning you can group multiple command groups in other groups. This fact alone makes this tool very powerful, creating a ton of flexibility and utility that otherwise would be very complex to perform. There are 4 types of command groups: SequentialCommandGroup, ParallelCommandGroup, ParalellRaceGroup, and ParalellDeadlineGroup. The only differences between them are how the commands execute and when it finishes.

The Sequential Group runs commands one after another, finishing after the last one is done.

The Parallel Command Group runs each command at the same time, finishing after all commands have finished.

The Parallel Race Group executes each command at the same time, finishing after ANY command is completed. All other commands within that group will be interrupted at this point.

The Parallel Deadline Group executes each command at the same time, finishing after a SPECIFIC command (called the deadline) is completed. All other commands will be interrupted at this point. 

A command group can be created in 1 of 2 ways. 1 is by creating a class for it like you would with the regular commands. The other is by just creating an object of the specific command group with the commands you want as the parameters.

Note: A command group will require ALL subsystems to run that command group. This also means that all commands within any parallel command group must not use the same subsystem more than once.

## [The Command Scheduler](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-scheduler.html)

The Command Scheduler is the class that actually runs the commands. To use this class, you call the `CommandScheduler.getInstance()` method. For the most part, this does not have to be directly accessed, except it must be called in the `robotPeriodic()` method for the command scheduler to actually work (this is done automatically in the template)

Methods the command scheduler uses:

* `schedule()` - this method is called to schedule a command and add it to the list of commands to run
* `run()` - this method runs all scheduled commands
* `disable()` and 'enable()` - these commands disable and enable the scheduler respectively. While disabled, the `run()` and `schedule()` methods won't work.
* `onCommandInitialize`, `onCommandExecute`, `onCommandFinish`, and `onCommandInterrupted` - these are all methods that can be used to do something when something related to a command occurs.

## [Other Classes Used in the Command-Based Project](https://docs.wpilib.org/en/stable/docs/software/commandbased/structuring-command-based-project.html)

### Robot Container
This is the class that will hold all of your subsystems. Here you define your subsystems and commands, bind commands to triggers, etc. This class contains a method called `getAutonomousCommand()`, which you can return a command to have it run during autonomous.

### Constants
This class is a convenient place to store all variables that can be accessed by the entire robot. This can include but isn't limited to speeds, unit conversion factors, PID gains, and sensor/motor ports.

Note: all constants in this class should be declared as "public static final".

# Similarities between Command-based and Timing-based (used currently)

* Both use subsystems to organize code
* "Robot" class looks the same
* Most methods used are similar
## Differences between Command-based and Timing-based (used currently)
* [Command-based uses a special format to run commands in autonomous](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-scheduler.html)
* Command base has a "Constants" class that can store universally used variables
* Command base uses a "robot container" to store subsystems and inputs, which acts as the "OI" for the timing based.
* Command base uses a command system to call, schedule, and organize commands.
* Most subsystems in timing base are directly used in robot, while in command based, subsystems are used to form commands which are called.

# Smart Dashboard compatibility
[You can see the status of commands and subsystems with smart dashboard](https://docs.wpilib.org/en/stable/docs/software/dashboards/smartdashboard/displaying-status-of-commands-and-subsystems.html)

[You can choose one of the multiple autonomies to run with smart dashboard using command Base](https://docs.wpilib.org/en/stable/docs/software/dashboards/smartdashboard/choosing-an-autonomous-program-from-smartdashboard.html)

# Useful Links
[how to bind a command to a button](https://docs.wpilib.org/en/stable/docs/software/commandbased/binding-commands-to-triggers.html)
[Other useful methods for the Command-Based program](https://docs.wpilib.org/en/stable/docs/software/commandbased/convenience-features.html)