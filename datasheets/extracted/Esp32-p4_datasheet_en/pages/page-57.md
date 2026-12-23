##### Pin Assignment 

For the CAM interface of the image signal processor, the pins used can be chosen from any GPIOs via the GPIO Matrix. 

#### 4.2.1.3 Pixel-Processing Accelerator (PPA) 

ESP32-P4 includes a pixel-processing accelerator (PPA) with scaling-rotation-mirror (SRM) and image blending (BLEND) functionalities. 

- Feature List _•_ Image rotation, scaling, and mirroring by SRM: – Input formats: ARGB8888, RGB888, RGB565, YUV420 

- – Output formats: ARGB8888, RGB888, RGB565, YUV420 

- – Counterclockwise rotation angles: 0°, 90°, 180°, 270° 

- – Horizontal and vertical scaling with scaling factors of 4-bit integer part and 8-bit fractional part 

- – Horizontal and vertical mirroring 

- _•_ Blending two layers of the same size and filling images with specific pixels by BLEND: – Input formats: ARGB8888, RGB888, RGB565, L4, L8, A4, A8 

- – Output formats: ARGB8888, RGB888, RGB565 

- – Layer blending based on the Alpha channel. If layers lack an Alpha channel, it can be provided through register configuration. 

- – Special color filtering by setting color-key ranges of foreground and background layers 

- Pin Assignment The pixel-processing accelerator does not directly interact with IOs, so it has no pins assigned. 4.2.1.4 LCD and Camera Controller (LCD_CAM) The LCD and Camera controller (LCD_CAM) on the ESP32-P4, consisting of an independent LCD control module and a camera control module, is a versatile component designed to facilitate interfacing with both LCDs and cameras. Feature List 

##### Feature List 

![](../images/Esp32-p4_datasheet_en.pdf-0057-07.png)

<!-- Start of picture text -->
–<br>Special color filtering by setting color-key ranges of foreground and background layers<br>Pin Assignment<br>The pixel-processing accelerator does not directly interact with IOs, so it has no pins assigned.<br><!-- End of picture text -->

4.2.1.4 LCD and Camera Controller (LCD_CAM) The LCD and Camera controller (LCD_CAM) on the ESP32-P4, consisting of an independent LCD control module and a camera control module, is a versatile component designed to facilitate interfacing with both LCDs and cameras. 

##### Feature List 

_•_ Operation modes: 

   - LCD master TX mode 

   - Camera slave RX mode 

   - Camera master RX mode 

- Simultaneous connection to an external LCD and a camera 

