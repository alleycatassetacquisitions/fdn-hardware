
![](../images/LTR-390UV-01.pdf-0028-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

##### **ALS_DATA Registers (Read Only)** 

//The registers 0x0D, 0x0E & 0x0F contain ALS data, up to 20bits. 

// ALS_DATA_0 address // ALS_DATA_1 address 

Register_Addr = 0x0D Data1 = ReadByte(Slave_Addr, Register_Addr) Register_Addr = 0x0E 

Data2 = ReadByte(Slave_Addr, Register_Addr) Register_Addr = 0x0F 

// ALS_DATA_2 address // ALS_DATA=Data3*65536+Data2*256+Data1. 

Data3 = ReadByte(Slave_Addr, Register_Addr) 

![](../images/LTR-390UV-01.pdf-0028-09.png)

##### **UVS_DATA Registers (Read Only)** 

//The registers 0x10, 0x11 & 0x12 contain UVS data, up to 20bits. 

// UVS_DATA_0 address // UVS_DATA_1 address 

Register_Addr = 0x10 Data1 = ReadByte(Slave_Addr, Register_Addr) Register_Addr = 0x11 

Data2 = ReadByte(Slave_Addr, Register_Addr) Register_Addr = 0x12 

// UVS_DATA_2 address // UVS_DATA=Data3*65536+Data2*256+Data1. 

Data3 = ReadByte(Slave_Addr, Register_Addr) 

![](../images/LTR-390UV-01.pdf-0028-17.png)

