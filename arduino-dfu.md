Arduino UNO R3 prijungiam per USB prie kompo.

I Arduino irasom nauja softa (su bet kokiu softu), kuris veiks po firmware atnaujinimo.

Uztrumpinam pinus - persijungia i DFU rezima.

Suinstaliuojam draiverius is Atmel USB DFU Programmer paketo.

Paleidziam FLIP.

   - Select a Target Device pasirenkam ATmega16U2

   - Select a Communication Medium pasirenkam USB ir spaudziam Open

   - Load HEX File pasirenkam nauja firmware ir spauziam Run (turi buti pazymeta Erase, Program, Verify)

Istraukiam ir ikisam USB laida. Viskas - uzsikraus naujas firmware su nauju kodu.

LINKS

Arduino Firmwares

https://github.com/arduino/Arduino/tree/master/hardware/arduino/firmwares/atmegaxxu2

Arduino UNO Big Joystick HID firmware

http://hunt.net.nz/users/darran/weblog/15f92/

FLIP

http://www.atmel.com/tools/FLIP.aspx

Atmel USB DFU Programmer

http://sourceforge.net/projects/dfu-programmer/files/dfu-programmer/

USB HID usage table

http://www.freebsddiary.org/APC/usb_hid_usages.php