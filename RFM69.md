# Stickpunkte-Sammlung
* [RadioHead Driver (Arduino)](http://www.airspayce.com/mikem/arduino/RadioHead/index.html)
* "The RH_RF69 driver [requires non-trivial amounts of memory](http://www.airspayce.com/mikem/arduino/RadioHead/classRH__RF69.html). … RAM requirements are … critical. Therefore, you should be vary sparing with RAM use in programs that use the RH_RF69 driver."
* [LowPowerLab](https://github.com/LowPowerLab/RFM69) ist veraltet: "… and bug fixes are found in the original repository of this library."
* Datenblätter und Breakout [bei tindie.com](https://www.tindie.com/products/modtronicsaustralia/slim-rfm69hw-breakout-board-pcb-arduino-compat/)
* [Ab 3,40€ bei Ali](http://www.aliexpress.com/wholesale?shipCountry=DE&SearchText=RFM69HW&isRtl=n&SortType=price_asc&isUnitPrice=y&isFreeShip=y) ohne Antenne
* DIO-Pins sind nicht als Port-Expander nutzbar (§5.3. Digital IO Pins Mapping)
* Der RFM69 hat AES implementiert (§5.5.5. AES). Nur nebenbei: Beim ESP8266 gibt es nur undokumentierte AES-Routinen. Mit denen könnte man aber auch NRF24L01p-Pakete verschlüsseln.
* Der RFM69 hat "unendlich" lange Pakete, der NRF24L01p nicht (§5.5.2.3.  Unlimited Length Packet Format) 

# FS20
* FS20 siehe z.B. Thread "[Raspberry Pi mit RFM69 und FS20](https://www.mikrocontroller.net/topic/369204)"
* [FS20.c](https://www.mikrocontroller.net/attachment/highlight/62605), das gesamte [FS20-Repository](https://gitlab.brokenpipe.de/ethersex-projects/popust/tree/master/fs20) scheint hier zu sein.
* [Frequenz: 868,35 MHz](https://groups.google.com/forum/#!topic/fhem-users/HAaBri3eQgk), Praktisch … kann (sie) [deutlich von der nominalen Frequenz abweichen](http://www.fhemwiki.de/wiki/CUL). 

## Lesenswert
* [Die Möglichkeiten und Grenzen des Homematic-Funksystems](http://www.techwriter.de/beispiel/diemoegl.htm)