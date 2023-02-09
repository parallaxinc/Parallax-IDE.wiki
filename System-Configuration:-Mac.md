In early 2023, it became necessary to package and release Parallax IDE differently than before.  The macOS Configuration is shown below for this _nwjs wrapped_ version.

## Mac Configuration (nwjs wrapped)
These configuration steps need only be done once per development system.  Once done, follow the [Build and Package steps](https://github.com/parallaxinc/Parallax-IDE/wiki/Package:-Mac).

* Open Terminal (Mac command-line)
* Install _Git_ if necessary
* Install _Git LFS_ if necessary
* Clone the _Parallax-IDE_ repository
  * From the command line...
  * _$ git clone https://github.com/parallaxinc/Parallax-IDE.git_
  * _$ cd Parallax-IDE_
  * _$ git checkout {branch}_
* Install Apple Developer code signing certificates into the KeyChain
  * {This process is complicated and has not been documented by Parallax}

## Build and Package (nwjs wrapped)
After configuration (above), follow the [Build and Package steps](https://github.com/parallaxinc/Parallax-IDE/wiki/Package:-Mac).