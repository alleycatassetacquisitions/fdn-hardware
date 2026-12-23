###### **7.4.5 DSI Pixel Stream Packets** 

The SN65DSI83 device processes 18 bpp (RGB666) and 24 bpp (RGB888) DSI packets on each channel, as shown in Figure 7-9, Figure 7-10, andFigure 7-11. 

|**~~1 Byte~~**<br>**~~2 Bytes~~**||**~~1 Byte~~**<br>**~~WO~~**|**~~RD COUNT Bytes~~**|**~~2 Bytes~~**||
|---|---|---|---|---|---|
|**WORD CO**<br>**DATA TYPE (0x2E)**<br>**VIRTUAL CHANNEL**|**UNT**|**ECC**<br>**18 bpp Loose**<br>**(Variab**|**ly Packed Pi**<br>**le Size Paylo**|**CRC CHEC**<br>**xel Stream**<br>**ad)**|**KSUM**|
|**~~Packet Header~~**||**~~P~~**|**~~acket Payload~~**|**~~Packet Foot~~**|**~~er~~**|
|**~~1 Byte~~**<br>**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**<br>**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**<br>**~~1 Byte~~**|**~~1 Byte~~**|
|0 1<br>2                  7<br>R0<br>R5<br>2                  7<br>G0<br>G5|2                  7<br>B0<br>B5|2                  7<br>R0<br>R5<br>2                  7<br>G0<br>G5|2                  7<br>B0<br>B5|2                  7<br>R0<br>R5<br>2                  7<br>G0<br>G5|2                  7<br>B0<br>B5|
|**6-bits**<br>**RED**<br>**6-bits**<br>**GREEN**|**6-bits**<br>**BLUE**|**6-bits**<br>**RED**<br>**6-bits**<br>**GREEN**|**6-bits**<br>**BLUE**|**6-bits**<br>**RED**<br>**6-bits**<br>**GREEN**|**6-bits**<br>**BLUE**|
|**~~First Pixel in Packet~~**||**~~Second Pixel in Packet~~**||**~~Third Pixel in Packet~~**||
|**Fi**<br>**~~1 Byte~~**<br>**~~2 Bytes~~**|**Variable**<br>**gure 7-9.**|**Size Payload (Three Pixels Per Nine B**<br>**18 bpp (Loosely Packed)**<br>**~~1 Byte~~**<br>**~~WO~~**|**ytes of Payload**<br>**DSI Packet**<br>**~~RD COUNT Bytes~~**|**)**<br>**Structure**<br>**~~2 Bytes~~**||
|**WORD CO**<br>**DATA TYPE (0x1E)**<br>**VIRTUAL CHANNEL**|**UNT**|**ECC**<br>**18 bpp P**<br>**(Variab**|**acked Pixel S**<br>**le Size Paylo**|**CRC CHEC**<br>**tream**<br>**ad)**|**KSUM**|
|**~~Packet Header~~**||**~~P~~**|**~~acket Payload~~**|**~~Packet Foot~~**|**~~er~~**|
|**~~1 Byte~~**<br>**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**<br>**~~1 Byte~~**|**~~1 Byte~~**|**~~1 Byte~~**<br>**~~1 Byte~~**|**~~1 Byte~~**|
|0                  5<br>6  7  0          3<br>4          7   0 1|2                  7|0                  5<br>6  7  0          3<br>4          7   0 1|2                  7<br>0|5<br>6  7  0          3<br>4          7   0 1|2                  7|
|R0<br>R5<br>G0<br>G5<br>B0<br>B5|R0<br>R5|G0<br>G5<br>B0<br>B5<br>R0<br>R5|G0<br>G5<br>B|0<br>B5<br>R0<br>R5<br>G0<br>G5|B0<br>B5|
|**6-bits**<br>**RED**<br>**6-bits**<br>**GREEN**<br>**6-bits**<br>**BLUE**|**6-bits**<br>**RED**|**6-bits**<br>**GREEN**<br>**6-bits**<br>**BLUE**<br>**6-bits**<br>**RED**|**6-bits**<br>**GREEN**|**6-bits**<br>**BLUE**<br>**6-bits**<br>**RED**<br>**6-bits**<br>**GREEN**|**6-bits**<br>**BLUE**|
|**~~First Pixel in Packet~~**|**Variable S**<br>**~~Seco~~**|**ize Payload (Four Pixels Per Nine By**<br>**~~nd Pixel in Packet~~**<br>**~~Th~~**|**tes of Payload)**<br>**~~ird Pixel in Packet~~**|**~~Fourth Pixel in Pac~~**|**~~ket~~**|

**Figure 7-10. 18 bpp (Tightly Packed) DSI Packet Structure** 

