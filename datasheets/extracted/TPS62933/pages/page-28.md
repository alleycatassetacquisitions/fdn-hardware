#### **10 Application and Implementation** 

###### **Note** 

Information in the following applications sections is not part of the TI component specification, and TI does not warrant its accuracy or completeness. TI’s customers are responsible for determining suitability of components for their purposes, as well as validating and testing their design implementation to confirm system functionality. 

##### **10.1 Application Information** 

The TPS62933 is a highly integrated, synchronous, step-down, DC-DC converter. This device is used to convert a higher DC input voltage to a lower DC output voltage, with a maximum output current of 3 A. 

##### **10.2 Typical Application** 

The application schematic of Figure 10-1 was developed to meet the requirements of the device. This circuit is available as the TPS62933EVM evaluation module. The design procedure is given in this section. 

**Figure 10-1. TPS62933 5-V Output, 3-A Reference Design** 

![](../images/TPS62933.pdf-0028-10.png)

<!-- Start of picture text -->
VIN = 5.5V to 30VVIN VIN 3 U1VIN BST 6 BST R40 100nFC5 L16.8uH C6 C7 C8 VOUT = 5V/3AVOUT<br>C1 C2 C3 EN 2 EN SW 5 SW 22uF 22uF 100nF<br>GND10µF 10µF 100nF 511kR1 JP1 321 GND SSRT 71 TPS62933DRLRSSRT GNDFB 48 GNDFB R7 DNP 53.6kC9R6 R5 GND<br>C433nF 21 JP2 10.2k 10pF 49.9<br>R2<br>88.7k<br>GND R3 GND GND<br>0<br>GND<br>GND<br><!-- End of picture text -->

###### **10.2.1 Design Requirements** 

Table 10-1 shows the design parameters for this application. 

**Table 10-1. Design Parameters**

## Structured tables

- [Table 10-1 shows the design parameters for this application. Table 10-1. Design Parameters](../tables/page-28-table-10-1-shows-the-design-parameters-for-this-application-table-10-1-design-pa.yaml)
