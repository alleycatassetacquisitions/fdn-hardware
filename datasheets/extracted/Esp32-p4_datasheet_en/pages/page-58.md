- External LCD interface: 

   - 8/16/24-bit parallel output modes 

   - RGB, MOTO6800, and I8080 LCD formats 

   - LCD data retrieved from internal memory or external memory via GDMA 

- External camera (DVP image sensor) interface: 

- 8/16-bit parallel input modes 

- – Camera data stored in internal or external memory via GDMA 

- _•_ Interrupt support 

- Pin Assignment For CAM and LCD interfaces of the Camera-LCD controller, the pins used can be chosen from any GPIOs via the GPIO Matrix. 4.2.1.5 H264 Encoder ESP32-P4 contains a baseline H264 encoder, which is used for real-time video sequence compression, significantly reducing the total amount of data while minimizing video quality loss. Feature List _•_ YUV420 progressive video with the maximum encoding performance of 1080p@30fps _•_ I-frame and P-frame _•_ GOP mode and dual-stream mode (in dual-stream mode, the total bandwidth of the two video image sequences to be encoded should not exceed 1080p@30fps) 

- _•_ Intra luma macroblock of 4 x 4 and 16 x 16 partitioning _•_ All nine prediction modes for 4 x 4 partitioning and all four prediction modes for 16 x 16 partitioning of intra luma macroblock 

- _•_ All four prediction modes for intra chroma macroblock _•_ All partition modes of inter prediction macroblock: 4 x 4, 4 x 8, 8 x 4, 8 x 8, 8 x 16, 16 x 8, and 16 x 16 _•_ Motion estimation with the precision of 1/2 and 1/4 pixel _•_ Search range of inter prediction horizontal motion being [–29.75, +16.75], vertical search range being [– 13.75, +13.75] 

- _•_ 

##### Pin Assignment 

#### 4.2.1.5 H264 Encoder 

##### Feature List 

- Enabling and disabling the deblocking filter 

- Context adaptive variable length coding (CAVLC) 

- P-skip macroblock 

- P slice supporting I macroblock 

- Decimate operation of luma and chroma component quantization results 

- Fixed QP and rate control at the macroblock level 

