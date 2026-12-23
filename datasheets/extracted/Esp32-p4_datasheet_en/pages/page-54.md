- SHA-256 digest to protect private key data against tampering by an attacker 

#### 4.1.5.7 Elliptic Curve Digital Signature Algorithm (ECDSA) 

In cryptography, the Elliptic Curve Digital Signature Algorithm (ECDSA) offers a variant of the Digital Signature Algorithm (DSA) which uses elliptic-curve cryptography. 

ESP32-P4’s ECDSA accelerator provides a secure and efficient environment for computing ECDSA signatures. It enables high-speed cryptographic operations while preserving the confidentiality of the signing process, 

- effectively minimizing the risk of information leakage. This makes it particularly valuable for applications that demand both strong security and fast performance. With the ECDSA accelerator, users can trust that their data — 

- is well protected without compromising on speed. Feature List _•_ Digital signature verification _•_ Two different elliptic curves, namely P-192 and P-256, defined in <u>FIPS 186-3 Spec</u> _•_ Two hash algorithms for message hash in the ECDSA operation, namely SHA-224 and SHA-256, defined in <u>FIPS PUB 180-4-44 Spec</u> 

- _•_ Dynamic access permission in different operation statuses to ensure information security 

- 4.1.5.8 External Memory Encryption and Decryption (XTS_AES) The ESP32-P4 integrates an External Memory Encryption and Decryption module that complies with the XTS-AES standard algorithm specified in <u>IEEE Std 1619-2007, providing security for users’ application code and-2007, providing security for users’ application code and2007, providing security for users’ application code and, providing security for users’ application code and providing security for users’ application code and</u> data stored in the external memory (flash and RAM). Users can store proprietary firmware and sensitive data (e.g., credentials for gaining access to a private network) in the external flash, or store general data in the external RAM. Feature List _•_ General XTS-AES algorithm, compliant with <u>IEEE Std 1619-2007</u> _•_ Software-based manual encryption _•_ High-speed auto encryption and decryption without software’s participation _•_ Encryption and decryption functions jointly enabled/disabled by register configuration, eFuse parameters, and boot mode 

- _•_ Configurable Anti-DPA 

##### Feature List 

- Two hash algorithms for message hash in the ECDSA operation, namely SHA-224 and SHA-256, defined in <u>FIPS PUB 180-4-44 Spec</u> 

4.1.5.8 External Memory Encryption and Decryption (XTS_AES) 

The ESP32-P4 integrates an External Memory Encryption and Decryption module that complies with the XTS-AES standard algorithm specified in <u>IEEE Std 1619-2007, providing security for users’ application code and-2007, providing security for users’ application code and2007, providing security for users’ application code and, providing security for users’ application code and providing security for users’ application code and</u> data stored in the external memory (flash and RAM). Users can store proprietary firmware and sensitive data (e.g., credentials for gaining access to a private network) in the external flash, or store general data in the external RAM. 

##### Feature List 

4.1.5.9 Random Number Generator (RNG) 

The ESP32-P4 contains a true random number generator (TRNG), which generates 32-bit random numbers that can be used for cryptographical operations, among other things. 

The TRNG in ESP32-P4 generates true random numbers, which means random numbers generated from a physical process, rather than by means of an algorithm. No number generated within the specified range is more or less likely to appear than any other number. 

Espressif Systems 

