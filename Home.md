# Welcome to the unix wiki!

A human readable kernel that can be used for experimentation and potentially some real world scenarios.

## Building

If you have the dependencies installed - its just a matter of hitting _make_ from the root directory.

To run the kernel under qemu -
```sh
make run
```

### Common Dependencies

* [Rust](http://www.rust-lang.org/install.html) compiler. You'd need to download and build RUST from source. And make sure that Rules.inc is set with the path to the RUST source. The makefiles assume that RUST source is located at $(HOME)/Documents/RUST/rust and is configured with prefix=$(HOME)/Documents/RUST/install
* Linker - ld
    You can download the latest binutils from ftp://ftp.gnu.org/gnu/binutils and then do the usual ./configure; make; make install
    I got the information from http://wiki.osdev.org/GCC_Cross-Compiler#Binutils

For mac, you can get pre-built binaries from http://crossgcc.rts-software.org/doku.php?id=compiling_for_linux
* [Qemu](http://wiki.qemu.org/Main_Page) - this is for running the kernel

### Building on Mac

#### Binutils

1. Download binutils-2.24 from ftp://ftp.gnu.org/gnu/binutils

2. Untar the contents - say at /path/to/binutils-2.24

3. Go to /path/to/binutils-2.24 and run the configure script as follows

```sh
./configure --prefix=/path/to/binutils/install --target=x86_64-linux-gnu --disable-nls --disable-werror
make
make install
```
4. Set the following environment variables (assuming that build went through successfully in step 3)
```sh
ARCHIVE=/path/to/binutils/install/bin/x86_64-linux-gnu-ar
LINKEDITOR=/path/to/binutils/install/bin/x86_64-linux-gnu-ld
```

#### RUST

1. Download both Linux and Mac nightly binaries from http://www.rust-lang.org/install.html

2. Uzip the contents under a common directory - say, /path/to/RUST. So, /path/to/RUST will contain the following subdirectories rust-nightly-x86_64-unknown-linux-gnu and rust-nightly-x86_64-apple-darwin

3. Edit Rules.inc and update RUST_ROOT=/path/to/RUST

That's it, just hit make and kernel build should go through.

### Building on Linux

#### RUST

1. Download  Linux nightly binaries from http://www.rust-lang.org/install.html

2. Uzip the contents under a common directory - say, /path/to/RUST. So, /path/to/RUST will contain the following subdirectory rust-nightly-x86_64-unknown-linux-gnu

3. Edit Rules.inc and update RUST_ROOT=/path/to/RUST

That's it, just hit make and kernel build should go through.

