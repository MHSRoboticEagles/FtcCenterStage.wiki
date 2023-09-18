The software runs on Android and extends the code provided by FTC. 

# Key Concepts

## Subsystem
The robot can be modeled as a collection of cooperating subsystems, such as the `Color Sensor` or `Gyro` subsystem. A subsystem encapsulates the hardware interaction details within it and makes the code easier to manage.

## Command
A command represents a high-level goal accomplished by utilizing one or more subsystems. For example, `Move to Position` can be a command.  

## Op Mode
The robot can operate in different Op(eration) Modes, which can handle different contexts; for example, different starting positions.  