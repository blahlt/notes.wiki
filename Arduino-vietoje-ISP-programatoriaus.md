<h2 id="index">Turinys</h2>
* [Arduino paruošimas](#prepare)
* [Porto keitimas](#port)
* [Schema su Atmega16](#schema-atmega16)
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

1. Einam į Device Manager

2. Prie Ports (COM & LPT) susirandam Arduino UNO R3 (COM15)

3. Spaudžiam dešinį pelės klavišą ir einam į Properties

4. Einam į Port Settings skiltį ir spaudžiam Advanced...

5. Pakeičiam COM Port Number į norimą laisvą reikšmę, pvz. COM2 ir spaudžiam OK. Likusiame lange taip pat spaudžiam OK ir turėtų matytis naujai nustatytas portas

<h2 id="schema-atmega16">Schema su Atmega16</h2>

[TODO]

<h2 id="avrdudess">AVRDUDESS</h2>

Main skiltyje

* Programmer nustatom Atmel AVR ISP
* MCU nustatom programuojamo čipo pavadinimą (šiuo atveju ATMEGA16)
* Port nustatom Arduino portą (šiuo atveju COM2)
* Boud rate nustatom 19200 (su kitomis reikšmėmis kažkodėl nepavyko paleisti)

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
