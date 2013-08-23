<h2 id="index">Turinys</h2>
* [Nestandartinio firmware įrašymas ir standartinio firmware atstatymas](#newfirmware)
* [Nuorodos](#links)

<h2 id="newfirmware">Nestandartinio firmware įrašymas ir standartinio firmware atstatymas</h2>

1. Prijungiam Arduino UNO R3 per USB prie kompiuterio

2. Jei rašom naują firmware, tai dabar įrašom naują softą (pvz, joystick'o <a href="https://raw.github.com/blahlt/notes/master/arduino%20dfu/dwn/joystick_usb_demo.ino" target="_blank">►</a>), kuris veiks po firmware įrašymo. Jei atstatinėjam standartini Arduino firmware <a href="https://github.com/blahlt/notes/blob/master/arduino%20dfu/img/201308232115%20arduino%20icon.jpg" target="_blank">►</a> galim nieko nerašyi, nes tai galėsim atlikti vėliau

3. Užtrumpinam pin'us <a href="https://raw.github.com/blahlt/notes/master/arduino%20dfu/img/201308232027%20dfupins.jpg" target="_blank">►</a>. Arduino reset'insis ir užsikraus į DFU režimą <a href="https://github.com/blahlt/notes/blob/master/arduino%20dfu/img/201308232114%20dfu%20icon.jpg" target="_blank">►</a>

4. Jei reikia suinstaliuojam draiver'ius iš Atmel USB DFU Programmer paketo

5. Paleidžiam Flip (daryta su Flip 3.4.7 for Windows)

6. Device->Select... ir pasirenkam ATmega 16U2 (priklauso nuo to kas stovi Arduino plokštėje)

7. Settings->Communication->USB ir spaudžiam Open

8. File->Load HEX File... pasirenkam norimą firmware (pvz, joystick'o <a href="https://raw.github.com/blahlt/notes/master/arduino%20dfu/dwn/Arduino-big-joystick.hex" target="_blank">►</a>), o jei norim atstatyti standartinį firmware pasirenkam Arduino-usbserial-atmega16u2-Uno-Rev3.hex <a href="https://raw.github.com/blahlt/notes/master/arduino%20dfu/dwn/Arduino-usbserial-atmega16u2-Uno-Rev3.hex" target="_blank">►</a>

9. Pažymim (jei nėra pažymeta) Erase, Program, Verify ir spaudžiam Run <a href="https://github.com/blahlt/notes/blob/master/arduino%20dfu/img/201308232112%20run.jpg" target="_blank">►</a>. Jei viskas gerai turėtų užsidegti žalios švieselės <a href="https://github.com/blahlt/notes/blob/master/arduino%20dfu/img/201308232113%20ok.jpg" target="_blank">►</a>

8. Atjungus ir vėl prijungus USB laidą Arduino užsikraus su nauju firmware

<h2 id="links">Nuorodos</h2>

Arduino Firmwares
* https://github.com/arduino/Arduino/tree/master/hardware/arduino/firmwares/atmegaxxu2

Arduino UNO Big Joystick HID firmware
* http://hunt.net.nz/users/darran/weblog/15f92/

FLIP programa
* http://www.atmel.com/tools/FLIP.aspx

Atmel USB DFU programatorius (galima naudoti vietoj FLIP)
* http://sourceforge.net/projects/dfu-programmer/files/dfu-programmer/

USB HID prietaisų lentelė
* http://www.freebsddiary.org/APC/usb_hid_usages.php