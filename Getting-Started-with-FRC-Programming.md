# Documentation

- [WPILib Docs](https://docs.wpilib.org/en/stable/index.html)
  - This is an excellent overview of everything FRC, from basic hardware terms, programming, networking, using the various software tools, and provides links to examples.  Read this.

# Setting up VSCode

- Install WPILib tools/VSCode [latest release](https://github.com/wpilibsuite/allwpilib/releases/latest)
  - Setup instructions for [VSCode](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html)
  - Installing [3rd party libraries](https://docs.wpilib.org/en/stable/docs/software/vscode-overview/3rd-party-libraries.html#rd-party-libraries)
  - REV sparkmax [online installation](https://docs.revrobotics.com/sparkmax/software-resources/spark-max-api-information#online-installation)

- Log in to [GitHub on VSCode](https://code.visualstudio.com/docs/editor/github)
  - Install [Git for Windows](https://git-scm.com/downloads) - accept all defaults on the installer
  - Follow the directions on [GitHub on VSCode](https://code.visualstudio.com/docs/editor/github) to also [clone this repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository), saving a local copy to work on


# Other Tools

- [FRC Game Tools](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html)
- [Phoenix Installer](https://docs.ctre-phoenix.com/en/stable/ch05_PrepWorkstation.html)
  - [Prep Workstation - Phoenix Specific Docs](https://docs.ctre-phoenix.com/en/stable/ch05_PrepWorkstation.html)
- [Good programming practices](https://frc-pdr.readthedocs.io/en/latest/index.html)

# Debugging
**Note**: you must be connected to the robot to debug (networked via ethernet or wifi)

#### Viewing Console Output and Logs
- Use the [roboRIO console viewer](https://docs.wpilib.org/en/stable/docs/software/vscode-overview/viewing-console-output.html).
- You can alternatively use the RioLog in VSCode by clicking `Ctrl+Shift+P`, then `WPILib: Start RioLog`

#### Debugging Robot Code
- From VSCode, hit `Ctrl+Shift+P`, type `WPILib: Debug Robot Code` and then press `Enter`.
- You can add breakpoints to examine lines in the code during execution by clicking next to the line number in the code editor.

#### CAN Bus Faults
- First, determine what the issue is. Green is typically good, blinking red typically means that there's actively a problem that we need to fix, and blinking yellow means that there was a problem, but we need to clear a fault.
  - [Status Lights Quick Reference](https://docs.wpilib.org/en/stable/docs/hardware/hardware-basics/status-lights-ref.html?highlight=faults#status-light-quick-reference)
- Connect your computer to the robot and use [Phoenix Tuner software](https://docs.ctre-phoenix.com/en/stable/ch03_PrimerPhoenixSoft.html#what-is-phoenix-tuner) to self-test the CAN bus to clear a sticky fault (orange light).
- Verifying the robot is connected to the robot controller
  - [Verifying Robot Controller Connection](https://docs.ctre-phoenix.com/en/stable/ch05_PrepWorkstation.html)