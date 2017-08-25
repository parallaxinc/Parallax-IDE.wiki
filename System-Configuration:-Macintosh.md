Some of these configuration steps may need to be performed each time you package.  Once done, follow the [Package Steps](https://github.com/parallaxinc/Parallax-IDE/wiki/Package:-All_Platforms).

## Macintosh Configuration

  * Install _Git_
  * Clone the Parallax-IDE repository
  * Checkout the _repackage_ branch
  * Install NodeJS
    * [https://nodejs.org/en/](https://nodejs.org/en/)  Used v6.10.3 LTS as of this writing. 
  * Using the Git Bash console, create a folder for packaging
    * ```$ mkdir c:/Temp/ParallaxIDEPkg```
  * Create a subfolder for the app contents
    * ```$ cd c:/Temp/ParallaxIDEPkg```
    * ```$ mkdir app```
  * Using Windows Explorer, copy the _drivers_ and _package_ subfolders (from the local Parallax IDE repository's _repackage_ branch) into the packaging folder c:/Temp/ParallaxIDEPkg
  * Using Windows Explorer, copy the _release files_ from the latest Parallax IDE build into the packaging folder's _app_ subfolder c:/Temp/ParallaxIDEPkg/app
    * The Parallax IDE release files consists of:
      * ___locales__ (folder)
      * __assets__ (folder)
      * __fonts__ (folder)
      * __icons__ (folder)
      * __background.js__
      * __bundle.js__
      * __index.html__
      * __manifest.json__
  * Initialize packaging root folder for node:
    * ```$ cd c:/Temp/ParallaxIDEPkg```
    * ```$ npm init```
      * Enter "parallaxide" for _name_
      * Enter proper version for _version_
      * Enter proper description for the project (can be found on the Chrome Web Store page)
      * Enter "background.js" for the _entry point_
      * Choose the default answer for most of the rest of the attributes
        * Except _license_ - enter "MIT"
      * NOTE: pressing ENTER or typing "yes" and pressing ENTER on the _Is this okay? (yes)_ prompt may seem to freeze.  Just give it a moment and Ctrl-C to end it.
    * This will create a package.json file that is required for node operations.
  * Update the app subfolder's manifest.json file to include details the build settings.
    * Adjust details (some are variables that don't work in this context)
      * Update the _name_ attribute's value to be ```"Parallax IDE"```
      * Include a new attribute, _companyName_: ```"companyName": "Parallax Inc.",```
      * Update the _description_ attribute's value to be ```"Write, compile, and download code to your Parallax Boe-Bot Robot or custom BASIC Stamp microcontroller-based electronic creations."```
    * Find the _app_ section (should be near the end), locate it's ending '}', add a comma ',' after it followed by the _build_ and _window_ sections below
    * 
```
      "build": {
        "appId": "com.parallax.parallaxide",
        "outputPattern": "${NAME}-${PLATFORM}-${ARCH}",
        "win": {
          "icon": "icons/icon.ico"
        },
        "mac": {
          "icon": "icons/icon.icns"
        }
      },
      "window": {
        "icon": "icons/icon128.png"
      }
```
  * Here's an example of the entire manifest.json file:
      ```
      {
        "name": "Parallax IDE",
        "companyName": "Parallax Inc.",
        "description": "Write, compile, and download code to your Parallax Boe-Bot Robot or custom BASIC Stamp microcontroller-based electronic creations.",
        "version": "0.12.0",
        "manifest_version": 2,
        "default_locale": "en",
        "permissions": [
          "serial",
          "unlimitedStorage",
          "syncFileSystem",
          "storage",
          "usb",
          {
            "usbDevices": [
              {
                "vendorId": 1027,
                "productId": 24577
              },
              {
                "vendorId": 1027,
                "productId": 24597
              }
            ]
          }
        ],
        "icons": {
          "16": "icons/icon16.png",
          "48": "icons/icon48.png",
          "128": "icons/icon128.png"
        },
        "app": {
          "background": {
            "scripts": [
              "background.js"
            ]
          }
        },
        "build": {
          "appId": "com.parallax.parallaxide",
          "outputPattern": "${NAME}-${PLATFORM}-${ARCH}",
          "win": {
            "icon": "icons/icon.ico"
          },
          "mac": {
            "icon": "icons/icon.icns"
          }
        },
        "window": {
          "icon": "icons/icon128.png"
        }
      }
      ```
  * Install nw.js
    * ```$ npm install nwjs --save-dev```
  * Install nwjs-builder-phoenix
    * ```$ npm install nwjs-builder-phoenix --save-dev```
    * This will create a _node_modules_ folder with many node libraries, including nwjs-builder-phoenix
    * It may finish with a few warnings; this is okay.

Install Setup Tool
  * Install _Innosetup 5.5.9 (non-Unicode)_
    * [http://www.jrsoftware.org/isdl.php](http://www.jrsoftware.org/isdl.php)
    * Check _Install Inno Setup Preprocessor_ option
    * Check _Create a desktop shortcut_ option
    * If you chose to run Inno Setup, just close the _Open_ dialog for now

## Package
After configuration (above), follow the [Package steps](https://github.com/parallaxinc/Parallax-IDE/wiki/Package:-All-Platforms).