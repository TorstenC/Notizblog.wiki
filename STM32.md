##Anleitungen und Tipps##

* [STM32F1xx Tutorial](http://www.diller-technologies.de/stm32_wide.html)
* [STM32F0xx Standard Peripheral Library](http://www.han-ese.nl/STM32/stm32f0stdlibrary/html/index.html)
* [Timer als Impuls-Zähler verwenden](http://www.fmf.uni-lj.si/~ponikvar/STM32F407%20project/Timer2_Counting.pdf)

##20 Pin (13 freie GPIOs)##

**STM32F030F4P6**

* [Unter 50ct bei Aliexpress](http://www.aliexpress.com/wholesale?shipCountry=DE&SearchText=STM32F030F4P6&maxQuantity=50&isFreeShip=y&isAtmOnline=n&CatId=0&SortType=price_asc&needQuery=y&isUnitPrice=y)
* [Datenblatt](http://www.st.com/web/en/resource/technical/document/datasheet/DM00088500.pdf) /
[Referenz](http://www.st.com/web/en/resource/technical/document/reference_manual/DM00091010.pdf) /
[Programmierung](http://www.st.com/web/en/resource/technical/document/programming_manual/DM00051352.pdf) / [AN2606 Bootloader](http://www.st.com/web/en/resource/technical/document/application_note/CD00167594.pdf)
* 5-Kanal-DMA für SPI, I2C, USART, ADC und folgende Timer:

| Nr | Bits | DMA | Ch1 | Ch2 |  Ch3 |  Ch4 |
|:--:|------|:---:|-----|-----|------|------|
| 1  |  16  |  X  | 13/PA7 | 17/PA9 | 14/PB1, 18/PA10 | |
| 3  |  16  |  X  | 12/PA6 | 13/PA7 | |14/PB1 |
| 14 |  16  |  -  | 10,PA4, 13/PA7, 14/PB1 | | |
| 16 |  16  | X | 12/PA6 | | | |
| 17 |  16  | X | 13/PA7 | | | |

##48 Pin (?? freie GPIOs)##

**STM32F103C8T6**