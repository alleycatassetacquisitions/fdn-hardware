
![](../images/IP101GRI.pdf-0038-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

##### **MII page17 register17** 


The other Registers are reserved registers. User is inhibited to access to these registers. It may introduce abnormal function to write these registers. 

- Example 1, Read page3 register16 (Read Data from page3 register16 of PHY address 0): 1. Write 0.20 = 0x0003 //page3 2. Read 0.16 //Read Data from page3 register16 3. Write 0.20 = 0x0000 //restore to page0 

- Example 2, Write page3 register16 = 0x3400 (Write Data 0x3400 to page3 register16 of PHY address 0): 1. Write 0.20 = 0x0003 //page3 

   2. Write 0.16 = 0x3400 //Write Data 0x3400 to page3 register16 

   3. Write 0.20 = 0x0000 //restore to page0 

#### **4.8 UTP PHY Specific Control Register** 

##### **MII page1 register22**

## Structured tables

- [MII page17 register17](../tables/page-38-mii-page17-register17.yaml)
- [MII page1 register22](../tables/page-38-mii-page1-register22.yaml)
- [MII page1 register23](../tables/page-38-mii-page1-register23.yaml)
