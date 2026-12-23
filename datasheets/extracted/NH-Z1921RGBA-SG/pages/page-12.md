表单编号FGH/BD-0053.01-15A 

![](../images/NH-Z1921RGBA-SG.pdf-0012-02.png)

#### <u>使用注意事项</u> **<u>(2)</u>** 

###### **Precautions (2)** 

###### **3.** 设计建议 

###### **Design Consideration** 

- 设计电路时通过 LED 的电流不能超过规定的最大值同时还需使用保护电阻否则微小的电压 变化将会引起较大的电流变化可能导致产品损毁。 

   - In designing a circuit, the current through each LED must not exceed the absolute maximum rating specified for each LED. In the meanwhile, resistors for protection should be applied, otherwise slight voltage shift will cause big current change which will probably lead to damage. 

- 建议使用以下A电路该电路能够很好的调节通过每个 LED 的电流不推荐使用B电路该电 路在持续的电压驱动下LED 的正向电压VF发生变化电流会随之而发生变化可能使某些 LED 承受高于规定的电流值。 

It is recommended to use Circuit A which regulates the current flowing through each LED rather than Circuit B. When driving LEDs with a constant voltage in Circuit B, the current through the LEDs may vary due to the variation in Forward Voltage (VF) of the LEDs. In the worst case, some LED may be subjected to stress in the excess of the Absolute Maximum Rating. 

![](../images/NH-Z1921RGBA-SG.pdf-0012-11.png)

<!-- Start of picture text -->
(A)  (B)<br>…  …<br><!-- End of picture text -->

- LED 的特性容易因为自身的发热和环境的温度的改变而发生改变。温度的升高会降低 LED 的发光效率、 影响发光颜色等所以在设计时应充分考虑散热的问题。 

Thermal Design is paramount importance because heat generation may result in the Characteristics decline, 

- such as brightness decrease, Color change and so on. Please consider the heat dissipation when making the system design. 

###### **4.** 反压保护 **Reverse voltage protection** 

   - 通常 LED 的反向漏电流都很小不会影响正常使用。如果 LED 长期遭受超过其所能承受的反向电压冲 击时LED 会被损伤 例如反向漏电流会迅速变大等。这样会引起显示屏零灰度下串光的发生。在 设计中要注意控制反向电压建议加在 LED 上的反向电压值不超过 5V。 

- In general, the reverse current of LED is very small, which won’t affect the normal use of components. But 

- when it is often suffered the reverse voltage which exceeds the limit of the component then it will be damaged. 

