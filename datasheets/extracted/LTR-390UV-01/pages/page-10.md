
![](../images/LTR-390UV-01.pdf-0010-00.png)

# **OPTICAL SENSOR LTR-390UV-01** 

**III. I2C Read Protocol** 

![](../images/LTR-390UV-01.pdf-0010-03.png)

<!-- Start of picture text -->
1 7 1 1 8 1 1<br>S Slave address R A Register Command N P<br>Slave ID (Read)<br>Slave ID (Read)<br>1 2 3 4 5 6 7 8 9 1 2 3 4 5 6 7 8 9<br>SCL<br>S S S S S S S C C C C C C C C<br>SDA<br>6 5 4 3 2 1 0 7 6 5 4 3 2 1 0<br>S Slave address R A Register Command N P<br>IV.  I2C Read (Block Read) Protocol<br>1 7 1 1 8 1 1 7 1 1 8 1 1<br>S Slave address W A Register Address A Sr Slave address R A Register Command N P<br>Slave ID (Write) Slave ID (Read)<br>Slave ID (Write) Slave ID (Read)<br>1 2 3 4 5 6 7 8 9 1 2 3 4 5 6 7 8 9 1 2 3 4 5 6 7 8 9<br>SCL ……<br>S S S S S S S A A A A A A A A S S S S S S S<br>SDA ……<br>6 5 4 3 2 1 0 7 6 5 4 3 2 1 0 6 5 4 3 2 1 0<br>S Slave address W A Register Address A Sr Slave address R A<br>1 2 3 4 5 6 7 8 9<br>……<br>C C C C C C C C<br>…… 7 6 5 4 3 2 1 0<br>A Register Command N P<br><!-- End of picture text -->

**A** Acknowledge (0 for an ACK) **S** Start condition **P** Stop condition **W** Write (0 for writing)<sup>Slave-to-master</sup> 

**N** Non-Acknowledge(1 for an NACK) **Sr** Repeated Start condition 

**R** Read (1 for read) Master-to-Slave 

**10** /34 

