## Requirements

This tutorial assumes a familiarity with the Linux operating system - how to use the command-line, how to install packages, navigating the filesystem, etc. Most (all?) of the tools discussed are available on other OS's, but how to configure/install/compile them on Windows or MacOS are out of scope. This tutorial was developed using Ubuntu 20.04 on an AMD64 architecture.

The very first package you're going to want to install is the 'build-essential' package. This provides some of the basic tools that we'll be using to build the actual tools we'll be using for the STM8. 

## Tools Overview

We'll be installing/configuring a bunch of stuff, but before we do, let's take a look at the list of all the things we'll need, and describe what each one is and why we need it.

1.  **build-essential package**
2.  **SDCC compiler.**
3.  **GNU binutils - STM8 patch**
4.  **OpenOCD**
5.  **stm8flash**
6.  **An editor of your choosing. There are many to select from; here I'll be using vim, and Geany.**
7.  **ST Microelectronics Standard Peripheral Library**

### 1\. build-essential

This isn't so much a tool, as a collection of tools bundled together. It provides a baseline set of functions necessary to compile code. Things like 'make' are provided, which we'll be using directly on our STM8 project, as well as a bunch of other stuff that we'll use to build the tools that we WILL need. This one's easy:

```shell
apt install build-essential
```

I also had to add the source code repos to my Ubuntu configuration. Go to the 'Software & Updates' tool, and tick the 'source code' box.

### 2\. SDCC Compiler

The compiler (and its included tools and libraries) are what take our C code and convert it into a binary machine language firmware file that will run on our STM8. There are lots of different compilers out there (such as the famous gcc CNU C Compiler), however, most don't support the STM8. SDCC does, in versions >= 3.7.0. Ubuntu has a package available which can be installed via 'apt install sdcc'. However, this version is several revisions out of date, and later versions of SDCC offer reduced output file sizes and better optimization. We'll install version 4.0.7.

> Note: SDCC includes a debugger, sdcdb. I haven't used it though, but it looks like it does debugging on an emulator on your pc. We'll set up gdb and openocd so that we can do actual on-chip debugging.

SDCC has some quirks and limitations, though:

1.  It supports only plain C, and not C++. If you're familiar with Arduino, then you might find a lot of the object-oriented conventions used there are not available in SDCC. Frankly, I don't particularly care for C++ in a microcontroller anyway - it offers a lot of heavy duty features that are just unnecessary overkill and overly complex for a small microcontroller. C++ is a superset of C, which means there is a lot of common ground, and many of the basic features are shared.
2.  Limited code optimization. SDCC (currently) doesn't do a great job of trimming out unused functions. This is a big deal on a small device with limited flash, like our STM8 target, ESPECIALLY when we use an abstraction library like the SPL (discussed below). When you use a library function in your project, SDCC will compile and include _everything_ else that's in the library file containing your function. Other compilers, like GCC, are intelligent enough to trim out all of the unused functions to keep your final output small. There are some workarounds available, which we'll have to adopt in our project, otherwise it won't end up fitting into our 8k of flash.

