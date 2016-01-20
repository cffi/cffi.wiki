## What

It's a proposal to implement the generation of optional wrappers
(```defstruct```'s or ```defclass```'es) around foreign objects
in cffi/c2ffi.

You're welcome to edit it.

## Why

Debugging is expensive, so it's important to bring visible symptoms
of errors closer to the time/place of the errors themselves in the
program code.

## Identified issues/questions

 - If we stick to the current API then type checks need to be
   done by the ```defcfun``` bodies, but this would slow down the FFI
   for people, or even use-cases within the same code, that don't
   want to use wrappers.

 - Is it worth accommodating for the specification of a type
   hierarchy on the lisp side among the wrappers?

 - This may open a roadmap for supporting raw FFI calls
   that don't go through any kind of runtime ```convert-to-foreign```
   calls, but rather a fixed code-path (e.g. a ```char *``` arg is
   unconditionally expected to be provided as a lisp string).

## Implementation plan (very tentative)

 - Implement a new API where FFI funcalls are going through some
   kind of identifiable syntax, e.g. a macro called ```(FFCALL ...)```.
   This way FFI calls could be syntax colored by Slime/Emacs,
   and call sites could have parameters (e.g. whether that call site
   should optionally remove wrappers, or treat the lack of wrappers
   as an error; or whether to apply ```convert-to-foreign```
   to its arguments or not, etc).

## Rejected ideas

 - Generate two defcfun's for each FFI function.
 - Using reader macros is still a source of headache in Slime and ASDF.