<img src="https://raw.github.com/blahlt/notes/master/ov7670/img/ov7670.png" />

<h2 id="pinout">Išvadai (angl. pins)</h2>
<table>
<tr><td>VDD</td><td>GND</td></tr>
<tr><td>SDIOC</td><td>SDIOD</td></tr>
<tr><td>VSYNC</td><td>HREF</td></tr>
<tr><td>PCLK</td><td>XCLK</td></tr>
<tr><td>D7</td><td>D6</td></tr>
<tr><td>D5</td><td>D4</td></tr>
<tr><td>D3</td><td>D2</td></tr>
<tr><td>D1</td><td>D0</td></tr>
<tr><td>RESET</td><td>PWDN</td></tr>
</table>

<h2 id="pinout_desc">Išvadų (angl. pins) aprašymas</h2>
<table>
<tr><th>Išvadas (angl. pin)</th><th>Tipas</th><th>Aprašymas</th></tr>
<tr><td>VDD</td><td>Maitinimas (angl. supply)</td><td>Matinimas</td></tr>
<tr><td>GND</td><td>Maitinimas (angl. supply)</td><td>Žemė</td></tr>
<tr><td>SDIOC</td><td>Įvestis (angl. input)</td><td>SCCB taktas (angl. clock)</td></tr>
<tr><td>SDIOD</td><td>Įvestis/išvestis (angl. input/output)</td><td>SCCB duomenys</td></tr>
<tr><td>VSYNC</td><td>Išvestis (angl. output)</td><td>Vertikali sinchronizacija</td></tr>
<tr><td>HREF</td><td>Išvestis (angl. output)</td><td>Horizontali sinchronizacija</td></tr>
<tr><td>PCLK</td><td>Išvestis (angl. output)</td><td>Pikselio taktas (angl. pixel clock)</td></tr>
<tr><td>XCLK</td><td>Įvestis (angl. input)</td><td>Pagrindinis taktas (angl. clock)</td></tr>
<tr><td>D0-D7</td><td>Išvestis (angl. output)</td><td>Vaizdo duomenų išvestys</td></tr>
<tr><td>RESET</td><td>Įvestis (angl. input)</td><td>Atstatymas (angl. reset) (Aktyvus žemas lygis)</td></tr>
<tr><td>PWDN</td><td>Įvestis (angl. input)</td><td>Išjungimas (angl. power down) (Aktyvus aukštas lygis)</td></tr>
</table>
> XCLK signalas būtinas, net naudojant tik SCCB

<h2 id="schema">Schema</h2>
<img src="https://raw.githubusercontent.com/blahlt/notes/master/ov7670/img/ov7670%20schema.jpg" />

<h2 id="schema">Registrų nuskaitymas su STM32F103C8T6</h2>
<h3>Schema</h3>
<img src="https://raw.githubusercontent.com/blahlt/notes/7ed2c9ece4fa0e7958346a0f4ae2d294cd5868aa/ov7670/img/ov7670stm32f103c8t6bitbangregread.png" />
<h3>Projekto pavyzdys</h3>

[Ov7670 Bit Bang Register Read](https://github.com/blahlt/source/tree/master/arm/examples/stm32f103c8t6/Ov7670BitBangRegRead)