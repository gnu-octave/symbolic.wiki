Note: the main Octave Symbolic package developer (Colin) has no direct Windows access so this is likely to be a bit rough!  Help *much* appreciated: please be bold, edit and improve this documentation.

# Installing from packages

First get Octave! The latest version can be downloaded from [https://ftp.gnu.org/gnu/octave/windows/](https://ftp.gnu.org/gnu/octave/windows/). Install with default options.   
Octave should be started from the Octave(GUI) or Octave(CLI) launchers - or from the octave.bat file in the Octave binaries directory. This will ensure that the system path is correctly set for Octave.

## Self-contained "bundle" package

Probably the easiest way to get started.  No dependencies, includes a Python interpreter and SymPy.

1.  download the `symbolic-win-py-bundle-x.y.z.zip` file at [our github releases page](https://github.com/cbm755/octsympy/releases).
2.  start Octave, change folder to where your downloads are.
3.  type `pkg install symbolic-win-py-bundle-x.y.z.zip`
4.  type `pkg load symbolic`
5.  type `syms x`


## Windows installers, Symbolic from Octave-Forge

1.  Download the Python .msi installer from [https://www.python.org/downloads/](https://www.python.org/downloads/). The 2.7.10 version works fine. Install with the following option 'Add python.exe to path' set to 'Will be installed on local hard drive' in the Customize Python dialog.
      * When installing on Windows 10, I had to leave the box "[ ] install for all users" **unchecked*.  I filed Issue #371 about this.
2.  Download the Sympy .exe installer from [https://github.com/sympy/sympy/releases](https://github.com/sympy/sympy/releases). Run the installer 'as administrator'.
3.  Start Octave from the Octave(GUI) or Octave(CLI) launchers - or from the octave.bat.
4.  Run the Octave command: `pkg install -forge symbolic`.  This automatically downloads the latest version.  Some people have reported some (harmless?) warnings about directory creation.
6.  The symbolic package is loaded with the Octave command: `pkg load symbolic`
5.  Try the command `syms x` and then `factor(x^2-x-6)`

## Installing Python and SymPy with Anaconda

It seems that Anaconda is a popular way to install Python and friends on Windows.

Please help document this in a step-by-step fashion.  Does `Symbolic` just work or do we need to do something with `setenv PYTHON ...`?


***

# Issues and workarounds

Please add them here.  I've added a couple things I don't understand very well.  You can/should also [file issues](https://github.com/cbm755/octsympy/issues).

### "ut8_heavy.pl" Perl warnings/errors

Some people are seeing an error (TODO: or is it a warning?) during install:
````
Use of uninitialized value in lc at /usr/lib/perl5/5.8/utf8_
````
See https://savannah.gnu.org/bugs/?49839 and https://github.com/cbm755/octsympy/issues/610.  TODO: does this block installing, or is it just annoying?  TODO: if this is blocking installs, can someone document here what to do with the patch that [Mike Miller posted at the Savannah bug report](https://savannah.gnu.org/support/download.php?file_id=39225)?



### Python

For the self-contained -windows package, I bundle David Manthey's [single-file stand-alone Python](http://www.orbitals.com/programs/pyexe.html).

Other options are the www.python.org Python installer.  There are other options in the scientific Python community.  I am not familiar with any of them.

### Windows XP 

As of 2.3.0, no particular action should be necessary.
~~It is necessary to edit winwrapy.bat file, as it's using a batch command unsupported by XP and other older systems. Details on required changes can be found within the file itself. By default, it should be present in "Octave\Octave-[octave version]\share\octave\packages\symbolic-[symbolic version]\bin\" on the disk Octave has been installed on.~~

### Paths

How paths are supposed to work on modern Windows?  Do Python installers take care of this for you?  If you open a "cmd.exe" command line, does "python" work?  If so, how about "import sympy"?

### SymPy

Does it matter where SymPy is installed?  My experimenting with the self-contained package suggests it does.

### 32 vs 64 bit windows?

Does the self-contained package work on both?  MXE Octave seems to support both.
