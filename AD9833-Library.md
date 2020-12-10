### Overview

This is really the meat of the project. There was no existing library for the AD9833 module on the STM8 platform, and I wanted to try my hand out at writing a driver from scratch using datasheets only, and using it as an opportunity to learn the STM8 development process. This is the result. 

### Porting

This driver library is written in plain C, and only uses three STM8 proprietary function calls (all found int the AD9833\_WriteReg function). This means that it should be portable to other platforms, if you edit these functions to use whatever their equivalents are on your platform.

Specifically:

GPIO\_WriteHigh/Low - function to set a GPIO pin high (or low). Could use digitalWrite() on Arduino

SPI\_SendData() - a function to send 8-bit character to SPI. Arduino's SPI.transfer() function should work.

SPI\_GetFlagStatus() - Check to see if the SPI is ready to transmit. May not be needed, depending on how your target platform's SPI function works, and whether it handles this for you.

### Library Usage

#include AD9833.h in your project. It's up to you to setup hardware (or software) SPI before using this library (see the SPI\_Config() in 'main.c'). 

**Functions provided:**

*   AD9833\_Init(void);
    *   Initializes the AD9833 module to default values. Should be done on powerup.
*   AD9833\_SetFreq(float frequency);
    *   Programs the desired output frequency.
*   AD9833\_SetPhase(float phase);
    *   Programs the desired phase (to 0.1 degrees)
*   AD9833\_SetMode(mode);
    *   Programs the waveshape. Can choose from SINE, TRIANGLE, or SQUARE
*   AD9833\_Reset(bool reset);
    *   Sets the Reset bit - recommend to run AD9833\_Reset(1), then change one (or more) parameters, then call AD9833\_Reset(0), so as to prevent odd garbage from being produced while programming your settings

### Advanced

the AD9833 is programmed via SPI. Each programming 'frame' is 16 bits long. The first few bits of each frame are the address of the register that you're writing to, and the remaining bits are the 'data' bits that your're sending.

The AD9833\_WriteReg function has been provided to handle the transmission of data to the module. The function takes a single argument, the name of the register being written. The name definitions are found in an enum in the ad9833\_reg.h file. Before calling this function, you must ensure that the data you want to send has been written into the global register array, AD\_REG\_VAL. This array is indexed by the same enum as the WriteReg function. So, a typical call would be in two parts:  set the value of the register: AD\_REG\_VAL\[AD\_REG\_CTL\] = \\\<some data\\>; AD9833\_WriteReg(AD\_REG\_CTL);

You can use WriteReg in conjunction with the datasheet to send pretty much any command to the module. 

There is no way to read the current register values from the AD9833, so, it's important to always update the global AD\_REG\_VAL variable so that you have a local version of the data that you can use to lookup the current settings (should you ever need to).

There are 5 registers in total:

*   a Control register that's used for device initialization, sleep mode, waveshape selection, and other device control functions. See the datasheet.
*   two frequency registers, used to program the desired output frequency. (only one is used in the library)
*   two phase registers, used to program the phase characteristics of the output signal (only one is used in the library)

Additionally, each of the bits within the Control register has been mapped out in another enum. The names of each of the bits correspond to the names used in the datasheet.

### Other platforms

It should be fairly straightforward to adapt this library to work with other platforms. The only platform specific function in the library itself is the call to the SPI routines in AD9833\_WriteReg function. All other platform specific intialization is done in the example 'main.c' and kept out of the library.