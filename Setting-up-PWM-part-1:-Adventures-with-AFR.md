## Setting up PWM on our board

> ### _EDIT: This is a bad idea. While it DOES work (and I'll leave this page up as a reference for configuring AFR's), the only pin I have available for use is C7: SPI\_MISO. I'm using SPI in write-only mode, so I'm not using MISO (only MOSI), but I guess the STM8 disables the entire SPI if I try to re-assign MISO in the AFR. I_ CAN _however, use MISO in GPIO mode without  wiggin out the SPI so I'll use C7 as slave select, freeing up A3. A3 works as a timer 2 output, so I should be able to do PWM with that pin, and it doesn't require messing around with AFR's to do so._

### part 1: Adventures with AFR

I decided to try to implement a PWM function as well as the sin/triangle/square wave outputs supported by the AD9833. However, the 9833 itself doesn't support variable duty-cycle features that we'd need to do PWM. I suppose I could try to 'bitbang' it by precisely continuously changing the frequency, and/or precisely modulating the 'reset' bit, but that seems like a lot of work and I'm dubious about what the results would even look like. But, the STM8 can do PWM, so, let's use one of the (very few) remaining pins to try to do some PWM.

### Pin assignments

To do PWM, we need an analog (for a potentiometer to set the duty cycle), and a digital output for the PWM signal itself.  At this stage in our project, we only have 4 pins not being used: PD1, PD3, PD5, and PC7. I'm not eager to use PD1, as that's the SWIM pin that I'm using to program the board and do debugging. Likewise, PD5 is the serial UART Tx pin - I'm not using serial output for anything, but it might be useful down the road for troubleshooting or additional features. That leaves PC7 and PD3. Let's see what the datasheet has to say about these pins' capabilities.

![](https://user-images.githubusercontent.com/57373245/101671257-7c591500-3a11-11eb-96af-3c251028b645.png)

According to the datasheet, PC7 has no analog capabilities, but could be configured as an output channel from timer1. PD3 can be configured as an analog input channel as well as a timer output channel. Cool, so, that means we'll set up PC7 as our PWM output, and PD3 as the potentiometer control to set the duty cycle.

### Alternate Functions

So, there's a small item we need to address. By default, PC7 is configured as SPI MISO, and we need to change that to it's alternate function as a timer output. According to the datasheet, we can accomplish this by writing a '1' to AFR0. Digging a bit further into the documentation, we also find that we also need to write a '0' to nAFR0. This is presumably a safety feature - we need to set BOTH bits to let the STM know that yes, we really are SURE we want to change the pin assignment.

These bits are part of the memory region known as 'opt.' It's a non-volatile area, sort of analogous to the 'fuses' on an AVR chip. We set them once, and they'll stay set. Looking at the datasheet, these bits exist in memory, at address 0x4803 and 0x4804:

![](https://user-images.githubusercontent.com/57373245/101672273-e58d5800-3a12-11eb-8f21-bab54a74f46f.png)

### Setting AFR bits

Before we start mucking around in opt, it's probably a good idea to make a backup: 'stm8flash -cstlinkv2 -pstm8s103f3 -sopt -ropt-bak.bin"

Nowm what are our options for setting these bits? A few things come to mind as possiblities:

1.  stm8flash - this tool can read and write to 'opt', in an 'offline' mode. It really doesn't hold our hand at all while we do it, though. We'd need to manually construct a binary image of the entire memory range, and flash the whole thing. The best way to accomplish this would be to read the existing OPT bytes, hexedit the bits we're interested in the bin file, and then flash it back.
2.  openocd/gdb - directly change the bits on a running board in ICP mode, as described in the datasheet by accessing the EEPROM addresses through SWIM
3.  Within our application code. (so called 'IAP mode'. ) We can write a routine that reads this memory address, and modifies the bits that we need to modify. I decided against this approach for a couple reasons:
    1.  We only need to set the bits once, and they'll stay set. No sense in using up code space in flash for a routine that will never actually be used. Though I suppose we could compile, flash, and run it once, then remove it. Seems clumsy though.
    2.  Also seems a bit dangerous - a bug in this routine (that's called each reset) seems like it has potential to cause problems that I don't want to deal with. I don't think we could do any irreparable damage, but I really don't see a compelling reason to do this configuration in-app.
4.  proprietary (windows) tools - ST Micro has (no cost) tools available to help setting these bits. But I didn't look into this much as I'm focused on using FOSS tools on linux.

### Setting AFR with gdb and openocd

To me, option 2 seemed to be the easiest and safest way to write these bits, assuming gdb is actually capable of writing to this memory region. Let's find out. In my project directory, I wrote a quick and dirty 'debug.sh' script to start up openOCD and gdb, and connect to the stm8. (eventually, I should incorporate this into the Makefile, so I can 'make debug'). Googling some gdb commands shows that examining memory bytes is easy:

```
(gdb) x/ub 0x4803
0x4803: 0
(gdb) x/ub 0x4804
0x4804: 255
(gdb) 
```

cool, cool, so - gdb can access OPT, and seems to be returning the data that we'd expect to see there (from the default settings in the datasheet). 

We want to set bit 0 of these, to 00000001 and 11111110 (1 and 254 in decimal or 0x1 and 0xfe in hex) But writing data with gdb isn't quite as easy. There doesn't seem to be a function that corresponds 1:1 to the 'x' command above. However, a quick google later give us the answer:

```
(gdb) set *((unsigned char *) 0x4803) = 0x01
(gdb) set *((unsigned char *) 0x4804) = 0xFE
(gdb)
```

This is the same way we would write a byte to an arbitary memory address in C, and it seems to work here. Let's examine those memory locations again to see if we actually wrote the data, though:

```
(gdb) x/ub 0x4803
0x4803: 1
(gdb) x/ub 0x4804
0x4804: 254
(gdb) 
```

Cool. I powered down the device, booted it back up, and got the same results. Our AFR setting appear to have taken. Nice.

### Using stm8flash

Option 1 was to use stm8flash to set these bits. We can dump the opt area with the following:

```
$ stm8flash -cstlinkv2 -pstm8s103f3 -sopt -ropt.bin
```

and we can examine the bin file with hexdump:

```
$ hd opt.bin 
00000000  00 00 ff 01 fe 00 ff 00  ff 00 ff 00 00 00 00 00  |................|
00000010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00000040
$
```

Neat. I can see our '01' and 'fe' there, right where we'd expect them (according to the datasheet, at the 4th and 5th bytes). 

I could now set these bits on a fresh new device like so:

```
$ stm8flash -cstlinkv2 -pstm8s103f3 -sopt -wopt.bin
```