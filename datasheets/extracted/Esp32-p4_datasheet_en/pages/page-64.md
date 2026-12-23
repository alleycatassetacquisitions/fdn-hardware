#### 4.2.2.5 I3C Controller 

ESP32-P4 includes one I3C master interface. 

##### Feature List 

The I3C master interface supports the following features: 

- Compliant with I3C protocol 

- Compatible with I2C mode (FM, FM+) 

- Compatible with I2C mode (FM, FM+) 

- _•_ SDR mode _•_ Dynamic address allocation _•_ In-Band interrupts _•_ DMA transfer 

- Pin Assignment For I3C master interface, the pins for clock and data signals are multiplexed with GPIO32–GPIO33 via the GPIO–GPIO33 via the GPIOGPIO33 via the GPIO Other signals can be routed to any GPIOs via the GPIO matrix. 

- 4.2.2.6 I2S Controller (I2S) ESP32-P4 has three built-in I2S interfaces, which provide flexible communication interfaces for streaming digital data in multimedia applications, especially digital audio applications. Feature List _•_ Master mode and slave mode _•_ Full-duplex and half-duplex communications _•_ Separate TX and RX units that can work independently or simultaneously _•_ A variety of audio standards supported: – TDM Philips standard 

- – TDM MSB alignment standard 

- – TDM PCM standard – PDM standard 

- _•_ Various TX/RX modes supported: 

##### Pin Assignment 

#### 4.2.2.6 I2S Controller (I2S) 

##### Feature List 

– TDM TX mode, up to 16 channels supported 

- TDM RX mode, up to 16 channels supported 

- PDM TX mode 

   - Raw PDM data transmission 

   - PCM-to-PDM data format conversion (for I2S0 only), up to two channels supported 

