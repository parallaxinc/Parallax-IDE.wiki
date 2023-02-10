These steps are for building and packaging using the _2023 nwjs wrapped_ method and are to be performed on a [pre-configured development system](https://github.com/parallaxinc/Parallax-IDE/wiki/System-Configuration:-Mac).

---

The first steps (below) need to be performed _only_ when an updated version of nwjs is needed.  This is rarely-needed as normally you can reuse the existing version on the developer computer from previous sessions.

## Update nwjs [rare]
  * Download and touch-up desired nw.js release
    * Rename existing .dist/ParallaxIDE.app to preserve it in case of error below
    * Download stable release (not -rcx, -alphax, or -betax) from http://dl.nwjs.io/
    * Extract the downloaded archive
    * Find extracted subfolder and locate nwjs.app within it
    * Move nwjs.app bundle to the **./dist** subfolder
    * Switch to **./dist** subfolder (for next few operations): _cd ./dist_
    * Rename the nwjs.app bundle to ParallaxIDE.app: _mv nwjs.app ParallaxIDE.app_
    * Dequarantine the entire app bundle (else gatekeeper may refuse to let it run locally)
      * Dequarantine recursively with: _xattr -d -r com.apple.quarantine ParallaxIDE.app_
    * Add permissions to read and execute for groups and other users on entire app bundle (else bundle will not run once installed)
      * NOTE: Default permissions on new nwjs bundle are **rwx** for owner and **---** on executable, library, and some subfolders for group and other users, which makes it non-functional for all but owner once the installer places it in the Applications folder  
      * Amend permissions recursively with: _sudo chmod -R g+r+x,o+r+x ParallaxIDE.app/*_
    * Touch-up ParallaxIDE.app 
      * Copy the **./package/mac-resources/ParallaxIDE.icns** file (we'll use it soon)
        * NOTE: The icon should appear in Finder for the ParallaxIDE.icns file; if it does not, it's because the repository has changed it somehow and you'll need to instead copy the file from the old **ParallaxIDE.app/Contents/Resources** bundle
      * On ParallaxIDE.app, right-click > Show Package Contents
        * Then navigate to Contents/Resources subfolder
        * Move the app.icns file to trash
        * Paste the ParallaxIDE.icns file in its place
      * Navigate to the Contents subfolder
      * Open ParallaxIDE app bundle's Info.plist file with XCode
      * Set the "Bundle display name" value to "Parallax IDE" (including quotes; that's important)
      * Note that the "Executable file" should already be nwjs
      * Set the "Icon file" value to ParallaxIDE.icns
      * Set the "Bundle versions string, short" value to the proper Major, Minor, and Release number of the Parallax IDE app
      * All the rest can stay as-is.  Save the file and quit XCode.
    * NOTE: The app bundle's icon may not appear properly in Finder right away.  It will resolve itself when the app bundle is signed in later steps, below.

---

These steps (below) need to be performed every time a new installation package is desired.

## Mac Packaging (nwjs wrapped)
  * Checkout the desired Parallax IDE version
    * Open a command window
    * Check out the needed branch from the _Parallax-IDE_ repository
      * in Git command line: 
        * _$ cd /Users/{username}/{folder}/Parallax-IDE_
        * _$ git checkout origin {branch}_
  * Create **./release** and **./dist/../app.nw** subfolders if necessary
    * If **./release** doesn't exist:  _$ mkdir release_
    * If **./dist/ParallaxIDE.app/Contents/Resources/app.nw** doesn't exist:  _$ mkdir dist/ParallaxIDE.app/Contents/Resources/app.nw_
  * Make Release
    * Run the build script from within the repository directory:
      * _$ ./MakeReleaseMac_
        * This builds and stores the application files in the **<project folder>/release** subfolder and also into the **<project folder>/dist/ParallaxIDE.app/Contents/Resources/app.nw** subfolder (see Note)
        * If the above script doesn't work, this can be achieved in Finder by...
          * navigating to the **./dist** subfolder,
          * finding the ParallaxIDE app,
          * right-click > Show Package Contents,
          * then navigate to Contents/Resources/app.nw subfolder and paste
  * Touch up **Parallax IDE app** product version (NOTE: This step is already done if a new nwjs app release was downloaded and touched up; from steps above)
    * Open Parallax IDE app bundle's Contents/Info.plist file with XCode and set the "Bundle versions string, short" value to the proper Major, Minor, and Release number of the Parallax IDE app
      * NOTE: At the time of this writing, the mac_app_sign_and_package script below says it's setting the version, but it fails to actually do so
  * Sign and Package Parallax IDE
    * _$ cd ./package_
    * _$ ./mac_app_sign_and_package.sh -a "ParallaxIDE" -v #.#.# -d_ __;where #.#.# is the proper application version number__
    * (OPTIONAL) _$ ./mac_app_verify_signatures.sh -a "ParallaxIDE"_
    * Notarize ParallaxIDE package; so Mac Gatekeeper (on macOS Catalina (10.15) and above) allows proper execution
      * _$ ./mac_app_notarize.sh -a "ParallaxIDE" -v #.#.# -d {apple_developer_email_address}_ __;where #.#.# is the proper application version number__
        * NOTES:
          1. Use the App Notarization password (from the Apple Developer account in our password database)
          2. After entering password, the CLI will appear frozen for a couple minutes; it's okay, it's uploading the package to Apple's notary service
          3. If no errors are reported, wait for notarization email (which may be a few minutes)
              * It comes to the Apple Developer account email
          4. When the email arrives, if it reports success, this means Apple has reviewed the app and give it their stamp of approval (called a notarization ticket) signifying that it does not contain any known malicious software.  Their servers communicate the approval information to any macOS Gatekeepers that question it; however, the app needs to have the notarization ticket attached to it; the next step.   
      * If notarization arrives and was successful, staple the notarization ticket to the app...
         * _$ ./mac_app_staple.sh -a "ParallaxIDE" -v #.#.#_ __;where #.#.# is the proper application version number__
           * NOTE: It may complain near the end of the response output that "We do not know how to deal with trailer version..." but this issue doesn't seem to be fatal as it later reports "The staple and validate action worked!"
    * Rename installer
      * _$ package % mv ../dist/ParallaxIDE-#.#.#-setup-MacOS.pkg ../dist/Setup-Parallax-IDE-#.#.#-MacOS.pkg_

Note: The Chrome App must be placed in raw _release_ form (no zipping of folder) so that nwjs launches it with the same chrome.runtime.id each time, in order to not break the local storage api's ability to find the previous session's files.  The issue of starting each time with a different chrome.runtime.id was discussed [here](https://github.com/nwjs/nw.js/issues/7778), which relates to the [domain](http://docs.nwjs.io/en/latest/References/Manifest%20Format/#quick-start) setting, and also [here](https://github.com/nwjs/nw.js/issues/5970), which relates to the [package your app](https://docs.nwjs.io/en/latest/For%20Users/Package%20and%20Distribute/#package-your-app) techniques, but only the latter solution seems to solve the problem in this case.