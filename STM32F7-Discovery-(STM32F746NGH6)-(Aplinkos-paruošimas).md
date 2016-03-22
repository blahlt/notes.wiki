<img src="https://raw.githubusercontent.com/blahlt/notes/master/stm32f7disco/img/stm32f746g-disco.jpg" />

<h2>STM32F7 Discovery (STM32F746NGH6) (Aplinkos paruošimas)</h2>

0. Iš https://launchpad.net/gcc-arm-embedded/+download parsisiunčiam **GCC ARM Embedded** (gcc-arm-none-eabi-5_2-2015q4-20151219-win32.exe) ir sudiegiam (paskutiniame žingsnyje pažymim **Add path to environment variable**)
0. Iš http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html parsisiunčiam **Java Runtime Environment** (jre-8u74-windows-x64.exe) ir sudiegiam
0. Iš https://www.eclipse.org/downloads/ parsisiunčiam **Eclipse IDE for C/C++ Developers** (eclipse-cpp-mars-1-win32-x86_64.zip) ir išskleidžiam į **C:\eclipse**
0. Iš http://gnuwin32.sourceforge.net/packages/make.htm parsisiunčiam **Make for Windows** (make-3.81.exe), sudiegiam ir pridedam prie **PATH**:
	0. Einam į **Control Panel**->**System and Security**->**System** ir spaudžiam ant **Advanced system settings**
	0. Einam į **Advanced** skiltį ir spaudžiam **Environment Variables...**
	0. **System Variables** skiltyje, pažymim **Path** ir spaudžiam **Edit...**
	0. Pridedam **;C:\Program Files (x86)\GnuWin32\bin** reikšmę ir spaudžiam **OK**, **OK**, **OK**
0. Iš http://gnuwin32.sourceforge.net/packages/coreutils.htm parsisiunčiam **CoreUtils for Windows** (coreutils-5.3.0.exe) ir sudiegiam
0. Iš https://github.com/gnuarmeclipse/openocd/releases parsisiunčiam **OpenOCD** (gnuarmeclipse-openocd-win64-0.10.0-201601101000-dev-setup.exe) (su 0.9.0 versija ir ankstesnėmis neveikia) ir sudiegiam
0. Iš http://www.st.com/web/en/catalog/tools/PF258168 parsisiunčiam **STM32 ST-LINK utility** (stsw-link004.zip -> STM32 ST-LINK Utility v3.8.0.exe) ir sudiegiam (su tvarkyklėmis)
0. Iš http://gnuarmeclipse.github.io/developer/releases/ parsisiunčiam **GNU ARM Eclipse plug-ins** (ilg.gnuarmeclipse.repository-2.11.3-201602101653.zip)
0. Paleidžiam **Eclipse** ir einame į meniu **Help**->**Install New Software...**, spaudžiame **Add...**, naujame lange spaudžiam **Archive...**, pasirenkam **ilg.gnuarmeclipse.repository-2.11.3-201602101653.zip** failą, spaudžiam **OK**, uždedam varneles ant **Cross Compiler**, **Generic Cortex-M Project Template**, **OpenOCD Debugging** spaudžiam **Next >**, **Next >**, **Finish** ir perkraunam **Eclipse**