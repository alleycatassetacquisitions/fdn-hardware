
![](../images/IP101GRI.pdf-0030-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

#### **4.3 MMD Control Register** 

##### **MII register 13** 


##### **MII register 14** 


- Example 1, Read 0.3.20 (Read Data from MMD register 3.20 of PHY address 0): 1. Write 0.13 = 0x0003 //MMD DEVAD 3 2. Write 0.14 = 0x0014 //MMD Address 20 3. Write 0.13 = 0x4003 //MMD Data command for MMD DEVAD 3 4. Read 0.14 //Read MMD Data from 0.3.20 

Example 2, Write 1.7.60 = 0x3210 (Write 0x3210 Data to MMD register 7.60 of PHY address 1): 1. Write 1.13 = 0x0007 //MMD DEVAD 7 

2. Write 1.14 = 0x003C //MMD Address 60 

3. Write 1.13 = 0x4007 //MMD Data command for MMD DEVAD 7 4. Write 1.14 = 0x3210 //Write MMD Data 0x3210 to 1.7.60 

![](../images/IP101GRI.pdf-0030-10.png)

<!-- Start of picture text -->
4.<br><!-- End of picture text -->

## Structured tables

- [MII register 13](../tables/page-30-mii-register-13.yaml)
- [MII register 14](../tables/page-30-mii-register-14.yaml)
