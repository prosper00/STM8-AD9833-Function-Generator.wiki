I couldn't find a way to generate interrupts on a single pin, but only on a whole port. This means that our ISR will need to determine which pin triggered the interrupt.

A nice side effect of this method is that it gets us some level of de-bouncing for free: when the button is pressed the variable is set to '1'. If there are multiple presses detected, it still only sets the variable to '1'. It's not until the button press is processed (by main() ) that the variable is cleared. So, if there is a bounce event that generates a bunch of interrupts, they'll tend to be filtered out.

> NOTE: I implemented a simple CR hardware de-bouncer on the buttons anyway. I'd need to scope it to see if there even is any bounce getting to the pin that would need software filtering. I haven't observed any bounce problems on my prototype.

Setting up our pins looks like this:

```c
void GPIO_Config(void)
{
  GPIO_Init(MODE_BTN,GPIO_MODE_IN_PU_IT);       //our buttons as inputs
  GPIO_Init(RANGE_BTN,GPIO_MODE_IN_PU_IT);

  //enabling interrupts on the falling edge (ie. the button 'down' event)
  EXTI_SetExtIntSensitivity(EXTI_PORT_GPIOD, EXTI_SENSITIVITY_FALL_ONLY);

  EXTI_SetTLISensitivity(EXTI_TLISENSITIVITY_FALL_ONLY);
}
```

Defining our ISR looks like this: (see Interrupts 1 page for comments on the definition of Interrupts)

> NOTE: variables used by the ISR must be declared as volatile and global

```c
INTERRUPT_HANDLER(EXTI_PORTD_IRQHandler, 6) 
{  // need to look at each pin to see which one generated an event.
   // We could simplify this a bit by examining the whole portd byte 
   // (i.e. look at the whole byte for bit 4 and/or bit 6)
  if (!GPIO_ReadInputPin(MODE_BTN))
    mode_btn_event=1;
  if (!GPIO_ReadInputPin(RANGE_BTN))
    range_btn_event=1;
}
```