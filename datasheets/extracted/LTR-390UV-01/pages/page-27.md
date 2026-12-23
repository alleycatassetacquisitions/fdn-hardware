
![](../images/LTR-390UV-01.pdf-0027-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

## **8 Pseudo Codes Examples** 

##### **SLAVE Addresses** 

Slave_Addr = 0x53 

// Slave address 

##### **MAIN_CTRL Register** 

// This defines the operating modes of the ALS,UV. Default setting is 0x00 in Standby mode. 

Register_Addr = 0x00 Command = 0x02 WriteByte(Slave_Addr, Register_Addr, Command); 

//MAIN_CTRL register // ALS in Active Mode // UVS in Active Mode, Command = 0x0A 

##### **ALS_UVS_MEAS_RATE Register** 

// This controls the ALS/UVS Resolution & Measurement rate. // Default setting of the register is 0x22 

Register_Addr = 0x04 Command = 0x22 

WriteByte(Slave_Addr, Register_Addr, Command) 

##### **ALS_UVS_GAIN Register** 

// This controls the ALS/UVS GAIN. // Default setting of the register is 0x01 

Register_Addr = 0x05 Command = 0x01 

// ALS_UVS_MEAS_RATE register // Resolution=18bits, Meas Rate = 100ms // Resolution=20bits, Meas Rate = 500ms, Command=0x04 

![](../images/LTR-390UV-01.pdf-0027-18.png)

// ALS_UVS_GAIN register // Gain Range=3. // Gain Range=18, Command=0x04 

WriteByte(Slave_Addr, Register_Addr, Command) 

##### **INT_CFG Register** 

// This controls the interrupt mode of  ALS, UVS. // Default setting of the register is 0x10 

Register_Addr = 0x19 Command = 0x14 

// INT_CFG register // ALS_INT_EN=1. // UVS_INT_EN=1, Command=0x34 

WriteByte(Slave_Addr, Register_Addr, Command) 

##### **INT_PST Register** 

// This controls the persistence of interrupt of ALS, UVS. // Default setting of the register is 0x00 

Register_Addr = 0x1A Command = 0x00 

// INT_CFG register // ALS/UVS Persist=0. // ALS/UVS Persist=1, Command=0x10 

WriteByte(Slave_Addr, Register_Addr, Command) 

