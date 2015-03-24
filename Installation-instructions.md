## How to install the polymake extension a-tint 

First, you'll need polymake installed on your computer, I recommend having the latest version. Older versions may or may not work with a-tint.
For instructions and downloads see [[http://polymake.mathematik.tu-darmstadt.de/doku.php/download/start|this page]].

** Note: ** As of polymake 2.14, cdd has been included as a bundle and thus a-tint needs to require it in its .ext file. This makes it essentially incompatible with older polymake versions. If you have an older version of polymake, either use the "-before-polymake-214" release in the Downloads tab, comment out the "REQUIRE bundled:cdd" lines in the polymake.ext file or update to a newer polymake version (recommended).

Assuming you have successfully installed polymake, proceed as follows:

### Obtaining a-tint

* Go to the downloads link in the navigation bar to your left and download either the current release (release names are always "atint-(date)-(time).tar.gz" and unpack it somewhere (e.g. /home/hampe/) or you can also download the current repository, i.e. the most recent version of a-tint. This is more up to date, but you also risk that I might have forgotten to remove some erroneous testcode before committing, so a-tint won't compile properly... ;-) In this case the zip file will contain a directory with some weird long name like "repos09-r-...". You might want to rename that directory to something more catchy, e.g. "atint"

### Importing a-tint

* Start polymake
* Type 'import_extension("[directory of the extension]");' and hit Enter. In our example case, the precise command would be 'import_extension("/home/hampe/atint/");'
* Wait. Polymake now compiles  some parts of the extension. 
* Type 'application "atint";' and hit Enter.
* Wait. Now polymake compiles most of a-tint and that might take a while.
* That's it.

### Starting a-tint

You can start polymake directly in a-tint by typing 'polymake -Aatint' in your console.
