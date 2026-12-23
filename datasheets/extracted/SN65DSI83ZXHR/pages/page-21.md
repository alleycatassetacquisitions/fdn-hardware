###### **www.ti.com** 

|**~~1 Byte~~**|**~~2 By~~**|**~~tes~~**|**~~1 Byte~~**||**~~WORD COUNT Byte~~**|**~~s~~**|**~~2 By~~**|**~~tes~~**|
|---|---|---|---|---|---|---|---|---|
|**VIRTUAL CHANNEL**<br>**DATA TYPE (0x3E)**|**WORD**|**COUNT**|**ECC**|**24 bp**<br>**(Var**|**p Packed Pixel**<br>**iable Size Payl**|**Stream**<br>**oad)**|**CRC CH**|**ECKSUM**|
||**~~Packet He~~**|**~~ader~~**|||**~~Packet Payload~~**||**~~Packet~~**|**~~Footer~~**|
|**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**|
|0                         7|0                         7|0                         7|0                         7|0                         7|0                         7|0                         7|0                         7|0                         7|
|R0<br>R7|G0<br>G 7|B0<br>B7|R0<br>R7|G0<br>G 7|B0<br>B7|R0<br>R7|G0<br>G7|B0<br>B7|
|**8-bits**<br>**RED**|**8-bits**<br>**GREEN**|**8-bits**<br>**BLUE**|**8-bits**<br>**RED**|**8-bits**<br>**GREEN**|**8-bits**<br>**BLUE**|**8-bits**<br>**RED**|**8-bits**<br>**GREEN**|**8-bits**<br>**BLUE**|
||**~~First Pixel in Pack~~**|**~~et~~**||**~~Second Pixel in Pac~~**|**~~ket~~**||**~~Third Pixel in Pack~~**|**~~et~~**|

![](../images/SN65DSI83ZXHR.pdf-0021-04.png)

<!-- Start of picture text -->
Variable Size Payload (Three Pixels Per Nine Bytes of Payload)<br><!-- End of picture text -->

**Figure 7-11. 24 bpp DSI Packet Structure** 

###### **7.4.6 DSI Video Transmission Specifications** 

The SN65DSI83 device supports burst video mode and non-burst video mode with sync events or with sync pulses packet transmission as described in the DSI specification. The burst mode supports time-compressed pixel stream packets that leave added time per scan line for power savings LP mode. The SN65DSI83 device requires a transition to LP mode once per frame to enable PHY synchronization with the DSI host processor; however, for a robust and low-power implementation, the transition to LP mode is recommended on every video line. 

Figure 7-12 shows the DSI video transmission applied to SN65DSI83 device applications. In all applications, the LVDS output rate must be less than or equal to the DSI input rate. The first line of a video frame shall start with a VSS packet, and all other lines start with VSE or HSS. The position of the synchronization packets in time is of utmost importance since this has a direct impact on the visual performance of the display panel; that is, these packets generate the HS and VS (horizontal and vertical sync) signals on the LVDS interface after the delay programmed into CHA_SYNC_DELAY_LOW/HIGH (CSR 0x28.7:0 and 0x29.3:0). 

As required in the DSI specification, the SN65DSI83 device requires that pixel stream packets contain an integer number of pixels (that is, end on a pixel boundary); TI recommends to transmit an entire scan line on one pixel stream packet. When a scan line is broken in to multiple packets, inter-packet latency shall be considered such that the video pipeline (that is, pixel queue or partial line buffer) does not run empty (under-run); during scan line processing, if the pixel queue runs empty, the SN65DSI83 device transmits zero data (18’b0 or 24’b0) on the LVDS interface. 

###### **Note** 

When the HS clock is used as a source for the LVDS pixel clock, the LP mode transitions apply only to the data lanes, and the DSI clock lane remains in the HS mode during the entire video transmission. 

