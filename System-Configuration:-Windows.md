These configuration steps need only be done once per development system.  Once done, follow the [Package Steps](https://github.com/parallaxinc/Parallax-IDE/wiki/Package:-All_Platforms).

## Windows Configuration

  * Install _Git_
  * Install NodeJS
    * [https://nodejs.org/en/](https://nodejs.org/en/)  Used v6.10.3 LTS as of this writing. 
  * Using the Git Bash console, create a folder for packaging
    * ```$ mkdir c:/Temp/ParallaxIDEPkg```
  * Using Windows Explorer, copy the _release files_ from the latest Parallax IDE build into the packaging folder
    * The Parallax IDE release files consists of:
      * ___locales__ (folder)
      * __assets__ (folder)
      * __fonts__ (folder)
      * __icons__ (folder)
      * __background.js__
      * __bundle.js__
      * __index.html__
      * __manifest.json__
  * Initialize folder for node:
    * ```$ npm init```
      * Enter "parallaxide" for _name_
      * Enter proper version for _version_
      * Enter proper description for the project (can be found on the Chrome Web Store page)
      * Enter "background.js" for the _entry point_
      * Choose the default answer for most of the rest of the attributes
        * Except _license_ - enter "MIT"
      * NOTE: pressing ENTER or typing "yes" and pressing ENTER on the _Is this okay? (yes)_ prompt may seem to freeze.  Just give it a moment and Ctrl-C to end it.
    * This will create a package.json file that is required for node operations.
  * Update the newly-created package.json file to include the following distribution line in the _scripts_ section
    * ```"dist": "build --tasks win-x64,linux-x64,mac-x64 --mirror https://dl.nwjs.io/ .",```
    * Make sure to keep the comma at the end of the line if there's another script already after it's pasted line, or append a comma to the script reference previous to where you paste in the distribution line.
    * Here's an example of the entire package.json file:
      ```
      {
        "name": "parallaxide",
        "version": "0.12.0",
        "description": "Write, compile, and download code to your Parallax Boe-Bot Robot or custom BASIC Stamp microcontroller-based electronic creations.",
        "main": "background.js",
        "scripts": {
          "dist": "build --tasks win-x64,linux-x64,mac-x64 --mirror https://dl.nwjs.io/ .",
          "test": "echo \"Error: no test specified\" && exit 1"
        },
        "author": "",
        "license": "MIT",
        "devDependencies": {
          "nwjs-builder-phoenix": "^1.14.3"
        }
      }
      ```
  * Install nw.js
    * ```$ npm install nwjs --save-dev```
  * Install nwjs-builder-phoenix
    * ```$ npm install nwjs-builder-phoenix --save-dev```
    * This will create a _node_modules_ folder with many node libraries, including nwjs-builder-phoenix
    * It may finish with a few warnings; this is okay.

__Possible Installer Setup (unfinished)__
  * Install _Innosetup 5.5.9 (non-Unicode)_
    * [http://www.jrsoftware.org/isdl.php](http://www.jrsoftware.org/isdl.php)
    * Check _Install Inno Setup Preprocessor_ option
    * Check _Create a desktop shortcut_ option
    * If you chose to run Inno Setup, just close the _Open_ dialog for now

## Package
After configuration (above), follow the [Package steps](https://github.com/parallaxinc/Parallax-IDE/wiki/Package:-All-Platforms).