The easiest way to get SDCC 4.0 (if you're on Ubuntu 20.10) is to just

```shell
apt install sdcc
```

Otherwise, you can get the latest version from:

http://sdcc.sourceforge.net/

Binary 4.0 build:

https://sourceforge.net/projects/sdcc/files/sdcc-linux-amd64/4.0.0/ (copy the 'share' and 'bin' directories to /usr)

(or, if you want to be bold, get the latest snapshot build here: https://sourceforge.net/projects/sdcc/files/snapshot_builds/)

I went with the 4.0.7 snapshot build 11994

### 3\. GNU binutils

Binutils is a collection of smaller tools, used for manipulating our firmware. It's not absolutely necessary, however, it provides us with the GNU debugger - gdb - a _fantastically_ helpful utility for us to use to examine our code while it's running. Far FAR more powerful than using printf's scattered through our code - and it doesn't use up the flash space that the printf function and UART functions would need. Furthermore, it means we don't need our serial UART tied up for debugging so we can use those pins (or that peripherial) for other stuff.

It's very much worth your time to watch some videos introducing GDB, and learn how to use it. Don't try to find videos on GDB with STM8 - you won't find many/any, but just a general GDB overview.

We need to patch binutils to support the STM8, and build it ourself, though.

I downloaded the source from here:

https://sourceforge.net/projects/stm8-binutils-gdb/files/

I also installed a bunch of library dependencies by:

```
$ sudo apt build-dep binutils
```

I'm using a fresh install of Ubuntu with only the fresh-install provided packages, so, on my system this installed about 2GB of various libraries, tools and other stuff. Great. No doubt, much of these prerequisites are common to a lot of other source-builds that I'll be doing.

And, I want to build the binaries with the prefix 'stm8-', so that they don't overwrite the 'standard' binutils that are already installed on my system. So, I edited the 'configure\_binutils.sh' file, and changed the last line to 

```shell
$ ./configure --host=$_HOST --target=stm8-none-elf32 $_PREFIX --enable-tui=yes --program-prefix=stm8-
```

I'm getting some complaints about a missing 'termcap.h' file. Which library provides this?

```shell
$ apt install apt-file
$ apt-file update
$ apt-file search termcap.h
elks-libc: /usr/lib/bcc/include/termcap.h  
libnbcompat-dev: /usr/include/nbcompat/termcap.h 
libncurses-dev: /usr/include/ncursesw/termcap.h 
libncurses-dev: /usr/include/termcap.h
$ apt install libncurses-dev
```

...and now I find I'm missing 'gawk.'

install, make clean; make - and another missing dependency. Lather, rinse, repeat.... In the interests of brevity, these are all the packages I had to install:

```shell
sudo apt build-dep binutils 
sudo apt install gawk libncurses-dev python libpython3-all-dev libpython-all-dev libbabeltrace-dev liblzma-dev libmpfr-dev
```

> NOTE: I _HATE_ python, and all its various versions and libraries and mutual incompatibilities. Hate hate HATE

then I followed the instructions by running the following:

```shell
$ ./patch_binutils.sh
$ ./configure_binutils.sh
$ cd binutils-2.30 
$ make 
$ make install 
```

### 4\. OpenOCD

openocd - the 'On Chip Debugger' is the bridge between GDB and the STM8 board. It's the glue that allows the two to talk together. Unfortunately, I think we'll have to build this one ourselves too, I don't _think_ there's pre-made package out there of openocd with STM8 support.

https://sourceforge.net/p/openocd/code/ci/master/tree/

### 5\. STM8Flash

A handy tool for getting our STM8 programs transferred from our computer to our STM8 board. Although you CAN also use openocd (above) to do the same

https://github.com/vdudouyt/stm8flash

### 6\. An Editor

Really, a matter of personal preference. I recommend any text editor that (at the very least) has syntax highlighting to make your life easier. On Linux, I highly recommend learning to use vim - it's kind of a common denominator, you can pretty much expect vi or vim to be present on any \*nix system. And it's text-based, so you can use it remotely via SSH without having to fuss around with a remote graphical connection. SSH in, vi a few quick config file edits or whatnot, and you're done. A must-have for any \*nix admin. There are other editors out there - emacs and nano come to mind, but none that are really as widespread as vi is.

For a graphical editor, there is also a bunch of choices. Personally, I like Geany - they call it an 'IDE' (integrated development environment), but it's really more of a tabbed text editor with a handful of programmer-friendly features. It's far lighter than VS Code, Eclipse, or other 'big' IDE's. I like Geany because it's slim and super easy to set up and configure (looking at YOU, eclipse), and it really doesn't clutter up the interface with features I don't want or need.

```
apt install vim geany
```

### 7\. ST Standard Peripheral Library (SPL)

The SPL is a set of definitions and macros and a few 'helper' functions which help to 'abstract' the nitty gritty details of the hardware from your programming. For example, you _could_ just look up the register names and addresses from the relevant STM8 datasheet, define them, and then start poking bits into them in order to do what you want. In fact, several folks have [done exactly that.](https://github.com/gicking/STM8_headers) That's not particularly portable though - if you wanted to re-use code that you developed on one STM8 variant to another, you'd need to update all of your register definitions and macros. Doable - and not all that difficult - but it's an annoyance. And ST has done the leg work for you. 

The SPL also has some helper functions that configure the hardware for you. Rather than reading the datasheet, finding the register bits that need to be configured, and then one-by-one poking the relevant bits into the various control registers, these 'helper functions' do much of that set up for you. It's nowhere NEAR as abstract as Arduino - you won't find an 'analogRead()' function in the SPL, but it's also much more readable than direct register manipulation. You'll still need to consult your datasheets and the SPL 'stm8s-a\_stdperiph\_lib\_um.chm' documentation file.

Setting up an analog read using Register Manipulation (on AVR):

```
void ScanPots(void)
{ 
  ADCSRA = ((0 << ADPS0) | (0 << ADPS1) | (1 << ADPS2));    // prescaler to 16
  ADMUX = (0 | (1<<REFS0) | 1<<ADLAR);                      // Set Voltage reference to Avcc (5v), starting at A0, left-aligned.
  DIDR0 = 0x1F;                                             // Disable digital input registers on analog inputs A0-A5
  ADCSRB &= ~( (0 << ADTS2) | (0 << ADTS1) | (0 << ADTS0)); // Select free running conversion.
  ADCSRA |= ((1 << ADEN) | (1 << ADIE) | (1 << ADATE));     // Turn on ADC, Enable interrupts, enable automatic triggering
  ADCSRA |= (1 << ADSC);                                    // start conversion
}
```

Setting up an analog read using SPL Helper functions and macros (on STM8):

```
static void ADC_Config(void) 
{ 
  ADC1_DeInit();
  ADC1_Init(ADC1_CONVERSIONMODE_CONTINUOUS, ADC1_CHANNEL_3, ADC1_PRESSEL_FCPU_D2,
            ADC1_EXTTRIG_TIM, DISABLE, ADC1_ALIGN_RIGHT, ADC1_SCHMITTTRIG_CHANNEL3, 
            DISABLE);
  ADC1_StartConversion();
}
```

We will be using a modified version of the SPL, cloned from [here](https://github.com/MightyPork/stm8s_inline_spl). This SPL has been modified for compatibility with SDCC, and has been 'inlined,' so that only functions that we actually use will be included in our firmware (it helps work around SDCC's deficiency at pruning out unused code). It directs the compiler to essentially copy/paste the function directly into your code where it's called, rather than compiling both files separately and then linking them together

> NOTE: In the future, I'll be moving from the 'inlined spl' to [this](https://github.com/bschwand/STM8-SPL-SDCC) modified version. Rather than 'inlining' it, it's been split into a series of files each containing a single function. In some circumstances (e.g. when you're using a particular function many times), it probably makes more sense not to inline it. Plus, it seems to support more boards and peripherals than the inlined version.