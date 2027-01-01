## Introduction

### A Preface on Operating Systems and Linux

If you are reading this page, you hopefully have an interest in learning more about either Linux or operating systems in general. This series of documents is aimed at the layperson wanting a deeper understanding of what Linux is, how it works, and, more broadly, how operating systems do what they do. Any specific terminal commands, specialty programs, or code used in this series will be discussed; however, it is highly encouraged to use your favorite web search engine to read more about any and all topics discussed in this series. Specifically, the end goal of this series of documents is that you come away with a deeper appreciation of what an operating system "kernel" is, what role it plays in the user's interaction with an operating system, and specifically how Linux implements that user-system interface.

With all that said, the first thing that must be discussed is what an operating system is. Most fundamentally, an operating system is a special collection of computer programs that are designed to help an end user (a person at their office workstation, on their smartphone, playing games on a video game console, etc.) use their computer hardware without knowing the nitty gritty details of how that hardware actually works under the hood. The most common operating systems you may be familiar with are the Windows family of operating systems from Microsoft, macOS that is found on Apple computers, iOS and iPadOS on Apple touch devices, or Android on various smartphones. The topic of discussion for this series is on a specific family of operating systems, known collectively as "Linux".

Linux is not a uniform family of operating systems in the way that Windows or macOS has a direct lineage or selection of operating systems from one vendor. Instead, what many refer to as "Linux" actually has a vast number of sources. This is because Linux operates on a very different philosophy from many of the operating systems you may be familiar with. In Windows or Mac, the developers are aiming to sell you an end-product that fulfills a need: use their hardware, or hardware that has been developed with the intent of running those operating systems. Microsoft will give you a download of Windows or Apple will give you a download of macOS, and once it is installed, that's all there is to it; you can customize it superficially with various settings, or download additional programs made by other people that can run on it, but that's the extent of it. 

In contrast to this philosophy, the "Linux family" of operating systems are *designed* to be modular -- you the end-user are entrusted with the keys to the kingdom, so to speak. If you don't like how the operating system talks to your graphics processor, you can swap it out. If you don't like how the operating system schedules the tasks put to your CPU, you can swap it out. If you don't like the language your underlying filesystem uses to encode your files, you can swap it out. If you don't like the heavy load of using a graphical interface with mouse and buttons, you can swap it out. These are *not* things you can do with macOS or Windows -- once you've committed to one, you are mostly stuck with the decisions Microsoft or Apple has made for you.

Maybe that is attractive to you, or maybe it isn't, and either choice is perfectly valid. But, because of this philosophy, Linux has grown in popularity immensely over the years, with major contributors and funding leading to a very mature collection of software, with more users than ever wanting to give this operating system a try. But, it is important to recognize that what is referred to as "Linux" is **not** one operating system in the way that Windows 10, or macOS Sequoia, or Android 17 is. The "Linux" name is specifically for the "Linux kernel", developed by Linus Torvalds. There is a whole bunch of history behind its development that could be its own book, but the short version is that Linux was developed as a "source compatible" kernel that could be used for free as an alternative to the dominant UNIX family of operating systems at the time of its development. What this means is that many people who may have a computer program written for a Unix system (yes, fellow *Jurassic Park* fans, *that* very same Unix System!) but who did not have a license for a very expensive Unix system would be able to compile it on a *Linux* system, and it would work, free of charge. This is in contrast to "binary compatible": you *cannot* take a computer program that is already compiled for Unix and run it on Linux. As an example of this, if you download an EXE of Google Chrome, and try to run it on macOS, this will not work -- Windows and macOS are not "binary compatible". 

If you have the *source code*, on the other hand, of a computer program that does not use any conventions specific to Windows or Mac, then you could compile it on both machines and it would work; this is "source compatibility", because the source code can be compiled and work on both systems without any changes. This was important because many in academia would share their source code to run on expensive university-owned Unix computers, but not every student could always get access to those. With Linux, they now had a way to build a local version of those programs that they can use! This idea of distributing source code for people to download and build for themselves, or do what they want with for themselves, is known as "open source", and is a foundational paradigm to the Linux community.

### The Linux Kernel

