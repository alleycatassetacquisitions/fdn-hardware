
![](../images/LTR-390UV-01.pdf-0017-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

### **6.6 ALS_DATA Registers (Address: 0x0D/ 0x0E/0x0F) (Read Only)** 

The Ambient Light Sensor Channel digital output data are expressed as a 13 to 20 bit unsigned integer data. When I<sup>2</sup> C read operation is active and points to any of the register address between 0x07 and 0x18, all 3 registers will be locked until the I<sup>2</sup> C read operation has been completed or the specified address range is left. This is to ensure that the data in the registers is from the same measurement even if an additional measurement cycle ends during the read operation. New measurement data is stored into temporary registers and the actual ALS_DATA registers will be updated as soon as there is no on-going I<sup>2</sup> C read operation to the address range 0x07 to 0x18. 

|updated as soon as there is no on-g<br>**0x0D**<br> <br>|oing I<sup>2</sup>C read operation to the address ran<br>**ALS_DATA_0 (default = 0x0**<br> <br> <br>|ge 0x07 to 0x18<br>**0)**<br>|.<br>||
|---|---|---|---|---|
|**Bit 7**<br>**Bit 6**|**Bit 5**<br>**Bit 4**<br>**Bit 3**|**Bit 2**|**Bit 1**|**Bit 0**|
|**0x0E**<br> <br>|**_ALS_DATA_0, Low_**<br>**ALS_DATA_1 (default = 0x00**<br> <br> <br>|**)**<br>|||
|**Bit 7**<br>**Bit 6**|**Bit 5**<br>**Bit 4**<br>**Bit 3**|**Bit 2**|**Bit 1**|**Bit 0**|
|**0x0F**<br> <br>|**_ALS_DATA_1, Middle_**<br>**ALS_DATA_2 (default = 0x0**<br> <br> <br>|**0)**<br>|||
|**Bit 7**<br>**Bit 6**|**Bit 5**<br>**Bit 4**<br>**Bit 3**|**Bit 2**|**Bit 1**|**Bit 0**|
|<br> <br>**_Re_**|<br> <br>**_served_**|<br>**_ALS_DATA_**|<br>**__2, High_**||
|**Field**<br>**Address**|**Bits**<br>**Default**|**Descrip**|**tion**||
|ALS_Data_0,<br>Low<br>0x0D|7:0<br>00000000<br>ALS Data lowe|r byte data|||
|ALS_Data_1,<br>Middle<br>0x0E|7:0<br>00000000<br>ALS Data Midd|le byte data|||
|ALS_Data_2,<br> <br>0x0F|7:4<br>0000<br>Reserved||||
|High<br>|3:0<br>0000<br>ALS Data High|er byte data|||

