## Subsystem 
The different parts of a robot (ex: Arm, Swerve, etc.)  
For more info, check out https://docs.wpilib.org/en/stable/docs/software/commandbased/subsystems.html

## [Command](https://docs.wpilib.org/en/stable/docs/software/commandbased/commands.html)
Commands perform functions/do stuff.  
The command scheduler calls commands.  

## Component  
They're the hardware and software that make up the subsystems (ex: Motor, code that sets the angle, etc.)

## [Container](https://docs.wpilib.org/en/stable/docs/software/commandbased/structuring-command-based-project.html)
A container for subsystems and commands and most of the **setup** for the robot.  

## Constants 
An easier way to store variables so that we don't have to go all over the place to change the value of variables.

## [Dashboard](https://docs.wpilib.org/en/stable/docs/software/dashboards/smartdashboard/smartdashboard-intro.html)
A piece of software that shows information about the robot.  

## Factory  
class constructors containing methods you set up and create instances of a component.

## Utility 
Other things are needed for the code that doesn't fit anywhere else.

## Vendor Deps 
Libraries for hardware. They consist of JSON files.