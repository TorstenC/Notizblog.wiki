Siehe auch Thread: "[Mini-Segway-Roboter](https://www.mikrocontroller.net/topic/368640?goto=4159649#4159649)"

**Bauteile und Preise:**
* [Nidec-Stepper](http://www.nidec-sankyo.co.jp/english/product/motor/stm.html) mit 15mm Durchmesser haben ein Drehmoment von ca. 1mNm (Haltemoment 3mNm aufwärts, [Umrechner](http://www.numberfactory.com/nf_torque.html)) und kosten etwa 230ct für zwei Stepper, z.B. [1](http://www.aliexpress.com/item/-/1987383551.html), [2](http://www.aliexpress.com/item/-/32328580054.html), [3](http://www.aliexpress.com/item/-/32263346061.html), [4](http://www.aliexpress.com/item/-/1609183272.html), [5](http://www.aliexpress.com/item/-/1783791859.html)
* Solche [2€-Zeiger-Module](Zeiger-Module) als Motoren haben ebenfalls ein Drehmoment von etwa 1mNm. Vielleicht hält der Akku damit länger. Sie sind also eine Alternative für 170ct Aufpreis.
* L293D Doppel-H-Brücke ([zwei Stück für 60 Cent](http://www.aliexpress.com/snapshot/6716980675.html)): [Datenblatt](http://www.ti.com/lit/ds/symlink/l293.pdf)
* [Zwei 20mm-Reifen für 60ct](http://www.aliexpress.com/snapshot/6711147279.html)
* 6-DOF-IMU [GY-521 MPU-6050 für 150ct](http://www.aliexpress.com/snapshot/6717016347.html)
* [NRF24L01+ für 50ct](http://www.aliexpress.com/snapshot/6269895439.html) zur Fernsteuerung des 'Segway-Roboters'
* [Rhino 610mAh 3S 11.1v 20C Lipoly Pack für 500ct](http://www.hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=7308) incl. Versand
* STM32F103C8T6 MCU für ca. 130ct, [siehe Übersicht](Mikrocontroller)
* [PCB für 180ct](http://imall.iteadstudio.com/open-pcb/pcb-prototyping/im120418002.html) (12 PCBs für $14.90 + $6.43 für 'Registered Air Mail'):  
Ob ein 50cm²-Nutzen für ein 'PCB-3D-Puzzle' ausreicht, ist noch unklar. Die großen DIL-Gehäuse der L293D sollen stirnseitig an den PCB-Rändern verlötet werden, damit sie wie ein 'Stoßfänger' aussehen. 

BOM-Zwischenstand: 230 + 60 + 150 + 130 + 60 + 50 + 180 = **860ct** (13,60€ incl. Akku)  
Es kommen noch 'Hühnerfutter', Steckverbinder usw. dazu.

![](https://notizblog.files.wordpress.com/2015/06/mini-segway.jpg)  
Frank M. (ukw) fragte: ["Oder meinst Du ein Lego-Männchen, was das Ding selbstständig fahren soll?"](https://www.mikrocontroller.net/topic/368640?goto=4159649#4158753). Gesteuert wird der Segway über ein Funk-Modul, die Männchen-Idee ist aber gut. Dieses Bild hat natürlich nichts mit dem Projekt zu tun und ist nur ein _eye catcher_. 

**Andere Bauteile Zum Vergleich:**
* Diese extrem billigen [Stepper aus Autofokus-Objektiven](http://www.aliexpress.com/snapshot/6710026782.html) (vergleichbar [zu diesen](http://www.alibaba.com/product-detail/S06PM-dc-stepper-motor-for-camera_60165719282.html)) haben ein noch geringes Drehmoment (Holding Torque = 1.2g.cm = 0,1mNm).
* Bei **Bürstenmotoren** benötigt man gegenüber Schrittmotoren einen Rad-Sensor oder eine andere Art der Positionsbestimmung, sonst rollt der Segway irgendwann langsam weg, **Stichwort "self balancing robot"**, wie hier bei dem  
 - ["Balance Robot **without Wheel Sensor**"](https://www.youtube.com/watch?v=eLpIY7Tf4Vs),  
 - ["PIDDYBOT"](https://www.youtube.com/watch?v=S9BQsCDw53s),  
 - ["Eddie the balance bot"](https://www.youtube.com/watch?v=XQCCbod4Lm4) oder bei diesem  
 - ["Balancing Bot"](https://www.youtube.com/watch?v=VOS6JBykmW0)
* Getriebe-Bürstenmotor [für 75ct](http://www.aliexpress.com/item/-/32348004301.html), also 150ct pro Segway
* Getriebe-Bürstenmotor mit Reifen [für 240ct](http://www.aliexpress.com/item/-/1906061413.html), also 480ct pro Segway
* Diese 16mm-Räder [(zwei Stück für 60ct)](http://www.aliexpress.com/snapshot/6717312652.html) sind schöner, aber zu knapp für Motoren mit 15mm Durchmesser