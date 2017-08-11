These steps need to be performed on a [pre-configured development system](https://github.com/parallaxinc/Parallax-IDE/wiki/Developers) every time a new installation package is desired.

## Packaging (All Platforms)

  * Build Parallax IDE
    * Use the steps shown in the repository's readme.md file
  * Package Parallax IDE for Window, Macintosh, and Linux
    * ```$ npm run dist```
    * This will create a _dist_ folder containing a subfolder for each platform target
  * Clean Up
    * Explore each target folder in the _dist_ folder and remove every _package.*_ file
      * These are only good for NWJS projects, not for Chrome App projects, and will prevent the app from starting properly
  * Test
    * Perform normal testing on the app
      * If you receive a message indicating "Your profile can not be used because it is from a newer version of NW.js.", the following is useful:
        * https://github.com/nwjs/nw.js/issues/5761
          * Note: Also look for and delete the "__MSG_appName__" folder in %LOCALAPPDATA% as the Parallax IDE manifest uses that text.
        * http://docs.nwjs.io/en/latest/References/Command%20Line%20Options/#-user-data-dir

__Possible installer (unfinished)__
    * Run InnoSetup
      * _File > Open_ the .spec file: _C:\Users\{username}\PycharmProjects\BlocklyPropClient\package\blocklypropclient-installer.iss_
      * Select _Build > Compile_
    * Now the installer executable will be in the __./dist__ subfolder.