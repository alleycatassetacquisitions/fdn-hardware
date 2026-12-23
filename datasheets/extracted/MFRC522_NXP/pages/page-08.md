## **8. Functional description** 

The MFRC522 transmission module supports the Read/Write mode for ISO/IEC 14443 A/MIFARE using various transfer speeds and modulation protocols. 

![](../images/MFRC522_NXP.pdf-0008-05.png)

<!-- Start of picture text -->
BATTERY<br>MFRC522 ISO/IEC 14443 A CARD<br>MICROCONTROLLER<br>contactless card<br>reader/writer 001aak583<br>Fig 4. MFRC522 Read/Write mode<br><!-- End of picture text -->

The physical level communication is shown in Figure 5. 

![](../images/MFRC522_NXP.pdf-0008-07.png)

<!-- Start of picture text -->
(1)<br>ISO/IEC 14443 A<br>READER ISO/IEC 14443 A CARD<br>MFRC522 (2)<br>001aak584<br><!-- End of picture text -->

- (1) Reader to card 100 % ASK, Miller encoded, transfer speed 106 kBd to 848 kBd. 

- (2) Card to reader subcarrier load modulation, Manchester encoded or BPSK, transfer speed 106 kBd to 848 kBd. 

**Fig 5. ISO/IEC 14443 A/MIFARE Read/Write mode communication diagram** 

The physical parameters are described in <u>Table 4.</u> 

**Table 4. Communication overview for ISO/IEC 14443 A/MIFARE reader/writer** 


The MFRC522’s contactless UART and dedicated external host must manage the complete ISO/IEC 14443 A/MIFARE protocol. Figure 6 shows the data coding and framing according to ISO/IEC 14443 A/MIFARE.

## Structured tables

- [The physical parameters are described in Table 4. Table 4.Communication overview for ISO/IEC 14443 A/MIFARE reader/writer](../tables/page-08-the-physical-parameters-are-described-in-table-4-table-4-communication-overview.yaml)
