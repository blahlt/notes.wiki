1. Iš **http://www.eclipse.org** parsisiunčiam **Eclipse IDE for C/C++ Developers**

2. Išskleidžiam **eclipse-cpp-kepler-SR2-win32-x86_64.zip** į **C:\eclipseavr**

3. Paleidžiam **C:\eclipseavr\eclipse.exe**

4. **Select a workspace** pasirenkam **D:\Projects\eclipseAVR** ir spaudžiam **OK**

5. Sudiegiam **WinAVR** iš **http://winavr.sourceforge.net/**

6. **Eclipse** einame į menių **Help->Install New Software...**

7. Naujame **Install** lange į **Work with:** įrašome **http://avr-eclipse.sourceforge.net/updatesite/** ir spaudžiam **Add...**

8. Iššokusiame **Add Repository** lange į **Name:** įrašom **AVR Eclipse Plugin** ir spaudžiam **OK**

9. Uždedam varelę ant **AVR Eclipse Plugin**, spaudžiam **Next >**, **Next >**, uždedam varnelę ant **I accept the terms of the license agreement** ir spaudžiam **Finish** (jei iššoka **Security Warning** langas spaudžiam **OK**)

10. Restartuojam **Eclipse** paspausdami mygtuką **Yes**

11. Einame į meniu **File->New->C Project** (?? gal galima ir C++ Project ??)

12. Įrašom **Project name:**, pasirenkam **AVR Cross Target Application->Empty Project** tipą ir spaudžiam **Next >**

13. Nuimam varnelę nuo **Debug** ir spaudžiam **Finish** (spausti **Next >** ir pasirinkti **MCU type** ir **MCU Frequency (Hz)** nereikia, juos pasirinksim vėliau)

14. Pažymim projektą ir kontekstiniame meniu einam į **Properties**

15. Einam į **C/C++ Build->Settings** ir uždedam varneles ant **Generate Hex File for Flash Memory**, **Print Size**, **AVR Dude** (šito galim nedėti, tada po build'o nebandys automatiškai įkelti hex'o), nuimam nuo **Generate HEX file for EEPROM** ir **Generate Extended Listing (Source + generated Assembler)**, spaudžiam **Apply**

16. Einam į **AVR->AVR Dude** ir prie **Programmer configuration** spaudžiam **New...**

17. Konfiguracijos lange **Configuration name** įrašom **Arduino Programmer**, **Description** įrašom **For programming a standard Arduino**, pasirenkam **Programmer Hardware** (jei naudojam **Arduino** kaip programatorių tai renkamės **Atmel AVR ISP**, **Override default port (-P)** įrašom pvz. **COM2**, o **Override default boudrate (-b)** įrašom **19200**), spaudžiam **OK** ir **Apply**

18. Einam į **AVR->Target Hardware**, pasirenkam **MCU Type** arba jei viskas sujungta spaudžiam **Load from MCU**, nurodom **MCU Clock Frequency** ir spaudžiam **Apply**, **OK**

19. Einam **File->New->Source File**, **Source file** įrašom **main.c** ir spaudžiam **Finish**