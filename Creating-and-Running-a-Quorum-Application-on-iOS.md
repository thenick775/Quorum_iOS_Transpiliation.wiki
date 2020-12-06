Much of the project structure generation and internal commands are now handled by Quorum Studio, allowing for a one button configuration and send. 

Configuration of native compilation and external resources are managed through `Edit->Edit Project Properties`, as shown below.

<div align="center">  

Mobile Configuration |  Send to iOS Button
:-------------------------:|:-------------------------:
<img float="left" src="https://github.com/thenick775/Quorum_iOS_Transpiliation/blob/main/graphics/mobileconfig.png" height="450px"> | <img float="left" src="https://github.com/thenick775/Quorum_iOS_Transpiliation/blob/main/graphics/Screen%20Shot%202020-11-19%20at%201.15.13%20PM.png" height="450px">

</div>

This "Send to iOS" button does a lot, but in essence this is what Quorum Studio is doing under the hood:
* compiling our Quorum source code to jar files
* constructing the base gradle project structure and scripts used to invoke the RoboVM compiler
* creating the robovm xml and properties files used to configure the compiler
* generating and compiling the native C/C++/Objective-C portion of the Quorum code base using Xcode and Cmake
* moving all files to their required locations
* after all processing has finished, issues the RoboVM gradle command to launch on a connected device/simulator

In addition to this, the [robovm gradle plugin](https://github.com/robovm/robovm-gradle-plugin) is also exposed within the iOS folder through the gradle wrapper located there.
Meaning that we can also manually issue the gradle command to launch on a connected device/simulator, shown below:

````    
    For a simulator run:
        ./gradlew ios:launchIPhoneSimulator --info --stacktrace
````
````
    For a connected physical device run the following command:
        ./gradlew ios:launchIOSDevice --info --stacktrace  

    note this requires a separate xcode project for code signing,
    described further in the following page
````

After running these commands, if specified your simulator is launched, and then the app is installed onto the specified device.


Example screenshots:
<div align="center">  

Modified Skybox  |  Physics3D Sample Template |  Graphics2D Sample Template  |  Live iPhone Capture
:-------------------------:|:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://github.com/thenick775/Quorum_iOS_Transpiliation/blob/main/graphics/skybox.png" width="202"> | <img src="https://github.com/thenick775/Quorum_iOS_Transpiliation/blob/main/graphics/Screen%20Shot%202020-10-30%20at%206.33.28%20PM.png" width="200"> |  <img src="https://github.com/thenick775/Quorum_iOS_Transpiliation/blob/main/graphics/Screen%20Shot%202020-10-30%20at%206.33.28%20PM-2.png" width="200"> |  <img src="https://github.com/thenick775/Quorum_iOS_Transpiliation/blob/main/graphics/liveiphonecapture.png" width="235">

</div>

Note: The live iPhone capture was created by taking a screenshot on my personal iPhone of the running application, where this was edited onto an iPhone X template

