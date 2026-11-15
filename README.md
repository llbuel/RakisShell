# RakisShell

## What is RakisShell?

RakisShell (`rksh`) is a command-line shell interface. First and foremost, RakisShell was built as a learning exercise and to fulfill some curiosity in giving an end-user extremely low-level control, and to document the building in a more tutorial/blog style, rather than fill some specific need. 

Unlike a typical shell interface, RakisShell is not intended to interface with a fully-fledged operating system, but instead interfaces directly with the Linux kernel along the System Call Interface. Instead of using Unix-like commands, the intended use is sending system calls directly to the kernel as PID 1. The tools included in this repo will launch the kernel, and then launch RakisShell as the userland init binary.

The name is derived from "rachis", which is the botanical term for the hard core of an ear of corn. This is the main conduit through which each kernel receives nutrients. It is also an homage to the KornShell Unix shell (`ksh`) interface that was distributed with the famous UNIX System V.

## Documentation

As stated above, the primary goal of this project is as a learning experience. While a build script is included, following along with the documented build tutorial is the intended way of learning about this system (and for just learning more about operating systems and Linux in general).

As such, here are the documented chapters (these will change as the project evolves, and will be tagged as necessary):

* [PART 1: Setting Up the Base System Environment](docs/ch-001.md)

## Dependencies

While the dependencies is discussed in the above referenced documentation, the main dependencies are:

* Linux kernel (and kernl build dependencies)
* QEMUs