### Introduction
This step in the project automation and creation was arguably the more complex portion, being how Quorum code calls down to natively written functions interacting with the iOS operating system. 

Much of this code was already in place, but was spread out among various archive files and was hard to recompile and move between machines.

In summary before getting into the details, what I did here was take the Xcode and cmake projects incorporated in the following static archive files from the previous Quorum iOS iteration:
* libGameEngineCPlugins.a
* libfreetype.a
* libObjectAL.a

And merged these into a single compact cmake project, that is capable of generating the Xcode project needed to compile for iOS architectures.

This was necessary as we required the ability to compile for different devices, being simulators and physical devices, while also having control over which version of iOS we target.

### Regenerating natives on your machine

To begin, delete all auto generated files/folders present in the `xcode_all_natives_v2allcmake` folder. Your directory structure should now only contain the following:

       |-xcode_all_natives_v2allcmake
   
            |--ObjectAL
    
            |--freetype-2.5.5
    
            |--ios
    
            |--ios_cmake


Now that all the generated content has been removed, we can issue the cmake generation command:

`/Applications/CMake.app/Contents/bin/cmake -G Xcode ./freetype-2.5.5/CMakeLists.txt -DCMAKE_TOOLCHAIN_FILE=/Users/nickvancise/Desktop/xcode_all_natives_v2allcmake/ios_cmake/iOS.cmake -B.`

Explanation: 
