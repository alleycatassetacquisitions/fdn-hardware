
![](../images/LTR-390UV-01.pdf-0022-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

#### **6.11 INT_PST Register (Address: 0x1A) (Read/Write)** 

This register INT_PST (Interrupt Persist) sets the ALS/UV persist level. Persist is the N number of times the measurement data is outside the range defined by the upper and lower threshold limits before asserting the interrupt. 

|**0x1A**<br>||**INT Persist (default = 0x00)**<br> <br> <br> <br>|<br>|<br>|
|---|---|---|---|---|
|**Bi**|**t 7**|**Bit 6**<br>**Bit 5**<br>**Bit 4**<br>**Bit 3**|**Bit 2**|**Bit 1**<br>**Bit 0**|
|||**_ALS/UV_ Persist_**|**_Reser_**|**_ved_**|
|**Field**|**Bits**|**Default**<br>**Desc**|**ription**||
|||0000<br>Every ALS/UV<br>an interrupt (def|value out of th<br>ault)|reshold range asserts|
|ALS/UV<br>Persist|7:4|0000<br>0001<br>2 consecutive A<br>assert an interru|LS/UV values<br>pt|out of threshold range|
|||…<br>…|||
|||1111<br>16 consecutive<br>range assert an|ALS/UV val<br>interrupt|ues out of threshold|
|Reserved|3:0|0000<br>…|||

![](../images/LTR-390UV-01.pdf-0022-05.png)

