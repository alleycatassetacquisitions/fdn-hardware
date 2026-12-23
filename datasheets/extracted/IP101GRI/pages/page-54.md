
![](../images/IP101GRI.pdf-0054-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

Set low to RESET_N pin, for at least 10ms will reset all functions available in IP101G. The bit 15 of Register 0 will put PHY into its default status. 

#### **5.9 Serial Management Interface** 

IP101G supports one serial management interface (SMI). User can access IP101G’s MII registers through MDC and MDIO. Its format is shown in the following table. To access MII register in IP101G, MDC should be at least one more cycle than MDIO. That is, a complete command consists of 32 bits MDIO data and at least 33 MDC clocks. When the SMI is idle, MDIO is in high impedance. 

Table 10 SMI Format 

![](../images/IP101GRI.pdf-0054-05.png)

## Structured tables

- [Table 10SMI Format](../tables/page-54-table-10smi-format.yaml)
