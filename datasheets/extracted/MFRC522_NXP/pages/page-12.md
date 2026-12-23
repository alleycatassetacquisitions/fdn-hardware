##### **8.1.3.2 Selectable UART transfer speeds** 

The internal UART interface is compatible with an RS232 serial interface. 

The default transfer speed is 9.6 kBd. To change the transfer speed, the host controller must write a value for the new transfer speed to the SerialSpeedReg register. Bits BR_T0[2:0] and BR_T1[4:0] define the factors for setting the transfer speed in the SerialSpeedReg register. 

The BR_T0[2:0] and BR_T1[4:0] settings are described in Table 9. Examples of different transfer speeds and the relevant register settings are given in <u>Table 10.</u> 

**Table 9. BR_T0 and BR_T1 settings** 


###### **Table 10. Selectable UART transfer speeds** 


[1] The resulting transfer speed error is less than 1.5 % for all described transfer speeds. 

The selectable transfer speeds shown in Table 10 are calculated according to the following equations: 

If BR_T0[2:0] = 0: 

![](../images/MFRC522_NXP.pdf-0012-14.png)

![](../images/MFRC522_NXP.pdf-0012-15.png)

If BR_T0[2:0] > 0: 

![](../images/MFRC522_NXP.pdf-0012-17.png)

![](../images/MFRC522_NXP.pdf-0012-18.png)

**Remark:** Transfer speeds above 1228.8 kBd are not supported. 

All information provided in this document is subject to legal disclaimers. 

> © NXP Semiconductors N.V. 2016. All rights reserved.

## Structured tables

- [transfer speeds and the relevant register settings are given in Table 10. Table 9.BR_T0 and BR_T1 settings](../tables/page-12-transfer-speeds-and-the-relevant-register-settings-are-given-in-table-10-table-9.yaml)
- [Table 10. Selectable UART transfer speeds](../tables/page-12-table-10-selectable-uart-transfer-speeds.yaml)
