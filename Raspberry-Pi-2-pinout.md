<h2 id="pinout">Išvadai (angl. pinout)</h2>
<img src="https://raw.githubusercontent.com/blahlt/notes/master/rpi2/img/pinout.jpg" />

## (DEPRECATED) Įvesčių/išvesčių (angl. pinout) valdymas
* Eksportuojam 4 įvestį/išvestį (parodys klaidą, jei toks jau buvo eksportuotas)  
`echo "4" > /sys/class/gpio/export`
* Nurodome, kad bus naudojamas kaip išvestis (angl. output)  
`echo "out" > /sys/class/gpio/gpio4/direction`
* Įjungiam išvestį  
`echo "1" > /sys/class/gpio/gpio4/value`
* Išjungiam išvestį  
`echo "0" > /sys/class/gpio/gpio4/value`
* Pažiūrime ar įvestis ar išvestis  
`cat /sys/class/gpio/gpio4/direction`
* Pažiūrime dabartinę reikšmę  
`cat /sys/class/gpio/gpio4/value`
* Deeksportujam  
`echo "4" > /sys/class/gpio/unexport`

# Naujoji GPIO sąsaja (angl. interface)
* Sudiegiam AlpineLinux paketą įvesčių/išvesčių valdymui (naudoja /dev/gpiochip*)  
`apk add libgpiod`


## Nuorodos
* https://www.kernel.org/doc/Documentation/gpio/sysfs.txt