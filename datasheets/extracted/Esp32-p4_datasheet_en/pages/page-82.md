Table 5-7 – cont’d from previous page 

|<br>Frequency<br><br>Typ<sup>1</sup><br>Typ<sup>2</sup>|
|---|
|Work mode<br>(MHz)<br>Description<br>(mA)<br>(mA)|
|Single core running CoreMark instructions, the<br>other core in idle state<br>51<br>72|
|Dual core running32-bit data access instructions<br>65<br>87|
|WAITI (Dual core in idle state)<br>28<br>44|
|90<br>Dual-core while(1) loop operation<br>40<br>83|
|Single core running CoreMark instructions, the<br>other core in idle state<br>37<br>51|
|Dual core running32-bit data access instructions<br>45<br>61|
|WAITI (Dual core in idle state)<br>26<br>35|
|40<br>Dual-core while(1) loop operation<br>31<br>39|
|Single core running CoreMark instructions, the<br>other core in idle state<br>30<br>38|
|Dual core running32-bit data access instructions<br>33<br>41|
|A<br>1Current consumption when all peripheral clocks aredisabled.<br>2Current consumption when all peripheral clocks areenabled. In practice, the current consumption<br>might be different depending on which peripherals are enabled.|
|I<br>3In Active mode, the current consumption might be higher when accessing fash/PSRAM.<br>Table 5-8. Current Consumption in Low-Power Modes|
|Typ|
|Mode<br>Description<br><br>(mA)<sup>1</sup>|
|All GPIOs are high-impedance, and all power supplies are enabled<br>3.5|
|Light-sleep<sup>2</sup><br>All GPIOs are high-impedance, most of peripherals are disabled,<br>and chip is connected through USB<br>0.25|
|All peripherals are disabled, and data is stored in HP memory<br>0.2|
|Deep-sleep<br>LP timer and LP memory are powered on<br>0.025|
|PR<br>Power off<br>CHIP_PU is set to low level, the chip is powered off<br>0.002<br>1The power consumption data was measured with USB 2.0 not working.<br>2The current in Light-sleep mode refers to the current measured when the PSRAM is not<br>powered. In Light-sleep mode, if the PSRAM is powered on, the chip’s internal current<br>increases by about 0.2 mA, in addition to the current required for the PSRAM’s operating<br>mode.|

