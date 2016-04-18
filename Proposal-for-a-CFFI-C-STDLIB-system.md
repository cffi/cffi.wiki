# What and Why

Most programs that use CFFI need this-and-that from the C stdlib (which is not to be confused with `libc`!). One typical example is the type `size_t`.

Currently `osicat` makes some of this available, but it's confused in that it's very posix centric, while the C stdlib is (or at least should be) the same on every platform. Restructuring or splitting `osicat`, a long established project, may not be the best idea. Also, implementing this as a CFFI subsystem sounds like a more natural place for this.

# Decisions to make
 * its name? `cffi/c-stdlib`?
 * should it be based on cffi/c2ffi?
     - automatically generated
     - some features of the C stdlib may be implemented in a way that requires groveling
 * or hand-written cffi-grovel?
     - the C stdlib is limited in size, so it's not too bad
 * or extend cffi/c2ffi to be able to generate cffi-grovel output?