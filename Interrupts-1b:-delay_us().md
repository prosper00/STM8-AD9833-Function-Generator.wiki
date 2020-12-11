Now that we've completed our delay\_ms to our satisfaction, let's throw it all away, and rebuild it so that we can provide a delay\_us function, and a micros() function!

I don't want to generate an interrupt every microsecond, and increment a counter like we do for our time\_ms tick. That would drive a lot of interrupt overhead, and isn't necessary to do what I want. What I'll do instead is this:

*   Setup TIM4 such that it's counter increments every microsecond
*   Set TIM4 to overflow every 250 counts
*   Call our ISR every time TIM4 overflows (so, every 250us)
*   Create a delay\_us function
*   Re-write delay\_ms (again) to simply call delay\_us(ms \* 1000)
*   Create a micros() and millis() function similar to those in Arduino, that return the current number of milliseconds/microseconds that have passed since startup

### Configuring TIM4

We know that we want each count to equal 1 microsecond, and that we want to overflow every 250 microseconds. This means we need 'p' to equal 250. Let's re-run our equation from the previous page to figure out our prescaler value at F\_CPU of 16MHz:

> 250 = 16000000Hz / pre \* .00025s      pre = 16

> NOTE: We can only use prescaler values that are powers of 2. So, if our F\_CPU is something like 20MHz instead of 16, then there is no valid combination of settings that will get us a timer4 counter increment of 1us exactly.

We find that, in order to get a non-fractional period within the 0-255 range, we need a prescaler of 16, and our period of 250. This will give us a configuration that increments the TIM4 counter every microsecond, and overflows/interrupts every 250us. 

```c
  TIM4_TimeBaseInit(TIM4_PRESCALER_16, 250); //TimerClock = 16000000 / 16 / 250 = 4000Hz
```

### Configuring the ISR

Not much change here, really:

```c
INTERRUPT_HANDLER(TIM4_UPD_OVF_IRQHandler, 23)
{     
  tick++;
  TIM4_ClearITPendingBit(TIM4_IT_UPDATE); 
}
```

### Creating delay\_x() functions

Straightforward; first we divide our requested delay into 250us chunks and wait them out, then wait out the remaining microseconds:

```c
void delay_us(uint16_t us)
{
    uint8_t start_us = TIM4_GetCounter();  //tim4 increments every us
    uint16_t start_tick = (uint16_t)tick;  //the tick increments every 250us
    uint16_t delay_ticks = us/250;         //do division here, once, instead of each time in the loop

    while(((uint16_t)tick - start_tick) < delay_ticks); // delay in multiples of 250us
    while(TIM4_GetCounter() < start_us); //now wait until our 1us counter matches our start us
}
```

And a delay\_ms() function is even more straightforward:

```c
void delay_ms(uint16_t ms)
{
    for(int i=0; i<ms; i++)
      delay_us(1000);
}
```

### millis() and micros()

Implementing my own version of these handy arduino functions is easy - our 'tick' variable is incremented every 1/4 ms. So, if we divide it by 4, we'll get a value in microseconds. Division is usually slow, but fortunately, diving by 4 is the same as right-shifting 2 bits. I would hope that our compiler would recognize and optimize a ' /4' statement into a '>>4' one, but, why _hope_ for optimization when we can just use a shift directly. This is a common practice on microcontrollers, and although this isn't a particularly performance-sensitive function, we may as well develop good habits:

```c
uint16_t millis(void){
    return((uint16_t)(tick >> 2));  // divide tick by 4 to get milliseconds.
}

uint32_t micros(void){
    return(tick*250 + TIM4_GetCounter()); // a tick = 250us, plus whatever the current counter value is
}
```

### Checking for accuracy

One of the most useful techniques I've found is simple GPIO pin toggling. Set an output high, do a procedure or function, then set it low. You can then measure the time between edges on a scope, and get real measurements of how fast your code is performing a task.

This particular project doesn't depend on microsecond accuracy, but, let's check to see just how accurate our timer _really_ is. We are using the internal high speed RC oscillator on the STM8, and oscillators of this type aren't known for precision (although this particular implementation is supposedly pretty good.). If we really cared to, we could 'trim' the clock a bit, using the 'option' byte (see the page on setting the AFR).

But first, let's measure the thing, and see just how close it is to our expected 250us 'tick' speed. First, we need a free GPIO pin. I'm going to use pin D5 for now. Setting it up as a GPIO is easy:

> NOTE: This is the UART Tx pin, so, this will preclude the use of the UART and serial printf() debugging. As of this writing, my code is already about 6.4kB, so, I'm not even sure UART functions are an option for me. Including UART routines may well put me over 8kB

```c
#define TICK_PIN GPIOD,GPIO_PIN_5

GPIO_Init(TICK_PIN,GPIO_MODE_OUT_PP_LOW_FAST); //initialize a pin to output a 2kHz systick 
```

The 'GPIO\_MODE\_OUT\_PP\_LOW\_FAST' part here means that we're setting up the pin as:

*   'OUT' - an output
*   'PP' - push-pull mode (so it can sink and source current.) (other options include 'OD' - open drain, which can only sink current, but not source positive voltages)
*   'LOW' - initialize the output of the GPIO to be 'LOW'
*   'FAST' - do not limit the slew rate (means we will generate sharper edges on our square wave, but potentially more RFI and power consumption)

And then add this line to our Timer4 ISR interrupt routine:

```c
GPIO_WriteReverse(TICK_PIN);            //toggle our systick pin (should be about 2kHz)
```

This will change the state (low or high) of the pin each time we enter the ISR. With the TIM4 configuration that we're using, we'd expect this to mean a full cycle - two state changes - in 2x250us, or, 1/2\*250us = 2000Hz.

Putting a scope on this pin shows that we're getting 1988Hz, for an error of (2000-1988)/2000=0.6%. We could now 'trim' the HSI clock using the option bits... but I think 99.4% accurate timing is sufficient for this project.

![](https://user-images.githubusercontent.com/57373245/101931698-0383c580-3b97-11eb-9953-fb5fe3dc81e5.png)