These steps are for building and packaging using the _2023 nwjs wrapped_ method and are to be performed on a [pre-configured development system](https://github.com/parallaxinc/Parallax-IDE/wiki/System-Configuration:-Windows).

---

The first steps (below) need to be performed _only_ when an updated version of nwjs is needed.

## Update nwjs [rare]
  * Download and touch-up desired nw.js release
    * Download stable release (not -rcx, -alphax, or -betax) from http://dl.nwjs.io/
    * Save it to **<project folder>/package/win-resources/nwjs/**
    * Extract it into **<project folder>/package/win-resources/nwjs/dependencies/** folder
    * Move (don't copy) the **nw.exe** file from the **dependencies** folder up into the **nwjs** folder
    * Rename the **nw.exe** file to **nw-v#.##.#-win-xAA.exe** _;where # and A exactly matches that of the stable release archive file and the bit-size (32 or 64 bit) of the system, respectively_
    * Touch-up **nw-v#*.exe** file's attributes
      * Open the **nw-v#*.exe** file using Resource Tuner
      * Replace the *Icon Group > IDR_MAINFRAME English* with the **parallaxide.ico** file
        * Select *IDR_MAINFRAME English*, right-click and choose *Resource Tools > Add or Replace Icon within Icon Group* (or press SHIFT+CTRL+R)
      * Update the *Version > 1: English* items as follows:
        * **CompanyName:** Parallax Inc.
        * **FileDescription:** Parallax IDE
        * **LegalCopyright:** Copyright 2023, Parallax Inc., the NW.js community, and The Chromium Authors. All rights reserved.
        * **ProductName:** Parallax IDE - packaged with NW.js
        * **CompanyShortName:** Parallax
        * **ProductShortName:** Parallax IDE
      * Save the nw-v#*.exe file 
  * Copy (don't move) the touched-up nw-v#*.exe file into the **<project folder>/package/win-resources/nwjs/dependencies/** folder
  * Rename the newly-copied nw-v#*.exe file (in the **<project folder>/package/win-resources/nwjs/dependencies/** folder) to **ParallaxIDE.exe**
  * Touch up **ParallaxIDE.exe** product version
    * Open newly-created **dependencies/ParallaxIDE.exe** file using Resource Tuner
      * Update the *Version > 1: English* items as follows:
        * In the explorer pane (left side), expand _Version_ and select the _1: English (United States)_ item 
        * In the **Object Inspector** (lower-left), set the File Version's Major, Minor, and Release properly (do not change the Product Version)
        * Click the "F" button to update the FileVersion string.  Remove the build value, if desired
      * Save the file, ParallaxIDE.exe
    * Code-sign the ParallaxIDE.exe
  * This file is now the target executable to run the Parallax IDE app once the app files have been placed (in the steps below)

---

These steps (below) need to be performed every time a new installation package is desired.

## Windows Packaging (nwjs wrapped)
  * Checkout the desired Parallax IDE version
    * Open a command window
    * Check out the needed branch from the _Parallax-IDE_ repository
      * in Git command line: 
        * _$ cd C:\Users\{username}\{folder}\Parallax-IDE_
        * _$ git checkout origin {branch}_
    * NOTE: The source can be run from here- no build process needed; however, follow extra steps below to package for Windows
  * Make Release
    * Run the build script from within the repository directory:
      * _$ ./MakeReleaseWin_
        * This builds and stores the application files in the **<project folder>/release** subfolder and also into the **<project folder>/package/win-resources/nwjs/dependencies/package.nw** subfolder (see Note)
  * Package Parallax IDE
    * Run Inno Setup Compiler
    * Open the installer script
      * _File > Open_ the .iss file: _C:\Users\{username}\{folder}\Parallax-IDE\package\parallaxide-installer.iss_
      * Find and update the MyAppVersion value according to the app version
      * Save updated file
      * Select _Build > Compile_
    * Now the installer executable will be in the **./release_exe** subfolder
    * Rename the installer to: Setup-Parallax-IDE-v#.#.#.exe __;where # is the proper application version number__
    * Code-sign the installer

Note: The Chrome App must be placed in raw _release_ form (no zipping of folder as was done in the past) so that nwjs launches it with the same chrome.runtime.id each time, in order to not break the local storage api's ability to find the previous session's files.  The issue of starting each time with a different chrome.runtime.id was discussed [here](https://github.com/nwjs/nw.js/issues/7778), which relates to the [domain](http://docs.nwjs.io/en/latest/References/Manifest%20Format/#quick-start) setting, and also [here](https://github.com/nwjs/nw.js/issues/5970), which relates to the [package your app](https://docs.nwjs.io/en/latest/For%20Users/Package%20and%20Distribute/#package-your-app) techniques, but only the latter solution seems to solve the problem in this case.

### Additional Notes
  * [Inno Setup](http://www.jrsoftware.org/isdl.php) is used to create a Windows installer.
  * Need to use [Resource Tuner](http://www.heaventools.com/download-resource-editor.htm) to edit the internal resources (Icons, names, versions, and descriptions) of the nw.exe (later BlocklyProp Launcher.ede).
  * Need to use [IcoFx](https://icofx.ro) (if needed) to edit the .ico (Win) and/or .icns (Mac) files to be used as resources of the above.