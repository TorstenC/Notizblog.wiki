**STM32F030C8T6** und **STM32F103C8T6** sind nahezu Pin-kompatibel.

\<Vergleichstabelle erstellen\>

**STM32F103C8T6**

Es gibt verschiedene Ausführungen von Minimum-System-Boards, [ein Wiki-Artikel ist hier in Arbeit](https://www.mikrocontroller.net/articles/STM32F103C8T6_Boards).

![](http://static1.squarespace.com/static/53eba261e4b0c55851d7fae9/t/53f3a225e4b0c9b5912f8f27/1408475692874)

Die günstigste Variante, wenn man auf den Port PB2 verzichten kann, ist ein abgespeckter **Leaflab Maple Mini**,  
Schaltplan siehe 
[STM32_Min_System_Dev_Board.pdf](https://www.mikrocontroller.net/topic/350400#4042953)

* [Datenblatt](http://www.st.com/web/en/resource/technical/document/datasheet/CD00161566.pdf)
* [Referenzhandbuch](http://www.st.com/web/en/resource/technical/document/reference_manual/CD00171190.pdf)
* Heise-Artikel [Blue Pill mit ARM](https://www.heise.de/developer/artikel/Keine-bittere-Pille-die-Blue-Pill-mit-ARM-Cortex-M3-4009580.html)

**STM32F030C8T6**

Der STM32F030C8T6 kostet etwa die Hälfte, er hat zwei zusätzliche GPIOs und die GPIOs sind byte- und half-word-mode beschreibbar (DMA 'bit banging' mit PA0..7, PA8..15, PB0..7 oder PB8..15). Allerdings hat der STM32F030C8T6 nur 8KB SRAM, kein CAN und kein USB.