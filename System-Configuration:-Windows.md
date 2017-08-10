These configuration steps need only be done once per development system.  Once done, follow the [Package Steps](https://github.com/parallaxinc/Parallax-IDE/wiki/Package:-All_Platforms).

## Windows Configuration

  * Install _Git_
  * Install NodeJS
    * [https://nodejs.org/en/](https://nodejs.org/en/)  Used v6.10.3 LTS as of this writing. 
  * Using the Git Bash console, create a folder for packaging
    * $ mkdir c:/Temp/ParallaxIDEPkg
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
  * Install _Innosetup 5.5.9 (non-Unicode)_
    * [http://www.jrsoftware.org/isdl.php](http://www.jrsoftware.org/isdl.php)
    * Check _Install Inno Setup Preprocessor_ option
    * Check _Create a desktop shortcut_ option
    * If you chose to run Inno Setup, just close the _Open_ dialog for now

## Package
After configuration (above), follow the [Package steps](https://github.com/parallaxinc/Parallax-IDE/wiki/Package:-Windows).