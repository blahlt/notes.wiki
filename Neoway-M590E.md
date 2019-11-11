Neoway M590E GSM/GPRS

<table>
<tr><th>CP2101</th><th></th><th>NEO M590E</th><th></th><th>External 5V 2A Power Supply</th></tr>
<tr><td>GND</td><td>&lt;-&gt;</td><td>GND</td><td>&lt;-&gt;</td><td>GND</td></tr>
<tr><td></td><td></td><td>RING (N.C.)</td><td><td></td></td></tr>
<tr><td>RX</td><td>&lt;-&gt;</td><td>TXD</td><td></td><td></td></tr>
<tr><td>TX</td><td>&lt;-&gt;</td><td>RXD</td><td></td><td></td></tr>
<tr><td></td><td></td><td>5V</td><td>&lt;-&gt;</td><td>5V</td></tr>
<tr><td></td><td></td><td>GND (sujungiam su BOOT)</td><td></td><td></td></tr>
<tr><td></td><td></td><td>BOOT (sujungiam su GND)</td><td></td><td></td></tr>
<table>

[CP2101 drivers](https://github.com/blahlt/notes/tree/master/cp210x)

1. Pasileidus **PuTTY** nustatome **Serial line** (CP2101 COM porto numeris), **Speed:** 9600 ir **Connection type:** Serial ir spaudžiam **Open**  
![](https://raw.githubusercontent.com/blahlt/notes/master/m590e/img/00.jpg)

2. Jei konsolę rašo tik **MODEM:STARTUP** tai tikėtina, kad neužtenka maitinimo šaltinio srovės (tik CP2101 neužtenka, reikia išorinio maitinimo šaltinio)  
![](https://raw.githubusercontent.com/blahlt/notes/master/m590e/img/01.jpg)

3. Jei su maitinimu viskas gerai po **MODEM:STARTUP** po keletos sekundžių turi pasirodyti **+PBREADY** užrašas. **+PBREADY** (Phonebook is ready) reiškia, kad SIM kortelė paruošta.  
![](https://raw.githubusercontent.com/blahlt/notes/master/m590e/img/02.jpg)

4. Rašome komandą **AT** ir turime gauti atsakymą **OK**:
```
MODEM:STARTUP

+PBREADY
AT
OK
```

---
Naudingos komandos
=
<table>
<tr>
<td>AT+CPAS</td>
<td>Parodo dabartinė modulio būseną. Galimos reikšmės:<br/>
0: ready (modulis gali vykdyti AT komandas);<br/>
2: unknown (nežinoma modulio būsena);<br/>
3: ringing (modulis gali vykdyti AT komandas, bet modulis gauna įeinantį skambutį);<br/>
4: call in progress (modulis gali vykdyti AT komandas, bet modulis atlieka skambinimą arba turi atsilieptą skambutį);<br/>
5: asleep (modulis poilsio rėžime).<br/>
</td>
</tr>
<tr>
<td>AT+CREG?</td>
<td>Parodo registracijos prie tinklo statusą. Jei komandos atsakymas "+CREG: 0,1" tai reiškia, kad modulis sėkmingai prisiregistravo prie tinklo.</td>
</tr>
<tr>
<td>AT+CMEE=[&lt;n&gt;]</td>
<td>Išjungia arba įjungia klaidos pranešimų rodymą (naudinga įjungti bandant modulį)<br/>
&lt;n&gt;:<br/>
0: Išjungia klaidų rodymą. Įvykus klaidai rodomas tik pats klaidos faktas (pvz.: ERROR);<br/>
1: Įjungiamas klaidų rodymas. Įvykus klaidai parodomas klaidos numeris (pvz.: +CME ERROR: 3);<br/>
2: Įjungiamas klaidų rodymas. Įvykus klaidai parodomas klaidos pranešimas (pvz.: +CME ERROR: operation not allowed).<br/>
</td>
</tr>
<tr>
<td>AT+CMEE?</td>
<td>Parodo klaidos pranešimų nustatymo reikšmę (galimas reikšmes žiūrėti prie AT+CMEE)</td>
</tr>
<tr>
<td>AT+CSG</td>
<td>Parodo signalo stiprumą. Atsakymas turėtų būti pvz. "+CSQ: 29,0". Pagal modulio aprašymą 29 yra puikus signalo stiprumas. Su 17.2 dar galima išsiųsti SMS, bet 16.3 dB žinutės siuntimas nebepavyksta.</td>
</tr>
</table>

Links:
* http://www.wzona.info/2017/04/pigus-gsm-modulis-neoway-m590e.html
* https://www.shortn0tes.com/2016/10/application-of-neoway-m590-remote.html
* Encode SMS in PDU (Protocol Data Unit) mode - https://www.developershome.com/sms/cmgsCommand4.asp)