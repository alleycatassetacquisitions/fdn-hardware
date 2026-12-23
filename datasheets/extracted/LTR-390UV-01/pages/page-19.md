
![](../images/LTR-390UV-01.pdf-0019-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

#### **6.8 UVS_COMP_DATA Registers (Address: 0x13 / 0x14 / 0x15) (Read Only)** 

The UVS Compensation Channel digital output data are expressed as a 13 to 20 bit unsigned integer data. When I<sup>2</sup> C read operation is active and points to any of the register address between 0x07 and 0x18, all 3 registers will be locked until the I<sup>2</sup> C read operation has been completed or the specified address range is left. This is to ensure that the data in the registers is from the same measurement even if an additional measurement cycle ends during the read operation. New measurement data is stored into temporary registers and the UVS Compensation Data registers UVS_COMP_DATA will be updated as soon as there is no on-going I<sup>2</sup> C read operation to the address range 0x07 to 0x18. 

|range 0x0<br>**0x13**|to 0x18.<br>|**UVS_C**<br> <br>|**OMP_DATA**<br>|**_0 (default = 0x00)**<br> <br> <br> <br>|
|---|---|---|---|---|
||**Bit 7**|**Bit 6**<br>**Bit 5**|**Bit 4**|**Bit 3**<br>**Bit 2**<br>**Bit 1**<br>**Bit 0**|
|**0x14**||**_UVS_**<br>**UVS_C**<br> <br>|**_Comp Data_**<br>**OMP_DATA**<br>|**_, Low Byte Data_**<br>**_1 (default = 0x00)**<br> <br> <br> <br>|
||**Bit 7**|**Bit 6**<br>**Bit 5**|**Bit 4**|**Bit 3**<br>**Bit 2**<br>**Bit 1**<br>**Bit 0**|
|**0x15**||**_UVS C_**<br>**UVS_C**<br> <br>|**_omp Data ,_**<br>**OMP_DATA**<br>|**_Middle Byte Data_**<br>**_2 (default = 0x00)**<br> <br> <br> <br>|
||**Bit 7**|**Bit 6**<br>**Bit 5**|**Bit 4**|**Bit 3**<br>**Bit 2**<br>**Bit 1**<br>**Bit 0**|
|||**_Reserved_**||**_UVS Comp Data , Higher Byte Data_**|
|**F**|**ield**|**Address**<br>**Bits**|**Def**|**ault**<br>**Description**|
|UVS_CO|MP_Data_0|0x13<br>7:0|0000|0000<br>UVS Comp Data lower byte data|
|UVS_CO|MP_Data_1|0x14<br>7:0|0000|0000<br>UVS Comp Data Middle byte data|
|||<br>7:4|00|00<br>Reserved|
|UVS_CO|P_Data_2|0x15<br>3:0|00|00<br>UVS Comp Data Higher byte data|

