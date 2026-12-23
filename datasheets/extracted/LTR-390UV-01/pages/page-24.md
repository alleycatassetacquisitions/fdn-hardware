
![](../images/LTR-390UV-01.pdf-0024-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

|**Field**|**Address**|**Bits**|**Default**|**Description**|
|---|---|---|---|---|
|UVS/ALS Upper<br>Threshold,Low|0x21|7:0|11111111|CS/ALS upper interrupt threshold, Low byte|
|UVS/ALS Upper<br>Threshold,Mid|0x22|7:0|11111111|CS/ALS upper interrupt threshold, Mid byte|
|UVS/ALS Upper|023|7:4|0000|Reserved|
|Threshold, Higher|x|3:0|1111|UVS/ALS upper interrupt threshold, Higher byte|
|UVS/ALS Lower<br>Threshold,Low|0x24|7:0|00000000|UVS/ALS lower interrupt threshold, Low byte|
|UVS/ALS Lower<br>Threshold,Mid|0x25|7:0|00000000|UVS/ALS lower interrupt threshold, Mid byte|
|UVS/ALS Lower||7:4|0000|Reserved|
|Threshold, Higher|0x26|3:0|0000|UVS/ALS lower interrupt threshold, Higher byte|

### **6.13 UVS_ALS_THRES_VAR Register (Address: 0x27) (Read/Write)** 

This register UVS_ALS_THERS_VAR sets the variance threshold of light sensor. 

|**0x27**<br>**INTER**<br> <br> <br>|**RUPT_PERSIST (default = 0x00)**<br> <br> <br> <br> <br>|
|---|---|
|**Bit 7**<br>**Bit 6**<br>**Bit 5**|**Bit 4**<br>**Bit 3**<br>**Bit 2**<br>**Bit 1**<br>**Bit 0**|
|**Reserved**|**UVS/ALS Variance Threshold**|
|**Field**<br>**Bits**<br>**Default**|**Description**|
|Reserved<br>7:3<br>00000<br>--||
|000|New DATA_x varies by 8 counts compared to previous result.|
|001|New DATA_x varies by 16 counts compared to previous result.|
|010|New DATA_x varies by 32 counts compared to previous result.|
|UVS/ALS<br>Vi<br>20<br>000<br>011|New DATA_x varies by 64 counts compared to previous result.|
|arance<br>Threshold<br>:<br> <br>100|New DATA_x varies by 128 counts compared to previous result.|
|101|New DATA_x varies by 256 counts compared to previous result.|
|110|New DATA_x varies by 512 counts compared to previous result.|
|111|New DATA_x varies by 1024 counts compared to previous result.|

