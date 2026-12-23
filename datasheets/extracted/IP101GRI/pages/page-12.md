
![](../images/IP101GRI.pdf-0012-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

### **3 Pin description** 


![](../images/IP101GRI.pdf-0012-03.png)

![](../images/IP101GRI.pdf-0012-04.png)

<!-- Start of picture text -->
3.1 IP101GA pin description<br>IP101GA<br>Pin no.  Label  Type  Reset Description<br>State<br>Serial Management Interface Pins<br>25 MDC I Hi-Z Management Data Interface Clock:  This pin provides a<br>clock reference to MDIO. The clock period can be to<br>300ns.<br>26 MDIO I/O I Management  Data  interface  Input/Output: The<br>(PU) (PU) function of this pin is to transfer management information<br>between PHY and MAC.<br>MII/RMII Pins<br>2 TXEN I I Transmit Enable or Signal Detect.<br>(PD) (PD)<br>43 TXER/FXSD I I Transmit Error or FXSD:<br>(PD) (PD) This is a dual-function pin which is determined by the<br>media type selection. If RXDV/CRS_DV/FX_HEN is<br>latched as “0 (default)” upon reset, the TP interface is<br>selected and its function as TXER. If the fiber interface is<br>selected, this pin’s function as FXSD.<br>FXSD:<br>0: Fiber link down; 1: Fiber link up<br>Transmit Enable:<br>TXEN TXER Description<br>1 1 Transmission error<br>propagation.<br>0 1 Combine TXD[3:0] that equal<br>to 0001 for request PHY to<br>enter LPI mode.<br>1 0 Normal operation<br>0 0<br>This pin TXER must be either floating or connecting to<br>GND in RMII mode.<br>7 TXCLK/50M_CLKI I/O Hi-Z Transmit Clock output or 50M clock input:<br>In MII mode, this pin provides a continuous 25MHz clock<br>at 100Base-TX and 2.5MHz at 10Base-T.<br>In RMII mode, a 50Mhz clock should input to this pin for<br>the timing reference of the internal circuit.<br>3,4,5,6 TXD[3:0] I Hi-Z Transmit Data Input:<br>12/66 May 20, 2014<br>IP101G-DS-R01<br><!-- End of picture text -->

_Copyright © 2011, IC Plus Corp._

## Structured tables

- [3 Pin description](../tables/page-12-3-pin-description.yaml)
