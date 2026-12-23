
![](../images/TPS62933.pdf-0022-02.png)

![](../images/TPS62933.pdf-0022-03.png)

where 

- VREF is 0.8 V (the internal reference voltage). 

- ISS is 5.5 µA (typical), the internal pullup current. 

If the output capacitor is prebiased at start-up, the devices initiate switching and start ramping up only after the internal reference voltage becomes greater than the feedback voltage, VFB. This scheme makes sure that the converters ramp up smoothly into regulation point. 

A resistor divider connected to the SS pin can implement voltage tracking of the other power rail. 

###### **9.3.8 Power Good** 

The TPS62933P and TPS62933O have a built-in power good (PG) function to indicate whether the output voltage has reached its appropriate level or not. The PG signal can be used for start-up sequencing of multiple rails. The PG pin is an open-drain output that requires a pullup resistor to any voltage below 5.5 V. TI recommends a pullup resistor of 10 kΩ – 100 kΩ. The device can sink approximately 4 mA of current and maintain its specified logic low level. After the FB pin voltage is between 90% and 110% of the internal reference voltage (VREF) and after a deglitch time of 70 μs, the PG turns to high impedance status. The PG pin is pulled low after a deglitch time of 18 μs when FB pin voltage is lower than 85% of the internal reference voltage or greater than 115% of the internal reference voltage, or in events of thermal shutdown, EN shutdown, or UVLO conditions. VIN must remain present for the PG pin to stay low. 

**Table 9-2. PG Status** 


###### **9.3.9 Minimum On Time, Minimum Off Time, and Frequency Foldback** 

Minimum on time (tON_MIN) is the smallest duration of time that the high-side switch can be on. tON_MIN is typically 70 ns in the TPS6293x. Minimum off time (tOFF_MIN) is the smallest duration that the high-side switch can be off. tOFF_MIN is typically 140 ns. In CCM operation, tON_MIN, and tOFF_MIN, limit the voltage conversion range without switching frequency foldback. 

The minimum duty cycle without frequency foldback allowed is: 

![](../images/TPS62933.pdf-0022-16.png)

The maximum duty cycle without frequency foldback allowed is: 

![](../images/TPS62933.pdf-0022-18.png)

Given a required output voltage, the maximum VIN without frequency foldback is: 

![](../images/TPS62933.pdf-0022-20.png)

## Structured tables

- [conditions. VIN must remain present for the PG pin to stay low. Table 9-2. PG Status](../tables/page-22-conditions-vin-must-remain-present-for-the-pg-pin-to-stay-low-table-9-2-pg-statu.yaml)
