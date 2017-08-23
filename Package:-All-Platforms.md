These steps need to be performed on a [pre-configured development system](https://github.com/parallaxinc/Parallax-IDE/wiki/Developers) every time a new installation package is desired.

## Packaging (All Platforms)

  * Build Parallax IDE
    * Use the steps shown in the repository's readme.md file
  * Remove "Update" message (which doesn't work properly wrapped in NW.js)
    * Remove the _...runtime.onInstalled..._ function from the _background.js_ file
        ```
        chrome.runtime.onInstalled.addListener(function(evt){
          chrome.storage.local.set({newVersion: 'newVersion'});
        });
        ```
  * Package Parallax IDE for Window, Macintosh, and Linux
    * ```$ ./node_modules/.bin/build --chrome-app --win --x64 ./src```
    * This will create a _dist_ folder containing a subfolder for the platform target(s)
  * Clean Up
    * Unfortunately, nwjs-builder-phoenix mangles the icon resources.  Use the application __ResourceHacker__ to remove the icon resources from the windows target _Parallax IDE.exe_ executable and replace them with the icon.ico resource.  This results in a nicely anti-aliased icon at every resolution.
      * Note that Windows Explorer often won't update right away; changing the filename may fix this - restarts don't seem to fix it, but the problem only exists on the system that built it.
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