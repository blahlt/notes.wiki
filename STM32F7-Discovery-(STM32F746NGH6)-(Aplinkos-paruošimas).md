<img src="https://raw.githubusercontent.com/blahlt/notes/master/stm32f7disco/img/stm32f746g-disco.jpg" />

<h2>STM32F7 Discovery (STM32F746NGH6) (Aplinkos paruošimas)</h2>

0. Iš https://launchpad.net/gcc-arm-embedded/+download parsisiunčiam **GCC ARM Embedded** (gcc-arm-none-eabi-5_2-2015q4-20151219-win32.exe) ir sudiegiam (paskutiniame žingsnyje pažymim **Add path to environment variable**)
0. Iš http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html parsisiunčiam **Java Runtime Environment** (jre-8u74-windows-x64.exe) ir sudiegiam
0. Iš https://www.eclipse.org/downloads/ parsisiunčiam **Eclipse IDE for C/C++ Developers** (eclipse-cpp-mars-1-win32-x86_64.zip) ir išskleidžiam į **C:\eclipse**
0. Iš http://gnuwin32.sourceforge.net/packages/make.htm parsisiunčiam **Make for Windows** (make-3.81.exe), sudiegiam ir pridedam prie **PATH**:
	0. Einam į **Control Panel**->**System and Security**->**System**
	0. Einam į **Advanced** skiltį ir spaudžiam **Environment Variables...**
	0. **System Variables** skiltyje, pažymim **Path** ir spaudžiam **Edit...**
	0. Pridedam **;C:\Program Files (x86)\GnuWin32\bin** reikšmę ir spaudžiam **OK**, **OK**, **OK**
0. Iš http://gnuwin32.sourceforge.net/packages/coreutils.htm parsisiunčiam **CoreUtils for Windows** (coreutils-5.3.0.exe) ir sudiegiam
0. Iš https://github.com/gnuarmeclipse/openocd/releases parsisiunčiam **OpenOCD** (gnuarmeclipse-openocd-win64-0.10.0-201601101000-dev-setup.exe) (su 0.9.0 versija ir ankstesnėmis neveikia) ir sudiegiam
0. Iš http://www.st.com/web/en/catalog/tools/PF258168 parsisiunčiam **STM32 ST-LINK utility** (stsw-link004.zip -> STM32 ST-LINK Utility v3.8.0.exe) ir sudiegiam (su tvarkyklėmis)
0. Iš http://gnuarmeclipse.github.io/developer/releases/ parsisiunčiam **GNU ARM Eclipse plug-ins** (ilg.gnuarmeclipse.repository-2.11.3-201602101653.zip)
0. Paleidžiam **Eclipse** ir einame į meniu **Help**->**Install New Software...**, spaudžiame **Add...**, naujame lange spaudžiam **Archive...**, pasirenkam **ilg.gnuarmeclipse.repository-2.11.3-201602101653.zip** failą, spaudžiam **OK**, uždedam varneles ant **Cross Compiler**, **Generic Cortex-M Project Template**, **OpenOCD Debugging** spaudžiam **Next >**, **Next >**, **Finish** ir perkraunam **Eclipse**
0. Einam į **File**->**New**->**C++ Project**
	0. Įrašom **Project name**
	0. **Project type** pasirenkam **Executable**->**Hello World ARM Cortex-M C/C++ Project** ir spaudžiam **Next >**
	0. Nustatom **Processor core: Cortex-M7**, **Clock (Hz): 8000000**, **Flash size (kB): 1024**, **RAM size (kB): 320** ir spaudžiam **Next >**
	0. **Vendor CMSIS name** įrašom **stm32f7xx** ir spaudžiam **Next >**, **Next >** ir **Finish**
0. Projekte atsidarome **ldscripts**->**mem.ld** ir pakeičiam eilutę **FLASH (rx) : ORIGIN = 0x00000000, LENGTH = 1024K** į **FLASH (rx) : ORIGIN = 0x08000000, LENGTH = 1024K**
0. Padarom **Build Project**
0. Prijungiam **STM32F7 Discovery** prie kompiuterio per USB (USB ST-LINK jungtis)
0. Einam į **Run**->**Debug Configurations...** ir sukuriam naują konfigūraciją pažymėję **GDB OpenOCD Debugging**
	0. **Main** skiltyje **C/C++ Application** spaudžiam ant **Search Project...** ir nurodom projekto **.elf** failą (.elf failas atsiranda tik po build)
	0. **Debugger** skiltyje **Executable** nurodom **${openocd_path}/${openocd_executable}**, o **Config options** įrašom konfigūraciją **-s "${openocd_path}/../scripts" -f "${openocd_path}/../scripts/board/stm32f7discovery.cfg"**
	0. Spaudžiam **Apply** ir **Debug** (pagamins .hex failą, įrašys .hex failą, paleis debuggerį ir sustos ties main() metodu)