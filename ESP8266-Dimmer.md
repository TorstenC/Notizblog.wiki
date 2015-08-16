Siehe dazu den Thread "[Funk-Dimmer und -Schalter mit ESP8266 - wer will mitbauen?](https://www.mikrocontroller.net/topic/356863)".

### Universaldimmer und Schalter

Lösungen, um mit dem ESP8266 einen Pin umzuschalten, sind trivial und haufenweise im Netz zu finden. Im ersten Schritt ist daher ein Phasen**AN**schnitt-Dimmer mit Triac in Arbeit, danach soll eine Variante mit MOSFETs oder IGBTs folgen [(Diskussion)](https://www.mikrocontroller.net/topic/357598). In alle Dimmer ist ein Energie-Zähler integriert. Die Dimmer sollen auch als Relais-Station für 868MHz-RFM69 oder NRF24L01+ verwendet werden, falls diese Funkmodule noch in das Gehäuse passen.

### MQTT Protokoll

Als bestes Protokoll für den ESP8266 hat sich in der Diskussion MQTT heraus kristallisiert. MQTT-Broker auf dem ESP8266:
* https://github.com/tuanpmt/esp_mqtt
* https://bitbucket.org/scargill/hackitt_mqtt (Peter Scargill ), siehe auch "[Home Control 2015](http://tech.scargill.net/home-control-2015/)".

Eine Alternative dazu ist [Mosquitto (auch ein MQTT broker) auf einem Raspberry Pi](http://jpmens.net/2013/09/01/installing-mosquitto-on-a-raspberry-pi/). 