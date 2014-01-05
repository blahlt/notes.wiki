0. Kolkas geriau naudoti [2013 Main SDK : SDK 4.5](https://github.com/blahlt/notes/wiki/Samsung-TV-JavaScript-App-%282013-Main-SDK-:-SDK-4.5%29)
1. Iš www.samsungdforum.com parsisiunciam "SDK IDE Download for Windows 64bit" (sec_tv_sdk_ide_5_0b_win64.zip) arba atinkamai pagal naudojamą operacinę sistemą.
2. Išskleidžiam į "C:\Program Files\sec_tv_sdk_ide_5_0b_win64" ir bandom paleist
	2a. Gaunam klaidą:
	------------------
		A Java Runtime Environment (JRE) or Java Development Kit (JDK)
		must be available in order to run Eclipse. No Java virtual machine
		was found after searching the following locations:
		C:\Program Files\sec_tv_sdk_ide_5_0b_win64\jre\bin\javaw.exe
		javaw.exe in your current PATH
	todėl į eclipse.ini prieš -vmargs irašom (kelias turi būti atitinkamas kur yra sudiegta JRE arba JDK):
		-vm
		C:\Program Files (x86)\Java\jre6\bin\
	2b. Gaunam klaidą:
	------------------
		Failed to load the JNI shared library "C:\Program Files (x86)\Java\jre6\bin\client\jvm.dll".
	nes tikriausiai java yra 32 bitų, o eclipse 64 bitų, todėl reikia sudiegti naują java.
	Iš http://www.java.com/en/download/manual.jsp siunčiam jre-7u45-windows-x64.exe ir sudiegiam (taip pat nebereikia įrašyti -vm rakto į eclipse.ini failą)

3. Paleidus eclipse.exe, kuriam naują projektą "File -> New -> Project...", pasirenkam "JavaScript App Project" iš "Samsung Smart TV Apps" grupės ir spaudžiam "Next >"

4. Įrašom "Project name:" pvz. "MyFirstSamsungTVApp" ir pasirenkę "1280x720" rezoliuciją spaudžiam Finish

5. Paleidžiam projektą "Run -> Run As -> 1 Samsung Smart TV Emulator" (turi būti pažymėtas projektas "Project Explorer" lange)
	5a. Gaunam klaidą:
	------------------
	Could not find a registered machine.
	Please check the Emulator setting from Samsung Smart TV Preference page.
	Einam į "Window -> Proferences", susirankam "Samsung Smart TV" grupę ir einam į Emulator, kur nurodom "Emulator Machine Name" (prieš tai turi būti parsiųstas "SDK Emulator Image for Virtual Box" (2014_Smart_TV_Emulator_5_0b.zip) iš www.samsungdforum.com ir suimportuotas į VirtualBox)

Links:

http://www.samsungdforum.com/Guide/art00011/index.html

http://www.samsungdforum.com/Guide/cod00001/index.html