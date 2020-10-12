<h2 id="index">Turinys</h2>

* [Apie CRC (Cyclic Redundancy Check)](#aboutcrc)
* [CRC-1](#crc1)
* [CRC aritmetika](#crcarithmetic)
* [CRC skaičiavimas](#crccalculate)
* [Paprasta CRC algoritmo implementacija](#crcsimplealgorithm)
* [CRC skaičiavimas naudojant lentelę](#crccalculatetable)
* [CRC algoritmo implementacija naudojant lentelę](#crctablealgorithm)
* [Nuorodos](#crclinks)

<h2 id="aboutcrc">Apie CRC (Cyclic Redundancy Check)</h2>
CRC yra kontrolinės sumos (checksum) metodas, naudojamas aptikti duomenų (pvz. duomenų perdavimo) klaidas. Norint patikrinti ar duomenys yra perduodami neiškraipyti - kartų su duomenimis yra perduodama ir kontrolinė suma (apskaičiuojama iš normų perduoti duomenų). Perduodant duomenis su kontroline suma pilnas duomenų srautas įgauna tokia forma: &lt; _norimi perduoti duomenys_ &gt;&lt; _kontrolinė suma apskaičiuota iš norimų perduoti duomenų_ &gt;.

Kiekvienas CRC metodas turi jį atitinkantį polinomą (CRC metodo pavadinime bitų skaičius tik nurodo vienanarių kiekį, bet ne jų koeficientus, todėl prieš skaičiuojant išsiaiškinti pagal kokį polinomą reikia atlikti skaičiavimus. Pavyzdžiui CRC-3 gali naudoti bet kokį x<sup>3</sup>+a<sub>2</sub>x<sup>2</sup>+a<sub>1</sub>x<sup>1</sup>+a<sub>0</sub>x<sup>0</sup> = x<sup>3</sup>+a<sub>2</sub>x<sup>2</sup>+a<sub>1</sub>x+1 formos polinomą, kur a<sub>i</sub> gali būti 0 arba 1 (aukčiausias koeficientas visada bus 1) t.y. _teoriškai_ ir x<sup>3</sup>+1 ir x<sup>3</sup>+x<sup>2</sup>+x+1 gali būti naudojamas CRC-3 skaičiavime).

<h2 id="crc1">CRC-1</h2>

Paprasčiausias (taip pat ir mažiausiai patikimas) CRC metodas aptikti perdavimo klaidas yra CRC-1. Visa CRC-1 yra perduodamų duomenų gale pridėti bitą, kuris naudojamas kaip kontrolinė suma. CRC-1 gali būti dviejų tipų: lyginis ir nelyginis. Kai naudojamas lyginis CRC-1 skaičiavimas - kontrolinės sumos bito reikšmė yra "1" (loginis vienetas) tik tuo atveju, jei "1" (loginių vienetų) skaičius yra nelyginis (į skaičiavimą neįtraukiamas kontrolinės sumos bitas). Jei "1" (loginių vienetų) skaičius yra lyginis - kontrolinės sumos bito reikšmę yra "0" (loginis nulis). Nelyginio CRC-1 atveju viskas atvirkčiai: kontrolinio bito reikšmę yra "1" (loginis vienetas) kai "1" (loginių vienetų) skaičius lyginis ir "0" (loginis nulis) kai - nelyginis. Lyginis CRC-1 yra specialus CRC atvejis, kur vieno bito kontrolinė suma apskaičiuojama pagal x+1 polinomą.

<table>
  <tr>
    <th rowspan="2">9 bitai duomenų</th>
    <th rowspan="2">"1" (loginių vienetų) suma</th>
    <th colspan="2">perduodami duomenys su kontroline suma (10 bitų)</th>
  </tr>
  <tr>
    <th>lyginis</th>
    <th>nelyginis</th>
  </tr>
  <tr>
    <td>000000000</td>
	<td>0</td>
	<td>000000000<b>0</b></td>
	<td>000000000<b>1</b></td>
  </tr>
  <tr>
    <td>1011001001</td>
	<td>5</td>
	<td>1011001001<b>1</b></td>
	<td>1011001001<b>0</b></td>
  </tr>
  <tr>
    <td>1110101100</td>
	<td>6</td>
	<td>1110101100<b>0</b></td>
	<td>1110101100<b>1</b></td>
  </tr>
  <tr>
    <td>1111111111</td>
	<td>9</td>
	<td>1111111111<b>1</b></td>
	<td>1111111111<b>0</b></td>
  </tr>
</table>


<h2 id="crcarithmetic">"CRC aritmetika"</h2>
Dviejų skaičių sudėtis "CRC aritmetikoje" yra lygiai tokia pat kaip paprasta binarinė sudėtis tik rezultatas turi būti moduliu 2. Paprastai tariant, tai reiškia, kad kiekviena atitinkama bitų pora duoda atitinkamą rezultatą, kuris neįtakoja kitų bitų rezultato. Atitinkami bitai sudedami pagal tokias taisykles:

<pre>
0+0=0
0+1=1
1+0=1
1+1=0 (bet ne 10<sub>2</sub> = 2<sub>10</sub>, nes 2<sub>10</sub> mod 2<sub>10</sub> = 0)
</pre>

Pavyzdžiui:

<pre>
 10110101011
+10010011100
 ===========
 00100110111
</pre>

Atimtis atliekama analogiškai vadovaujantis tokia logika:

<pre>
0-0=0
0-1=1 (!)
1-0=1
1-1=0
</pre>

Pavyzdžiui:

<pre>
 10110101011
-10010011100
 ===========
 00100110111
</pre>

Kaip matosi iš pavyzdžiu, sudėtis ir atimtis "CRC aritmetikoje" atitinka XOR operaciją, kuri yra pati sau atvirkštinė operacija.

Apibrėžus sudėti, nesunku atlikti daugybos ir dalybos veiksmus:

Daugyba:

<pre>
1001 x 1011 = 1010011
</pre>

<pre>
   1001
  x1011
=======
   1001
  1001.
 0000..
1001...
=======
1010011
</pre>

Dalyba:

<pre>
100110 / 101 = 1011 ir liekana 1
</pre>

<pre>
     1011
     ======
101) 100110
     101,,.
     ====,.
      011,.
      000,.
      ====.
       111.
       101.
       ====
        100
        101
        ===
          1 - liekana
</pre>

<h2 id="crccalculate">CRC skaičiavimas</h2>
CRC skaičiavimas yra ne kas kita kaip "CRC aritmetikos" dalyba. Prieš atliekant skaičiavimus yra pasirenkama, kokio pločio (n - bitų) kontrolinę sumą norime apskaičiuoti. Nuo to priklauso ir daliklio - polinomo (n+1 pločio) pasirinkimas.  

> CRC-4 rezultatas yra 4 bitų pločio, bet polimonas 5(!), CRC-16 - rezultatas 16 bitų, bet polinomas 17(!), CRC-32 - rezultatas 32 bitų, bet polinomas 33(!) ir t.t.

Tarkim, kad turim duomenis sudarytus is 1101011011 bitų sekos ir norim apskaičiuoti CRC-4 (rezultatas bus 4 bitų pločio) pagal x<sup>4</sup>+0\*x<sup>3</sup>+0\*x<sup>2</sup>+x+1 = x<sup>4</sup>+x+1 polinomą, kuris atitinka 10011 bitų seką (5 bitų pločio). Prie duomenų sekos yra "pridedama" tiek "nulinių" bitų, koks yra rezultato plotis (CRC-4 atveju - 4) ("1101011011" + "0000" = "11010110110000") ir atliekama dalyba tarp naujai gautos sekos ir atitinkamos polinomo bitų sekos:

<pre>
           1100001010
       ==============
10011) 11010110110000
       10011,,.,,....
       =====,,.,,....
        10011,.,,....
        10011,.,,....
        =====,.,,....
         00001.,,....
         00000.,,....
         =====.,,....
          00010,,....
          00000,,....
          =====,,....
           00101,....
           00000,....
           =====,....
            01011....
            00000....
            =====....
             10110...
             10011...
             =====...
              01010..
              00000..
              =====..
               10100.
               10011.
               =====.
                01110 = 1110 - liekana (CRC kontrolinė suma)
</pre>

Trumpai tariant yra trys žingsniai:
 * Pasirenkamas W pločio (pavyzdyje - 5) polinomas G (pavyzdyje - x<sup>4</sup>+0\*x<sup>3</sup>+0\*x<sup>2</sup>+x+1 = x<sup>4</sup>+x+1)
 * Duomenys papildomi "W pločio"-1 skaičiumi "nulinių" bitų (pavyzdyje - 0000) ir gauname naujus duomenis M' (pavyzdyje - 11010110110000)
 * Atliekę dalybą M' (pavyzdyje - 11010110110000) iš G (pavyzdyje - 10011) gaunam liekaną (pavyzdyje - 1110), kuri ir yra kontrolinė suma

<h2 id="crcsimplealgorithm">Paprasta CRC algoritmo implementacija</h2>

[TODO]

<h2 id="crccalculatetable">CRC skaičiavimas naudojant lentelę</h2>

[TODO]

<h2 id="crctablealgorithm">CRC algoritmo implementacija naudojant lentelę</h2>

[TODO]

<h2 id="crclinks">Nuorodos</h2>

* http://www.sunshine2k.de/articles/coding/crc/understanding_crc.html
* http://www.maximintegrated.com/app-notes/index.mvp/id/3969
* https://marcel.wanda.ch/Tutorial/CRC/CyclicRedundancyCheck
* http://www.ross.net/crc/download/crc_v3.txt