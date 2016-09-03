Ziel ist eine Bibliothek für Schüler-AGs, um selbstgebaute Roboter auf ATMega328p mit 2,4HGz fernzusteuern:
* mit selbstgebauten Sendern,
* mit einer Billig-Fernbedienung (z.B. [JD-385](https://github.com/hackocopter/JD385_Documentation/tree/master/Remote%20Control) oder [Walkera, Turnigy, Skyartec, Hisky usw.](http://www.deviationtx.com/)) oder
* mit Billig-Funk-Mäusen oder Funk-Tastaturen.

Aktueller Stand des "Proof-Of-Concept" im Gist "[RF_24_Remote01.c](https://gist.github.com/TorstenC/7c02b06953d4382648d4ecbc03997076)"

… to be continued

Datenblätter:
* Nordic Semiconductor [NRF24L01+](http://www.nordicsemi.com/eng/nordic/content_download/2726/34069/file/nRF24L01P_Product_Specification_1_0.pdf)
* (Firma?) [SE8R01](https://1ae734ed-a-62cb3a1a-s-sites.googlegroups.com/site/ralphdoncaster/home/files/SE8R01_DataSheet_v1%20-%20%E5%89%AF%E6%9C%AC.pdf?attachauth=ANoY7cpOzCO2zhzhtFAXq2A8ZjFpvcP_U-N-9soDmxoLWJrAaTyNb92y9LY73lL2bcDsOLXlDD_MdofI3Q6msDAEaooxqCUzvTJdm_4ehUPPDMFnOV5fqnI0_NAB9gjPUyMNnP7qx7_jadL2PVTHj_MWiRh55hvvUAq6Mck6OLOwiWGfbrjCLhLoafObHY8-5mzakVfdfuIVy4Z9RBcdPFG4aPZkRjFeHS0HrjOJTfn_yA9pas_X_U9w9W-r9hgkaKPt3qibmvdKyG6ekVp6x7u-M4MsOSRtuA%3D%3D&attredirects=0)
* Beken [BK2421](https://halckemy.s3.amazonaws.com/uploads/document/file/1337/Beken-BK2421.pdf) = RFM70 ([Pollin](http://www.pollin.de/shop/dt/MDU4OTgxOTk-))
* Beken [BK2423](http://www.inhaos.com/uploadfile/otherpic/BK2423%20Datasheet%20v2.0.pdf)
* Silicon Labs(?) [Si24R1](https://1ae734ed-a-62cb3a1a-s-sites.googlegroups.com/site/ralphdoncaster/home/files/SI24R1%281%29.pdf?attachauth=ANoY7cq3tV-UjgDtUtntqtcOPebn1mGvSqafNrUJ0m-u2pfRY2eZl3J36fRTVFvNNmC0TrlbZEOXeFouK8EeQjuPujKd91We5e6Hp5_4nNxPYXoUpMsHPrjymuAkcWGsPFuW04zwxkRC3z4KRiLz1AAoXPyB2N-au-Y8OhL7Q4B4VY1npUIlI5bt0teQURZparIPAm1f-Mm1bgwPvqUQGNfxgdy7nDRXVJIK0VdGZe3o8phUAABI1zM%3D&attredirects=0)
* evt. BK2425, XN297, LT8900, CC1101, CC2500, NRF905 usw. (?)