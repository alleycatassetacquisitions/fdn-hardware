- Lock function 

- Critical word first and early restart 

#### 4.1.4 System Components 

This subsection describes the essential components that contribute to the overall functionality and control of the system. 

#### 4.1.4.1 GPIO Matrix and IO MUX 

- The ESP32-P4 chip features 55 GPIO pins, including 16 low-power (LP) GPIO pins and 39 high-performance (HP) GPIO pins. Each pin can be used as a general-purpose I/O, or be connected to an internal peripheral _•_ Through HP GPIO matrix and HP IO MUX, HP peripheral input signals can be from any GPIO pins, and HP peripheral output signals can be routed to any GPIO pins. 

- _•_ Through LP GPIO matrix and LP IO MUX, LP peripheral input signals can be from any LP GPIO pins, and LP peripheral output signals can be routed to any LP GPIO pins. 

- Together these modules provide highly configurable I/O. The 55 GPIO pins are numbered from GPIO0 to GPIO54. _•_ LP GPIO pins (GPIO0–GPIO15) can be used by either HP or LP peripherals. _•_ HP GPIO pins (GPIO16–GPIO54) can be used only by HP peripherals. 

- Feature List HP GPIO matrix has the following features: _•_ A full-switching matrix between HP peripheral input/output signals and the GPIO pins _•_ 222 HP peripheral input signals sourced from the input of any GPIO pins _•_ 232 HP peripheral output signals routed to the output of any GPIO pins _•_ Signal synchronization for HP peripheral inputs based on HP IO MUX operating clock _•_ GPIO Filter hardware for input signal filtering _•_ Glitch Filter hardware for second-time filtering on input signal _•_ Sigma delta modulated (SDM) output _•_ GPIO simple input and output _•_ HP GPIO Wakeup 

- The ESP32-P4 chip features 55 GPIO pins, including 16 low-power (LP) GPIO pins and 39 high-performance (HP) GPIO pins. Each pin can be used as a general-purpose I/O, or be connected to an internal peripheral signal. _•_ Through HP GPIO matrix and HP IO MUX, HP peripheral input signals can be from any GPIO pins, and HP peripheral output signals can be routed to any GPIO pins. 

- _•_ Through LP GPIO matrix and LP IO MUX, LP peripheral input signals can be from any LP GPIO pins, and 

##### Feature List 

HP GPIO matrix has the following features: 

HP IO MUX has the following features: 

- Control of 55 GPIOs (GPIO0–GPIO54) for HP peripherals. 

- A configuration register provided for each GPIO pin, to control the pin’s input/output, pull-up/pull-down, drive strength, and function selection. 

- Better high-frequency digital performance achieved by routing some digital signals (SPI, EMAC) directly from HP IO MUX to peripherals. 

