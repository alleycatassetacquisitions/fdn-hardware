
![](../images/IP101GRI.pdf-0024-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

Register 6 defines more auto-negotiation registers to meet the requirement. 

|**Bit**|**Name**|**Description/Usage**|**Default value**<br>**(h):**<br>**0004 **|
|---|---|---|---|
|**Regist**|**er 6 : Auto-Negot**|**iation Expansion Register **||
|15:5|Reserved|This bit is always set to 0.|0,RO|
|4|MLF|This status indicates if a multiple link fault has occurred.<br>1 = fault occurred<br>0= nofaultoccurred|0, RO|
|3|LP_NP_ABLE|This status indicates if the link partner supports Next Page<br>negotiation.<br>1 = supported<br>0= notsupported|0, RO|
|2|NP_ABLE|This bit indicates if the device is able to send additional Next<br>Pages.|1, RO|
|1|PAGE_RX|This bit will be set if a new link code word page has been<br>received. It is cleared automatically after the auto-negotiation<br>link partner’s ability register (register 5) is read by the<br>management.|0, RO|
|0|LP_NW_ABLE|1 = linkpartner supports auto-negotiation.|0,RO|

Register 7 defines more auto-negotiation registers to meet the requirement. 

|**Bit**|**Name**|**Description/Usage**|**Default value**<br>**(h):**<br>**2001 **|
|---|---|---|---|
|**Regist**|**er 7 : Auto-Negotiati**|**on Next Page Transmit Register **||
|15|Next Page|Next Page<br>TransmitCodeWordBit 15|0, RW|
|14|Reserved|Reserved<br>TransmitCodeWordBit 14|0, RW|
|13|Message Page|Message Page<br>TransmitCodeWordBit 13|1, RW|
|12|Acknowledge 2|Acknowledge 2<br>TransmitCodeWordBit 12|0, RW|
|11|Toggle|Toggle<br>TransmitCodeWordBit 11|0, RW|
|[10:0]|Message/Unformatt<br>ed Field|Message/Unformatted Field<br>Transmit Code Word Bit 10:0|1, RW|

