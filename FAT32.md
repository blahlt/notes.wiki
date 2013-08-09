<h2 id="index">Turinys</h2>

* [FAT32 disko struktūra](#fat32diskstructure)
* [Įkrovos sektoriaus (Boot block arba Boot sector) struktūra/pavyzdys](#bootsector)
* [Klasteris (Cluster arba Allocation unit)](#cluster)
* [Failų lokacijos lentelė (File allocation table arba FAT)](#fat)
  * [FAT įrašų reikšmės](#fatvalues)
  * [FAT struktūra/pavyzdys](#fatstructure)
* [Šakninis katalogas (Root directory)](#rootfolder)
* [Failo įrašo struktūra](#filestructure)
  * [Failo sukūrimo algoritmas](#filecreatealgorithm)
  * [Failo naikinimo algoritmas](#filedeletealgorithm)
* [Ilgų failo pavadinimų (Long File Name, LFN) įrašai](#lfnentries)
  * [Ilgų failo pavadinimų įrašo struktūra](#lfnstructure)
* [Nuorodos](#links)

<h2 id="fat32diskstructure">FAT32 disko struktūra</h2>
* Rezervuoti sektoriai (Reserved sectors)
 * Įkrovos sektorius (Boot block arba Boot sector)
 * Kiti rezervuoti sektoriai
* Failų lokacijos lentelė (File Allocation Table, gali būti kelios kopijos, dažniausiai dvi)
* Šakninio katalogo pirmas klasteris (Root directory)
* Failų duomenų sritis
* Nepanaudota sritis

> Pastaba: Baitų sekoje pirmas baitas yra mažiausias baitas (LSB, least significant byte), o paskutinis baitas - aukščiausias baitas (MSB, most significant byte). Pavyzdžiui, jei turim baitų seką 5E 49 FF 1D tai bendrą jų reikšmė reikia laikyti 0x1DFF495E, o ne 0x5E49FF1D.

<h2 id="bootsector">Įkrovos sektoriaus (Boot block arba Boot sector) struktūra/pavyzdys</h2>

> Pastaba: Nemaišyti su MBR (Master Boot Record), kuris yra panašus ir yra pačioje disko pradžioje. MBR sudaro įkrovos instrukcijos, particijų lentelė ir parašas (0x55 0xAA). [Plačiau](http://technet.microsoft.com/en-us/library/cc976786.aspx)

<table>
  <tr>
    <th>Postūmis<sub>10</sub></th>
    <th>Postūmis<sub>8</sub></th>
    <th>Užimama vieta baitais</th>
    <th>Reikšmės pavyzdys</th>
    <th>Aprašymas</th>
  </tr>
  <tr>
    <td>0</td>
    <td>0x000</td>
    <td>3</td>
    <td>EB 58 90</td>
    <td><a href="#jumpcode">Instrukcija vykdanti užkrovimo kodą</a></td>
  </tr>
  <tr>
    <td>3</td>
    <td>0x003</td>
    <td>8</td>
    <td>4D 53 44 4F 53 35 2E 30</td>
    <td><a href="#oem">OEM pavadinimas</a></td>
  </tr>
  <tr>
    <td>11</td>
    <td>0x00B</td>
    <td>2</td>
    <td>00 02</td>
    <td><a href="#sectorsize">Baitai sektoriuje</a></td>
  </tr>
  <tr>
    <td>13</td>
    <td>0x00D</td>
    <td>1</td>
    <td>08</td>
    <td><a href="#sectorspercluster">Sektoriai klasteryje</a></td>
  </tr>
  <tr>
    <td>14</td>
    <td>0x00E</td>
    <td>2</td>
    <td>30 03</td>
    <td><a href="#reservedsectors">Rezervuoti sektoriai</a></td>
  </tr>
  <tr>
    <td>16</td>
    <td>0x010</td>
    <td>1</td>
    <td>02</td>
    <td><a href="#fattablescount">FAT lentelių kiekis</a></td>
  </tr>
  <tr>
    <td>17</td>
    <td>0x011</td>
    <td>2</td>
    <td>00 00</td>
    <td><a href="#maxrootfolderentries">Maksimalus šakninio katalogo įrašų skaičius</a></td>
  </tr>
  <tr>
    <td>19</td>
    <td>0x013</td>
    <td>2</td>
    <td>00 00</td>
    <td><a href="#sectorsperdisk">Sektorių kiekis diske</a></td>
  </tr>
  <tr>
    <td>21</td>
    <td>0x015</td>
    <td>1</td>
    <td>F8</td>
    <td><a href="#devicedescription">Įrenginio aprašas</a></td>
  </tr>
  <tr>
    <td>22</td>
    <td>0x016</td>
    <td>2</td>
    <td>00 00</td>
    <td><a href="#fattablesize">FAT lentelės dydis sektoriais</a></td>
  </tr>
  <tr>
    <td>24</td>
    <td>0x018</td>
    <td>2</td>
    <td>3F 00</td>
    <td><a href="#sectorspertrack">Sektorių kiekis takelyje</a></td>
  </tr>
  <tr>
    <td>26</td>
    <td>0x01A</td>
    <td>2</td>
    <td>FF 00</td>
    <td><a href="#headcount">Galvų skaičius</a></td>
  </tr>
  <tr>
    <td>28</td>
    <td>0x01C</td>
    <td>4</td>
    <td>3F 00 00 00</td>
    <td><a href="#hiddensectorscount">Pasleptų sektorių skaičius</a></td>
  </tr>
  <tr>
    <td>32</td>
    <td>0x020</td>
    <td>4</td>
    <td>80 DF 79 00</td>
    <td><a href="#sectorsperdisk">Sektorių skaičius diske</a></td>
  </tr>
  <tr>
    <td>36</td>
    <td>0x024</td>
    <td>4</td>
    <td>68 1E 00 00</td>
    <td><a href="#fatsize">FAT dydis sektoriais</a></td>
  </tr>
  <tr>
    <td>40</td>
    <td>0x028</td>
    <td>2</td>
    <td>00 00</td>
    <td></td>
  </tr>
  <tr>
    <td>42</td>
    <td>0x02A</td>
    <td>2</td>
    <td>00 00</td>
    <td>Failų sistemos versija</td>
  </tr>
  <tr>
    <td>44</td>
    <td>0x02C</td>
    <td>4</td>
    <td>02 00 00 00</td>
    <td><a href="#rootfolderfirstcluster">Šakninio katalogo pirmas klasteris</a></td>
  </tr>
  <tr>
    <td>48</td>
    <td>0x030</td>
    <td>2</td>
    <td>01 00</td>
    <td><a href="#infosectorcount">Failų sistemos informacinių sektorių skaičius</a></td>
  </tr>
  <tr>
    <td>50</td>
    <td>0x032</td>
    <td>2</td>
    <td>06 00</td>
    <td><a href="#bootsectorbackup">Įkrovos sektoriaus atsarginės kopijos sektoriaus numeris</a></td>
  </tr>
  <tr>
    <td>52</td>
    <td>0x034</td>
    <td>12</td>
    <td>00 00 00 00 00 00 00 00 00 00 00 00</td>
    <td>Rezervuoti baitai ateičiai</td>
  </tr>
  <tr>
    <td>64</td>
    <td>0x040</td>
    <td>1</td>
    <td>80</td>
    <td><a href="#disknumber">Fizinio disko numeris</a></td>
  </tr>
  <tr>
    <td>65</td>
    <td>0x041</td>
    <td>1</td>
    <td>00</td>
    <td>Rezervuotas baitas</td>
  </tr>
  <tr>
    <td>66</td>
    <td>0x042</td>
    <td>1</td>
    <td>29</td>
    <td>Papildomas įkrovos parašas</td>
  </tr>
  <tr>
    <td>67</td>
    <td>0x043</td>
    <td>4</td>
    <td>F3 FF 2F A0</td>
    <td><a href="#diskserial">Disko serijos numeris</a></td>
  </tr>
  <tr>
    <td>71</td>
    <td>0x047</td>
    <td>11</td>
    <td>4E 4F 20 4E 41 4D 45 20 20 20 20</td>
    <td><a href="#diskname">Disko pavadinimas</a></td>
  </tr>
  <tr>
    <td>82</td>
    <td>0x052</td>
    <td>8</td>
    <td>46 41 54 33 32 20 20 20</td>
    <td><a href="#filesystemid">Failų sistemos ID</a></td>
  </tr>
  <tr>
    <td>90</td>
    <td>0x05A</td>
    <td>420</td>
    <td>33 C9 8E D1 BC F4 7B 8E C1 8E D9 BD 00 7C 88 4E 02 8A 56 40 B4 41 BB AA 55 CD 13 72 10 81 FB 55 AA 75 0A F6 C1 01 74 05 FE 46 02 EB 2D 8A 56 40 B4 08 CD 13 73 05 B9 FF FF 8A F1 66 0F B6 C6 40 66 0F B6 D1 80 E2 3F F7 E2 86 CD C0 ED 06 41 66 0F B7 C9 66 F7 E1 66 89 46 F8 83 7E 16 00 75 38 83 7E 2A 00 77 32 66 8B 46 1C 66 83 C0 0C BB 00 80 B9 01 00 E8 2B 00 E9 2C 03 A0 FA 7D B4 7D 8B F0 AC 84 C0 74 17 3C FF 74 09 B4 0E BB 07 00 CD 10 EB EE A0 FB 7D EB E5 A0 F9 7D EB E0 98 CD 16 CD 19 66 60 80 7E 02 00 0F 84 20 00 66 6A 00 66 50 06 53 66 68 10 00 01 00 B4 42 8A 56 40 8B F4 CD 13 66 58 66 58 66 58 66 58 EB 33 66 3B 46 F8 72 03 F9 EB 2A 66 33 D2 66 0F B7 4E 18 66 F7 F1 FE C2 8A CA 66 8B D0 66 C1 EA 10 F7 76 1A 86 D6 8A 56 40 8A E8 C0 E4 06 0A CC B8 01 02 CD 13 66 61 0F 82 75 FF 81 C3 00 02 66 40 49 75 94 C3 42 4F 4F 54 4D 47 52 20 20 20 20 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 0D 0A 52 65 6D 6F 76 65 20 64 69 73 6B 73 20 6F 72 20 6F 74 68 65 72 20 6D 65 64 69 61 2E FF 0D 0A 44 69 73 6B 20 65 72 72 6F 72 FF 0D 0A 50 72 65 73 73 20 61 6E 79 20 6B 65 79 20 74 6F 20 72 65 73 74 61 72 74 0D 0A 00 00 00 00 00 AC CB D8 00 00</td>
    <td>Įkrovos instrukcijos,<strike>? particijų informacija ?</strike></td>
  </tr>
  <tr>
    <td>510</td>
    <td>0x1FE</td>
    <td>2</td>
    <td>55 AA</td>
    <td><a href="#bootsignature">Krovimo sektoriaus pabaigos parašas</a></td>
  </tr>
</table>

* <p id="jumpcode">**Instrukcija vykdanti užkrovimo kodą** (0xEB 0x58 0x90 = JMP 0059 NOP, toliau vykdys kodą esantį 0x005A vietoje (JMP_Adresas + 2 + Sekancio_Baito_Reiksme = Kitos_Instrukcijos_Adresas, 0x0000 + 0x0002 + 0x0058 = 0x005A))</p>
* <p id="jumpcode">**OEM pavadinimas** (0x4D 0x53 0x44 0x4F 0x53 0x35 0x2E 0x30 = 'MSDOS5.0')</p>
* <p id="sectorsize">**Baitai sektoriuje** (0x0200 = 512 baitai)</p>
* <p id="sectorspercluster">**Sektoriai klasteryje** (Sectors per cluster, sectors  per allocation unit, 0x08 = 8 sektoriai sudaro klasterį)</p>
* <p id="reservedsectors">**Rezervuoti sektoriai** (Sektoriai esantys prieš pirmąją FAT lentelę (0x0330 = 816 rezervuoti sektoriai, įskaitant įkrovos sektorių))</p>
* <p id="fattablescount">**FAT lentelių kiekis** (0x02 = 2 FAT lentelės)</p>
* <p id="maxrootfolderentries">**Maksimalus šakninio katalogo įrašų skaičius** (FAT32 šakninio katalogo įrašams vieta išskiriama dinamiškai, todėl visada 00 00)</p>
* <p id="sectorsperdisk">**Sektorių kiekis diske** (Reikšmė 00 00 (FAT32 visada) jei diskas turi daugiau nei 65.535 sektorius ir tada reikia žiurėti į 0x0020 postūmio reikšmę)</p>
* <p id="devicedescription">**Įrenginio aprašas** (0xF8 - kietasis diskas, 0xF0 - 3.5 colio diskas ir t.t.)</p>
* <p id="fattablesize">**FAT lentelės dydis sektoriais** (FAT32 visada 00 00)</p>
* <p id="sectorspertrack">**Sektorių kiekis takelyje** (0x003F = 63)</p>
* <p id="headcount">**Galvų skaičius** (Number of Heads, 0x00FF = 255)</p>
* <p id="hiddensectorscount">**Pasleptų sektorių skaičius** (Sektoriai esantys prieš įkrovos sektorių, 0x0000003F = 63 sektoriai)</p>
* <p id="sectorsperdisk">**Sektorių skaičius diske** (0x0079DF80 = 7.987.072)</p>
* <p id="fatsize">**FAT dydis sektoriais** (0x00001E68 = 7.784)</p>
* <p id="rootfolderfirstcluster">**Šakninio katalogo pirmas klasteris** (0x00000002 = 2 - antrame klasteryje prasideda šakninis katalogas)</p>
* <p id="infosectorcount">**Failų sistemos informacinių sektorių skaičius** (0x0001 = 1 sektorius skirtas informacijai apie failų sistemą)</p>
* <p id="bootsectorbackup">**Įkrovos sektoriaus atsarginės kopijos sektoriaus numeris** (0x0006 = 6 sektoriuje yra krovimo sektoriaus atsarginė kopija)</p>
* <p id="disknumber">**Fizinio disko numeris** (0x80 - kietasis diskas, 0x00 - diskelis ir t.t.)</p>
* <p id="diskserial">**Disko serijos numeris** (atsitiktinis skaičius)</p>
* <p id="diskname">**Disko pavadinimas** (Nebenaudojamas, disko pavadinimas nurodomas specialiame faile, kuris yra šakniniame kataloge, 0x4E 0x4F 0x20 0x4E 0x41 0x4D 0x45 0x20 0x20 0x20 0x20 = 'NO NAME    ')</p>
* <p id="filesystemid">**Failų sistemos ID** (0x46 0x41 0x54 0x33 0x32 0x20 0x20 0x20 = 'FAT32   ')</p>
* <p id="bootsignature">**Krovimo sektoriaus pabaigos parašas** (Visada 55 AA)</p>

<h2 id="cluster">Klasteris (Cluster arba Allocation unit)</h2>
Klasteris - sektorių grupė.

<h2 id="fat">Failų lokacijos lentelė (File allocation table arba FAT)</h2>
FAT aprašo kiekvieną klasterį diske (arba particijoje, jei diskas suskaldytas (partitioned)) ir prasideda iškarto po rezervuotų sektorių (0x001C reikšmė nurodo sektorių kur prasideda FAT duomenys). FAT turi 32 bitų (4 baitų) (FAT32 atveju) įrašus, kurie nurodo failo pabaigą, failo duomenų tęsinio klasterį (jei failas užima daugiau nei vieną klasterį), blogus sektorius (bad sectors, ištikrųjų kaip blogas yra pažymimas visas klasteris) arba laisvą klasterį (free cluster, laisva vieta į kurią galima rašyti failo duomenis).

<h3 id="fatvalues">FAT įrašų reikšmės</h3>
<table>
  <tr>
    <th>Reikšmė</th>
    <th>Aprašymas</th>
  </tr>
  <tr>
    <td>0x#0000000</td>
    <td>laisvas klasteris</td>
  </tr>
  <tr>
    <td>0x0001</td>
    <td>rezervuotas klasteris</td>
  </tr>
  <tr>
    <td>0x0002 - 0xFFF0</td>
    <td>užimtas klasteris. Reikšmė nurodo sekantį duomenų klasterio numerį</td>
  </tr>
  <tr>
    <td>0x#FFFFFF7</td>
    <td>sugadintas klasteris (pažymimas, jei klasteryje yra sugadintų sektorių (bad sectors))</td>
  </tr>
  <tr>
    <td>0x#FFFFFF8 - 0x#FFFFFFF</td>
    <td>klasterių grandinės pabaiga (EOF, End Of Clusterchain, paprastai naudojama 0x#FFFFFFF reikšmė)</td>
  </tr>
</table>

<h3 id="fatstructure">FAT struktūra/pavyzdys</h3>
<table>
  <tr>
    <th>Postūmis<sub>10</sub></th>
    <th>Postūmis<sub>8</sub></th>
    <th>Užimama vieta baitais</th>
    <th>Reikšmės pavyzdys</th>
    <th>Aprašymas</th>
  </tr>
  <tr>
    <td>0</td>
    <td>0x00</td>
    <td>4</td>
    <td>F8 FF FF 0F</td>
    <td>Rezervuota</td>
  </tr>
  <tr>
    <td>4</td>
    <td>0x04</td>
    <td>4</td>
    <td>FF FF FF FF</td>
    <td>Rezervuota</td>
  </tr>
  <tr>
    <td>8</td>
    <td>0x08</td>
    <td>4</td>
    <td>FF FF FF 0F</td>
    <td>Įrašas apie 2 klasterį (konkrečiu atveju 0x0FFFFFFF reiškia šakninio katalogo klasterio pabaiga)</td>
  </tr>
  <tr>
    <td>12</td>
    <td>0x0C</td>
    <td>4</td>
    <td>04 00 00 00</td>
    <td>Įrašas apie 3 klasterį, kurio reikšmė yra nuoroda į 4 klasterio įrašą (0x00000004 = 4)</td>
  </tr>
  <tr>
    <td>16</td>
    <td>0x10</td>
    <td>4</td>
    <td>FF FF FF 0F</td>
    <td>Įrašas apie 4 klasterį, kurio reikšmė - 0x0FFFFFFF yra klasterio grandinės pabaiga</td>
  </tr>
  <tr>
    <td>20</td>
    <td>0x14</td>
    <td>4</td>
    <td>00 00 00 00</td>
    <td>Laisvas klasteris</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>#</td>
    <td>0x##</td>
    <td>4</td>
    <td>## ## ## ##</td>
    <td>Irašas apie # klasterį</td>
  </tr>
</table>

<h2 id="rootfolder">Šakninis katalogas (Root directory)</h2>
Šakniniame kataloge aprašomi failai (katalogai irgi yra failai tik turintys katalogo žymenį) nesantys jokiame kataloge (esantys auksčiausiame (top level) failų sistemos kataloge, kuris atvaizduojamas kaip diskas).

<h2 id="filestructure">Failo įrašo struktūra</h2>
Failus (katalogus) aprašo 32 baitų įrašai.
<table>
  <tr>
    <th>Postūmis<sub>10</sub></th>
    <th>Postūmis<sub>8</sub></th>
    <th>Užimama vieta baitais</th>
    <th>Aprašymas</th>
  </tr>
  <tr>
    <td>0</td>
    <td>0x00</td>
    <td>8</td>
    <td>Failo pavadinimas (Pirmas baitas aprašo failo būseną: 0x00 - failo pavadinimas nenaudojamas, 0xE5 - failo pavadinimas buvo naudojamas, bet failas pašalintas, 0x05 - pirmas failo pavadinimo simbolis yra 0xE5, 0x2E - esamo katalogo žymuo (jei antras baitas irgi 0x2E tai įrašas apie tėvinį (parent) katalogą. Jei tėvinis katalogas yra šakninis katalogas) tai pirmo katalogo klasterio numerio reikšmė bus 00 00, bet koks kitas simbolis yra realus failo pavadinimo simbolis). Jei failo pavadinimas trumpesnis nei 8 simboliai - tuščia vieta užpildoma tarpo simboliais (0x20).</td>
  </tr>
  <tr>
    <td>8</td>
    <td>0x08</td>
    <td>3</td>
    <td>Failo pavadinimo išplėtimas (taško simbolis nėra saugomas). Jei išplėtimas trumpesnis nei 3 simboliai tai tuščia vieta užpildoma tarpo simboliais (0x20)</td>
  </tr>
  <tr>
    <td>11</td>
    <td>0x0B</td>
    <td>1</td>
    <td><a href="#filestructure-fileattributes">Failo atributai</a></td>
  </tr>
  <tr>
    <td>12</td>
    <td>0x0C</td>
    <td>1</td>
    <td>Rezervuotas baitas WindowsNT (visada 0)</td>
  </tr>
  <tr>
    <td>13</td>
    <td>0x0D</td>
    <td>1</td>
    <td>Sukūrimo laikas (dešimtosios sekundės dalys, 0 - jei nenaudojama)</td>
  </tr>
  <tr>
    <td>14</td>
    <td>0x0E</td>
    <td>2</td>
    <td>Sukūrimo laikas (valandos, minutes ir minutės, 0 - jei nenaudojama)</td>
  </tr>
  <tr>
    <td>16</td>
    <td>0x10</td>
    <td>2</td>
    <td>Sukūrimo data</td>
  </tr>
  <tr>
    <td>18</td>
    <td>0x12</td>
    <td>2</td>
    <td>Paskutinio kreipimosi data (Last accessed date, 0 - jei nenaudojama)</td>
  </tr>
  <tr>
    <td>20</td>
    <td>0x14</td>
    <td>2</td>
    <td>Išplėstiniai atributai (rezervuoti OS/2, visada 0), kur aukštestnieji žodžio (Hight word) bitai kartu su 0x001A nurodo pirmąjį failo klasterį</td>
  </tr>
  <tr>
    <td>22</td>
    <td>0x16</td>
    <td>2</td>
    <td>Paskutinio rašymo į failą laikas</td>
  </tr>
  <tr>
    <td>24</td>
    <td>0x18</td>
    <td>2</td>
    <td>Paskutinio rašymo į failą data</td>
  </tr>
  <tr>
    <td>26</td>
    <td>0x1A</td>
    <td>2</td>
    <td><a href="#filestructure-firstcluster">Failo duomenų pirmo klasterio numeris</a></td>
  </tr>
  <tr>
    <td>28</td>
    <td>0x1C</td>
    <td>4</td>
    <td>Failo dydis bitais</td>
  </tr>
</table>
* <p id="filestructure-fileattributes">Failo atributai
  <table>
    <tr>
      <th>Bitas</th>
      <th>Bito kaukė (Bitmask)</th>
      <th>Aprašymas</th>
    </tr>
    <tr>
      <td>0</td>
      <td>0x01</td>
      <td>Tik skaitymui (ReadOnly)</td>
    </tr>
    <tr>
      <td>1</td>
      <td>0x02</td>
      <td>Paslėptas (Hidden)</td>
    </tr>
    <tr>
      <td>2</td>
      <td>0x04</td>
      <td>Sistemonis (System)</td>
    </tr>
    <tr>
      <td>3</td>
      <td>0x08</td>
      <td>Disko žymuo (Volume Label)</td>
    </tr>
    <tr>
      <td>4</td>
      <td>0x10</td>
      <td>Katalogas (Subdirectory)</td>
    </tr>
    <tr>
      <td>5</td>
      <td>0x20</td>
      <td>Suarchyvuotas (Archive)</td>
    </tr>
    <tr>
      <td>6</td>
      <td>0x40</td>
      <td>Įrenginys (Device)</td>
    </tr>
    <tr>
      <td>7</td>
      <td>0x80</td>
      <td>Rezervuotas bitas, nekeičiamas</td>
    </tr>
  </table>
</p>

* <p id="filestructure-firstcluster">Failo duomenų pirmo klasterio apskaičiavimas: jei failo įrašas atrodo taip <table>
<tr>
 <th>#</th><th>0</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th><th>7</th><th>8</th><th>9</th><th>A</th><th>B</th><th>C</th><th>D</th><th>E</th><th>F</th>
</tr>
<tr>
 <th>0x00</th><td>41</td><td>20</td><td>20</td><td>20</td><td>20</td><td>20</td><td>20</td><td>20</td><td>54</td><td>58</td><td>54</td><td>20</td><td>18</td><td>97</td><td>D2</td><td>8D</td>
</tr>
<tr>
 <th>0x10</th><td>8E</td><td>42</td><td>8E</td><td>42</td><th>08</th><td>00</td><td>B8</td><td>8D</td><td>8E</td><td>42</td><th>2D</th><th>BB</th><td>01</td><td>00</td><td>00</td><td>00</td>
</tr>
</table> tai to failo pirmas duomenų įrašas yra 0x08BB2D=572.205 klasteryje</p>

<h3 id="filecreatealgorithm">Failo sukūrimo algoritmas</h3>
1. Surandam pirmą laisvą įrašą kataloge ir įrašom failo pavadinimą
2. Failų lokacijos lentelėje surandamas laisvas klasteris ir nustatoma failo pabaiga (EOF, reikšmė - 0x0FFFFFFF)
3. Į failo įrašą kataloge įrašom klasterio numerį
4. Jei failas netilpo į vieną klasterį
  * Surandam laisvą vietą failų lokacijos lentelėje
  * Nustatom reikšmę į 0x0FFFFFFF (failo pabaiga)
  * Pakeičiam ankstesnio įrašo reikšmę naujo klasterio numeriu
  * Kartojam 4. žingsnį kol įrašom visą failą

<h3 id="filedeletealgorithm">Failo naikinimo algoritmas</h3>
1. Kataloge surandam naikinamo failo įrašą
2. Pradedant pirmuoja klasterio reikšme FAT lentelėje nustatome nulius visai klasteriu grandinei
3. Atlaisvinam įrašą kataloge pakeičiant pirmąjį baitą 0xE5 reikšme

<h2 id="lfnentries">Ilgų failo pavadinimų (Long File Name, LFN) įrašai</h2>
Ilgi (daugiau nei 8 simboliai failo pavadinimui ir/ar daugiau nei 3 simboliai failo išplėtimui) failų pavadinimų irašai saugomi kaip ir paprastų failų irašai, 32 baitų įrašais kataloguose, tik skiriasi jų struktūra. Sukuriant failą su ilgu pavadinimu pirmiausia kataloge yra sukuriami ilgų pavadinimų failų įrašai ir po to paprastai failo įrašas. 

<h3 id="lfnstructure">Ilgų failo pavadinimų įrašo struktūra</h3>
<table>
  <tr>
    <th>Postūmis<sub>10</sub></th>
    <th>Postūmis<sub>8</sub></th>
    <th>Užimama vieta baitais</th>
    <th>Aprašymas</th>
  </tr>
  <tr>
    <td>0</td>
    <td>0x00</td>
    <td>1</td>
    <td>Sekos numeris ir statusas</td>
  </tr>
  <tr>
    <td>1</td>
    <td>0x01</td>
    <td>10</td>
    <td>Failo pavadinimo simboliai (5 unicode simboliai)</td>
  </tr>
  <tr>
    <td>11</td>
    <td>0x0B</td>
    <td>1</td>
    <td>Failo atributai</td>
  </tr>
  <tr>
    <td>12</td>
    <td>0x0C</td>
    <td>1</td>
    <td>Rezervuotas baitas (visada - 0x00)</td>
  </tr>
  <tr>
    <td>13</td>
    <td>0x0D</td>
    <td>1</td>
    <td>Kontrolinė suma</td>
  </tr>
  <tr>
    <td>14</td>
    <td>0x0E</td>
    <td>12</td>
    <td>Failo pavadinimo simboliai (6 unicode simboliai)</td>
  </tr>
  <tr>
    <td>26</td>
    <td>0x1A</td>
    <td>2</td>
    <td>Rezervuoti baitai (visada - 0x0000)</td>
  </tr>
  <tr>
    <td>28</td>
    <td>0x1E</td>
    <td>4</td>
    <td>Failo pavadinimo simboliai (2 unicode simboliai)</td>
  </tr>
</table>

<h2 id="links">Nuorodos</h2>
* http://en.wikipedia.org/wiki/File_Allocation_Table
* http://technet.microsoft.com/en-us/library/cc776720%28v=ws.10%29.aspx
* http://technet.microsoft.com/en-us/library/cc938438.aspx
* http://www.tavi.co.uk/phobos/fat.html
* http://cs.nyu.edu/courses/spring13/CSCI-UA.0202-002/kholodov-fat.html
* http://www.codeguru.com/cpp/cpp/cpp_mfc/files/article.php/c13809/Extract-Floppy-Disk-Geometry-from-the-Boot-Sector.htm
* http://www.codeguru.com/cpp/cpp/cpp_mfc/files/article.php/c13831/FAT-Root-Directory-Structure-on-Floppy-Disk-and-File-Information.htm
* http://www.codeguru.com/cpp/cpp/cpp_mfc/files/article.php/c13907/Long-File-Name-LFN-Entries-in-the-FAT-Root-Directory-of-Floppy-Disks.htm
* http://www.maverick-os.dk/FileSystemFormats/VFAT_LongFileNames.html
* http://www.pjrc.com/tech/8051/ide/fat32.html
* http://web.archive.org/web/20090105222122/http://www.teleport.com/~brainy/fat32.htm
* http://web.archive.org/web/20080830051327/http://www.teleport.com/~brainy/diskaccess.htm
* http://www.embedded-code.com/manuals/secure-digital-card-driver/category/layout-of-a-mmc-or-sd-card-with-fat
* http://codeandlife.com/2012/04/25/simple-fat-and-sd-tutorial-part-3/