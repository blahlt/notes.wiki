0. Geriau naudoti [2014 Main SDK : SDK 5.1](https://github.com/blahlt/notes/wiki/Samsung-TV-JavaScript-App-%282014-Main-SDK-:-SDK-5.1%29)
1. Iš www.samsungdforum.com parsisiunčiam "SDK IDE Download for Windows 64bit" (Samsung_Smart_TV_SDK_IDE_4_5_Windows_64.zip) arba atinkamai pagal naudojamą operacinę sistemą ir išskleidžiam į "C:\Program Files\Samsung_Smart_TV_SDK_IDE_4_5_Windows_64bit"
2. Taip pat parsisiunčiam emuliatorių "SDK Emulator Image for Virtual Box" (2013_Smart_TV_Emulator_4_5.zip) ir paleisdami 2013_Smart_TV_Emulator_4_5.ova suimportuojam į VirtualBox (turi būti suinstaliuotas VirtualBox iš https://www.virtualbox.org/, o prieš paspaudžiant Import dar galima pakeisti CPU reikšmę į 1)
3. VirtualBox'e spaudžiam dešinį ant 2013_Smart_TV_Emulator_4_5 virtualios mašinos ir einam į Settings..., o atsidariusiame lange į "Shared Folders" skiltį ir nustatom egzistuojantį "Apps" aplanką.
4. Paleižiam eclipse.exe iš "C:\Program Files\Samsung_Smart_TV_SDK_IDE_4_5_Windows_64bit" paspaudus dešinį ir pasirinkus "Run as administrator"
5. Pasileidus "Samsung Smart TV SDK - Eclipse" einam į meniu "Samsung Smart TV SDK -> Create Samsung Smart TV JavaScript App Project", sutinkam su licenzijos sąlygomis pažymėdami "I accept the terms of the license agreements" ir spaudžiam "Finish"
6. Dar kartą einam "Samsung Smart TV SDK -> Create Samsung Smart TV JavaScript App Project", įrašom "Project Name:" pvz. "MyApp001", paliekam pažymėta "Use default location", nurodom "Resolution" į "1280x720" ir spaudžiam "Finish"
7. Einam į meniu "Samsung Smart TV SDK -> Run Samsung Smart TV Emulator" ir palaukiam kol pasileis virtuali mašina su naująją programėlę.
8. Ant pulto dešinėje spaudžiam "SMART HUB" ir pasirodo visos programėlės

! Kad nereiktų kaskart paleidinėti emuliatoriaus, pakeitus programėlės kodą, emuliatoriuje reikia tiesiog paspausti "Refresh" mygtuką esantį emuliatoriaus ekrano viršuje.