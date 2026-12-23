
![](../images/IP101GRI.pdf-0047-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

##### Table 4 PHY Address Configuration 


Note: “X” indicate don’t care (either 1 or 0). Do not let these PHY address pins floating for the latched-in settings after the power is ready. 

LED pins also include the information of PHY address. The PHY address can be modified by changing the LED circuitry. The modification can be arranged as follows. 

![](../images/IP101GRI.pdf-0047-05.png)

<!-- Start of picture text -->
Figure 12 PHY Address Configuration<br><!-- End of picture text -->

![](../images/IP101GRI.pdf-0047-06.png)

The left diagram will enable the specific PHY address to 1, if it is connected to VDD33. The diagram on the right shows the configuration for setting PHY address to 0, when the circuit is connected to ground. By setting either one of the bits according to the diagram will allow one to modify PHY addresses from PHY_AD0 to PHY_AD3. 

Table 5 PHY Address Configuration by register 


Note: If system initial have two device at the same PHY address will be conflicting, User can use Register setting IP101G to another PHY address, but two device both will be setting, so must to write

## Structured tables

- [Data SheetTable 4PHY Address Configuration](../tables/page-47-data-sheettable-4phy-address-configuration.yaml)
- [Table 5PHY Address Configuration by register](../tables/page-47-table-5phy-address-configuration-by-register.yaml)
