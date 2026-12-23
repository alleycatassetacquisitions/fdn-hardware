- **Operating Range of 4.5 V to 5.5 V** 

- **Max t of 6 ns at 5 V pd** 

- **Low Power Consumption, 10-** µ **A Max ICC** 

   - **Inputs Are TTL-Voltage Compatible** 

   - **Latch-Up Performance Exceeds 250 mA Per JESD 17** 

- ± **8-mA Output Drive at 5 V** 

#### **DBV PACKAGE** 

**(TOP VIEW)** 

![](../images/SN74AHCT1G125DBVR.pdf-0001-09.png)

<!-- Start of picture text -->
DCK PACKAGE DRL PACKAGE<br>(TOP VIEW) (TOP VIEW)<br>OE 1 5 VCC OE 1 5 VCC OE 1 5 VCC<br>A 2<br>A 2<br>A 2<br>GND 3 4 Y<br>GND 3 4 Y<br>GND 3 4 Y<br><!-- End of picture text -->

See mechanical drawings for dimensions. 

## **description/ordering information** 

The SN74AHCT1G125 is a single bus buffer gate/line driver with 3-state output. The output is disabled when the output-enable (OE) input is high. When OE is low, true data is passed from the A input to the Y output. 

To ensure the high-impedance state during power up or power down, OE should be tied to VCC through a pullup resistor; the minimum value of the resistor is determined by the current-sinking capability of the driver. 

### **ORDERING INFORMATION** 


- Package drawings, standard packing quantities, thermal data, symbolization, and PCB design guidelines are available at www.ti.com/sc/package. 

- The actual top-side marking has one additional character that designates the assembly/test site. 

![](../images/SN74AHCT1G125DBVR.pdf-0001-18.png)

<!-- Start of picture text -->
FUNCTION TABLE<br>INPUTS OUTPUT<br>OE A Y<br>L H H<br>L L L<br>H X Z<br><!-- End of picture text -->

## **logic diagram (positive logic)** 

![](../images/SN74AHCT1G125DBVR.pdf-0001-20.png)

<!-- Start of picture text -->
1<br>OE<br>2 4<br>A Y<br><!-- End of picture text -->

Please be aware that an important notice concerning availability, standard warranty, and use in critical applications of Texas Instruments semiconductor products and disclaimers thereto appears at the end of this data sheet. 

> �������� ��������� ���������� ���������� ���� ��� ����������� ������� ������� �� ��� �����������

## Structured tables

- [resistor; the minimum value of the resistor is determined by the current-sinking capability of the driver. ORDERING INFORMATION](../tables/page-01-resistor-the-minimum-value-of-the-resistor-is-determined-by-the-current-sinking.yaml)
