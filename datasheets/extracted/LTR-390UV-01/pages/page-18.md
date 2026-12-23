
![](../images/LTR-390UV-01.pdf-0018-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

#### **6.7 UVS_DATA Registers (Address: 0x10/0x11/0x12) (Read Only)** 

The UV Sensor Channel digital output data are expressed as a 16 to 20 bit unsigned integer data. When I<sup>2</sup> C read operation is active and points to any of the register address between 0x07 and 0x18, all 3 registers will be locked until the I<sup>2</sup> C read operation has been completed or the specified address range is left. This is to ensure that the data in the registers is from the same measurement even if an additional measurement cycle ends during the read operation. New measurement data is stored into temporary registers and the UV Sensor registers will be updated as soon as there is no on-going I<sup>2</sup> C read operation to the address range 0x07 to 0x18.

## Structured tables

- [soon as there is no on-going I2C read operation to the address range 0x07 to 0x18.](../tables/page-18-soon-as-there-is-no-on-going-i2c-read-operation-to-the-address-range-0x07-to-0x1.yaml)
- [Table 2](../tables/page-18-table-2.yaml)
