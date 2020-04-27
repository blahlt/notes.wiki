# LoRa (RFM95W & STM32F103)
![RFM95W](https://raw.githubusercontent.com/blahlt/notes/master/lora/rfm95w/rfm95w.jpg)
1. **ArduinoIDE** aplinkoje einame į **Tools->Manage Libraries...** ir sudiegiam **LoRa by Sandeep Mistry** (v0.7.2)
2. Sujungiam **STM32F103** ir **RFM95W**
<table>
<tr><th>STM32F103</th><th>RFM95W</th></tr>
<tr><td>G</td><td>GND</td></tr>
<tr><td>3.3</td><td>3.3V</td></tr>
<tr><td>A1</td><td>RESET</td></tr>
<tr><td>A4</td><td>NSS</td></tr>
<tr><td>A5</td><td>SCK</td></tr>
<tr><td>A6</td><td>MISO</td></tr>
<tr><td>A7</td><td>MOSI</td></tr>
</table>

Jei norim matyti duomenis per **Serial** tai taip pat prijungiam **USB to Serial** (PL2303, CP2102 ir pan.):
<table>
<tr><th>STM32F103</th><th>PL2303, CP2102 ir pan.</th></tr>
<tr><td>G</td><td>GND</td></tr>
<tr><td>3.3</td><td>3V3</td></tr>
<tr><td>A9</td><td>RXD</td></tr>
<tr><td>A10</td><td>TXD</td></tr>
</table>

3. Siųstuvas (angl. transmitter)
```c
#include <LoRa.h>

int counter = 0;

#define PIN_SPI_SS              PA4
#define PIN_SPI_MOSI            PA7
#define PIN_SPI_MISO            PA6
#define PIN_SPI_SCK             PA5

void setup() { 
  Serial1.begin(9600);
  while (!Serial1);
  Serial1.println("Init Serial...[OK]");
  
  LoRa.setPins(PA4, PA1, PA2);
  Serial1.print("Init LoRa sender...");
  if (!LoRa.begin(866E6)) {
    Serial1.println("[FAILED]");
    Serial1.println("Check wires and reset.");
    while(1);
  }
  Serial1.println("[OK]");

  Serial1.println("Registers:");
  LoRa.dumpRegisters(Serial1);
  Serial1.println("Registers...[DONE]");
}

void loop() {
  Serial1.print("Sending packet: ");
  Serial1.println(counter);

  LoRa.beginPacket();
  LoRa.print("hello ");
  LoRa.print(counter);
  LoRa.endPacket();

  counter++;

  delay(2000);
}
```
4. Imtuvas (angl. receiver)
```c
#include <LoRa.h>

#define PIN_SPI_SS              PA4
#define PIN_SPI_MOSI            PA7
#define PIN_SPI_MISO            PA6
#define PIN_SPI_SCK             PA5

void setup() {
  Serial1.begin(9600);
  while (!Serial1);
  Serial1.println("Init Serial...[OK]");

  LoRa.setPins(PA4, PA1, PA2);
  Serial1.print("Init LoRa receiver...");
  if (!LoRa.begin(866E6)) {
    Serial1.println("[FAILED]");
    Serial1.println("Check wires and reset.");
    while(1);
  }
  Serial1.println("[OK]");

  Serial1.println("Registers:");
  LoRa.dumpRegisters(Serial1);
  Serial1.println("Registers...[DONE]");
}

void loop() {
  int packetSize = LoRa.parsePacket();
  if (packetSize) {
    Serial1.print("Received packet '");
    while (LoRa.available()) {
      Serial1.print((char)LoRa.read());
    }
    Serial1.print("' with RSSI ");
    Serial1.println(LoRa.packetRssi());
  }
}
```
---

Monopolinės antenos ilgis: ~86.5mm

---
# Nuorodos
* https://github.com/sandeepmistry/arduino-LoRa