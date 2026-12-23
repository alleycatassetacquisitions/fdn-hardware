#### 4.2.2.1 UART Controller (UART) 

ESP32-P4 has six UART controllers, including five UARTs in the HP system and one low-power (LP) UART. 

Feature List 

|Table 4-1. UART and LP UART Feautre Comparison|
|---|
|UART Feature<br>LP UART Feature|
|Programmable baud rate up to 5 MBaud|
|260 x 8-bit RAM, shared by TX FIFOs<br>20 x 8-bit RAM, shared by the TX FIFO|
|and RX FIFOs of the UART controllers<br>and RX FIFO of LP UART|
|Full-duplex asynchronous communication|
|Data bits (5 to 8 bits)|
|Stop bits (1, 1.5, or 2 bits)|
|Parity bit|
|Special character AT_CMD detection|
|RS485 protocol<br>—|
|IrDA protocol<br>—|
|High-speed data communication using<br>GDMA<br>—|
|Receive timeout<br>UART as wakeup source<br>Software and hardware fow control|
|I<br>Three prescalable clock sources:<br>1. XTAL_CLK<br>2. RC_FAST_CLK<br>Three prescalable clock sources<br>1. RC_FAST_CLK<br>2. XTAL_DIV_CLK|
|PREL<br>3. PLL_F80M_CLK<br>3. PLL_F8M_CLK<br>in Assignment<br>or UART0–UART4 interfaces, the pins used can be chosen from any GPIOs via the GPIO Matrix. By default,<br>e pins connected to transmit and receive signals (UART0_TXD_PAD and UART0_RXD_PAD) of UART0 are<br>ultiplexed with GPIO37–GPIO38 and the eight-line interface of SPI2 controller via IO MUX.<br>or LP UART, the pins used can be chosen from any LP GPIOs via the LP GPIO Matrix. By default, the pins<br>onnected to transmit and receive signals (LP_UART_TXD_PAD and LP_UART_RXD_PAD) are multiplexed wit<br>P_GPIO14–LP_GPIO15 via LP IO MUX.|

- Pin Assignment 

For UART0–UART4 interfaces, the pins used can be chosen from any GPIOs via the GPIO Matrix. By default, the pins connected to transmit and receive signals (UART0_TXD_PAD and UART0_RXD_PAD) of UART0 are – multiplexed with GPIO37 GPIO38 and the eight-line interface of SPI2 controller via IO MUX. 

For LP UART, the pins used can be chosen from any LP GPIOs via the LP GPIO Matrix. By default, the pins connected to transmit and receive signals (LP_UART_TXD_PAD and LP_UART_RXD_PAD) are multiplexed with – LP_GPIO14 LP_GPIO15 via LP IO MUX. 

4.2.2.2 SPI Controller (SPI) 

The Serial Peripheral Interface (SPI) is a synchronous serial interface commonly used for communicating with external peripherals. The ESP32-P4 chip integrates four SPI controllers: 

- MSPI controller, including two sub-controllers 

   - FLASH MSPI controller 

