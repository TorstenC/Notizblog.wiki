# Pseudo- Time-Differential-Of-Arrival Direction-Finding
## Kohärenter Takt
* Si5338  I²C, 4 x 0.7 ps RMS; 13ps pk-pk ~10,82€ (E: Phase Inc/Dec; M: 10,82€ 1879 Stock<br>
  Si5356A I²C, 4 x 2.0 ps RMS; 50ps pk-pk ~5,05€
* Used Morion Double oven ultra precision OCXO MV89A 10MHz +12V<br>
  http://www.ebay.de/sch/i.html?_from=R40&_sacat=0&LH_BIN=1&_nkw=OCXO+MV89A&LH_PrefLoc=2&_sop=15<br>
  TL780-12
* Verteilung auf mehrere Sticks: 2510CGLF (1: 2,58€)

## Antennen-Umschaltung
* Ein SP6T:<br>
  „SKY13416-485LF“ (~50ct bei Mouser) oder<br>
  „MASW-000105“
* Mehrere SPDT:<br>
  „AS213-92LF“ (SC-70-6, je ~50ct bei Mouser) oder<br>
  „MASWSS0179“ (SOT-23-6)
* „It is better to use a reflective switch“, <br>
  siehe http://wiki.spench.net/wiki/SDRDF 
* Optional LNA z.B. BGA2866 ~23dB oder BF 998 (~50ct bei Mouser)?
* 145MHz-Bandpass nötig? Helical? SMD? <br>
  Werte berechnen: https://www-users.cs.york.ac.uk/~fisher/lcfilter <br>
  Beispiel: http://www.funcubedongle.com/?p=456


