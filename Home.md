# Introduction

This document briefly describes the OpenPCH distribution, an embedded Linux distribution for Popcorn Hours Set-Top-Boxes manufactured by Syabas Technology.

OpenPCH is based on the OpenEmbedded build framework, which uses BitBake to transform build instructions into distributable software packages.

The current version, OpenPCH 1.0.0, is based on the Yocto Project, release 1.5.1 ”Dora”, an umbrella project for OpenEmbedded and related tools.

## Target audience
Developers familiar with previous versions of OpenDreambox or OpenEmbedded in general.

## <a name="supported_products"></a>Supported products
The current version includes support for the following products:
<pre>
Product name    Environment variable    Kernel          LibC  
C200            MACHINE=c200            linux-2.6.22    eglibc-2.17
</pre>

## Obtaining the source code
OpenPCH uses the Git version control system. To obtain the source code, it is required to install Git. See http://git-scm.com/.

To initially download the source into the current directory, issue the following command:
```bash
git clone https://github.com/openpch/openpch.git
```
The Git repository can be viewed online at: https://github.com/openpch/openpch

## Quick start
For the impatient:
```bash
MACHINE=c200 make
source bitbake.env
cd build/c200
bitbake busybox bash python
```
If this command fails, prerequisites my be missing. 

## Directory structure

OpenPCH consists of a set of layers containing build instructions. This meta data is used by BitBake to download and compile source code and to assemble installable software packages.

Currently, these layers are used, ordered by priority from highest to lowest:

    meta-pch-bsp
    meta-openpch
    meta-openembedded/meta-oe
    meta-openembedded/meta-filesystems
    meta-openembedded/meta-initramfs
    meta-openembedded/meta-multimedia
    meta-openembedded/meta-networking
    meta-openembedded/meta-ruby
    openembedded-core/meta

If a recipe for the same package exists in multiple layers, then the higher priority layer takes precedence over the lower priority layer.

For example, if libmad_0.15.1b.bb existed in both meta-openembedded and openembedded-core, the recipe in meta-openembedded would be used, because openembedded-core has lower priority.

NOTE: This would still be true even if the version of libmad in openembeded-core was higher than the version in meta-openembedded, unless PREFERRED_VERSION_libmad was set to the version in openembedded-core. There is currently no way to prefer a version of a lower priority layer, if the same version is present in a higher priority layer.

### openembedded-core and meta-openembedded
These directories contain copies of Git repositories from git.openembedded.org, including the OpenEmbedded-Core layer and the (Meta-)OpenEmbedded layers. They get created automatically when building the distribution for the first time.

Throughout this document, the combination of these directories will be referred to as OpenEmbedded.

The latest changes to these Git repositories can be seen at:  
http://git.openembedded.org/openembedded-core/log/?h=dora  
http://git.openembedded.org/meta-openembedded/log/?h=dora  

### meta-openpch
This directory contains:
* Recipes for packages written specifically for the OpenPCH distribution
* Modifications to recipes from OpenEmbedded
* Recipes for software versions older than those available from OpenEmbedded
* Recipes for software versions newer than those available from OpenEmbedded

### meta-pch-bsp
The directory meta-pch-bsp contains Board Support Packages (BSP) for the supported PopcornHours models. This includes:
* Machine specific overrides
* The Linux kernel

# Further readings
The Yocto Project Reference Manual: https://www.yoctoproject.org/docs/1.5.1/ref-manual/ref-manual.html

# Prerequisites
## Required software

The OpenEmbedded project provides a general list of prerequisites for many Linux distributions and also for some other operating systems.  
http://www.openembedded.org/wiki/Getting_started#Required_software

It is highly recommended to use Linux to build OpenPCH. In theory, any recent distribution will do, but not many distributions have been verified to build OpenPCH without errors. Tested distributions include:

* Fedora 17 ”Beefy Miracle” [i386, amd64]
* Debian 7.6 ”Wheezy” [i386, amd64]
* Ubuntu 14.04.1 LTS ”Trusty Tahr” [amd64]

