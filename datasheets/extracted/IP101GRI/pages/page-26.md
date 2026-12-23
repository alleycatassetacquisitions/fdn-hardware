
![](../images/IP101GRI.pdf-0026-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

##### **MII page16 register16** 

|**page **|**MII**|**ROM**|**R/W**|**Description**|**Default**|
|---|---|---|---|---|---|
||16[8]||R/W|FEF_DISABLE<br>To enable or disable the functionality of Far-End Fault<br>Mode<br>Enable<br>Disable<br>100Base-TX<br>1<br>0|0|
||16[7]||R/W|NWAY_PSAVE_DIS<br>Set high to disable thepower savingduringauto-negotiation|0|
||16[6]||RO|Reserved|0|
||16[5]||R/W|BYPASS_DSP_RESET<br>Set high to bypass the reset DSP mechanism in PCS sub-layer|0|
|1|6[4:3]||RO|Reserved|2’b00|
||16[2]||R/W|REPEATER_MODE<br>Set high toput IP101G into repeater mode|0|
||16[1]||R/W|Reserved|1|
||16[0]||R/W|ANALOG_OFF<br>Set high topower down analogtransceiver|0|

The other Registers are reserved registers. User is inhibited to access to these registers. It may introduce abnormal function to write these registers. 

##### **MII page16 register17** 

|**page **<br>**MII**|**ROM**|**R/W**|**Description**|**Default**|
|---|---|---|---|---|
|**Interrupt Status**|**Registe**|**r**|||
|17[15]<br>16||R/W|INTR pin used<br>Interrupt pin used.<br>Set high to enable INTR or INTR_32 as an interrupt pin. Pin<br>INTR or INTR_32 will be high impedance if this bit is set low.|0|
|17[14:12]||RO|Reserved|3’b000|
|17[11]||R/W|All Mask<br>When this bit is set high, flags to be raised on bit 6, 2, 1 and 0<br>will not cause an interrupt.|1|
|17[10]||R/W|Speed Mask<br>When this bit is set high, changes in speed mode will not cause<br>an interrupt.|1|
|17[9]||R/W|Duplex Mask<br>When this bit is set high, changes in duplex mode will not<br>cause an interrupt.|1|
|17[8]||R/W|Link Mask<br>When this bit is set high, changes in link status will not cause<br>an interrupt.|1|
|17[7:4]||RO|Reserved|0x0|
|17[3]||RO<br>(SC)|INTR Status<br>Flagto indicate interrupt status|0|
|17[2]||RO<br>(SC)|Speed Change<br>Flagto indicate speed change interrupt|0|