As was mentioned before, Linux is not the whole operating system. More directly, Linux is *not* the operating system, but rather *only a piece* -- a specific piece that is called the "kernel". A kernel simply is the core collection of hardware management functions in one neat package, and exposes the *use* of those functions over an interface. Scheduling, memory management, file management, and coordinating those abstract ideas with the physical hardware that makes it possible are the jobs of the kernel. Every operating system has a kernel -- Windows has the "NT kernel"; macOS has the "Darwin kernel". The difference with Linux is that anyone can download the kernel source code and build it for the jobs they care about; you cannot separate the Windows kernel or the macOS kernel from its operating system. We do not need to discuss the specific jobs of the kernel here, but it is highly encouraged that you research independently what those jobs are. The core idea to take away, however, is that a kernel gives an operating system *the tools* to talk to the hardware, but it is not on its own a full operating system. When you install "Linux", you are actually installing any number of "distributions" -- these are a collection of programs paired with the Linux kernel. Ubuntu, Red Hat, Fedora, Arch, Android -- these are all examples of distributions, where some specific organization of developers decide what programs and release structure is best for their goals, and collect them together *around* the Linux kernel. Some are *very* different from each other, feel different, look different, behave different; the thing that ties them together is the Linux kernel.

In the world of operating systems, there are two general "jurisdictions" of operation: the "kernel space" and the "user space". As the name implies, the vast majority of everything an end user would use an operating system for occurs in "user space". This is because the idea behind an operating system is to make it so that an end-user doesn't need to know how the underlying quirks of the system work to do a job -- you open a program, and that program just does its job; it is the job of the operating system to give that program what it needs to accomplish the job, but not tell it *how* to do that job on *that* system. As an example, a user may want to save a new file. The program will ask the kernel to create a file the user can write to, and then the kernel worries about how to tell the hardware how to store it. The kernel provides the specific way programs are allowed to request for it to do something in kernel space, while the program stays safe in user space. It is the kernel's job to provide a safe area for the user program to attempt to do its job, and if it goes wrong, the kernel will reclaim that safe space for another program, and not completely crash the whole system.

### Linux Boot Sequence

The Linux kernel is the main collection of tools that allow a user program to interface with hardware management. But, how does the kernel start? How does the user space start? What happens when you press the power button on your computer?

While this can vary quite significantly system to system, we'll discuss specifically what happens on a typical desktop computer. Each desktop computer has a few *essential* components: the central processor, the system memory, long-term storage (also called "non-volatile storage" or "non-volatile memory"), a means to connect those components physically (often a physical circuit board called the "motherboard" or "logic board"), and a power supply. The motherboard has another job beyond just sockets to connect the other components, however: it contains a special piece of software called the BIOS -- Basic Input/Output System. When the power button is pressed, and small electrical signal is sent to the motherboard that tells it to start pulling power from the power supply, and waking up the hardware. But just because the hardware has power and is "awake" doesn't mean it will actually start doing anything. This is where the BIOS comes in. This is a piece of software that can pulls another program called the "bootloader" from long-term storage, put it into system memory (also called "volatile memory" or "random access memory" -- RAM for short), and then request the central processor -- CPU for short -- to start executing.

This is the very start of what is, in general, the boot sequence. In general, the full simplified boot sequence is:

1. Power applied
2. BIOS accounts for and tests the hardware
3. BIOS loads the bootloader into RAM from the identified boot device
4. BIOS hands CPU control over to bootloader
5. Bootloader loads the kernel and a light filesystem into RAM from boot device
6. Kernel uses the light filesystem to initialize some storage device tools
7. Kernel loads the user operating system full filesystem from storage and mirrors the previous devices to it
8. Kernel transfers execution control to an initialization script in the full filesystem and wipes the light filesystem

### RakisShell

So, what does any of this have to do with RakisShell? As was mentioned earlier, the kernel of an operating system provides the basic interface to interact with the management tools the kernel uses to manage the system hardware. This interface is composed of what is known as "system calls" -- "syscalls" for short. As far as any program in user space is concerned, they trust that when they request a syscall, the kernel will tell them if it was successful, and provide any data returned by it. But, this interface is all done at the binary level, which is not very user friendly or even very legible. 

A technically inclined user may be able to go into an operating system terminal emulator and use the command line interface to write commands and programs (often called "shell scripts"). One such user on Linux might use a Unix-derived command to move a file from one place to another: "`mv /home/user/docs/my-file /home/user/a-different-folder/my-file`". This is well and good once the user space of the operating system has been deployed; however, this is *not* how programs interact with the kernel. The kernel has no concept of "`mv`", nor "`/home/user/docs`", nor even what a character typed by the user even is -- all it understands is binary instructions. This binary interface is called the Application-Binary Interface -- "ABI" for short. Further, the only "commands" that work on this interface are not "`mv`" or "`rm`" or "`ls`" (all Linux commands), but rather exclusively binary representations of syscalls. Many syscalls have similar corresponding shell commands. Linux has a user command "`mkdir`", which makes a folder (also called a "directory"); the Linux kernel has a syscall *also* called "mkdir". There is a command called "`mount`" which is used to give the file system access to the folder structure of a different device, such as an SD card or a network drive; the kernel also has a syscall "mount". However, there are also syscalls that have no meaning in user space, and therefore no shell command callable by a user; some examples are "fork", which generates a new execution process that the kernel manages, or "brk" which changes how much system memory is allocated to a user process.

