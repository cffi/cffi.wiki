## Version 0.16.1

Released on August 23rd, 2015.

* _bugfix_: the groveller is now able to process output coming from subprocesses on CLISP, which notably allows it to use the output of pkg-config. (Thanks to Daniel Kochmański.)
* _enhancement_: uffi-compat now runs on ECL. (Thanks to Daniel Kochmański.)

## Version 0.16.0

Released on August 5th, 2015.

* _enhancement_: new type `:bool` type that converts between Lisp boolean and C99 _Bool.
* _enhancement_: support loading 64bit libffi on Windows. (Thanks to Bart Botta.)
* _bugfix_: fix `expand-to-foreign-dyn-indirect` for built-in types. (Thanks to Bart Botta.)
* _bugfix_: fix calling foreign functions in compiled fasls on ECL. (Thanks to Daniel Kochmański.)
* _bugfix_: fix pathname parsing on Windows. (Thanks to Nikodemus Siivola.)
* _bugfix_: groveller now invokes external programs correctly on ECL. (Thanks to Daniel Kochmański.)

## version 0.15.0

Released on May 28th, 2015.

* _enhancement_: `pkg-flags` is a new groveller directive for grabbing `pkg-config` cc-flags. (Thanks to Sumant Oemrawsingh.)
* _enhancement_: `cffi-libffi` uses the aforementioned directive for improved reliability. ([lp:974396](https://bugs.launchpad.net/cffi/+bug/974396))
* _enhancement_: we attempt to mimic the normal behavior of OS X's `dlopen()` so that the semantics are maintained when using CFFI under codesigned programs such as LispWorks 6. ([lp:1414277](https://bugs.launchpad.net/cffi/+bug/1414277))
* _enhancement_: `close-foreign-library` has been implemented on the ECL backend. (Thanks to Daniel Kochmański.)
* _optimization_: inline expansions for foreign bitfield types and functions were added. (Thanks to Ryan Pavlik.)
* _optimization_: an expander for `foreign-enum` was added. (Thanks to Bart Botta.)
* _bugfix_: invocation of C compilers on Windows and/or ECL was fixed. (Thanks to resttime and Daniel Kochmański.)
* _bugfix_: the groveller no longer ignores the `base-type` argument for `constantenum` and `cenum` directives. (Thanks to Mark Cox. [lp:1395242](https://bugs.launchpad.net/cffi/+bug/1395242))
* _bugfix_: handling of return types with translations within cffi-libffi was fixed. (Thanks to Vadim Penzin.)
* CFFI now depends on UIOP, ASDF's utility library.

## version 0.14.0

Released on September 21st, 2014.

* _enhancement_: the ABCL backend has been greatly improved. (Thanks to Cyrus Harmon, Mark Evenson and Olof-Joachim Frahm.)
* _bugfix_: the `:long` type on CCL/Win64 is now correctly sized. (Thanks to Tim Moore.)

## version 0.13.0

Released on May 29th, 2014.

* _enhancement_: cffi-grovel errors are now instances of `grovel-error` rather than `simple-error`. (Thanks to Anton Vodonosov.)
* _bugfix_: `foreign-funcall` was fixed on ABCL + JNA >= 4.0.0. (Thanks to Cyrus Harmon.)

## version 0.12.0

Released on March 5th, 2014.

* _enhancement_: foreign functions defined on Allegro CL don't block the heap nor GC anymore. (Thanks to Felix Filozov.)
* _enhancement_: `with-foreign-slots` can now bind variables to slot pointers as well as values.
* _bugfix_: passing strings to functions via cffi-libffi now works.
* _bugfix_: fixed issue loading libffi on OS X. (Thanks to Camille Troillard.)
* _enhancement_: the Groveller's `bitfield` syntax has been expanded to match the capabilities of `constantenum`. (Thanks to Nicolas Martyanoff.)
* _bugfix_: restored the ECL backend. ([lp:1281140](https://bugs.launchpad.net/cffi/+bug/1281140), reported by Philipp Marek.)
* _enhancement_: the ABCL backend now support JNA 4.0.0. (Thanks to Mark Evenson.)

## version 0.11.2

Released on June 10th, 2013.

* _bugfix_: removed out-of-defpackage exportations to appease SBCL. (Reported by Zach Beane.)
* _enhancement_: ASDF3-support for the groveller. (Thanks to Faré.)

## version 0.11.1

Released on April 3rd, 2013.

* _bugfix_: the ABCL backend now loads the required contribs properly.
* _bugfix_: some callback bugs were fixed in the ACBL backend. (Thanks to Mark Evenson.)
* _bugfix_: the groveller was failing to regenerate its lisp files whenever a grovel- or wrapper-file was modified.

## version 0.11.0

Released on February 25th, 2013.

* _new feature:_ [fsbv](http://repo.or.cz/w/fsbv.git) has been integrated into CFFI, courtesy of Liam Healy. This means we now support passing structs by value via [libffi](http://sourceware.org/libffi/)! **NB:** in order to differentiate between structure passing by value from structure by reference, `(:struct foo)` and `:pointer` should be used. The old way of referring to struct types by bare name is now deprecated.
* _new feature:_ a new MKCL backend has been added courtesy of Jean-Claude Beaudoin.
* _enhancement:_ the ABCL backend has improved considerably thanks to Mark Evenson and Stas Boukarev.
* _enhancement:_ the ECL backend now supports multiple linking strategies thanks to Juanjo Garcia-Ripoll.
* _optimization:_ `foreign-free` is non-consing on SBCL. (Thanks to Stas Boukarev.)
* _bugfix:_ in some situations we were not signalling a warning upon defining a foreign type using a symbol from the `:cl` or `:keyword` packages. Because of this, some projects will see new compilation warnings that will require fixing.
* and various other bugfixes.