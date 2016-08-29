# Pseudo- Time-Differential-Of-Arrival Direction-Finding
## Kohärenter Takt
* Beispiel für Frequenznormal: http://www.dl4jal.eu/fnormal/fnormal.html
* **Si5338**  I²C, 4 x 0.7 ps RMS; 13ps pk-pk ~10,82€ (**E**: Phase Inc/Dec; **M**: 10,82€ 1879 Stock) oder<br>
  **Si5356A** I²C, 4 x 2.0 ps RMS; 50ps pk-pk ~5,05€
* Gebrauchter "Morion Double oven OCXO MV89A 10MHz +12V" ([Ebay](http://www.ebay.de/sch/i.html?_from=R40&_sacat=0&LH_BIN=1&_nkw=OCXO+MV89A&LH_PrefLoc=2&_sop=15))<br>
* Präzisions-12V: TL780-12
* Sinus nach Rechteck z.B. TLV3502AID
* STM32F030F4P6: 24MHz = 10 /5 * 12; 28,8MHz = 24MHz / 5 * 6
* Verteilung "lange LVDS-Leitung" über SN65LVDS104
* Verteilung "kurz auf max. 9 Sticks" über 2510CGLF (1: 2,58€)
* LVDS RX/TX über USB-Kabel: FIN1027 und FIN1027 (auch preiswert bei AliExpress)

## Antennen-Umschaltung
* Ein SP6T:<br>
  „SKY13416-485LF“ (~50ct bei Mouser) oder „MASW-000105“
* Mehrere SPDT:<br>
  „AS213-92LF“ (SC-70-6, je ~50ct bei Mouser) oder<br>
  „AS169-73“ (3V≤U_HIGH≤5V, 0V≤U_LOW≤0.2V) kein „MASWSS0179“ (SOT-23-6)
* Klären: „It is better to use a reflective switch“, <br>
  siehe http://wiki.spench.net/wiki/SDRDF 
* Optional LNA z.B. BGA2866 ~23dB oder BF 998 (~50ct bei Mouser)?
* 145MHz-Bandpass nötig? Helical? SMD? <br>
  Werte berechnen z.B.: https://www-users.cs.york.ac.uk/~fisher/lcfilter <br>
  Beispiel: http://www.funcubedongle.com/?p=456