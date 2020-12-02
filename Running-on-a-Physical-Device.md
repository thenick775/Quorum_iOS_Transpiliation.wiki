In addition to issuing the command to send to a connected physical iOS device:

`./gradlew ios:launchIOSDevice --info --stacktrace`

which is defined in the robovm gradle plugin, we must manage signing and certificates to get our application installed correctly.

There are two ways to do this, the easiest being to let Xcode manage the singing automatically, requiring a minimal setup as described below.

To set up automatic management of certificates and signing for a Quorum RoboVM project with Xcode:
* First create a blank Xcode project, opening Xcode and going to `File->New->Project->iOS->App`
* Once this project has been generated, navigate to the `Signing & Capabilities` panel of the project
* Ensure that the `Automatically manage signing` box is checked
* Ensure that the bundle identifier in the Xcode project is set to the `app.id` used in the robovm.properties file

  Example:
  `app.id=org.quorumlanguage`
* Select a `team`, `provisioning profile`, and `Signing Certificate`. Some of these may be generated and filled in when selecting a team.

Sample screenshots:


  <img align="left" src="https://github.com/thenick775/Quorum_iOS_Transpiliation/blob/main/graphics/xcodeblankproj.png" width="40%" >   
  <img align="right" src="https://github.com/thenick775/Quorum_iOS_Transpiliation/blob/main/graphics/robovmprops.png" width="40%" style="float:right; padding-right:100px">


