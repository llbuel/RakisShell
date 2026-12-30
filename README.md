# RakisShell

## What is RakisShell?

RakisShell (`rksh`) is a command-line shell interface. First and foremost, RakisShell was built as a learning exercise and to fulfill some curiosity in giving an end-user extremely low-level control, and to document the building in a more tutorial/blog style, rather than fill some specific need. 

Unlike a typical shell interface, RakisShell is not intended to interface with a fully-fledged operating system, but instead interfaces directly with the Linux kernel along the System Call Interface. Instead of using Unix-like commands, the intended use is sending system calls directly to the kernel as PID 1. The tools included in this repo will launch the kernel, and then launch RakisShell as the userland init binary.

The name is derived from "rachis", which is the botanical term for the hard core of an ear of corn. This is the main conduit through which each kernel receives nutrients. It is also an homage to the KornShell Unix shell (`ksh`) interface that was distributed with the famous UNIX System V.

## Documentation

As stated above, the primary goal of this project is as a learning experience. While a build script is included, following along with the Pages docs is the intended way of learning and following this project.

The landing page for the documentation starts here:

* [RakisShell: Introduction](https://llbuel.github.io/RakisShell/)

## Dependencies

While the dependencies is discussed in the above referenced documentation, and the build script will check for the installation of dependencies, they are listed below:

* Linux kernel (and kernel build dependencies)
* QEMU