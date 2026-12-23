##### Feature List 

- Monitors the voltage level of pins VDD_ANA and VDD_BAT 

- Two configurable monitoring modes 

   - Mode 0: The brown-out detector triggers interrupts when the brown-out counter reaches the predefined threshold and selects the reset mode according to the configuration. 

- Mode 1: The brown-out detector triggers a system reset when the voltage falls below the threshold. 

- _•_ Configurable voltage-monitoring thresholds and noise tolerance _•_ Configurable handling modes for under-voltage events Cryptography/Security Component 

- This subsection describes the security features incorporated into the chip, which safeguard data and operations. AES Accelerator (AES) 

- ESP32-P4 integrates an Advanced Encryption Standard (AES) accelerator, which is a hardware device that speeds up computation using AES algorithm significantly, compared to AES algorithms implemented solely in software. The AES accelerator integrated in ESP32-P4 has two working modes, which are Typical AES and DMA-AES. Feature List _•_ Typical AES working mode – AES-128/AES-256 encryption and decryption 

- _•_ DMA-AES working mode – AES-128/AES-256 encryption and decryption 

- – Block cipher mode * ECB (Electronic Codebook) * CBC (Cipher Block Chaining) * OFB (Output Feedback) * CTR (Counter) * CFB8 (8-bit Cipher Feedback) 

#### 4.1.5 Cryptography/Security Component 

#### 4.1.5.1 AES Accelerator (AES) 

##### Feature List 

   - CFB128 (128-bit Cipher Feedback) 

- GCM (Galois/Counter Mode) 

- Interrupt on completion of computation 

