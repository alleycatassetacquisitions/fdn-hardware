
![](../images/LTR-390UV-01.pdf-0021-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

#### **6.10 INT_CFG Register (Address: 0x19) (Read/Write)** 

This register controls the operation of the interrupt pin and functions. The ALS/UVS interrupt is enabled by LS_INT_EN=1 (Bit 2). It can function as either threshold triggered (LS_VAR_MODE=0) or variance trigged (LS_VAR_MODE=1). The ALS/UVS interrupt source generator either uses the ALS_DATA or the UVS_DATA registers as input. The ALS/UVS interrupt source is selected by the LS_INT_SEL bits in the INT_CFG register 



![](../images/LTR-390UV-01.pdf-0021-06.png)

## Structured tables

- [Table 1](../tables/page-21-table-1.yaml)
- [Table 2](../tables/page-21-table-2.yaml)
