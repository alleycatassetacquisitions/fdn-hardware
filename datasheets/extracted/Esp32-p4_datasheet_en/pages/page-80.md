Table 5-2 – cont’d from previous page 

|Parameter<br>Description<br>Min<br>Typ<br>Max<br>Unit|
|---|
|VDD_USBPHY<br>Recommended input voltage<br>2.97<br>3.3<br>3.63<br>V|
|I_V DD_<br>Current supplied to core<br>0.5<br>—<br>—<br>A|
|T_A_<br>Ambient temperature<br>–40<br>—<br>85<br>°C<br>1The chip can automatically adjust the input voltage of VDD_HP_x based on the situation.|
|Y<br>5.3<br>VDDO_FLASH Output Characteristics<br>Table 5-3. VDDO_FLASH Internal and Output Characteristics<br><br><br><br>|
|Parameter<br>Description<br>Typ<br>Unit|
|R_V F B_<br>VDDO_FLASH<br>powered<br>by<br>VDD_LDO<br>via<br>R_V F B_ for 3.3 V fash <sup>1</sup><br>3<br>Ω|
|I_V F B_<br>Output current when VDDO_FLASH is pow-<br>   <br>50<br>mA|
|ered by Flash Voltage Regulator for 1.8 V fash|
|MIN<br>  <br>1See in conjunction with Section2.6.2_Power Scheme_.<br>1VDD_LDO must be more than _VDD_fash_min + I_fash_max ×_<br>_RV F B_;<br>where<br>_• VDD_fash_min_– minimum operating voltage of fash<br>_• I_fash_max_– maximum operating current of fash<br>|
|5.4<br>DC Characteristics (3.3 V, 25 °C)|
|L<br>Table 5-4. DC Characteristics (3.3 V, 25 °C)|
|Parameter<br>Description<br>Min<br>Typ<br>Max<br>Unit|
|C_IN_<br>Pin capacitance<br>—<br>2<br>—<br>pF|
|V_IH_<br>High-level input voltage<br>0.75 × VDD<sup>1</sup><br>—<br>VDD<sup>1 </sup>+ 0.3<br>V|
|V_IL_<br>Low-level input voltage<br>–0.3<br>—<br>0.25 × VDD<sup>1</sup><br>V|
|I_IH_<br>High-level input current<br>—<br>—<br>50<br>nA|
|I_IL_<br>Low-level input current<br>—<br>—<br>50<br>nA|
|V_OH_<sup>2</sup><br>High-level output voltage<br>0.8 × VDD<sup>1</sup><br>—<br>—<br>V|
|V_OL_<sup>2</sup><br>Low-level output voltage<br>—<br>—<br>0.1 × VDD<sup>1</sup><br>V|
|I_OH_<br>High-level source current (VDD<sup>1 </sup>= 3.3 V,<br>V_OH_ >= 2.64 V, PAD_DRIVER = 3)<br>—<br>40<br>—<br>mA|
|I_OL_<br>Low-level sink current (VDD<sup>1 </sup>= 3.3 V, V_OL_<br>= 0.495 V, PAD_DRIVER = 3)<br>—<br>28<br>—<br>mA|
|R_P U_<br>Pull-up resistor<br>—<br>45<br>—<br>kΩ|
|R_P D_<br>Pull-down resistor<br>—<br>45<br>—<br>kΩ|
|Chip reset release voltage (CHIP_PU<br> <br> <br>|
|V_IH_nRST_<br>should satisfy the required voltage)<br>0.75 × VDD_BAT<br>—<br>VDD_BAT + 0.3<br>V|

