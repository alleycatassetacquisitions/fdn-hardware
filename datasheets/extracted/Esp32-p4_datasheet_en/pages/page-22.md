#### 2.3.2 LP IO MUX Functions 

When the chip is in Deep-sleep mode, the IO MUX described in Section 2.3.1 _IO MUX Functions_ will not work. That is where the LP IO MUX comes in. It allows multiple input/output signals to be a single input/output pin in Deep-sleep mode, as the pin is connected to the LP system and powered by VDD_LP or VDD_BAT. 

LP IO pins can be assigned to LP IO MUX functions. They can 

- Either work as LP GPIOs (LP_GPIO0, LP_GPIO1, etc.), connected to the LP CPU 

- Or connect to LP peripheral signals (LP_UART_TXD_PAD, LP_UART_RXD_PAD) - see Table 2-4 _LP IO MUX Functions_ 

|___, _<br>_MUX Functions_<br>Table 2-4. LP Peripheral Signals Routed via L|__ <br>P IO MUX|Y<br>|
|---|---|---|
|Pin Function<br>Signal<br>Descrip|tion||
|LP_UART_TXD_PAD<br>Transmit data<br>|||
|LP UAR<br>LPUARTRXDPAD<br>Receive data|interface||
|___<br> <br>Table2-5_LP IO MUX Functions_shows the LP functions of LP IO pins.<br>Table 2-5. LP IO MUX Functions<br><br><br>|A<br>||
|Pin<br>LP<br>LP IO MUX Fu<br>|ction||
|No.<br>IO Name <sup>1, 2</sup><br>F0<br>Type|F1|Type|
|1<br>LP_GPIO1<br>LP_GPIO1<br>I/O/T|LP_GPIO1|I/O/T|
|2<br>LP_GPIO2<br>LP_GPIO2<br>I/O/T|LP_GPIO2|I/O/T|
|3<br>LP_GPIO3<br>LP_GPIO3<br>I/O/T|LP_GPIO3|I/O/T|
|4<br>LP_GPIO4<br>LP_GPIO4<br>I/O/T|LP_GPIO4|I/O/T|
|5<br>LP_GPIO5<br>LP_GPIO5<br>I/O/T|LP_GPIO5|I/O/T|
|6<br>LP_GPIO6<br>LP_GPIO6<br>I/O/T|LP_GPIO6|I/O/T|
|7<br>LP_GPIO7<br>LP_GPIO7<br>I/O/T|LP_GPIO7|I/O/T|
|8<br>LP_GPIO8<br>LP_GPIO8<br>I/O/T|LP_GPIO8|I/O/T|
|10<br>LP_GPIO9<br>LP_GPIO9<br>I/O/T|LP_GPIO9|I/O/T|
|11<br>LP_GPIO10<br>LP_GPIO10<br>I/O/T|LP_GPIO10|I/O/T|
|12<br>LP_GPIO11<br>LP_GPIO11<br>I/O/T|LP_GPIO11|I/O/T|
|13<br>LP_GPIO12<br>LP_GPIO12<br>I/O/T|LP_GPIO12|I/O/T|
|14<br>LP_GPIO13<br>LP_GPIO13<br>I/O/T|LP_GPIO13|I/O/T|
|15<br>LP_UART_TXD_PAD<br>LP_UART_TXD_PAD<br>O|LP_GPIO14|I/O/T|
|16<br>LP_UART_RXD_PAD<br>LP_UART_RXD_PAD<br>I1|LP_GPIO15|I/O/T|
|104<br>LPGPIO0<br>LPGPIO0<br>I/O/T|LPGPIO0|I/O/T|
|_<br>_<br><br>1This column lists the LP GPIO names, since LP functions are c<br>registers that use LP GPIO numbering.|_<br>onfgured with|LP GPIO|

