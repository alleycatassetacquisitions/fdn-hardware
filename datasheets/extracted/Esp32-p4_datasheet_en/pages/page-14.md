### 2.2 Pin Overview 

The ESP32-P4 chip integrates multiple peripherals that require communication with the outside world. To keep the chip package size reasonably small, the number of available pins has to be limited. So the only way to route all the incoming and outgoing signals is through pin multiplexing. Pin muxing is controlled via software programmable registers (see _<u>ESP32-P4 Technical Reference Manual</u>_ > Chapter _GPIO Matrix and IO MUX_ ). In addition, ESP32-P4 has a number of pins that are dedicated to certain peripherals, such as MIPI DSI and CSI, and cannot be used for general-purpose IO. 

|All in<br>_•_ <br>_•_ <br>_•_ <br>_•_ <br>Table <br>each<br>|all, the ESP32-P<br> IO pinswith the<br>– EachIO pin<br>– SomeIO pi<br>– SomeIO pi<br>_Predefned func_<br>on-chip compo<br>predefned set t<br> Dedicated inter<br>see Table2-9_D_<br> Analog pinstha<br> Power pinsthat<br>2-1_Pin Overvie_<br>pin type below,<br>|4 chip has th<br>following pr<br>has predef<br>ns have pred<br>ns have pred<br>_tions_means<br>nents. Durin<br>o connect to<br>face pinsca<br>_edicated Inte_<br>t have exclus<br>supply pow<br>_w_gives an ov<br>orAppendix<br>|LIMINAR<br>e following types of pins:<br>edefned sets of functions to choose from:<br>nedIO MUX functions– see Table2-3_IO MUX Function_<br>efnedLP IO MUX functions– see Table2-5_LP IO MUX_<br>efnedanalog functions– see Table2-7_Analog Functio_<br>that each IO pin has a set of direct connections to certa<br>g run-time, the user can confgure which component sig<br>a certain pin at a certain time via memory mapped regis<br>n only be used by certain peripherals, such as fash, MIPI<br>_rface Pins_<br>ively-dedicatedanalog functions– see Table2-10_Analo_<br>er to the chip components and non-power pins – see Ta<br>erview of all the pins. For more information, see the res<br>A – ESP32-P4 Consolidated Pin Overview.<br>Table 2-1. Pin Overview<br> <br> <sup>4</sup><br>|Y<br>_s_<br>_Functions_<br>_ns_<br>in signals fr<br>nal from a<br>ters.<br>DSI, and MI<br>_g Pins_<br>ble2-11_Pow_<br>pective sect<br>|om<br>PI CSI –<br>_er Pins_<br>ions for<br> <sup>1</sup>|
|---|---|---|---|---|---|
|Pin|Pin|Pin|Pin Providing<br>Pin Settings <br>Pin|Function Set|s|
|No.|Name|Type|Power <sup>2, 3</sup><br>At Reset<br>After Reset<br>IO MUX|LP IO MUX|Analog|
|1|GPIO1|IO|VDD_LP / VDD_BAT<br>–<br>–<br>IO MUX<br>|LP IO MUX|Analog|
|2|GPIO2|IO|VDD_LP / VDD_BAT<br>–<br>IE, WPU<sup>5</sup><br>IO MUX|LP IO MUX|Analog|
|3|GPIO3|IO|VDD_LP / VDD_BAT<br>–<br>IE<br>IO MUX|LP IO MUX|Analog|
|4|GPIO4|IO|VDD_LP<br>–<br>IE<br>IO MUX|LP IO MUX|Analog|
|5|GPIO5|IO|VDD_LP<br>–<br>–<br>IO MUX|LP IO MUX|Analog|
|6|GPIO6|IO|VDD_LP<br>–<br>–<br>IO MUX|LP IO MUX|Analog|
|7|GPIO7|IO|VDD_LP<br>–<br>–<br>IO MUX|LP IO MUX|Analog|
|8|GPIO8|IO|VDD_LP<br>–<br>–<br>IO MUX|LP IO MUX|Analog|
|9|VDD_LP|Power|–<br>–<br>–<br>–|–|–|
|10|GPIO9|IO|VDD_LP<br>–<br>–<br>IO MUX|LP IO MUX|Analog|
|11|GPIO10|IO|VDD_LP<br>–<br>–<br>IO MUX|LP IO MUX|Analog|
|12|GPIO11|IO|VDD_LP<br>–<br>–<br>IO MUX|LP IO MUX|Analog|
|13|GPIO12|IO|VDD_LP<br>–<br>–<br>IO MUX|LP IO MUX|Analog|
|14|GPIO13|IO|VDD_LP<br>–<br>–<br>IO MUX|LP IO MUX|Analog|
|15|GPIO14|IO|VDD_LP<br>–<br>–<br>IO MUX|LP IO MUX|Analog|

Cont’d on next page 

