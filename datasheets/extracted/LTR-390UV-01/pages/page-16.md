
![](../images/LTR-390UV-01.pdf-0016-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

#### **6.5 MAIN_STATUS Register (Address: 0x07) (Read Only)** 

This register stores the information about the ALS/UVS interrupts and data status. The interrupt status in Bit 4 determines if the ALS/UVS interrupt criteria are met in Normal Interrupt Mode. It triggers when the UVS/ALS data is above the upper or below the lower threshold for a specified number of consecutive measurements in respective interrupt persist settings. 

|**0x07**||**MA**|**IN_STATUS**|**(default = 0x2**|**0)**|||
|---|---|---|---|---|---|---|---|
||**Bit 7**<br>**Bit 6**|**Bit 5**|**Bit 4**|**Bit 3**|**Bit 2**|**Bit 1**|**Bit 0**|
||**_Reserved_**|**_Power-On_**<br>**_status_**|**_ALS/UVS_**<br>**_Interrupt_**<br>**_status_**|**_ALS/UVS_**<br>**_data_**<br>**_status_**||**_Reserved_**||

|**Field**|**Bits**|**Default**|**Descripti**|**on**|
|---|---|---|---|---|
|Reserved|7:6|00|--||
|Power-On<br>Stt|5|1|1|Power on event and all interrupt threshold settings in the<br>registers have been reset to power on default states and<br>should be examinedif necessary.|
|aus|||0|This flag is cleared after the register is read.|
|ALS/UVS<br>|||0|Interrupt is NOT triggered (default)|
|Interrupt<br>Status|4|0|1|Interrupt is triggered and will be cleared after read|
||||0|UVS/ALS data is old data (Data has been read)|
|UVS/ALS<br>Data Status|3|0|1|UVS/ALS data is new data (Data has not been read and will<br>be cleared after read)|
|Reserved|2:0|000|---||

