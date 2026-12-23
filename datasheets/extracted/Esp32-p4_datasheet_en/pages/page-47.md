- Support for checking event and task status 

- Peripherals supporting ETM include GPIO, LED PWM, general-purpose timers, RTC Timer, system timer, MCPWM, temperature sensor, ADC, I2S, LP CPU, GDMA-AHB, GDMA-AXI, 2D DMA, and PMU 

#### 4.1.4.6 Low-Power Management 

With advanced power-management technologies, ESP32-P4 can switch between different power modes. 

- Active mode: CPU and all peripherals are powered on. 

- _•_ Light-sleep mode: CPU is paused. Any wake-up events (host, RTC timer, or external interrupts) will wake up the chip. CPU (excluding L2MEM) and most peripherals (See <u>ESP32-P4 Block Diagram) can also be</u> powered down based on requirements to further reduce power consumption. 

- _•_ Deep-sleep mode: CPU (including L2MEM) and most peripherals (See <u>ESP32-P4 Block Diagram) are</u> powered down. Only the LP memory is powered on, and some peripherals of the LP system can be powered down based on requirements. 

- 4.1.4.7 System Timer ESP32-P4 provides a 52-bit system timer, which can be used to generate tick interrupts for the operating system, or be used as a general timer to generate periodic interrupts or one-time interrupts. Feature List _•_ Two 52-bit counters and three 52-bit comparators _•_ Software accessing registers clocked by APB_CLK _•_ CNT_CLK used for counting, with an average frequency of 16 MHz in two counting cycles _•_ 40 MHz XTAL_CLK as the clock source of CNT_CLK _•_ 52-bit alarm values (t) and 26-bit alarm periods ( _δ_ t) _•_ Two modes to generate alarms: – Target mode: only a one-time alarm is generated based on the alarm value (t) 

- – Period mode: periodic alarms are generated based on the alarm period ( _δ_ t) 

- _•_ Three comparators generating three independent interrupts based on configured alarm value (t) or alarm period ( _δ_ t) 

- _•_ Software configuring the reference count value. For example, the system timer is able to load back the 

- Light-sleep mode: CPU is paused. Any wake-up events (host, RTC timer, or external interrupts) will wake 

#### 4.1.4.7 System Timer 

##### Feature List 

- Three comparators generating three independent interrupts based on configured alarm value (t) or alarm period ( _δ_ t) 

- _•_ Software configuring the reference count value. For example, the system timer is able to load back the sleep time recorded by RTC timer via software after Light-sleep 

- Able to stall or continue running when CPU stalls or enters the on-chip-debugging mode 

- Alarm for Event Task Matrix (ETM) event 

