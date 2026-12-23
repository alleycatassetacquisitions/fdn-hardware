##### Feature List 

- Two external cards 

- SD memory Card specification v3.0 and v3.01 

- MMC: v4.41, v4.5, and v4.51 

- CE-ATA: v1.1 

_•_ 1-bit, 4-bit, and 8-bit modes 

- Pin Assignment For the SD/MMC host controller, the pins connected to clock, command, and data signals of the SDIO3.0 – 

- interface are multiplexed with GPIO39 GPIO48, the second RMII interface of EMAC, and the output signal of 50 MHz clock via IO MUX. Other signals can be routed to any GPIOs via the GPIO matrix. For the SDIO2.0 interface, the pins can be chosen from any GPIOs via the GPIO Matrix. 4.2.2.15 LED PWM Controller (LEDC) The LED PWM Controller is a peripheral designed to generate PWM signals for LED control. It has specialized features such as automatic duty cycle fading. However, the LED PWM Controller can also be used to generate PWM signals for other purposes. Feature List _•_ Eight independent PWM generators (i.e., eight channels) _•_ Maximum PWM duty cycle resolution: 20 bits _•_ Four independent timers that support fractional division _•_ Adjustable phase of PWM signal output _•_ PWM duty cycle dithering _•_ Automatic duty cycle fading —gradual increase/decrease of a PWM’s duty cycle without interference —gradual increase/decrease of a PWM’s duty cycle without interferencegradual increase/decrease of a PWM’s duty cycle without interference from the processor. An interrupt will be generated upon fade completion 

- _•_ Up to 16 duty cycle ranges for each PWM generator to generate gamma curve signals - each range can be independently configured in terms of fading direction (increase or decrease), fading amount (the amount by which the duty cycle increases or decreases each time), the number of fades (how many times the duty cycle fades in one range), and fading frequency 

- _•_ PWM signal output in low-power mode (Light-sleep mode) 

##### Pin Assignment 

#### 4.2.2.15 LED PWM Controller (LEDC) 

##### Feature List 

- Automatic duty cycle fading —gradual increase/decrease of a PWM’s duty cycle without interference —gradual increase/decrease of a PWM’s duty cycle without interferencegradual increase/decrease of a PWM’s duty cycle without interference from the processor. An interrupt will be generated upon fade completion 

- _•_ Up to 16 duty cycle ranges for each PWM generator to generate gamma curve signals - each range can be independently configured in terms of fading direction (increase or decrease), fading amount (the amount by which the duty cycle increases or decreases each time), the number of fades (how many times the duty cycle fades in one range), and fading frequency 

_•_ Event generation and task response related to the Event Task Matrix (ETM) peripheral 

##### Pin Assignment 

The pins for the LED PWM controller can be chosen from any GPIOs via the GPIO Matrix. 

Espressif Systems 

