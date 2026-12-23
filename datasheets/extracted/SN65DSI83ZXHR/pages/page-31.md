###### **8.2 Typical Application** 

Figure 8-1 shows a typical application using the SN65DSI83 device for a single channel DSI receiver to interface a single-channel DSI application processor to an LVDS single-link 18 bit-per-pixel panel supporting 1280 × 800 WXGA resolutions at 60 frames per second. 

![](../images/SN65DSI83ZXHR.pdf-0031-04.png)

<!-- Start of picture text -->
SN65DSI83 A_Y0N<br>100Ω<br>A_Y0P<br>ApplicationProcessorProcessor DA0PDA0N A_Y1NA_Y1P 100Ω To column driver<br>DA1P<br>DA1N A_Y2N 100Ω To row driver<br>A_Y2P<br>DA2P<br>DA2N A_CLKN<br>100Ω<br>DA3P A_CLKP<br>DA3N<br>A_Y3N<br>DACP A_Y3P<br>DACN<br>SCL<br>SDA<br>IRQ<br>EN<br>ADDR<br>REFCLK<br>GND<br>1.8V<br>VCC<br>C1<br>18bpp TCON<br><!-- End of picture text -->

![](../images/SN65DSI83ZXHR.pdf-0031-05.png)

<!-- Start of picture text -->
ApplicationProcessorProcessor<br><!-- End of picture text -->

**Figure 8-1. Typical WXGA 18-bpp Panel Application** 

###### **8.2.1 Design Requirements** 

**Table 8-1. Design Parameters**

## Structured tables

- [8.2.1 Design RequirementsTable 8-1. Design Parameters](../tables/page-31-8-2-1-design-requirementstable-8-1-design-parameters.yaml)
