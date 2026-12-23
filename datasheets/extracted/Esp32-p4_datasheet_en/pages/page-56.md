   - YUV422: the horizontal resolution of the output decoded image is the multiples of 16 and the vertical resolution is multiples of 8, i.e., 150 × 150 images with an output resolution of 160 × 152 

   - YUV420: both the horizontal and vertical resolutions of the output decoded image are multiples of 16, i.e., 150 × 150 images with an output resolution of 160 × 160 

- Performance: 

   - Still image decoding: up to 4K resolution 

- Pin Assignment The JPEG Codec does not interact directly with IOs, so it has no pins assigned. 4.2.1.2 Image Signal Processor (ISP) ESP32-P4 includes an image signal processor (ISP), which is a pipeline composed of various image processing algorithms. Feature List _•_ Maximum resolution: 1920 x 1080 _•_ Three input channels: MIPI-CSI, DVP, and AXI-DMAC _•_ Input formats: RAW8, RAW10, and RAW12 _•_ Output formats: RAW8, RGB888, RGB565, YUV422, and YUV420 _•_ Pipeline features: – Bayer filter (BF) 

- – Demosaic – Color correction matrix (CCM) 

- – Gamma correction – RGB2YUV – Sharpen 

- – Contrast/hue/saturation/luminance adjustment (COLOR) 

- – YUV_limit 

- – YUV2RGB 

##### Pin Assignment 

The JPEG Codec does not interact directly with IOs, so it has no pins assigned. 

4.2.1.2 Image Signal Processor (ISP) 

##### Feature List 

– Automatic exposure statistics (AE) 

- Automatic focus statistics (AF) 

- Automatic white balance statistics (AWB) 

- Histogram statistics (HIST) 

