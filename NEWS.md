## Version 0.24.1

Released on April 3rd, 2021.

* _bugfix_: reverted the groveller's newly introduced support for floats and doubles in the `:auto` type. ([lp#1922428](https://bugs.launchpad.net/bugs/1922428))

## Version 0.24.0

Released on April 2nd, 2021.

* _bugfix_: callbacks with stdcall calling convention were not taking effect on SBCL. ([lp#1890671](https://bugs.launchpad.net/bugs/1890671))
* _enhancement_: optimize cycle checking in `parse-type`, which is sometimes invoked at runtime.
* _enhancement_: uffi-compat converts UFFI types to CFFI types at macro-expansion time when possible, improving performance.
* _feature_: new built-in types `:size`, `:ssize`, `:intptr`, `:uintptr`, `:ptrdiff` and `:offset`. (Shinmera)
* _bugfix_: fixed loading/closing of foreign libraries on sbcl/macosx. (Stas Boukarev)
* _enhancement_: optimized type lookups. (Paul F. Dietz)
* _enhancement_: adapted to macOS Big Sur's new constraints on framework loading. ([lp#1906982](https://bugs.launchpad.net/bugs/1906982)) (ellisvelo)
* _bugfix_: fixed the edge case of empty structure/union definitions. (Stuart Dilts)
* _enhancement_: `load-foreign-library` now looks for libraries also in `/opt/homebrew/lib` when on macosx/arm64. (Cyrus Harmon)
* _enhancement_: the groveller's `:auto` type is now able to detect floats and doubles. (Salad Tea)

## Version 0.23.0

Released on July 10th, 2020.

* _feature_: `define-foreign-library`D has a new keyword arg `:canary`, to allow detecting statically compiled libraries
* _feature_: ABCL now implements MAKE-SHAREABLE-BYTE-VECTOR
* _bugfix_: the ASDF class `:c-file` now correctly passes `:cflags` to the C compiler instead of ignoring them
* _bugfix_: avoid --export-dynamic on Solaris because the flag is unsupported and its intended effect is the default

## Version 0.22.0

Released on May 11th, 2020.

* _bugfix_: apply translations to struct typedefs. (Madhu)
* _bugfix_: handle recent SBCL versions that no longer push `:sb-linkable-runtime` to `*features*`. ([lp#1866386](https://bugs.launchpad.net/bugs/1866386))
* _new feature_: `defcenum` now accepts a new `:allow-undeclared-values`. (Shinmera)
* _bugfix_: minor adjustments to cffi/c2ffi and cffi-tests for LispWorks. ([lp#1876713](https://bugs.launchpad.net/bugs/1876713), [lp#1877156](https://bugs.launchpad.net/bugs/1877156))

## Version 0.21.0

Released on Jan 24th, 2020.

* _bugfix_: use libtool on macOS. (Ed Langley)
* _bugfix_: fix varargs on ABCL. (Cyrus Harmon)
* _bugfix_: load shared libraries on SBCL without threads on macOS. (Mark Skilbeck)
* _enhancement_: add compiler macro for `inc-pointer`. (Stelian Ionescu)
* _bugfix_: handle recent SBCL versions that no longer push `:linkage-table` to `*features*`.

## Version 0.20.1

Released on May 29th, 2019.

* _enhancement_: add support for libffi.so.7.
* _enhancement_: include MacPorts's `lib/` in `darwin-fallback-library-path`.
* _bugfix_: handle ECL's ASDF 3.1.8.

## Version 0.20.0

Released on November 12th, 2018.

* _new feature_: a new grovel directive, `feature`, has been added. It allows items to be added to `*features*` or another list if specified c preprocessor macros are defined. (Courtesy of Stuart Dilts.)
* _new feature_: improve support for variadic functions. Functions `foreign-funcall-varargs` and 
  `foreign-funcall-pointer-varargs` are now exported.
* _enhancement_: arguments to `make-array` can be specified when using `foreign-array-to-lisp`. 
* _enhancement_: update ASDF usage according to ASDF guidelines.
* _enhancement_: improved the ECL backend with proper varargs support and updated manual and test suite to reflect ECL's improved support for callbacks, long long types and Unicode. (Courtesy of Daniel Kochmanski.)
* _enhancement_: increase chances of finding libffi headers on FreeBSD.
* _bugfix_: the groveller's `:cc-flags` ASDF option has been restored and is not ignored when CFLAGS is set. (Thanks to Stuart Dilts and Stas Boukarev.)
* _bugfix_: handle pathnames within `define-foreign-library definitions`. ([lp#1720626](https://bugs.launchpad.net/cffi/+bug/1720626))

## Version 0.19.0

Released on June 27th, 2017.

* _new feature_: a new CFFI-SYS backend for Clasp has been added, courtesy of Frank Gröninger.
* _enhancement_: `cffi/c2ffi` now handles anonymous `enum`s properly, properly parses double float constants and has a new facility, `callback-factory`, that allows users to customize form generation. (Thanks to Chris Bagley.)
* _enhancement_: various improvements to `cffi-toolchain`. (Thanks to François-René Rideau.)
* _bugfix_: foreign library alternatives are now searched taking into account the `search-path` provided to `load-foreign-library` (or equivalently specified via `define-foreign-library`). (Thanks to Pavel Korolev.)

## Version 0.18.0

Released on October 15th, 2016.

* _enhancement_: the groveller wrapper `in-package` directive now catches missing packages earlier and more clearly. (Thanks to Chris Bagley.)
* _enhancement_: added `expand-into-foreign-memory` optmization hook similar to `expand-to-foreign`. (Thanks to Chris Bagley.)
* _enhancement_: cffi-toolchain no longer needlessly depends on a very recent ASDF. (Thanks to Stas Boukarev.)
* _optimization_: a new `foreign-slot-pointer` compiler macro avoids slot info lookups at runtime when then struct type and slot name are constant. (Thanks to Chris Bagley.)  
* _bugfix_: cffi-toolchain parses command flags properly on windows. (Thanks to Mirko Vukovic.)
* _bugfix_: various cffi/c2ffi fixes. (Thanks to Attila Lendvai.)
* _bugfix_: defcallback fixed on Android/ECL. (Thanks to Daniel Kochmanksi.)
* _bugfix_: the ABCL backend has been fixed to handle recent JNA changes. (Thanks to Daniel Kochmanksi.)


## Version 0.17.1

Released on March 12th, 2016.

* _bugfix_: restored the `:sizet` type.
* _bugfix_: fixed some regressions in `defcenum`.
* _bugfix_: the cffi-toolchain system depends on cffi, but it wasn't explicit in the ASDF system.

## Version 0.17.0

Released on February 19th, 2016.

* _new feature_: new system `cffi/c2ffi`, courtesy of Attila Lendvai, that integrates produces CFFI bindings via [c2ffi](https://github.com/rpav/c2ffi), a clang-based FFI wrapper generator. (Not yet documented in the manual, sorry.)
* _new feature_: the groveller now provides `:static-image-op` and `:static-program-op` ASDF operations for static linking wrapper libraries generated by the groveller see [Ch. 14 &mdash; Static Linking](https://common-lisp.net/project/cffi/manual/html_node/Static-Linking.html) in the User Manual, for more information.
* _enhancement_: on Allegro CL, don't try to release the heap on platforms that don't support it and honor `without-interrupts` on platforms that do.
* _enhancement_: exported various `foreign-array` operations. (Still not documented in the manual, sorry.) 
* _bugfix_: handle enums when calling functions via libffi.
* _bugfix_: tweak the groveller to work on ARM64.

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