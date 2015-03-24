### How to update a-tint

Suppose you have downloaded a newer version of a-tint and want to replace your old one. How do you do that? The safest version is the following:

* Start polymake
* Type: obliterate_extension("[your a-tint directory]");
* Remove your old a-tint directory (except if you have stored any personal data in it :-) )
* Install a-tint as described under [Installation](https://github.com/simonhampe/atint/wiki/Installation-instructions) (and yes, that means everything in the extension has to be compiled again)

There is potentially faster version, that will also work in most cases:
* Replace your old a-tint directory with the new one
* Open a terminal, go to your a-tint directory and call 'make'
* Once done, restart polymake