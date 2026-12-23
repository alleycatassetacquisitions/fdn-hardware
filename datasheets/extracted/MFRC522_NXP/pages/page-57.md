#### **9.3.3 Page 2: Configuration** 

##### **9.3.3.1 Reserved register 20h** 

Functionality is reserved for future use. 

|**Table 85.**|**Reserved**|**register (**|**address 20**|**h); reset value: 00h bit allocation**||
|---|---|---|---|---|---|
|**Bit**|**7**|**6**|**5**|**4**<br>**3**<br>**2**<br>**1**|**0**|
|Symbol||||-||
|Access||||reserved||
|**Table 86.**|**Reserved**|**register b**|**it descript**|**ions**||
|**Bit**|**Symbol**|**Desc**|**ription**|||
|7 to 0|reserved|reser|ved for futu|re use||

##### **9.3.3.2 CRCResultReg registers** 

Shows the MSB and LSB values of the CRC calculation. 

**Remark:** The CRC is split into two 8-bit registers. 

|**Table 87.**<br>|**CRCResultReg (**<br>|**higher bits) register (address 21h);**<br>|**reset value: FFh bit allocation**<br><br>|
|---|---|---|---|
|**Bit**|**7**<br>**6**|**5**<br>**4**<br>**3**|**2**<br>**1**<br>**0**|
|Symbol||CRCResultMSB[7:0]||
|Access||R||
|**Table 88.**|**CRCResultReg r**|**egister higher bit descriptions**||
|**Bit**|**Symbol**|**Description**||
|7 to 0|CRCResultMSB<br>[7:0]|shows the value of the CRCResultR<br>byte<br>only valid if Status1Reg register’s CR|eg register’s most significant<br>CReady bit is set to logic 1|
|**Table 89.**|**CRCResultReg (**|**lower bits) register (address 22h); r**|**eset value: FFh bit allocation**|
|**Bit**|**7**<br>**6**|**5**<br>**4**<br>**3**|**2**<br>**1**<br>**0**|
|Symbol||CRCResultLSB[7:0]||
|Access||R||
|**Table 90.**|**CRCResultReg r**|**egister lower bit descriptions**||
|**Bit**|**Symbol**|**Description**||
|7 to 0|CRCResultLSB<br>[7:0]|shows the value of the least significa<br>register<br>only valid if Status1Reg register’s CR|nt byte of the CRCResultReg<br>CReady bit is set to logic 1|

