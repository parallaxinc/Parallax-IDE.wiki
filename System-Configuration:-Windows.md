These configuration steps need only be done once per development system.  Once done, follow the [Package Steps](https://github.com/parallaxinc/Parallax-IDE/wiki/Package:-All_Platforms).

## Windows Configuration

  * __IMPORTANT:__ Don't use _McAfee_ (or possibly any anti-virus) on build system - it prevents proper builds of BlocklyPropClient installer
  * Install _Git_
  * Install _Python v2.7.12_ 32-bit / 64-bit (as appropriate)
    * [https://www.python.org/downloads/release/python-2712/](https://www.python.org/downloads/release/python-2712/)
    * Use standard destination
    * NOTE: 32-bit and 64-bit versions need to be built on the corresponding OS - there appears to be no way to build both from a single OS.
  * Install _PyCharm v2016.2.3_ - Community Edition - this is convienent for package installation
    * [https://confluence.jetbrains.com/display/PYH/Previous+PyCharm+Releases](https://confluence.jetbrains.com/display/PYH/Previous+PyCharm+Releases)
    * Check option to create desktop shortcut
    * Uncheck .py association
  * Run PyCharm (be patient, it takes a long time to start sometimes) and then...
    * If prompted, select _I do not have a previous version..._
    * Allow default options on _Initial Configuration_ dialog
    * Select _Check out from Version Control > Git_
    * Set _Git Repository URL:_ to __https://github.com/parallaxinc/BlocklyPropClient.git__
    * Click _Test_ button
    * If test successfull, click the _Clone_ button
    * Choose to open the project's directory
    * Select _File > Settings..._
    * Expand the _BlocklyPropClient_ item
    * Select _Project Interpreter_
    * In the right pane, select the _+_ button (_Install_)
      * If the _+_ button is grayed out, try closing the _Settings_ window and reopening it again
    * In the _Available Packages_ window
      * Uncheck the _Install to user's site packages directory..._ item
      * Search for and _Install Package_ for each of the items below
        * Install _ws4py v0.3.5+_
        * Install _CherryPy v8.1.0_    (Select _CherryPy_, check the _Specify version_ box, and select _8.1.0_)
        * Install _pyserial v3.1.1_    (Select _pyserial_, check the _Specify version_ box, and select _v3.1.1_)
        * Install _PyInstaller v3.1.1_ (Select _PyInstaller_, check the _Specify version_ box and select _v3.1.1_)
          * Do not use v3.2 as it creates an msc..100 dependency
     * Close the _Available Packages_ window
     * Click the _Apply_ button (if available) on the _Settings_ window
     * Click _OK_ on the _Settings_ window
     * Wait for the installation steps (status bar of PyCharm) to finish
     * Exit PyCharm
  * Install _Innosetup 5.5.9 (non-Unicode)_
    * [http://www.jrsoftware.org/isdl.php](http://www.jrsoftware.org/isdl.php)
    * Check _Install Inno Setup Preprocessor_ option
    * Check _Create a desktop shortcut_ option
    * If you chose to run Inno Setup, just close the _Open_ dialog for now

## Build and Package
After configuration (above), follow the [Build and Package steps](https://github.com/parallaxinc/BlocklyPropClient/wiki/Build-and-Package:-Windows).