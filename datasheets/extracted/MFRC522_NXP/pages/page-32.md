The timer can be started manually using the ControlReg register’s TStartNow bit and stopped using the ControlReg register’s TStopNow bit. 

The timer can also be activated automatically to meet any dedicated protocol requirements by setting the TModeReg register’s TAuto bit to logic 1. 

The delay time of a timer stage is set by the reload value + 1. The total delay time (td1) is calculated using Equation 5: 

_td1_ = --------------------------------------------------------------------------------------------------------- _TPrescaler_  _13.562_ + _1_  _MHz_   _TReloadVal_ + _1_  

![](../images/MFRC522_NXP.pdf-0032-07.png)

An example of calculating total delay time (td) is shown in Equation 6, where the TPrescaler value = 4095 and TReloadVal = 65535: 

_39.59 s_ = --------------------------------------------------------------------- _4095_  _2_ + _1_    _65535_ + _1_ **-**  (6) _13.56 MHz_ 

**Example:** To give a delay time of 25 μs requires 339 clock cycles to be counted and a TPrescaler value of 169. This configures the timer to count up to 65535 time-slots for every 25 μs period. 

The MFRC522 version 2.0 offers in addition a second prescaler timer. Due to the fact that the prescaler counts down to 0 the prescaler period always count an odd number of clocks (1, 3, 5, ..). This may lead to inaccuracy. The second available prescaler timer implements the possibility to change the prescaler reload value to odd numbers, which results in an even prescaler period. This new prescaler can be enabled only in version 2.0 using the register bit DemodeReg, see Table 72. Within this option, the total delay time (td2) is calculated using Equation 5: 

_td2_ = --------------------------------------------------------------------------------------------------------- _TPrescaler_  _13.562_ + _2_  _MHz_   _TReloadVal_ + _1_  

(7) 

