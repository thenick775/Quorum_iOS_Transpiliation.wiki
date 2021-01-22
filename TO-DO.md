 ### Project Items
 - ~Standardize project generation structure in Quorum (in progress)~
 - ~Test and standardize resource access and locations relative to RoboVM~
 - ~Switch to device UUID instead of name in the destination specification (name has edge cases where this type of specification may fail)~
 - ~Test alternate Quorum project templates and accessibility features (in progress)~
 - Implement sound not from a file (ex. [white noise generator](https://quorumlanguage.com/tutorials/dsp/audiowhitenoise.html), [AM & FM Synthesis](https://quorumlanguage.com/tutorials/dsp/audiosynthesis.html) (specifically the AudioSample class)) in the Quorum Standard Library code used to access audio buffers (relevant files containing unimplemented methods located [here](https://bitbucket.org/stefika/quorum-language/src/master/Plugins/SoundPlugin/SoundPlugin/src/plugins/quorum/Libraries/Sound/IOS/))
 - Implement NSAccessibility project, and add the resulting natives to the modified freetype CmakeLists.txt for integration (relevant Apple docs [here](https://developer.apple.com/documentation/appkit/nsaccessibility?language=objc) [here](https://developer.apple.com/documentation/appkit/nsaccessibility) and [here](https://developer.apple.com/documentation/appkit/accessibility_for_macos/nsaccessibility))
 - Implement Cmake natives generation/build through gradle
 - Tactile vibration integration using [CoreHaptic RoboVM bindings](https://github.com/MobiVM/robovm/tree/master/compiler/cocoatouch/src/main/java/org/robovm/apple/corehaptic)