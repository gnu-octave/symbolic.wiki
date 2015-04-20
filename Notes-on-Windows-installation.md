Note: the main OctSymPy developer (Colin) has no direct Windows access so this is likely to be a bit rough!  Help *much* appreciated: be bold, edit and improve.

# Installing from packages

First get Octave!  I've tried the "MXE Builds" for 3.8.2.  Upcoming version 4 will have official Windows installer: release candidates are available now.

## Self-contained package

symbolic-win-py-bundle-x.y.z.zip:  No dependencies, includes a Python interpreter and SymPy.

1.  download the file at [releases](https://github.com/cbm755/octsympy/releases)
2.  start Octave, change folder to where your downloads are.
3.  type `pkg install symbolic-win-py-bundle-x.y.z.zip`
4.  type `pkg load symbolic`
5.  type `syms x`


## Regular package (from Octave-Forge)

(*Do not* download the symbolic-x.y.z.zip, we'll use Octave's built-in package manager.  But first we need to install the dependencies).

1.  download Python (from www.python.org?), download SymPy (from www.sympy.org).
2.  install Python.  (TODO: someone please document how to answer the "add to paths" question.)
3.  install SymPy.
4.  start Octave
5.  type `pkg install -forge symbolic`
6.  type `pkg load symbolic`
5.  type `syms x`


## Regular packages (without Octave-Forge)

Follow the steps above, but then manually download symbolic-x.y.z.zip from [releases](https://github.com/cbm755/octsympy/releases)

1.  start Octave, change folder to where your downloads are.
2.  type `pkg install octsympy-x.y.z.zip`
3.  type `pkg load octsympy`
4.  type `syms x`


***

# Issues and workarounds

Please add them here.  I've added a couple things I don't understand very well.  You can/should also [file issues](https://github.com/cbm755/octsympy/issues).

### Python

For the self-contained -windows package, I bundle David Manthey's [single-file stand-alone Python](http://www.orbitals.com/programs/pyexe.html).

Other options are the www.python.org Python installer.  There are other options in the scientific Python community.  I am not familiar with any of them.

### Paths

How paths are supposed to work on modern Windows?  Do Python installers take care of this for you?  If you open a "cmd.exe" command line, does "python" work?  If so, how about "import sympy"?

### SymPy

Does it matter where SymPy is installed?  My experimenting with the self-contained package suggests it does.

### 32 vs 64 bit windows?

Does the self-contained package work on both?  MXE Octave seems to support both.

### GUI

Does the Octave GUI have package management GUI?