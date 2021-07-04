# Welcome to the Quorum iOS Transpiliation wiki!

This was done as my Senior Design Project for CS 472, at the University of Las Vegas, Nevada.

Here I will be documenting from start to finish the process of integrating RoboVM into the quorum build chain, along with creating an iOS project utilizing the RoboVM gradle plugin.

### Why this project was necessary

RoboVM was bought by Xamarin, and converted to closed source code. This transition caused a block for Quorum applications within the iOS market, as there was no way to run the generated java bytecode on iOS devices in a suitable open source manner. Since iOS is one of the platforms that cannot run the java virtual machine, running the code without intermediate actions was unfeasible.

This conflict motivated us to seek out a solution, the open source fork of RoboVM maintained by [MobiVM](http://robovm.mobidevelop.com) and its gradle plugin, where this system is an ahead-of-time compiler for Java bytecode, targeting Linux, Mac OS X and iOS. We have successfully incorporated this system into the [Quorum Studio](https://quorumlanguage.com/download.html) build chain structure, allowing Quorum's reach to extend into a market where it is needed the most!

### This project is now featured in the Quorum Studio 3.0 and Quorum 9.0 release! Featured release notes [here](https://quorumlanguage.com/release.html)

### Requirements

<table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">id</th>
<th title="Field #2">Title</th>
<th title="Field #3">Requirements Description</th>
</tr></thead>
<tbody><tr>
<td>NF1</td>
<td> Xcode</td>
<td>This application is used to sign the code for running on a real device, along with compilation of natives. It will link a signing certificate tied to an apple id, to the app id defined in the Robovm properties file. Current tested versions: Xcode 10 - 12.</td>
</tr>
<tr>
<td>NF2</td>
<td> Cmake</td>
<td>This application is used for Xcode project generation, related to native C/C++ code base compilation. Current tested version: 3.18.4</td>
</tr>
<tr>
<td>NF3</td>
<td> Quorum Studio</td>
<td>This is the integrated development environment for Quorum, managing compilation and project generation</td>
</tr>
<tr>
<td>NF4</td>
<td> Java Version</td>
<td>We will support bytecode transpilation for Java JDK 1.8, the same specification as Quorum outputs</td>
</tr>
<tr>
<td>NF5</td>
<td> Robovm Gradle Plugin</td>
<td>This plugin defines the tasks needed to interact with the robovm compiler. Current tested version: 2.3.10-SNAPSHOT</td>
</tr>
<tr>
<td>NF6</td>
<td> Operating System</td>
<td>Guaranteed support for OS X Catalina, and Big Sur</td>
</tr>
<tr>
<td>NF7</td>
<td> iOS Version(s)</td>
<td>We will be supporting iOS versions 9 - 14.2</td>
</tr>
</tbody></table>

