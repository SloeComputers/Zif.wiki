## Status

This application is currently alpha quality. It has been built and seen to run on various platforms. But significant issues need to be addressed before it can be used for it's intended purpose.

## How to build

The application is built using the SConstruct file in the top level directory. Before building the SConstruct file should be edited to uncomment the intended target platform.

### Linux and macOS

Depends on SDL2. An installation of SDL2 header and library files is assumed to be in /use/local/include and /usr/local/lib respectively.

### Kindle3

Depends on gcc built for arm-linux-gnueabihf and a set of headers and static runtime libraries that are compatible with the Linux installed on the Kindle3. The original ARMv6 Raspberry Pi has been found to be suitable.

### Windows

Not supported. (and not interested)

## How to run

'NAME
        Zif - Z-code engine for IF

SYNOPSIS
        zif [options] [Z-file]

OPTIONS
        -v, --version         Display version information
        -h, --help            Display this help
        -d, --debug           Report extra debug information
        -c, --config          Config file
        -t, --term            Use the parent terminal'