### **Programming (continued)** 

![](../images/TMP102AIDRLR.pdf-0015-03.png)

<!-- Start of picture text -->
Pointer<br>Register<br>Temperature<br>Register<br>SCL<br>Configuration<br>Register<br>I/O<br>Control<br>Interface<br>TLOW<br>Register<br>SDA<br>THIGH<br>Register<br><!-- End of picture text -->

**Figure 12. Internal Register Structure** 

**Table 6. Pointer Register Byte** 


#### **7.5.2 Temperature Register** 

The Temperature Register of the TMP102 is configured as a 12-bit, read-only register (Configuration Register EM bit = 0, see the _Extended Mode_ section), or as a 13-bit, read-only register (Configuration Register EM bit = 1) that stores the output of the most recent conversion. Two bytes must be read to obtain data, and are described in Table 8 and Table 9. Note that byte 1 is the most significant byte, followed by byte 2, the least significant byte. The first 12 bits (13 bits in Extended mode) are used to indicate temperature. The least significant byte does not have to be read if that information is not needed. 

**Table 8. Byte 1 of Temperature Register**<sup>**(1)**</sup> 


(1) Extended mode 13-bit configuration shown in parenthesis.

## Structured tables

- [000000Register BitsTable 7. Pointer Addresses](../tables/page-15-000000register-bitstable-7-pointer-addresses.yaml)
- [have to be read if that information is not needed. Table 8. Byte 1 of Temperature Register(1)](../tables/page-15-have-to-be-read-if-that-information-is-not-needed-table-8-byte-1-of-temperature.yaml)
