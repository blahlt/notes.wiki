<h2 id="index">Turinys</h2>

* [Apie CRC (Cyclic Redundancy Check)](#aboutcrc)
* [CRC-1](#crc1)
* [CRC skaičiavimas](#crccalculate)
* [Nuorodos](#crclinks)

<h2 id="aboutcrc">Apie CRC (Cyclic Redundancy Check)</h2>
CRC yra kontrolinės sumos (checksum) metodas, naudojamas aptikti duomenų (pvz. duomenų perdavimo) klaidas. Norint patikrinti ar duomenys yra perduodami neiškraipyti - kartų su duomenimis yra perduodama ir kontrolinė suma (apskaičiuojama iš normų perduoti duomenų). Perduodant duomenis su kontroline suma pilnas duomenų srautas įgauna tokia forma: &lt; _norimi perduoti duomenys_ &gt;&lt; _kontrolinė suma apskaičiuota iš norimų perduoti duomenų_ &gt;.

Kiekvienas CRC metodas turi jį atitinkantį polinomą (CRC metodo pavadinime bitų skaičius tik nurodo vienanarių kiekį, bet ne jų koeficientus, todėl prieš skaičiuojant išsiaiškinti pagal kokį polinomą reikia atlikti skaičiavimus. Pavyzdžiui CRC-3 gali naudoti bet kokį x<sup>3</sup>+a<sub>2</sub>x<sup>2</sup>+a<sub>1</sub>x<sup>1</sup>+a<sub>0</sub>x<sup>0</sup> = x<sup>3</sup>+a<sub>2</sub>x<sup>2</sup>+a<sub>1</sub>x+1 formos polinomą, kur a<sub>i</sub> gali būti 0 arba 1 (aukčiausias koeficientas visada bus 1) t.y. _teoriškai_ ir x<sup>3</sup>+1 ir x<sup>3</sup>+x<sup>2</sup>+x+1 gali būti naudojamas CRC-3 skaičiavime).

<h2 id="crc1">CRC-1</h2>

Paprasčiausias (taip pat ir mažiausiai patikimas) CRC metodas aptikti perdavimo klaidas yra CRC-1. Visa CRC-1 yra perduodamų duomenų gale pridėti bitą, kuris naudojamas kaip kontrolinė suma. CRC-1 gali būti dviejų tipų: lyginis ir nelyginis. Kai naudojamas lyginis CRC-1 skaičiavimas - kontrolinės sumos bito reikšmė yra 1 tik tuo atveju, jei vienetų (bitų reikšmę) skaičius yra nelyginis (į skaičiavimą neįtraukiamas kontrolinės sumos bitas). Jei vienetų (bitų reikšmė) skaičius yra lyginis - kontrolinės sumos bito reikšmę yra 0. Nelyginio CRC-1 atveju viskas atvirkčiai: kontrolinio bito reikšmę yra 1 kai vienetų skaičius lyginis ir 0 kai - nelyginis. Lyginis CRC-1 yra specialus CRC atvejis, kur vieno bito kontrolinė suma apskaičiuojama pagal x+1 polinomą.

<table>
  <tr>
    <th rowspan="2">9 bitai duomenų</th>
    <th rowspan="2">vienetų suma</th>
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

<h2 id="crccalculate">CRC skaičiavimas</h2>


<h2 id="crclinks">Nuorodos</h2>
http://www.maximintegrated.com/app-notes/index.mvp/id/3969

https://marcel.wanda.ch/Tutorial/CRC/CyclicRedundancyCheck

http://www.ross.net/crc/download/crc_v3.txt
