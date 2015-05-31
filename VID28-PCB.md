### Ziel
Eine preiswerte Platine, um einen VID28 Doppel-Schrittmotor als Sensor und/oder Aktor zu benutzen.
* **Sensor**:  
Drehwinkel und Dreggeschwindigkeit ermitteln
* **Aktor**:  
Siehe auch Thread: [Uhr wie im Ham Yard Hotel in London](https://www.mikrocontroller.net/topic/363437)
* **Sensor und Aktor**:  
Doppelachsiger Dreh-Drückgeber mit programmierbarer hapischer Rückmeldung.

### Realisierung
Um bei hohen Drehzahlen trotz der Induktionsspannungen ausreichend hohe Spannungen für die Schrittmotoren in den VID28-Modulen erzeugen zu können, werden die Schrittmotoren mit bis zu 10V angetrieben. Da hierfür nur 20mA benötigt werden, kommen DA-Umsetzer und Operationsverstärker zum Einsatz, denn sie sind billiger und verursachen weniger Störungen (EMV) als PWM und H-Brücken.
* 16-Bit 2-Kanal DAC [PT8211](PT8211)
* LM324 4-fach Operationsverstärker,  
wahlweise auch den MC33204

Zur Steuerung wird der µC STM32F030F4P6 eingesetzt. Die Pin-Belegung:

| Pin | µC-Funktion | Uhr-Funktion|
|:--:|:--:|:---|
| 1 | BOOT0 | (BOOT)|
| 2 | PF0 Out | RS485-OE|
| 3 | - | frei|
| 4 | NRST  | (BOOT)|
| 5 | VDDA | (Supply)|
| 6 | (PA0) ADC_IN0 | Shunt 1|
| 7 | (PA1) ADC_IN1 | Shunt 2|
| 8 | (PA2) ADC_IN2 | Shunt 3|
| 9 | (PA3) ADC_IN3 | Shunt 4|
| 10 | (PA4) TIM14_CH1 | PT8211 - WS|
| 11 | (PA5) SPI1_SCK | PT8211 - BCK|
| 12 | (PA6) TIM14_CH1, ADC_IN6 | Hall / Counter|
| 13 | (PA7) SPI1_MOSI | PT8211 - DIN|
| 14 | (PB1) TIM3_CH4 | BCK-Select|
| 15 | VSS | (Supply)|
| 16 | VDD | (Supply)|
| 17 | (PA9) USART1_TX | Bootloader, Debug, RS485 TX|
| 18 | (PA10) USART1_RX | Bootloader, Debug, RS485 RX|
| 19 | SWDIO | (SWIM)|
| 20 | SWCLK | (SWIM)|
