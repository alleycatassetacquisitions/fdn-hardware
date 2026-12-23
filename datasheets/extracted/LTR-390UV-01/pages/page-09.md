
![](../images/LTR-390UV-01.pdf-0009-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

## **5. Principle of Operation** 

![](../images/LTR-390UV-01.pdf-0009-03.png)

<!-- Start of picture text -->
5.1 I2C Protocol<br>I.  I2C Write Protocol<br>1 7 1 1 8 1 1<br>S Slave address W A Register Address A P<br>Slave ID (Write)<br>Slave ID (Write)<br>1 2 3 4 5 6 7 8 9 1 2 3 4 5 6 7 8 9<br>SCL<br>S S S S S S S A A A A A A A A<br>SDA<br>6 5 4 3 2 1 0 7 6 5 4 3 2 1 0<br>S Slave address W A Register Address A P<br>II.  I2C Write (Block Write) Protocol<br>1 7 1 1 8 1 8 1 1<br>S Slave address W A Register Address A Register Command A P<br>Slave ID (Write)<br>Slave ID (Write)<br>1 2 3 4 5 6 7 8 9 1 2 3 4 5 6 7 8 9 1 2 3 4 5 6 7 8 9<br>SCL<br>S S S S S S S A A A A A A A A A A A A A A A A<br>SDA<br>6 5 4 3 2 1 0 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0<br>S Slave address W A Register Address A Register Command A P<br><!-- End of picture text -->

