|ESP32-P4 requires off-package fash to store application frm<br>fash, which can be connected through SPI, Dual SPI, and Q<br>ESP32-P4 includes sixteen-line PSRAM with the operation vo<br>pinned out.<br>Table2-14lists the pin mapping between the chip and fash f<br>For more information on SPI controllers, see also Section4.2<br>Table 2-14. Pin Mapping Between Ch<br> <br> <br>|Y<br>ware and data. ESP32-P4 supports up to 64 MB<br>uad SPI/QPI.<br>ltage of 1.8 V. Please note that PSRAM is not<br>or all SPI modes.<br>.2.2_SPI Controller (SPI)_.<br>ip and off-package Flash<br> <br>|
|---|---|
|Pin No.<br>Pin Name<br>Single SPI|Dual SPI<br>Quad SPI/QPI|
|27<br>FLASH_CS<br>CS#|CS#<br>CS#|
|28<br>FLASH_Q<br>DO|DO<br>DO|
|29<br>FLASH_WP<br>WP#|WP#<br>WP#|
|31<br>FLASH_HOLD<br>HOLD#|HOLD#<br>HOLD#|
|32<br>FLSH_CK<br>CLK|CLK<br>CLK|
|33<br>FLSHA_D<br>DI|DI<br>DI|
|PRELIM<br>Espressif Systems<br>32<br>Submit Documentation|IN<br>Feedback<br>ESP32-P4 Series Datasheet v0.|

