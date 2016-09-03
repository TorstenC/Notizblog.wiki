Ziel ist eine Bibliothek für Schüler-AGs, um selbstgebaute Roboter auf ATMega328p mit 2,4HGz fernzusteuern:
* mit selbstgebauten Sendern,
* mit einer Billig-Fernbedienung (z.B. [JD-385](https://github.com/hackocopter/JD385_Documentation/tree/master/Remote%20Control) oder [Walkera, Turnigy, Skyartec, Hisky usw.](http://www.deviationtx.com/)) oder
* mit Billig-Funk-Mäusen ([Tipps bitte hier](https://www.mikrocontroller.net/topic/357076?goto=4704589#4704589)) oder Funk-Tastaturen.

Das aktuelle "Proof-Of-Concept" befindet sich im Gist "[RF_24_Remote01.c](https://gist.github.com/TorstenC/7c02b06953d4382648d4ecbc03997076)"

… to be continued

### Datenblätter
* Nordic Semiconductor [NRF24L01+](http://www.nordicsemi.com/eng/nordic/content_download/2726/34069/file/nRF24L01P_Product_Specification_1_0.pdf)
* (Firma?) [SE8R01](https://sites.google.com/site/ralphdoncaster/home/files/SE8R01_DataSheet_v1%20-%20%E5%89%AF%E6%9C%AC.pdf?attredirects=0)
* Beken [BK2421](https://halckemy.s3.amazonaws.com/uploads/document/file/1337/Beken-BK2421.pdf) = RFM70 ([Pollin](http://www.pollin.de/shop/dt/MDU4OTgxOTk-))
* Beken [BK2423](http://www.inhaos.com/uploadfile/otherpic/BK2423%20Datasheet%20v2.0.pdf)
* Silicon Labs(?) [Si24R1](https://sites.google.com/site/ralphdoncaster/home/files/SI24R1(1).pdf?attredirects=0)
* evt. BK2425, XN297, LT8900, CC1101, CC2500, NRF905 usw. (?)