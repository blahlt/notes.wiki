1. Parsisiunčiam SLLogicLogger iš https://github.com/sodnpoo/sllogiclogger

2. Parsisiunčiam Logic Sniffer (ols-0.9.6.1-full.tar.gz, su ols-0.9.7-full.tar.gz nepavyko nes konfiguracijoj truksta dividerio) iš http://www.lxtreme.nl/ols/

3. Parsisiunčiam lm4flash.exe iš http://stuge.se/lm4flash.exe arba išeities kodą iš https://github.com/utzig/lm4tools ir sukompiliuojam

4. Prijungaim Stellaris Launchpad per USB jungtį

5. Užprogramuojam Stellaris Launchpad: lmflash.exe sllogiclogger.bin

6. Nukopijuojam ols.profile-SLLogicLogger.cfg į ols-0.9.6.1\plugins

7. Paleidžiam run.bat iš ols-0.9.6.1 (paleidinėjant ols-0.9.7 išmete konsolėje ERROR pranešimą del blogos ols.profile-SLLogicLogger.cfg konfiguracijos)

8. LogicSniffer spaudžiame "Start capturing data from the logic analyser"

9. "OLS Capture settings" lange parenkam "Analyzer port" tą kuriuo veikia Stellaris Launchpad, "Device Type" nustatom "SLLogicLogger (Stellaris Launchpad)" ir jei paspaudus "Show Device metadata" randa įrenginį, spaudžiam Capture (Acquisition skiltyje dar galima nustatyti "Sampling Rate", o jei kuris nors parametras nekeičiamas tai viską galima pasikeisti ols.profile-SLLogicLogger.cfg faile)

**Duomenų rinkimas prasideda kai įvyksta pasikeitimas bet kuriame PORTB[0..7] įvade. PB0 ir PB1 yra apriboti iki 3.6V visi kiti PORTB įvadai suderinami su 5V.**
