In order for the LCD library to work, I need to provide it with a delay\_ms() function for timing. Fortunately, the LCD isn't picky about exact timings, so 1 ms is fine enough. And initially, I just did a big for() loop to burn up approximately 1ms - and this did work fine:

```c
void delay_ms(u32 ms)  //hack. Kinda-sorta approximates 1ms. Kinda.
{
  for(u32 j=0;j<ms;j++)
    for(u32 i=0;i<1000;i++)
      __asm__("nop");
}
```

However - a delay function is a really useful thing to have, so I decided to do a better job of it, and implement it as an #include-able library for future use. Delays are such a fundamental function that there are plenty of examples available, even for this specific platform. However, I didn't find one that I really liked, so I more-or-less rolled my own.

I wanted to use an interrupt-driven timer that increments a global variable each millisecond. I can use this variable directly in the same way that you'd use the arduino millis() function (heck I could even implement a millis() function of my own). To do this requires the use of a timer peripheral though, which does raise the possibilities of conflicts with other programs that may want (or need) to use the same timer. I decided to use timer4, because it's a fairly simple timer, and doesn't tie up the more advanced functions that I might want (for things like PWM, for example). 

### creating the interrupt service routine (ISR)

The way the SPL 'wants' you to define interrupts is within a couple of really ugly files, stm8s\_it.c for the definitions, and stm8s\_it.h for the declarations. Personally, I wanted to keep the definitions of the interrupts within my own source files, in whatever module they'll be used. I found that I could just delete the stm8s\_it\* files without consequence, and define my own ISR's wherever I wanted.

> NOTE: I'm not sure if this is because of the modified SPL that I'm using sets up the vector tables for me somewhere else, or how exactly the various interrupt vectors are created. Therefore, I don't know whether or not this approach would work using the 'vanilla' SPL, or what it would take to make it work.
> 
> I have no idea what the INTERRUPT\_HANDLER(TIM4\_UPD\_OVF\_IRQHandler, 23) means, or where it's defined. I assume it's a macro that comes from something stm8s.h includes... in any case, look to stm8s\_it.c for a list of all the available interrupt handlers that are available, and the datasheet details out each of the IRQ's (in this case, '23').

Declaring the ISR was actually really easy:

```c
INTERRUPT_HANDLER(TIM4_UPD_OVF_IRQHandler, 23)
{
  time_ms++;
  TIM4_ClearITPendingBit(TIM4_IT_UPDATE);
}
```

Note that variables (such as time\_ms used here) need to be defined globally as 'volatile,'  Otherise, this ISR is really simple - it just increments our time\_ms variable each time it's called. Now we need to configure the timer to generate an interrupt every 1ms.

### configuring the TIM4 timer

The way that timer4 works is very simple: it counts up to (a maximum of) 255 over and over and over again, forever.

All we need to do is to is tell it:

1.  how high to count to (up to a maximum of 255
2.  how fast to count
3.  what to do when we get to the value we defined in 1. (we want it to generate an interrupt, and increment our time\_ms counter.)

To get to #3 every ms, we need to know our CPU clock rate (which we've previously set to 16MHz) select appropriate values for 1. and 2.

mathematically, this looks like this:

> 1000Hz = F\_CPU / prescaler / n

we can only choose from a limited list of values for prescaler (found in the datasheet), but we can choose anything from 0 to 255 for n. So, let's pick 128 for prescaler, and solve for n:

> n = 16000000Hz / 128 / 1000

> n = 125

> NOTE: I should probably implement a function that looks at F\_CPU and figures out an appropriate prescaler and 'n,' (especially if I ever do anything with power saving or on-the-fly clock changes that still needs an accurate ms counter). But, for the moment, I've hardcoded an assumption of a 16MHz clock.

```c
void TIM4_Config(void)
{
  CLK_PeripheralClockConfig (CLK_PERIPHERAL_TIMER4 , ENABLE); //this is enabled by default, but, let's just make sure it's on
  TIM4_DeInit(); // load the default configurations for tim4

  TIM4_TimeBaseInit(TIM4_PRESCALER_128, 125); //TimerClock = 16000000 / 128 / 125 = 1000Hz
  TIM4_ClearFlag(TIM4_FLAG_UPDATE);           //Reset the update flag
  TIM4_ITConfig(TIM4_IT_UPDATE, ENABLE);      //enable the timer4 interrupt ISR

  enableInterrupts(); // make sure global interrupts are enabled
  TIM4_Cmd(ENABLE);  //Start the Timer 4
}
```

### Creating a delay\_ms() function

By this point, we now have a variable, time\_ms, that increments once every millisecond. It should be relatively accurate as it's tied to the main CPU clock, and is low overhead. Let's construct a simple function that waits for the next millisecond increment

```c
/** Delay ms */
void delay_ms(uint16_t ms)
{     
  uint16_t start = time_ms;     
  uint16_t t2;     
    do
      t2 = time_ms;
    while((t2 - start) < ms);
}
```

> NOTE: this function will delay until the _start of the next millisecond._ delay\_ms(1) will NOT give you a full 1 ms of delay, but an unpredictable delay between 0 and 1 depending on whether we start the delay at (say) t=999us or t=1us.
> 
> If a precision delay is needed, we could start TIM4 within this function, and stop it before returning. But, that would break our 1ms 'tick' counter.
> 
> I wonder if there's a way to read the current TIM4 counter value, which should be 1/125th of 1 ms...? Need to consult the datasheet