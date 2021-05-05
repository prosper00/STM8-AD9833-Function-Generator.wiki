I decided to change from an analog potentiometer and two pushbuttons, to a rotary encoder (which includes a single pushbutton). The button will select the output mode (sine, triangle or square), and the dial will set the frequency. I want to implement velocity detection, such that slow rotations increment by one Hz, and faster movements can skip forward by an increasing amount. I don't what to have to turn the knob a million increments to get to 1 MHz, but I *DO* want the granularity to change from 100-101Hz, or from 1000000 to 1000001Hz. I'm thinking I can figure out some sort of exponential response to velocity.

A pot plus 2 buttons requires 3 input pins. A rotary encoder requires two pins, plus one for the switch. So, it seems feasible.

The STM8 apparently has a hardware encoder peripheral, which means I might be able to avoid writing a whole routine to read and parse the inputs from the encoder. However, upon further investigation, it seems that I need to use Timer1 to read the encoder. Looking at the datasheet, I can see right away that I'm never going to be able to use TIM1 channel 1 and 2, because they're already in use as my SPI pins. I could bitbang SPI in software and drive the AD9833 that way, but, I'd really rather use hardware SPI. With hardware SPI, I could conceivably add more SPI peripherals - like a second AD9833 - on the same bus, at the cost of only a single additional SS pin. I don't plan to do that, but I want to keep that option open.

I could free up TIM1 channels 3 and 4 by reassigning two of my LCD data lines, but, first I need to see if channels 3 and 4 can be used to read an encoder, or if I *must* use 1 and 2. If not, I'll implement the encoder using software-only.

Reading the STM8 reference manual section on Timer 1 and encoders, I can *only* use Ti1 and Ti2 for input from an encoder. Ti1 is Timer 1 channel 1 and Ti2 is Timer 1 channel 2... and on the STM8s103F3 device, the only pins where these inputs are mapped and exposed are the SPI CLK and MOSI pins, which I'm using to interface with the AD9833. (sad wah-wah tone). If I want to use hardware SPI and hardware encoder input, I need a different chip, like the 105K series. I guess I'll have to implement something in software, then.

For some background to how encoders actually work, I'll refer you to nice write up here: http://www.candrian.gr/index.php/3-pin-rotary-encoder-how-to/ - or to the googles. There are tons of examples and explanations from the Arduino world available, and even a working STM8 library here: https://github.com/unfrozen/stm8_libs/blob/master/lib_rotary.c ... however, I need something with velocity detection, so, I might have to 'roll my own.'


### Implementing the rotary encoder
There are 3 main ways of reading a rotary encoder:
   1. **Using the hardware decoder** discussed above. On this board, however, SPI and hardware encoder support are mutually exclusive - and I need SPI
   2. **Polling the encoder in software**. This involves setting up a timer interrupt (or some other way of calling a poll routine every 'n' milliseconds). Then, implement some logic in the polling routine to examine the encoder state (and optionally, debounce or validate the state - see [ReadingEncoderSwitches.pdf](https://github.com/prosper00/STM8-AD9833-Function-Generator/blob/dev/doc/ReadingEncoderSwitches.pdf)). The advantage of this is that it typically consumes fewer CPU cycles... Cycles are spend once per 'n' milliseconds, and outside of that polling window, inputs are ignored and not processed. This method also lends itself more naturally to software debouncing - in order to make polling work, you're required to track more data in the first place, and that same data can be used for debouncing as well. The disadvantage is lower resolution/responsiveness... inputs that occur outside the polling window are silently ignored. Not necessarily noticeable to the end user, but, if you're using the encoder to monitor a motor or something, this could be a problem. This method also requires more code and variables because there's no way to detect an *edge*, only a level. Which means more flash and sram usage - and that is already pretty constrained.
   3. **Detecting inputs in an Interrupt**. This involves triggering an interrupt each time a pin change is detected. The ISR can then look at the other pin to determine which direction rotation is moving. Advantages of this approach include: less code (so, cleaner/more readable and lower flash/SRAM usage), fewer (or no) missed inputs, and is highly responsive to input. Downsides include (potentially) higher CPU/interrupt overhead because the CPU needs to process each and every input received instead of only once every so often. Processing inputs themselves is simpler, but can happen a lot more often. Software debouncing can make this cost substantial, so, hardware debouncing is essentially *required* for this method.

Which method to use depends on a lot of factors, and the nature of the input expected. Ultimately, I decided to implement debouncing in hardware, and use an interrupt to receive data from the user. Hardware debouncing is pretty trivial to implement, involving a resistor and a capacitor for each pin on the encoder (or two resistors in my case, because I'm doing the pullup externally too. Conceivably, using built-in pullup would work, but I have more control over the RC time constant if I select my own resistors to use). The RC values I used seem to work well. Each detent of my encoder registers one - and only one - interrupt. See [Bourns_enc_sgnl_cond_technote.pdf](https://github.com/prosper00/STM8-AD9833-Function-Generator/blob/dev/doc/Bourns_enc_sgnl_cond_technote.pdf) 

First, I configured the GPIO input pins, ensuring that one of them triggers an interrupt:
```c
GPIO_Init(ENCODER_1,GPIO_MODE_IN_FL_IT);    //interrupt on ENCODER_1 only.
GPIO_Init(ENCODER_2,GPIO_MODE_IN_FL_NO_IT);
disableInterrupts();
EXTI_SetExtIntSensitivity(EXTI_PORT_GPIOD, EXTI_SENSITIVITY_FALL_ONLY);
enableInterrupts();
```

Second, I configured the interrupt handler. This handler is shared for all inputs on port D, so, there's an 'if' statement to determine which pin triggered the interrupt. Reading the (debounced) encoder is really trivial - each time an interrupt is triggered, look at the other encoder pin. If it's '1', then we're turning clockwise. Otherwise, we're going counterclockwise.

```c
INTERRUPT_HANDLER(EXTI_PORTD_IRQHandler, 6)
{
	if (!GPIO_ReadInputPin(ENCODER_BTN))
		encoder_btn_event=1;
		
	if(!GPIO_ReadInputPin(ENCODER_1)) {
	   if((!GPIO_ReadInputPin(ENCODER_2))) direction++;
		else direction--;
	}//if
}//INTERRUPT_HANDLER(EXTI_PORTD_IRQHandler, 6)
```

Lastly, I created a function to process all the inputs collected by the interrupt routine ever hundred milliseconds. This routine is called from the main loop as often as possible, and would be a good place to implement a software polled-only input method, instead of an interrupt. As it is, this routine is just used for input scaling, so that faster encoder movements generate a proportionately higher input. Right now, I'm just taking the reported number, and cubing it. This means that slow encoder movements only increment our frequency by 1Hz, but when you twist the dial really quickly, frequency is increased by a few kHz, thus giving high resolution and accuracy, but not requiring a million turns to get to a MHz.

```c
int enc_read(void) {
	#define POLLRATE 100 //ms
	int Delta = 0;
	if((millis() - encoder_polled) > POLLRATE){ encoder_polled = millis();
		Delta=direction*direction*direction; //cubic scaling. Still seems a bit too slow. A better curve is needed.
	direction=0; //reset ISR counter
	}//if
return Delta; 
}//int enc_read(void)
```
