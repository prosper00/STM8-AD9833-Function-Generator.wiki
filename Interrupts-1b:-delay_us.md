Now that we've completed our delay\_ms to our satisfaction, let's throw it all away, and rebuild it so that we can provide a delay\_us function, and a micros() function!

I don't want to generate an interrupt every microsecond, and increment a counter like we do for our time\_ms tick. That would drive a lot of interrupt overhead, and isn't necessary to do what I want. What I'll do instead is this:

*   Setup TIM4 such that it's counter increments every microsecond
*   Call our ISR every time TIM4 overflows (so, every 250us)
    *   Increment our time\_ms variable every 4 interrupts
*   Create a delay\_us function
*   Re-write delay\_ms (again) to simply call delay\_us(ms \* 1000)
*   Create a micros() function that returns time\_ms\*1000 + the number of microseconds that have passed since the last ms increment

### Configuring TIM4

Re-run our equation to solve for an increment of 250us instead of 1ms:

> p = 16000000Hz / 32 \* .00025s      p = 125 

We find that, in order to get a non-fractional period within the 0-255 range, we need a prescaler of 32, and a period of 125. This will give us a configuration that increments the TIM4 counter every microsecond, and overflows/interrupts every 250us. 

```c
  TIM4_TimeBaseInit(TIM4_PRESCALER_32, 125); //TimerClock = 16000000 / 32 / 125 = 4000Hz
```

### Configuring the ISR

Rather than incrementing time\_ms EVERY time, we need to do it every 4 times. Our ISR now looks like this:

```c
INTERRUPT_HANDLER(TIM4_UPD_OVF_IRQHandler, 23)
{     
  tick++;
  TIM4_ClearITPendingBit(TIM4_IT_UPDATE); 
}
```

And i created a macro so that functions depending on time\_ms will still work, and a millis() macro as well, while I'm at it:

```c
#define time_ms (uint16_t)(tick >> 2)
```

### Creating delay\_x() functions

Straightforward; first divide our requested delay into 250us chunks and wait them out, then wait out the remaining microseconds:

```c
void delay_us(uint16_t us)
{
    uint8_t start_us = TIM4_GetCounter();  //tim4 increments every us
    uint16_t start_tick = (uint16_t)tick;  //the tick increments every 250us
    uint16_t delay_ticks = us/250;
    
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

Implementing my own version of these handy arduino functions: