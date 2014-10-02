<img src="https://raw.github.com/blahlt/notes/master/arduino%20isp/img/201401131830%20atmega8.jpg" />

Gamykliniai saugiklių nustatymai (angl. fuse settings): lfuse: 0xe1, hfuse: 0xd9

Kad veiktų su 16MHz kristalu (angl. crystal) reikia nustatyti: lfuse: 0xff, hfuse: 0xc9
* Virš 8MHz reikia įjungti CKOPT (datasheet 27 psl.)
* Įjungiam maksimalų paleidimo (start-up) laiką, nes nežinom kiek "švarus" maitinimas

Kad veiktų su 8MHz vidiniu generatorium (angl. internal oscillator) reikia nustatyti: lfuse: 0xe4, hfuse: 0xd9