
![](../images/IP101GRI.pdf-0056-00.png)

<!-- Start of picture text -->
IP101G<br>Data Sheet<br><!-- End of picture text -->

### **6 Layout Guideline** 

#### **6.1 General Layout Guideline** 

Best performance depends on a good PCB layout. The following recommendation steps will help customer to gain maximum performance. 

- Create a good power source to minimize noise from switching power source. 

- All components are qualified, especially high noise component, such as clock component. 

![](../images/IP101GRI.pdf-0056-06.png)

- Use bulk capacitors between power plane and ground plane for 4 layers board, signals trace on component and bottom side, power plane on third layer, and ground layer on second layer. 

- Use decoupling capacitors to decouple high frequency noise between chip’s power and ground, must be as close as possible to IP101G. 

- The clock trace length to IP101G must be equal the clock trace length to MAC. 

- Use guard traces to protect clock traces if possible. 

- Avoid signals path parallel to clock signals path, because clock signals will interference with other parallel signals, degrading signal quality, such as MDC and X1 signals. 

- The clock must be low jitter for 25/50/125MHz PLL requirement with less than the 500ps Peak-to-Peak, or 83ps RMS for normal distribution. 

- Avoid highly speed signal across ground gap to prevent large EMI effect. 

- Keep ground region as one continuous and unbroken plane. 

- Place a gap between the system and chassis grounds. 

- No any ground loop exists on the chassis ground. 

![](../images/IP101GRI.pdf-0056-17.png)

#### **6.2 Twisted Pair recommendation** 

When routing the MDI_TP/MDI_TN signal traces from IP101G to transformer, the traces should be as short as possible. Center tap of primary winding of these transformers must be connected to decoupling capacitors respectively. It is recommended that MDI_RP/MDI_RN trace pair be route such that the space between it and others is three times space, which can separate individual traces from one another. 

It is recommended that offers chassis ground in the area between transformer and media connector (RJ-45 port), this isolates the analog signals from external noise sources and reduces EMI effect. Note the usage of the vias, it is best not use via to place anywhere other than in close proximity to device, in order to minimize impedance variations in a given signal trace. 

![](../images/IP101GRI.pdf-0056-21.png)

