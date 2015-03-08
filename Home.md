# Introduction

This document briefly describes the OpenPCH distribution, an embedded Linux distribution for Popcorn Hours Set-Top-Boxes manufactured by Syabas Technology.

OpenPCH is based on the OpenEmbedded build framework, which uses BitBake to transform build instructions into distributable software packages.

The current version, OpenPCH 1.0.0, is based on the Yocto Project, release 1.5.1 ”Dora”, an umbrella project for OpenEmbedded and related tools.

## Target audience
Developers familiar with previous versions of OpenDreambox or OpenEmbedded in general.

## Supported products
The current version includes support for the following products:
<pre>
Product name 	Environment variable  
C200            MACHINE=c200
</pre>

## Obtaining the source code
OpenPCH uses the Git version control system. To obtain the source code, it is required to install Git. See http://git-scm.com/.

To initially download the source into the current directory, issue the following command:
```bash
git clone https://github.com/openpch/openpch.git
```

The Git repository can be viewed online at: https://github.com/openpch/openpch