###### **7.4.4 DSI Lane Merging** 

The SN65DSI83 device supports four DSI data lanes, and may be configured to support 1, 2, or 3 DSI data lanes per channel. Unused DSI input pins on the SN65DSI83 device must be left unconnected or driven to LP11 state. The bytes received from the data lanes are merged in HS mode to form packets that carry the video stream. DSI data lanes are bit and byte aligned. 

Figure 7-8 shows the lane merging function for each channel; 4-, 3-, and 2-lane modes. 

||**HS BY**|**TES TRANSMITTED (n) IS INTEGER MULTIPLE OF 4**|**HS BYTES TRANSMITTED (n) IS INTEGER**|**MULTIPLE OF 3**||
|---|---|---|---|---|---|
|**LANE 0**|**SOT**|**BYTE 0**<br>**BYTE 4**<br>**BYTE 8**<br>**BYTE n-4**<br>**EOT**|**LANE 0**<br>**SOT**<br>**BYTE0**<br>**BYTE3**<br>**BYTE6**|**BYTE n-3**|**EOT**|
|**LANE 1**|**SOT**|**BYTE 1**<br>**BYTE 5**<br>**BYTE 9**<br>**BYTE n-3**<br>**EOT**|**LANE 1**<br>**SOT**<br>**BYTE 1**<br>**BYTE 4**<br>**BYTE 7**|**BYTE n-2**|**EOT**|
|**LANE 2**|**SOT**|**BYTE 2**<br>**BYTE 6**<br>**BYTE 10**<br>**BYTE n-2**<br>**EOT**|**LANE 2**<br>**SOT**<br>**BYTE2**<br>**BYTE5**<br>**BYTE8**|**BYTE n-1**|**EOT**|
|**LANE 3**|**SOT**|**BYTE 3**<br>**BYTE 7**<br>**BYTE 11**<br>**BYTE n-1**<br>**EOT**||||
||||**HS BYTES TRANSMITTED (n) IS 1 LESS THAN INT**|**EGER MULTIPLE**|**OF 3**|
|**HS**|**BYTES T**|**RANSMITTED (n) IS 1 LESS THAN INTEGER MULTIPLE OF 4**|**LANE 0**<br>**SOT**<br>**BYTE0**<br>**BYTE3**<br>**BYTE6**|**BYTE n-2**|**EOT**|
|**LANE 0**|**SOT**|**BYTE 0**<br>**BYTE 4**<br>**BYTE 8**<br>**BYTE n-3**<br>**EOT**|**LANE 1**<br>**SOT**<br>**BYTE 1**<br>**BYTE 4**<br>**BYTE 7**|**BYTE n-1**|**EOT**|
|**LANE 1**|**SOT**|**BYTE 1**<br>**BYTE 5**<br>**BYTE 9**<br>**BYTE n-2**<br>**EOT**|**LANE 2**<br>**SOT**<br>**BYTE2**<br>**BYTE5**<br>**BYTE8**|**EOT**||
|**LANE 2**|**SOT**|**BYTE 2**<br>**BYTE 6**<br>**BYTE 10**<br>**BYTE n-1**<br>**EOT**||||
|**LANE 3**|**SOT**|**BYTE 3**<br>**BYTE 7**<br>**BYTE 11**<br>**EOT**|**HS BYTES TRANSMITTED (n) IS 2 LESS THAN INT**|**EGER MULTIPLE**|**OF 3**|
|**HS**|**BYTES TR**|**ANSMITTED (n) IS 2 LESS THAN INTEGER MULTIPLE OF 4**|**LANE 0**<br>**SOT**<br>**BYTE0**<br>**BYTE3**<br>**BYTE6**|**BYTE n-1**|**EOT**|
|**LANE 0**|**SOT**|**BYTE 0**<br>**BYTE 4**<br>**BYTE 8**<br>**BYTE n-2**<br>**EOT**|**LANE 1**<br>**SOT**<br>**BYTE 1**<br>**BYTE 4**<br>**BYTE 7**|**EOT**||
|**LANE 1**|**SOT**|**BYTE 1**<br>**BYTE 5**<br>**BYTE 9**<br>**BYTE n-1**<br>**EOT**|**LANE 2**<br>**SOT**<br>**BYTE2**<br>**BYTE5**<br>**BYTE8**|**EOT**||
|**LANE 2**|**SOT**|**BYTE 2**<br>**BYTE 6**<br>**BYTE 10**<br>**EOT**|**_3 DSI Data Lane Configur_**|**_ation_**||
|**LANE 3**|**SOT**|**BYTE 3**<br>**BYTE 7**<br>**BYTE 11**<br>**EOT**||||
|**HS**|**BYTES T**|**RANSMITTED (n) IS 3 LESS THAN INTEGER MULTIPLE OF 4**|**HS BYTES TRANSMITTED (n) IS INTEGER**|**MULTIPLE OF 2**||
|**LANE 0**|**SOT**|**BYTE 0**<br>**BYTE 4**<br>**BYTE 8**<br>**BYTE n-1**<br>**EOT**|**LANE 0**<br>**SOT**<br>**BYTE 0**<br>**BYTE 4**<br>**BYTE 2**|**BYTE n-2**|**EOT**|
|**LANE 1**|**SOT**|**BYTE 1**<br>**BYTE 5**<br>**BYTE 9**<br>**EOT**|**BYTE 3**<br>**LANE 1**<br>**SOT**<br>**BYTE1**<br>**BYTE 5**|**BYTE n-1**|**EOT**|
|**LANE 2**|**SOT**|**BYTE 2**<br>**BYTE 6**<br>**BYTE 10**<br>**EOT**||||
|**LANE 3**|**SOT**|**BYTE 3**<br>**BYTE 7**<br>**BYTE 11**<br>**EOT**|**HS BYTES TRANSMITTED (n) IS 1 LESS THAN INT**|**EGER MULTIPLE**|**OF 2**|
||||**LANE 0**<br>**SOT**<br>**BYTE 0**<br>**BYTE 4**<br>**BYTE 2**|**BYTE n-1**|**EOT**|
||**_4 D_**|**_SI Data Lane Configuration (default)_**|**BYTE 3**<br>**LANE 1**<br>**SOT**<br>**BYTE1**<br>**BYTE 5**|**EOT**||

###### **_2 DSI Data Lane Configuration_** 

**Figure 7-8. SN65DSI83 DSI Lane Merging Illustration** 

