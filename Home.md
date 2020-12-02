# Welcome to the Quorum_iOS_Transpiliation wiki!

This was done as my Senior Design Project for CS 472, at the University of Las Vegas, Nevada.

Here I will be documenting from start to finish the process of integrating RoboVM into the quorum build chain, along with creating an iOS project utilizing the RoboVM gradle plugin.

## Why this project was necessary

RoboVM was bought by Xamarin, and converted to closed source code. This transition caused a block for Quorum applications within the iOS market, as there was no way to run the generated java bytecode on iOS devices in a suitable open source manner. Since the iOS is one of the platforms that cannot run the java virtual machine, running the code without intermediate actions was unfeasible.

This conflict motivated us to seek out a solution, the open source fork of RoboVM maintained by MobiVM and its gradle plugin, where this system is an ahead-of-time compiler for Java bytecode, targeting Linux, Mac OS X and iOS. We have successfully incorporated this system into the Quorum Studio build chain structure.

