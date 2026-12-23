Table 2-12. Voltage Regulators 

![](../images/Esp32-p4_datasheet_en.pdf-0030-02.png)

<!-- Start of picture text -->
Voltage Regulator Output Power Supply<br>HP LDO 1.1 V HP power domain<br>LP LDO 1.1 V LP power domain<br>Flash LDO 1.8 V/3.3 V Can be configured to power off-package flash<br>VDD_PSRAM LDO 1.9 V Can be configured to power in-package PSRAM<br>V03 LDO 0.5 ~ 2.7 V/3.3 V Can be configured to power external devices<br>V04 LDO 0.5 ~ 2.7 V/3.3 V Can be configured to power external devices<br>Flash DCDC<br>VDD_LDO VDD_FLASHIO VDD_LP VDD_BAT VDD_ANA VDD_DCDCC EN_DCDC FB_DCDC VDD_HP_0/2/3 VDD_IO_0/4/5/6 VDD_USBPHY VDD_MIPI_DPHY VDD_PSRAM_0/1<br>Flash LDO USB2.0<br>VDD_PSRAM LDOVO3 LDO LDO x 4 Flash IO LP IO LP LDO HP LDO HP IO PHY MIPI_DPHY PSRAM<br>VO4 LDO<br>Low PowerSystem PerformanceSystemHigh ESP32-P4<br>Figure 2-2. ESP32-P4 Power Scheme<br>2.6.3 Chip Power-up and Reset<br>Once the power is supplied to the chip, its power rails need a short time to stabilize. After that, CHIP_PU – the<br>pin used for power-up and reset – is pulled high to activate the chip. For information on CHIP_PU as well as<br>power-up and reset timing, see Figure 2-3 and Table 2-13.<br>VDD_LP,<br>VDD_IO_0, t ST BL t RST<br>VDD_USBPHY,<br>VDD_PSRAM_0/1,<br>1.8 V/3.3 V<br>VDD_IO_4,<br>VDD_LDO,<br>VDD_DCDCC,<br>VDD_IO_5,<br>VDD_IO_6,<br>VDD_ANA<br>V IL_nRST<br>CHIP_PU<br>PRELIMINARY<br><!-- End of picture text -->

Figure 2-3. Visualization of Timing Parameters for Power-up and Reset 