# Building OpenDreambox

In the top level directory, there is a Makefile, which is used to set up build directories and to fetch or update all used repositories. The Makefile can be influenced by environment variables, either by specifing them on the command-line or by storing them in a file called conf/make.conf. It is not recommended to edit the Makefile directly in order to avoid conflicts with future updates.

When the Makefile is run for the first time, the following steps will be executed:

    * Creation of configuration files
        * bitbake.env
        * conf/openpch.conf
        * build/${MACHINE}/conf/bitbake.conf
        * build/${MACHINE}/conf/bblayers.conf
        * build/${MACHINE}/conf/local.conf
    * Update or checkout of Git repositories
        * OpenPCH
        * BitBake
        * OpenEmbedded

## Makefile targets
Run `make help` to get a list of targets of the top level Makefile, together with a brief description.

## Configuration variables
`BB_NUMBER_THREADS`  
Controls how many BitBake tasks may run at a time. Defaults to the number of cores available on the build system.

`MACHINE`  
Controls the target machine to build packages for. See [supported_products](#supported_products) for a list of supported products.

`PARALLEL_MAKE`  
Controls how many processes per recipe make may use. Defaults to the number of cores available on the build system.

## Adding custom layers
It is possible to add custom layers to the build system. This can be done globally and per machine. To add a layer globally, edit conf/bblayers-ext.conf. To add a machine-specific layer, edit conf/bblayers-${MACHINE}-ext.conf. Assuming that an additional layer is available at ${HOME}/custom-layer, the entry to add to the file will look like this:

    BBLAYERS =+ "${HOME}/custom-layer"

## Adding custom options
It is possible to tweak a lot more options than those used by the Makefile by editing conf/local-ext.conf or conf/local-${MACHINE}-ext.conf.

In general, any variable in OpenEmbedded that uses weak assignment (?=) may be overridden from these files.

The following sections list some commonly used options.

### INHERIT

INHERIT specifies bbclasses to include from a configuration file. Usually, this variable gets appended to by using the += operator.

The OpenPCH distribution automatically appends "buildhistory recipe_sanity" to INHERIT.

Default: INHERIT = ""

Some examples:

Remove temporary files of previous versions of a recipe before a newer version gets built:

    INHERIT += "rm_old_work"

## Setting up a build directory

To set up a build directory for e.g. c200 run make MACHINE=c200. If MACHINE=c200 has been set in conf/make.conf (default), you can simply run make with no arguments instead. This will create and initialize the directory build/c200.

## Building a package
To build a single package, BitBake has to be used directly. First, the environment has to be set up, in order to make BitBake available to the shell. This can be done with the following command:
```bash
source bitbake.env
```
BitBake must be run from the machine’s build directory. For c200 run:
```bash
cd build/c200
```
In order to build openssh, run:
```bash
bitbake openssh
``` 
# Development hints
## Cross-compilation of external software

OpenPCH provides a script called cross-compile.env. Once run, the script will create the following commands (shell aliases), aiming to ease cross-compilation of external source trees:

    oe_autoreconf - Calls OE’s version of autoreconf. Useful for projects based on GNU autotools.
    oe_runconf - Calls ./configure with parameters suitable for OE. Useful for projects based on GNU autotools.
    oe_runmake - Calls make with parameters suitable for OE. Useful for projects based on GNU autotools or GNU make.
    oe_env - Useful to execute arbitrary commands in the OE environment (e.g. oe_env env).
    oe_setenv - Exports the OE environment to the currently running shell session.

The script needs to know the target machine, which can be one of the supported products (see [supported_products](#supported_products). Because the script adds aliases to your currently running shell session, it has to be invoked using source or . (the dot operator), e.g.:
```bash
source cross-compile.env c200
```
The script may be called from any location, but must reside inside the OpenDreambox Git tree. You may want to create a symlink to cross-compile.env somewhere in your PATH.

## Coding style
Run `scripts/do_stylize.sh` on new recipes to ensure proper coding style. 