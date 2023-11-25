<h2 id="pinout">Išvadai (angl. pinout)</h2>
<img src="https://raw.githubusercontent.com/blahlt/notes/master/rpi2/img/pinout.jpg" />

## Įvesčių/išvesčių (angl. pinout) valdymas
1. Eksportuojam 4 įvestį/išvestį (parodys klaidą, jei toks jau buvo eksportuotas)  
`echo "4" > /sys/class/gpio/export`
2. Nurodome, kad bus naudojamas kaip išvestis (angl. output)  
`echo "out" > /sys/class/gpio/gpio4/direction`
3. Įjungiam išvestį  
`echo "1" > /sys/class/gpio/gpio4/value`
4. Išjungiam išvestį  
`echo "0" > /sys/class/gpio/gpio4/value`
