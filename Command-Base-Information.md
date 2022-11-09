# This is the page for all things for the command base program in WPLIBJ java

[What command based programming is](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html)
## How command based programing works
### Overview
Command based programming works by creating subsystems that can do simple actions. These subsystems then are used in the command side of the command based system to perform more complex actions. The commands are sent through a command scheduler to run in the robot to have it perform that action.
### Subsystems

A subsystem is a basic part of your robot. For example, may be a drive train or an intake. A subsystem hides its parts (motors, sensors, etc) from the rest of the robot so that those parts can only be accessed through the subsystem. 

Subsystems also serve as the backbone for resource management in the command scheduler. The commands can ask for a specific subsystem to be used, and subsystems can only be used for one command at a time. Subsystems can have default commands in them that are used while no other command is using that subsystem.

Note: all subsystems created using the command base will extend the SubsystemBase class. This class allow the subsystem to be used with commands and the command scheduler.

### Commands and Command Groups

Commands are the "complex actions" formed by combining multiple methods defined in your subsystems. A command has 3 states while being run through the command scheduler: initializing, executing, and ending. You can tell the command what to do during each state by calling and overriding the initialize(), execute(), and end() commands. Commands take in subsystems through saying that they are required to run the command. A command can require multiple subsystems. A subsystem can only be used to run one command at a time, that is to say, a subsystem can not be accessed to run multiple commands at once. If you try to use a command that requires a subsystem that is in use, either the new command will not run or the old one will be interrupted.

The structure of a command is as follows:
* The constructor method calls in the subsystem that it needs by passing it in as a parameter and then though the addRequiremnts(subsystem) method
* the initialize() method is called once when the command starts. It can be used to run things that only need to be run once per command schedule as well as run things to start up the command
* the execute() method makes up the bulk of what you command will do. This method is repeatedly called until the command is finished. It is used for the part of your command that needs to be constantly updated.
* the end() method is called when your command ends, whether it finishes normally or is interrupted.

All 
## Similarities between Command-based and Timing-based (used currently)

* Both use subsystems to organize code
* "Robot" class looks the same
* Most methods used are similar
## Differences between Command-based and Timing-based (used currently)
* [Command based uses special format to run commands in autonomous](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-scheduler.html)
* Command base has a "Constants" class that can store universally used variables
* Command base uses a "robot container" to store subsystems and inputs, which acts as the "OI" for the timing based.
* Command base uses a command system to call, schedule, and organize commands.
* Most subsystems in timing base are directly used in robot, while in command based, subsystems are used to form commands which are called.
## Smart Dashboard compatibility
[You can see the status of commands and subsystems with smart dash board](https://docs.wpilib.org/en/stable/docs/software/dashboards/smartdashboard/displaying-status-of-commands-and-subsystems.html)

[You can choose one of multiple autonomies to run with smart dash board using command Base](https://docs.wpilib.org/en/stable/docs/software/dashboards/smartdashboard/choosing-an-autonomous-program-from-smartdashboard.html)