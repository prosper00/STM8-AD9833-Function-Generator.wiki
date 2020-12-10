### Requirements

I am using a potentiometer to adjust the frequency output. A rotary encoder might be a better choice, but

1.  I don't have one
2.  a potentiometer only needs one pin from the STM8

So, in order to effectively read a value from a potentiometer and set a desired frequency, I need to achieve the following:

*   I need to be able to set any frequency from 0 to 1000000Hz
*   I need better granularity at lower frequencies (i.e. from 1 to 100Hz, for example, I want to be able to adjust by +/-1 Hz, but at 100000Hz, +/-100 (or even 1000Hz) is adequate). 
*   A logarithmic response is desirable, though I'm using a linear pot (so implement a curve in software)
*   1 full turn of the pot is probably not enough to give the precision needed over the full range, so, multiple ranges must be implemented (i.e. range 1 is 0-100Hz, range 2 is 0-1000Hz, etc.) (I need to think about what ranges would make sense, eg. do I want a 0-100Hz and 0-1000Hz, or a 0-100Hz and a 100-1000Hz?)
*   The setting must be filtered for stability. Constant 'flickering' by a few digits would cause spurious outputs as we're constantly re-programming the AD9833. Hardware filtering will be implemented, but this alone will not resolve the problem. (cheap pots and power supply noise)
*   Better precision than 10-bits precision would be an asset
*   Controls must respond to input in \<100ms (ideally \<10ms)

### Configuring the ADC

Before we do anything else, we have to enable the ADC. Because we're currently only reading one pot, it simplifies our task somewhat.

> NOTE: The STM8 only has one actual ADC, and 5 different pins that we can 'connect' to the ADC. Therefore it's impossible to read multiple pots simultaneously, though we could rapidly switch between reading pot 1 and pot 2. Right now we only have one pot connected, so we don't need to worry about scanning multiple channels and switching between them, In the future, we might incorporate a second pot for other things, so, this may need enhancement in the future.

```c
/***********************************************************************   
* void ADC_Config - Enables, Configures and starts the ADC1 peripheral  
**********************************************************************/ 
static void ADC_Config(void) 
{ 	
	//pin mode D2 - input, floating, no interrupt: 	
	GPIO_Init(POTPIN, GPIO_MODE_IN_FL_NO_IT);    	
	
	//load ADC1 default registers 	
	ADC1_DeInit();    	
	
	//per the datasheet, PortD2 is AIN3 	
	ADC1_Init(ADC1_CONVERSIONMODE_CONTINUOUS, 			  
		POTCH, 		      //POTCH is a #define of our input pin
		ADC1_PRESSEL_FCPU_D6, //2.67MHz ADC CLK (<4MHz is optimal) 			  
		ADC1_EXTTRIG_TIM, 			  
		DISABLE, 			  
		ADC1_ALIGN_RIGHT, 			  
		ADC1_SCHMITTTRIG_CHANNEL3, 			  
		DISABLE);  	
		ADC1_StartConversion(); 
}
```

### Processing the input (analog oversample/debounce)

```c
uint32_t ReadPot(void)
{ 	
  uint32_t PotVal = 0; 	             //Oversampling, and filtering/averaging ADC readings 	
  for(int i=1;i<=1024;i++){          //take 1024 readings from the ADC and average them 		
    PotVal+=(uint32_t)(ADC1_GetConversionValue()); 		
    while(!(ADC1_GetFlagStatus(ADC1_FLAG_EOC))); //wait for the next reading to complete 	
  } 	
  PotVal>>=8;  // divide by 256, range~0-4096 (effectively a +2bit oversample) 	
  PotVal*=PotVal; // Square it: gives an exponential response, range ~0-16.7M 	 	

  return PotVal; 
}
```

### Scaling the input

```c
PotVal >>= (16-current_range);   // Reduce the range by 2^n, where 'n' is set by our range selection button
```