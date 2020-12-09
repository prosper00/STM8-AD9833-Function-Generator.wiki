For this project, we'll be using a cheap 'STM8S103F3 Minimum Development Board.' These can be obtained from ebay or aliexpress for about a buck a piece. They feature a 16MHz CPU, 8k Flash, 1k SRAM, 14 GPIO's, and a decent set of peripherals. Consult the [datasheet](https://www.st.com/resource/en/datasheet/stm8s103f2.pdf) for the peripheral details (the datasheet will become your best friend. Learn to love it :))

![](https://user-images.githubusercontent.com/57373245/100475532-95240b00-30a0-11eb-9353-ce413173d5bb.jpg)

Although this board has a USB connector on it, it's for power only. We can't program this board through the USB connector like you can with an arduino. You NEED a programmer. Fortunately, these are available for about $2, from the same place the boards themselves. Connect 'SWIM', "NRST', and GND between the programmer and the board. Note that you NEED an stlink programmer, you can't use a UART like an FTDI to program this board (well, you _can,_ but you need a bootloader installed, and you need the STLINK to install the bootloader...)

![](https://user-images.githubusercontent.com/57373245/100475647-df0cf100-30a0-11eb-8e7d-02ddf08561f5.jpg)

> **Warnings:**
> 
> 1.  There are a few STLink programmers out there which don't seem to work with STM8's (although they work fine with STM32's). I bought a few different stlink clones. Most work, but one consistently times out when trying to program the STM8 board.
> 2.  See the Crap Alert here: https://tenbaht.github.io/sduino/hardware/stm8blue/ - some STM8 blue boards have issues with the pins on the end of the board. My boards did not have the ground pin on the end connected. I scraped a bit of mask off of the ground plane near the pin, and soldered in a fine wire to a good ground point to fix it:

![](https://user-images.githubusercontent.com/57373245/100476656-62c7dd00-30a3-11eb-9ff4-db81159113fd.jpg)

We'll also be using a CJMCU AD9833 module, from the same sources above. Again, the datasheet (and a handy app note from the manufacturer) is a key piece of reading that we'll need to become very familiar with. Copies can be found [here](https://github.com/prosper00/STM8-AD9833-Function-Generator/tree/main/doc)

![](https://user-images.githubusercontent.com/57373245/100476800-c3571a00-30a3-11eb-93c6-82803209375f.jpg)