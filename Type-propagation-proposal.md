# What

This is a proposal to simplify the CFFI access API and make type declarations optional for most places.

# Why

Because my knowledge of macroexpansion and CFFI is not deep enough to get to work on this, so i'm inviting readers to help sketch up an implementation plan here that is feasible and detailed enough to get to work on it.

# Who

This initiative was created by attila@lendvai.name and inspired by cl-autowrap.

# How

## Idea 1: use macrolet's (and/or symbol-macrolet's)

The general idea is that macros like ```with-foreign-object```, that introduce a new binding and thus require a type to be declared, could expand into code that contains a macrolet along the lines of:

```
(macrolet
  ((,var ()
      ',type))
    ,@body)
```

This way whichever other API element needs the type of a variable could use the ```(var)``` macro call to get to it.

It's an option to keep two parallel API's, the current one with little magic and thus probably few constraints, and the new one doing magic at macroexpand time and thus with probably more constraints on how it can be used.

Or just one API that accommodates for optionally providing type info by hand where necessary, e.g. as an &optional or &key arg.

Access macros could know about each other and do some lookahead to extract the type (e.g. ```mem-ref``` could look at the form in its pointer arg position and recognize a ```foreign-slot-pointer``` and deal with it specially to extract the type). A compile-time error could be signaled for failed type derivation.

## Idea 2: use some form of code walking

This opens up a big can of worms that may make the whole thing not worthwhile. Or maybe just in a limited form where the toplevel API calls start walking downwards.

## Rejected ideas

### A common 'var-type-of' accessor ```macrolet```

The body of a ```macrolet``` sees itself, so there's no way to "(call-next-method)" from a macro.

### A symbol-macrolet on e.g. a 'foo-type' kind of generated symbol

This would pollute the package with symbols and i'm not sure it's easy to force macroexpansion of a symbol-macro from the running body of another macro.

# Precedents

The ```c-ref``` macro in https://github.com/rpav/cl-autowrap/blob/master/plus-c/plus-c.lisp#L54 does something like this, and the cl-autowrap package in general has some of this implemented.