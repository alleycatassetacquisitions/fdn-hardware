
![](../images/LTR-390UV-01.pdf-0020-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

#### **6.9 COMP_DATA Registers (Address: 0x16 / 0x17 / 0x18) (Read Only)** 

The ALS Compensation Channel digital output data are expressed as a 13 to 20 bit unsigned integer data. When I<sup>2</sup> C read operation is active and points to any of the register address between 0x07 and 0x18, all 3 registers will be locked until the I<sup>2</sup> C read operation has been completed or the specified address range is left. This is to ensure that the data in the registers is from the same measurement even if an additional measurement cycle ends during the read operation. New measurement data is stored into temporary registers and the UVS Compensation Data registers COMP_DATA will be updated as soon as there is no on-going I<sup>2</sup> C read operation to the address range 0x07 to 0x18.

## Structured tables

- [0x07 to 0x18.](../tables/page-20-0x07-to-0x18.yaml)
- [Table 2](../tables/page-20-table-2.yaml)
