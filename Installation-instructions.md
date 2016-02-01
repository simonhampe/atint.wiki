## How to install the polymake extension a-tint 

### You only have to install polymake!

Currently, you need at least version 2.15-beta3 of polymake. Using the latest release (>= 3.0) is recommended. 
**Older versions will not work with a-tint.**
For instructions and downloads see [this page](http://polymake.mathematik.tu-darmstadt.de/doku.php/download/start).

The nice thing is that as of polymake-2.15-beta3, a-tint is already included as a bundled extension. I.e. **there is nothing more to do!**

### Installing a different version of a-tint

**Disclaimer:** In all probability, you don't need to do this. If you insist on doing so, be aware that the version of a-tint lying in the master branch might require new polymake features that are not yet in the current release. In that case you'll also need access to the latest development version of polymake. Again - this should normally be unnecessary.

In case, you want to use a different version of a-tint than the one that is included in polymake, you'll need to do the following:

* When installing polymake (from source!), configure with the option --without-atint
* Follow the steps below.

#### Obtaining a-tint

* Go to the [main page](https://github.com/simonhampe/atint) of the repository and make sure you have selected the master branch (That should, by default, be the case). On the right hand side, there is a button saying "Download zip". Click it. You should now be downloading a zip file called "atint-master.zip" or something similar. 
* Alternatively, you can click on the "Releases" tab at the top and download an official (pre)release. This is often more stable, put possibly not quite as up to date.
* Extract the zip file to whereever you like. If you want, you can rename the newly created "atint-master" directory to something snappier, e.g. "atint".

#### Importing a-tint

* Start polymake
* Type 'import_extension("[directory of the extension]");' and hit Enter. 
* Wait. Polymake now compiles the extension and that might take a while.
* exit; and restart polymake.
* That's it.

### Starting a-tint

a-tint is part of polymake's application tropical. You can start polymake directly in tropical by typing 'polymake -Atropical' in your console.

### If you can't install polymake, use Docker!
In case you're using Windows, getting polymake to work is rather difficult, perhaps impossible. There might also be problems with newer versions of MacOS or your highly customized Linux kernel that you just don't have the time to figure out. In this case: Use [Docker](https://www.docker.com/)! This is essentially a lightweight virtual machine, which allows you to load so-called 'docker images' created by other people. Sebastian Gutsche has created [a great Docker image](https://hub.docker.com/r/sppcomputeralgebra/sppdocker/), which contains not only the latest polymake snapshot, but tons of other cool software as well - already installed! The only thing you have to do is install Docker - which is probably even easier than installing polymake.

### If you can't install polymake, use polymake-in-a-box
If you really just want to do a quick and small calculation and don't need to save,load or visualize anything, you can use [polymake in a box](http://polymake.org/doku.php/boxdoc).