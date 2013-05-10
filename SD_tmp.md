<h2 id="index">Turinys</h2>

* [Nuorodos](#links)

<h2 id="responses">Atsakymai (Responses) SPI rėžime</h2>

Atsakymai SPI rėžime gali būti trijų formatų: R1, R1b ir R2.

<h3>R1 atsakymo formatas</h3>

R1 formato atsakymą sudaro 1 baitą (8 bitus):

<table>
  <tr>
    <td>7</td><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td><td>0</td>
  </tr>
</table>

<table>
  <tr>
    <th>Bito numeris</th>
    <th>Pavadinimas</th>
    <th>Aprašymas</th>
  </tr>
  <tr>
    <td>7</td>
    <td>Rezervuotas</td>
    <td>Visada "0"</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Parametrų klaida (angl. Parameter error)</td>
    <td>Komandos argumentas (pvz. adresas, bloko dydis) viršija galimas reikšmes</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Adreso klaida (angl. Address error)</td>
    <td>Komandoje panaudotas adresas, kuris neatitinka bloko dydžio</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Sekos trynimo klaida (angl. Erase sequence error)</td>
    <td>Įvyko klaida trinant seką</td>
  </tr>
  <tr>
    <td>3</td>
    <td>CRC perdavimo klaida (angl. Communication CRC error)</td>
    <td>Nepavyko paskutinės komandos CRC tikrinimas</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Negalima komanda (angl. Illegal command)</td>
    <td>Buvo perduoda negalima komanda</td>
  </tr>
  <tr>
    <td>1</td>
    <td> (angl. Erase reset)</td>
    <td></td>
  </tr>
  <tr>
    <td>0</td>
    <td>Budėjimo režimas (angl. In idle state)</td>
    <td>Kortelė yra budėjimo rėžime ir vyksta inicializacija</td>
  </tr>
</table>

<h3>R1b atsakymo formatas</h3>

R1b formatas identiškas R1 tik perduoda užimtumo signalą (angl. busy signal). Užimtumo signalas (busy signal) gali būti bet kuris bitas, todėl kortelė galės priimti naujas komandas tik tada kai R1b formato atsakymo reikšmė bus 0 (visi 8 atsakymo bitai "0")

<h3>R2 atsakymo formatas</h3>

R2 formato atsakymas užima 2 baitus (16 bitų).

<table>
  <tr>
    <td colspan="8">1 baitas</td>
    <td colspan="8">2 baitas</td>
  </tr>
  <tr>
    <td>15 (7)</td><td>14 (6)</td><td>13 (5)</td><td>12 (4)</td><td>11 (3)</td><td>10 (2)</td><td>9 (1)</td><td>8 (0)</td>
    <td>7</td><td>6</td><td>5</td><td>4</td><td>3</td><td>2</td><td>1</td><td>0</td>
  </tr>
</table>

<table>
  <tr>
    <th>Bito numeris</th>
    <th>Pavadinimas</th>
    <th>Aprašymas</th>
  </tr>
  <tr>
    <td>15 (7)</td>
    <td>Rezervuotas</td>
    <td>Kaip R1 (Visada "0")</td>
  </tr>
  <tr>
    <td>14 (6)</td>
    <td>Parametrų klaida (angl. Parameter error)</td>
    <td>Kaip R1</td>
  </tr>
  <tr>
    <td>13 (5)</td>
    <td>Adreso klaida (angl. Address error)</td>
    <td>Kaip R1</td>
  </tr>
  <tr>
    <td>12 (4)</td>
    <td>Sekos trynimo klaida (angl. Erase sequence error)</td>
    <td>Kaip R1</td>
  </tr>
  <tr>
    <td>11 (3)</td>
    <td>CRC perdavimo klaida (angl. Communication CRC error)</td>
    <td>Kaip R1</td>
  </tr>
  <tr>
    <td>10 (2)</td>
    <td>Negalima komanda (angl. Illegal command)</td>
    <td>Kaip R1</td>
  </tr>
  <tr>
    <td>9 (1)</td>
    <td> (angl. Erase reset)</td>
    <td>Kaip R1</td>
  </tr>
  <tr>
    <td>8 (0)</td>
    <td>Budėjimo režimas (angl. In idle state)</td>
    <td>Kaip R1</td>
  </tr>
  <tr>
    <td>7</td>
    <td>(angl. Out of range)</td>
    <td></td>
  </tr>
  <tr>
    <td>6</td>
    <td>(angl. Erase param)</td>
    <td>An invalid selection, sectors or groups, for erase</td>
  </tr>
  <tr>
    <td>5</td>
    <td>(angl. Write protect violation)</td>
    <td>The command tried to write a write protected block</td>
  </tr>
  <tr>
    <td>4</td>
    <td>(angl. Card ECC failed)</td>
    <td>Card internal ECC was applied but failed to correct the data</td>
  </tr>
  <tr>
    <td>3</td>
    <td>(angl. CC error)</td>
    <td>Internal card controller error</td>
  </tr>
  <tr>
    <td>2</td>
    <td>(angl. Error)</td>
    <td>A general or an unknown error occurred during the operation</td>
  </tr>
  <tr>
    <td>1</td>
    <td>(angl. Write protect erase skip)</td>
    <td>Only partial address space was erased due to existing WP blocks</td>
  </tr>
  <tr>
    <td>0</td>
    <td>Rezervuotas</td>
    <td>Visada "0"</td>
  </tr>
</table>

<h2 id="sdinit">Inicializacija</h2>

* Kortelės pasirinkimo (chip select) signalas turi būti "1" (/CS yra invertuotas). Paleidžiam _minimum_ 74 "apšildymo" impulsus į kortelę (reikalinga, kad užsipildytų vidiniai kortelės registrai). Dažniausiai yra siunčiama 10 kartų 0xFF reikšmė (viso gaunasi 80 impulsų).
* Aktyvuojam kortelė į /CS paduodami "0" (aktyvuotas) ir palaukiam 5ms (kad stabilizuotusi įtampa).
* Siunčiam kortelei CMD0 komandą (įskaitant argumentą, CRC, pradžios ir pabaigos bitus): 0x40 0x00 0x00 0x00 0x00 0x95.
* Siunčiam du baitus "tuščių" duomenų (du kartus po 0x00), kad gautume atsakymą.

<h2 id="links">Nuorodos</h2>
* http://www.linuxforturkey.com/mp4_project/mp4_project_c2.php
* http://pwc.theclarkwebsite.com/sdcard.php
* http://bikealive.nl/sd-v2-initialization.html
* http://www.dharmanitech.com/2009/01/sd-card-interfacing-with-atmega8-fat32.html
* https://www.sdcard.org/downloads/pls/simplified_specs/part1_410.pdf