<h2 id="index">Turinys</h2>
* [Arduino paruošimas](#prepare)
* [Porto keitimas](#port)
* [Schema](#schema)
* [AVRDUDESS](#avrdudess)
* [avrdude](#avrdude)
* [Nuorodos](#links)

<h2 id="prepare">Arduino paruošimas</h2>

1. Prijungiam Arduino UNO R3 per USB prie kompiuterio

2. Pasiledžiam Arduino Software (daryta su 1.5.2)

3. Tools->Board pasirenkam Arduino Uno

4. Tools->Serial Port pasirenkam teisingą prievadą

4. Užsikraunam projektą File->Examples->ArduinoISP

5. Įrašom naują programą File->Upload

<h2 id="port">Porto keitimas</h2>

Jei Arduino veikia ant aukšto porto numerio, pvz. COM15 reikia jį pakeisti žemesniu:

<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201308262220%20port1.jpg" />

Einam į Device Manager 

Prie Ports (COM & LPT) susirandam Arduino UNO R3 (COM15)

Spaudžiam dešinį pelės klavišą ir einam į Properties

<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201308262220%20port2.jpg" />

Einam į Port Settings skiltį ir spaudžiam Advanced...

<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201308262220%20port3.jpg" />

<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201308262220%20port4.jpg" />

Pakeičiam COM Port Number į norimą laisvą reikšmę, pvz. COM2 ir spaudžiam OK

<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201308262220%20port5.jpg" />

Likusiame lange taip pat spaudžiam OK

<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201308262220%20port6.jpg" />

ir turėtų matytis naujai nustatytas portas

<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201308262220%20port7.jpg" />

<h2 id="schema">Schema</h2>

* Tarp Arduino UNO R3 GND ir RESET turi būti 10uF kondensatorius

#### Atmega8 <a target="_blank" href="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201401131830%20atmega8.jpg">►</a>

<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201405122148%20scheme.jpg" />

<table>
  <tr>
    <th></th>
    <th>Atmega8 pin'as</th>
    <th>Arduino pin'as</th>
  </tr>
  <tr>
    <td>MOSI</td>
    <td>17 (PB3)</td>
    <td>11</td>
  </tr>
  <tr>
    <td>MISO</td>
    <td>18 (PB4)</td>
    <td>12</td>
  </tr>
  <tr>
    <td>SCK</td>
    <td>19 (PB5)</td>
    <td>13</td>
  </tr>
  <tr>
    <td>/RESET</td>
    <td>1 (PC6)</td>
    <td>10</td>
  </tr>
  <tr>
    <td>VCC</td>
    <td>7</td>
    <td>5V</td>
  </tr>
  <tr>
    <td>GND</td>
    <td>8</td>
    <td>GND</td>
  </tr>
</table>

#### Atmega16 <a target="_blank" href="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201308262252%20atmega16.jpg">►</a>

<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201309122029%20scheme.jpg" />

<table>
  <tr>
    <th></th>
    <th>Atmega16 pin'as</th>
    <th>Arduino pin'as</th>
  </tr>
  <tr>
    <td>MOSI</td>
    <td>6 (PB5)</td>
    <td>11</td>
  </tr>
  <tr>
    <td>MISO</td>
    <td>7 (PB6)</td>
    <td>12</td>
  </tr>
  <tr>
    <td>SCK</td>
    <td>8 (PB7)</td>
    <td>13</td>
  </tr>
  <tr>
    <td>/RESET</td>
    <td>9</td>
    <td>10</td>
  </tr>
  <tr>
    <td>VCC</td>
    <td>10</td>
    <td>5V</td>
  </tr>
  <tr>
    <td>GND</td>
    <td>11</td>
    <td>GND</td>
  </tr>
</table>

<h2 id="avrdudess">AVRDUDESS</h2>

Main skiltyje

* Programmer nustatom Atmel AVR ISP
* MCU nustatom programuojamo čipo pavadinimą (šiuo atveju ATMEGA16)
* Port nustatom Arduino portą (šiuo atveju COM2)
* Boud rate nustatom 19200 (su kitomis reikšmėmis kažkodėl nepavyko paleisti)

<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201308262218%20avrdudess.jpg" />

<h2 id="avrdudes">avrdude</h2>

avrdude galima parsisiųsti kartu su WinAVR įrankių rinkiniu

Norint pratestuoti ar viskas veikia, galima paleisti komandą:

avrdude.exe -p m16 -b 19200 -c avrisp -P com2

<h2 id="links">Nuorodos</h2>

AVRDUDESS programa
* http://blog.zakkemble.co.uk/avrdudess-a-gui-for-avrdude/

WinAVR
* http://winavr.sourceforge.net/

* http://reprap.org/wiki/Burning_the_Sanguino_Bootloader_using_Arduino_as_ISP
* http://forum.elektronika.lt/viewtopic.php?t=85335
