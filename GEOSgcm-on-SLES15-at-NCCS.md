This page will outline how to get GEOSgcm tags that build on SLES15. 

NOTE: In all cases, _**you must build on SLES15 to run on SLES15**_. The OSs have library differences that prevent code built on SLES12 from running on SLES15 and vice versa. The usual sign of trying to run across the OSs is a `libssl` error.

## GEOSgcm v11

Any GEOSgcm v11 tag from v11.3.1 should build and run on SLES15. As usual we recommend the latest GEOSgcm v11 tag (v11.6.0 as of writing).

### Compiling for SLES15

#### parallel_build.csh

To build for SLES15 using `parallel_build.csh` you must run with the `-mil` option (along with any other options you use), e.g.:

```
./parallel_build.csh -mil (... any extra options ...)
```

The `-mil` option tells `parallel_build.csh` to submit to the Milan nodes which are SLES15. When complete, you should have `build-SLES15/` and `install-SLES15/` directories.

#### Building by hand

To compile on SLES15, you will need to build on SLES15. For this, grab a Milan node interactively and use the normal sequence of GEOSgcm build:

```
source @env/g5_modules.sh
cmake -B build-SLES15 -S . --install-prefix=$(pwd)/install-SLES15 (... any extra CMake options ...)
cmake --build build-SLES15 --target install -j 6
```

## GEOSgcm v10

A SLES15-compatible GEOSgcm v10 tag is:

```
v10.26.0+sles15
```

## R21C

## S2S v3

## Icarus

## Ganymed

