## Overview

- we use Makefile for building, internally it relies on [xgo](https://github.com/karalabe/xgo) for cross building (in a nutshell, xgo is a docker image with all necessary build dependencies, for a given build target, installed)
- we are cross building for Android (`android-16/aar`) and iOS (`ios-9.3/framework`, with extra variant for simulator builds)
- finally, for local testing building with cgo is also exposed:
  - everything is built within `build/_workspace` (we have `build/env.sh` script that makes sure that we do not touch system-wise Go installation, and all vendored dependencies are pushed to our `build/_workspace`)

## Targets

### Building with cgo (for development and tests)

Use `make` or `make test` (to run tests). With make executable is stored as `build/bin/statusgo`. This executable runs, but does nothing impressive - just prints out build version.

## Notes