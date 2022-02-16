## Robot Organization
Subsystem: The different parts of a robot (ex: Arm, Swerve, etc.) For more info, check out https://docs.wpilib.org/en/stable/docs/software/commandbased/subsystems.html

Command: They're things that perform functions. For more info, check out https://docs.wpilib.org/en/stable/docs/software/commandbased/commands.html

Component: They're the hardware and software that make up the subsystems (ex: Motor, code that sets the angle, etc.)

Container: A container for subsystems and commands and where most of the set up for the robot is contained such as Joystick buttons. For more info, check out https://docs.wpilib.org/en/stable/docs/software/commandbased/structuring-command-based-project.html

Constants: An easier way to store variables so that we don't have to go all over the place to change the value of variables.

Dashboard: A piece of software that shows information about the robot. For more info, check out: https://docs.wpilib.org/en/stable/docs/software/dashboards/smartdashboard/smartdashboard-intro.html

Factory: Code where you set up and create instances of the components into subsystems.

Utility: Other things that are needed for the code that don't fit in anywhere else.

Vendor Deps: Libraries for hardware. They consist of json files.

## Specific Files
.gitignore: It tells GitHub what files to ignore when committing to the GitHub repository. For more info, check out https://www.bmc.com/blogs/gitignore/

.gradle file: It's a type of file that allows you to build the robot code. For more info, check out https://fileinfo.com/extension/gradle

.bat file: It's a file exclusive to Windows that has commands that run in Command Prompt. For more info, check out https://www.windowscentral.com/how-create-and-run-batch-file-windows-10

.json file: It's a file For more info, check out https://fileinfo.com/extension/json. To learn how to use them, check out the Learning Resources.