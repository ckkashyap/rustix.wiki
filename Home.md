# Welcome to the unix wiki!

A human readable kernel that can be used for experimentation and potentially some real world scenarios.

## Building

If you have the dependencies installed - its just a matter of hitting _make_ from the root directory.

To run the kernel under qemu -
```sh
make run
```

### Common Dependencies

* [Rust](http://www.rust-lang.org/install.html) compiler. You'd need to download and build RUST from source. And make sure that Rules.inc is set with the path to the RUST source.
* [nasm](http://www.nasm.us/)
* Linker - ld
    You can download the latest binutils from ftp://ftp.gnu.org/gnu/binutils and then do the usual ./configure; make; make install
    I got the information from http://wiki.osdev.org/GCC_Cross-Compiler#Binutils

For mac, you can get pre-built binaries from http://crossgcc.rts-software.org/doku.php?id=compiling_for_linux

* [Qemu](http://wiki.qemu.org/Main_Page) - this is for running the kernel

### Building on Mac

Just make sure that you configure binutils with the following options

```sh
    ./configure --prefix=$PREFIXDIR --target=x86_64-linux-gnu --disable-nls --disable-werror
```

After this do a make and make install. Binutils should get installed at _$PREFIX/bin_. 
```sh
LINKEDITOR=$PREFIXDIR/bin/x86_64-linux-gnu-ld
```

### Building on Linux

Just install nasm and rust and you should be good to go.
