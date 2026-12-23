
![](../images/LTR-390UV-01.pdf-0025-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

## **7 Device Operation (State Machine and Interrupt Features)** 

#### **7.1 State Machine** 

Below diagram is the main state machine of LTR-390UV. 

![](../images/LTR-390UV-01.pdf-0025-05.png)

ALS measurements can be activated by setting the UVS/ALS_Enable bit to 1 and the UVS_Mode bit to 0 in the MAIN_CTRL register. UV measurements can be activated by setting the LS_EN bit to 1 and the UVS_Mode bit to 1 in the MAIN_CTRL register. As soon as  ALS or UVS become activated through an I²C™ command, the internal support blocks are powered on. Once the voltages and currents are settled (typically after 5ms), the state machine checks for trigger events from a measurement scheduler to start the ALS or UVS conversions according to the selected measurement repeat rates. Once LS_EN is changed back to 0, a conversion running on the respective channel will be completed and the relevant ADCs and support blocks will move to standby mode. 

