Note: the main OctSymPy developer (Colin) has no direct Windows access so this is likely to be a bit rough!  Help *much* appreciated.

# Installing from packages

Under [releases](https://github.com/cbm755/octsympy/releases), we have two types of packages that might work:

 * octsympy-windows-x.y.z.zip:  No dependencies, including Python interpreter and SymPy.

    1.  download the file
    2.  start Octave, change folder to where your downloads are.
    3.  type `pkg install octsympy-windows-x.y.z.zip`
    4.  type `pkg load octsympy`
    5.  type `syms x`


 *  octsympy-x.y.z.zip: Just OctSymPy, you'll need to install dependencies yourself.

    1.  download the file, download Python (from www.python.org?), download SymPy (from SymPy).
    2.  install Python.  (TODO: someone please document how to answer the "add to paths" question.)
    3.  install SymPy.
    2.  start Octave, change folder to where your downloads are.
    3.  type `pkg install octsympy-x.y.z.zip`
    4.  type `pkg load octsympy`
    5.  type `syms x`

# Python

For the "no-dependencies" -windows package, I bundle David Manthey's [single-file stand-alone Python](http://www.orbitals.com/programs/pyexe.html)

Other options are the www.python.org Python installer.  There are other options in the scientific Python community.  I am not familiar with any of them.