RakisShell is a thin program that is given to the kernel during its boot sequence. More specifically, when the bootloader loads the kernel and light filesystem, the kernel then loads a user space initialization script that sets up the rest of the system around the kernel -- the "full" operating system. RakisShell sits in place of that script, and has some basic utilities baked right in that allows the end user direct access to interface with the kernel. 

As was previously mentioned, the kernel only speaks cryptic binary sequences (called "machine code"), rather than using every-day text like in a text-only command line interface. The "fork" Linux syscall could actually look something like (on the x86_64 CPU architecture)

```
10111000 00111001 00000000 00000000 00000000 00001111 00000101
```

or, in hexadecimal 

```
b8 39 00 00 00 0f 05
```

As mentioned, this is for "x86_64". This is the "language" that only certain CPUs "speak". There are many architectures. One of the biggest jumps in performance and efficiency has come from Apple developing "Apple Silicon", which is based on a different architecture called "ARM". An instruction passed to one of these ARM processors would look *completely different* from an x86_64 processor. As such, a kernel is typically built to speak to a specific architecture: a x86_64 kernel will not work on an ARM processor, and vice versa.

For the sake of clarity, rarely do programmers working at this level use raw machine code, and would instead write programs in a "metalanguage" called "Assembly". This is not one specific language, but rather the collection of more-readable text mnemonics that represent the binary machine code. With programs written in Assembly, they would pass to an "assembler" which translates to machine code. The above machine code, on x86_64 Assembly would instead look like:

```
mov rax, 57
syscall
```

For the above examples, this can be roughly translated to "Load the number `57` into the register `rax` and tell the kernel to execute". A register is simply a tiny bit of memory on a CPU that tells the CPU "Hey, when you need to access this value, look here in RAM". It is like looking up an address in a phone book, and it is the main way to feed instructions to CPUs. Each CPU has its own instruction for "tell the kernel to execute this command".

So, what RakisShell does is let the user use text commands like a command-line interface, directly with the kernel. What this means is, instead of sending "`b8 39 00 00 00 0f 05`" directly to the CPU, the user can instead type "`fork`" at the system prompt; the user can use more readable syscall commands to request actions from the kernel, at a lower level than the full operating system shell (e.g. "Command Prompt" on Windows, or "Terminal" on macOS), but higher level than raw machine code. It sits *below* the fully loaded operating system, talking *directly* to the kernel by way of executing the CPU's syscall interface.

### Series Roadmap

This was a brief introduction to what RakisShell is, what this tutorial aims to achieve, what Linux is versus what it isn't, and how that fits into the operating system landscape in general. There are entire textbooks that discuss operating system architecture, kernel design, boot methods, instruction sets, and many more topics only touched on here. But, for this series, this brief preamble touched on the core ideas needed to understand the remaining tutorials.

We will be learning how to load RakisShell as the "PID 1", or the "init process". We will be learning how write a shell that can present a prompt to a user, take in text, and translate that into a syscall execution. We will then be learning what you can do with such a shell. We will be learning about emulation, device mounting, build environments, and root filesystems. Finally, we will be learning how to start from just a kernel and RakisShell, and building up our own usable graphical Linux distribution as if we simply downloaded and installed one directly from the Internet.

It is important to note that none of this is *necessary* if all you want is a working Linux operating system. In fact, this is arguably a very poor introduction to *using* Linux for the first time. While we will be learning each step from the perspective of a first-time layperson, this is *not* an introduction to using Linux, and there are much better resources for that goal. This is instead a look into how Linux works under the hood, and through the Linux kernel, better understanding how *any* generic operating system does what it does. While there are an uncountable number of ways to configure an operating system and a hardware system, well beyond the scope of this series, all of the ideas that will be introduced and discussed are transferrable to any arbitrary hardware/software system.

So with that all out of the way, below is an outline of the coming topics, and a link to the next chapter. It is ***highly*** encouraged to follow this series in order, as topics will build on each other, and previously discussed topics will be assumed understood in following chapters.

* **Chapter 1: Title**  
  One-sentence summary of what this post covers.

* **Chapter 2: Title**  
  One-sentence summary of what this post covers.

* **Chapter 3: Title**  
  One-sentence summary of what this post covers.

* **Chapter 4: Title**  
  One-sentence summary of what this post covers.

---

***[Chapter 1 >>>>](https://llbuel.github.io/RakisShell/chapters/ch-001.md)***