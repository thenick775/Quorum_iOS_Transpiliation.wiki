# Welcome to the Quorum_iOS_Transpiliation wiki!

This was done as my Senior Design Project for CS 472, at the University of Las Vegas, Nevada.

Here I will be documenting from start to finish the process of integrating RoboVM into the quorum build chain, along with creating an iOS project utilizing the RoboVM gradle plugin.

### Why this project was necessary

RoboVM was bought by Xamarin, and converted to closed source code. This transition caused a block for Quorum applications within the iOS market, as there was no way to run the generated java bytecode on iOS devices in a suitable open source manner. Since the iOS is one of the platforms that cannot run the java virtual machine, running the code without intermediate actions was unfeasible.

This conflict motivated us to seek out a solution, the open source fork of RoboVM maintained by MobiVM and its gradle plugin, where this system is an ahead-of-time compiler for Java bytecode, targeting Linux, Mac OS X and iOS. We have successfully incorporated this system into the Quorum Studio build chain structure.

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
<td>This application is used for Xcode project generation, related to native C/C++ code base compilation</td>
</tr>
<tr>
<td>NF3</td>
<td> Operating System</td>
<td>Guaranteed support for OS X Catalina, and Big Sur</td>
</tr>
<tr>
<td>NF4</td>
<td> Java Version</td>
<td>We will support bytecode transpilation for Java JDK 1.8, the same specification as Quorum outputs.</td>
</tr>
<tr>
<td>NF5</td>
<td> Robovm Gradle Plugin</td>
<td>This plugin defines the tasks needed to interact with the robovm compiler. Current tested version: 2.3.10-SNAPSHOT</td>
</tr>
<tr>
<td>NF6</td>
<td> iOS Version(s)</td>
<td>We will be supporting iOS versions 9 - 14.</td>
</tr>
</tbody></table>
<td> Cmake</td>
<td>This application is used for Xcode project generation, related to native C/C++ code base compilation</td>
</tr>
<tr>
<td>NF8</td>
<td> Operating System</td>
<td>Guaranteed support for OS X Catalina, and Big Sur</td>
</tr>
<tr>
<td>NF10</td>
<td> Java Version</td>
<td>We will support bytecode transpilation for Java JDK 1.8, the same specification as Quorum outputs.</td>
</tr>
<tr>
<td>NF15</td>
<td> iOS Version(s)</td>
<td>We will be supporting iOS versions 9 - 14.</td>
</tr>
</tbody></table>
