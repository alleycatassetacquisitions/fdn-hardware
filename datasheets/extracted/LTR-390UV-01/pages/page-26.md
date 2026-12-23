
![](../images/LTR-390UV-01.pdf-0026-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

### **7.2 Interrupt Features** 

This device generates  Light Sensor (ALS or UVS depending on configuration) interrupt signals and output to the INT pad. The interrupt conditions are always evaluated after completion of a new conversion on the ALS/UV channels. 

### **7.2.1 ALS/UVS Sensor Interrupt** 

The LS interrupt is enabled by LS_INT_EN=1. It can function as either threshold triggered (ALS/UVS_VAR_MODE=0) or variance trigged (ALS/UVS_VAR_MODE=1). The ALS/UVS interrupt source generator either uses the ALS_DATA or the UVS_DATA registers as input. The ALS/UVS interrupt source is selected by the ALS/UVS_INT_SEL bits in the INT_CFG register. The Light Sensor threshold interrupt is enabled with ALS/UVS_INT_EN=1 and ALS/UVS_VAR_MODE=0. It is set when the ALS_DATA or UVS_DATA data is above the upper or below the lower threshold for a specified number of consecutive measurements. The Light Sensor variance interrupt is enabled with ALS/UVS_INT_EN=1 and ALS/UVS_VAR_MODE=1. It is set when the absolute value of the difference between the previous and current ALS/UVS data is above the decoded ALS/UVS variance threshold for a specified number of consecutive measurements (1+ALS/UVS_PERSIST). 

![](../images/LTR-390UV-01.pdf-0026-06.png)

<!-- Start of picture text -->
consecutive measurements (1+ALS/UVS_PERSIST).<br><!-- End of picture text -->

