Much of the project structure generation and internal commands are now handled by Quorum Studio, allowing for a one button configuration and send. 

<div align="center"> 

<img src="https://github.com/thenick775/Quorum_iOS_Transpiliation/blob/main/graphics/Screen%20Shot%202020-11-19%20at%201.15.13%20PM.png" height="450px">

</div>

This "Send to iOS" button does a lot, but in essence this is what Quorum is doing under the hood:
* compiling our Quorum source code
* constructing the base gradle project structure and scripts used to invoke the RoboVM compiler
* creating the robovm xml and properties files used to configure the compiler
* generating and compiling the native c/c++ portion of the Quorum code base
* moving all files to their required locations
* after all processing has finished, issues the gradle command to launch on a connected device/simulator

