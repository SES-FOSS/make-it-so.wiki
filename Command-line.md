## SYNOPSIS
```
MakeItSo [-file=\path\to\proj.sln] [-cygwin]
```
## OPTIONS

### <tt>-file \path\to\proj.sln</tt>

MakeItSo will convert the solution file specified. The converted makefile will go into the solution's root folder, and not into the working directory that the command was issued from. 

If the `-file` parameter is not provided, MakeItSo will look for a `.sln` file in the working folder. 

### <tt>-cygwin</tt>

If this is set, MakeItSo will create a makefile that builds a cygwin project. In particular, shared-objects projects are build as `.dll` files instead of `.so` files. 

If the `-cygwin` parameter is not provided, MakeItSo defaults to a Linux (ie, non-cygwin) build . 

For older versions of MakeItSo, use `-cygwin=true`.
 