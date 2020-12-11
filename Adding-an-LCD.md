I want my function generator to have a display, to let me know (at a minimum) what frequency I'm set to. I'll also use it to display the currently set waveshape, as well as the 'range' setting of the frequency adjust.

I decided on a plain-jane 16x2 line character LCD, of the type you can find basically anywhere. This device has been around forever, is mature and well-documented, is easily available, and cheap. Plus, I had one in my drawer. I decided against and OLED or graphic display because the STM8S103F3 only has 8kb of flash, and I'm not sure I'll have space to define and store a character-set (font), and other graphics. The good old HD44780 controller on a character LCD has the fonts built in, so you just need to tell it _what_ character to draw, and not _how_ to draw it.

> NOTE: Most of these 16x2 LCD's require 5V. There are variants that run on 3V3, and there are modifications available to run a 5V one on 3V3. However, all the components and modules I'm using work at 5V anyway, so I decided to just run the whole thing at 5V. This is done by jumpering the 3V3 and 5V pins on the STM8blue board, and bypassing the regulator. You'll want to ensure you're feeding it reasonably clean power in order to get good results.

Because this device is so ubiquitous, I was able to find several examples and libraries on how to use it with the STM8. Great - I don't have to write my own driver for it!

I found a great article (and library) here: https://circuitdigest.com/microcontroller-projects/interfacing-16x2-lcd-display-with-stm8-microcontroller This documents the hardware, and the connections needed.

I pretty much just used the library as-is, with a few minor changes here and there (such as the pin assignments). I did, however, have to provide it a 'delay\_ms()' function, which I'll detail on a separate page. 

This library provide two functions to get data to the LCD: LCD\_Print\_Char() and LCD\_Print\_String(). I want to print integer values, as well as set up some field spacing. I have a few options I could use to do this:

1.  I could 'roll my own' function to convert an int to a character array, and even incorporate field length settings into the conversion. This would probably have the smallest flash requirement, and if I need to save some space, this is the first thing I'll look at doing. But I'm lazy, so I decided not to go this way for now.
2.  I could use sprintf() to construct a formatted string for me, and then fire that string off to the library to display. All I'd need is to "#include \<stdio.h>" to use this function.
3.  But, if I'm using stdio already, I may as well just use printf() to handle formatting and talking to the LCD library. This would be the 'cleanest' option in my opinion, so that's what I decided to set up.

## Setting up printf();

printf is a function in the standard c libraries, which are bundled with SDCC. All we need to do is "#include \<stdio.h>" at the top of whatever c-file needs access to these functions. This does, however, come at a cost of about 2k of our precious 8k flash.

We also need to tell printf where to send its output. We do this by defining the 'putchar()' function. Printf will format our string, and then call putchar() character-by-character in order to output it. We can therefore define putchar to send our output wherever we want - to the UART, to a bitbang GPIO pin toggle function, to SPI, or anywhere else we might want. Fortunately, our LCD library already has a function which accepts and outputs characters. So, our putchar definition looks like this:

```c
int putchar(int c)
{    
    LCD_Print_Char(c);
      return (c);
}
```

Easy peasy. Now we can use printf(), and it will send its output to the LCD. 

> NOTE: I'm not sure how printf would handle '\\n' newlines. I suspect we'd need to implement some more logic in putchar or LCD\_Print\_Char to detect them, and make them work correctly. Should be doable if we call LCD\_Set\_Cursor appropriately, but I haven't bothered.

### Pin assignments, GPIO's, and Open-Drains

The STM8s103f3 has a limited number of pins, and this project is using most of them. The pin assignment I settled on looks like this:       

*   LCD D7: C4        
*   LCD D6: C3        
*   LCD D5: B4 (10k pullup to Vcc)        
*   LCD D4: B5 (10k pullup to Vcc)  (also connects to the on-board LED)
*   LCD EN: A2         
*   LCD RS: A1

Pins B4 and B5 on the STM8S103F3 present an interesting 'gotcha' that we need to deal with: They are 'true open drain' connections only, and can't do push-pull output. We _can_ specify push-pull mode in software, but the hardware can't actually do it. 

> NOTE: pin B5 is connected to the on-board LED of the STM8S103F3 module. When the pin is 'low,' the LED is on. I had intended to de-solder the LED, but I found that I like it as a visual indicator of when the LCD is being updated. I updated the LCD library to ensure that this line is set 'high' when it's idle so that the LED is normally 'off,' and blinking when we're writing to the LCD.

Open drain means that the microcontroller is only capable of connecting the pin to ground, but not to Vcc. We can therefore transmit a 'low,' but not a 'high' via these outputs.

Fortunately, we don't have to supply any significant amounts of current to control the data pins on the LCD, and so we can use an external pullup resistor with these pins in order that the voltage goes 'high' if the GPIO pin isn't set 'low'. Here's the general idea (though we're using this with an output to the LCD, and not as an input with a button):

![](https://user-images.githubusercontent.com/57373245/101935737-c1f61900-3b9c-11eb-8ea7-57ac9f70779c.jpg)