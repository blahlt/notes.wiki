**Dėmesio**: Atnaujinant į **V2.J37.S7** išmetė klaidos pranešimą **V2.J37.S7 upgrade error**, bet bandant antrą kartą viskas suveikė ir sukėlė firmware.

1. Jei jungiantis prie mikrokontrolerio per ST-LINK v2 pradėjo rodyti pranešimą apie pasenusią firmware tai galima ją atnaujinti  
<img src="https://raw.githubusercontent.com/blahlt/notes/master/stlinkv2update/img/01.jpg" />

2. Einam į menių **ST-LINK**->**Firmware update** per meniu ir gauname klaidos pranešimą  
<img src="https://raw.githubusercontent.com/blahlt/notes/master/stlinkv2update/img/02.jpg" />

3. Einam į menių **Target**->**Settings...**  
<img src="https://raw.githubusercontent.com/blahlt/notes/master/stlinkv2update/img/03.jpg" />

4. Pakeiciam **Port** nustatymus iš **SWD** į **JTAG**  
<img src="https://raw.githubusercontent.com/blahlt/notes/master/stlinkv2update/img/04.jpg" />

5. Gaunam klaidos pranešimą ir spaudžiam **OK**  
<img src="https://raw.githubusercontent.com/blahlt/notes/master/stlinkv2update/img/05.jpg" />

6. Atjungiam ir prijungiam iš naujo **ST-LINK v2**

7. Einam į menių **ST-LINK**->**Firmware update**, spaudžiame **Device connect**, po to **Yes >>>>**  
<img src="https://raw.githubusercontent.com/blahlt/notes/master/stlinkv2update/img/06.jpg" />

8. Atsinaujina firmware  
<img src="https://raw.githubusercontent.com/blahlt/notes/master/stlinkv2update/img/07.jpg" />

8. Per menių **Target**->**Settings...** vėl nustatom **Port** reikšmę į **SWD**
