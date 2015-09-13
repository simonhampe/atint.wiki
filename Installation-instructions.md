## How to install the polymake extension a-tint 

First, you'll need polymake installed on your computer.

Currently, you need at least the [perpetual beta](http://polymake.org/doku.php/perpetualbeta). **Older versions will not work with a-tint.**
For instructions and downloads see [this page](http://polymake.mathematik.tu-darmstadt.de/doku.php/download/start).

Assuming you have successfully installed polymake, proceed as follows:

### Obtaining a-tint

* Go to the [main page](https://github.com/simonhampe/atint) of the repository and make sure you have selected the master branch (That should, by default, be the case). On the right hand side, there is a button saying "Download zip". Click it. You should now be downloading a zip file called "atint-master.zip" or something similar. 
* Alternatively, you can click on the "Releases" tab at the top and download an official (pre)release. This is often more stable, put possibly not quite as up to date.
* Extract the zip file to whereever you like. If you want, you can rename the newly created "atint-master" directory to something snappier, e.g. "atint".

### Importing a-tint

* Start polymake
* Type 'import_extension("[directory of the extension]");' and hit Enter. 
* Wait. Polymake now compiles the extension and that might take a while.
* exit; and restart polymake.
* That's it.

### Starting a-tint

a-tint is part of polymake's application tropical. You can start polymake directly in tropical by typing 'polymake -Atropical' in your console.