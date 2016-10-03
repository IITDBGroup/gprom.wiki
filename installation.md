# Prerequisites

+ Best build on a Unix system
+ Install necessary build-tools
    + Compiler: e.g., gcc
    + GNU autotools
    + libtool
    + flex and bison
    + Optional: Debugger: e.g., gdb
    + Optional: profiler: e.g., gprof or google performance tools
    + Optional: valgrind
+ Oracle oci library
+ OCILIB library (open source)

# Quick Walk-through

1. Install prerequisites 
2. clone git repository
3. run autotools (`autogen.sh`)
4. run configure
5. run make

# Step by Step guide

## Install build tools

Use your package manager to install the necessary build-tools (e.g., `apt-get`) mentioned above.

## Install and setup Oracle OCI library

Oracle deploys this library as part of their instantclient. 

1. Download the version for your operating system from [http://www.oracle.com/technetwork/database/features/instant-client/index-097480.html](http://www.oracle.com/technetwork/database/features/instant-client/index-097480.html). You need to download at least the `basic`, `sdk` and `sqlplus` packages.
2. Extract these files into a common directory.
3. Setup your environment to work with OCI lib

### Setup environment and configure OCI lib

This library requires a few tweaks to work (at least on linux). 

+ Move the extracted files to a directory of your choice. E.g., `$HOME/instantclient`. Now change to this directory and create some symbolic links for the libraries. You should see several `.so.XX.Y` files in the directory where `XX.Y` is the oracle version. 

+ You need to create links `libclntsh.so` and `libocci.so` in this directory that link to the files `libclntsh.so.XX.Y` and `libocci.so.XX.Y`:

```sh
ln -s libclntsh.so.XX.Y libclntsh.so
ln -s libocci.so.XX.Y libocci.so
```

+ You need to tell your system where to find these libraries. There are several ways how to do that
    + One option is to set the `LD_LIBRARY_PATH` path variable in your shell profile (e.g., `.bashrc`). Add your oracle instantclient path, e.g., `$HOME/instantclient`. Add the following line to the end of your `.bashrc` file:

```sh
LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/instantclient
```
    + Alternatively you can add the path to `/etc/ld.so.conf` and then run `/sbin/ldconfig`

## Install OCILIB library

OCILIB is an open-source library that provides a more convenient wrapper around OCI.

+ Download the source from [http://orclib.sourceforge.net/](http://orclib.sourceforge.net/)

Installation instruction can be found at [http://orclib.sourceforge.net/doc/html/group__g__install.html](http://orclib.sourceforge.net/doc/html/group__g__install.html)

+ Run `configure`:

Two important options are `--with-oracle-headers-path` (location of oracle OIC header files) and
`--with-oracle-lib-path` (location of OCI shared libraries)

The header files (`.h`) files are usually installed in the `sdk/include/` subdirectory of your instantclient installation. The `.so` shared library files should be in the main folder of your instantclient installation. Thus, if you have installed the instantclient into `$HOME/instantclient` then you should call configure like this:

```sh
./configure --with-oracle-headers-path=$HOME/instantclient/sdk/include --with-oracle-lib-path=$HOME/instantclient
```

If you want to you can tell `configure` to install the library in a non-standard location using the `prefix` option. E.g.:

```sh
./configure --with-oracle-headers-path=$HOME/instantclient/sdk/include --with-oracle-lib-path=$HOME/instantclient --prefix=$HOME/ocilib
```

+ Run make:

```sh
make
```

+ Run make install

```sh
sudo make install
```

## Build the system ##

switch to the directory you cloned the git repository to, e.g.,

```sh
cd $HOME/tprov
```

+ first you need to run autotools to create the makefile. We provide a script that you can use:

```sh
./autogen.sh
```

+ The you need to run configure. We support several configuration options. The details can be found in the `README` file in the main directory. The most important ones are the options that tell our system where to find the OCI and OCILIB libraries. These are:
	+ `--with-oci-lib=X`: set location of Oracle OCI library shared library files
	+ `--with-oci-headers=X`: set location of Oracle OCI library header files
	+ `--with-ocilib=X`: set location of OCILIB library

Assuming you have installed OCILIB into `$HOME/ocilib` and OCI into `$HOME/instantclient`, you could run configure like this:

```sh
./configure --with-oci-lib=$HOME/instantclient --with-oci-headers=$HOME/instantclient/sdk/include --with-ocilib=$HOME/ocilib
```

If `configure` does not find either OCI or OCILIB then there will be an error message. In this case you need to make sure that the paths you provide are ok and the your environment is set up correctly (e.g., `LD_LIBRARY_PATH`).

+ Now you can build the system by calling make:

```sh
make
```

This creates several binaries in the test directory. These binaries can be used to test varius aspects of the system and all take the same command line parameters. These binaries are also described in the `README` file and explained thoroughly in [Command Line Programs and Options](cmd_options) 
