# ESP8266 + TFT + GPS

# hardware Setup
i'm using ITDB02-2.2S module is 2.2" SPI TFT LCD 

url : https://www.itead.cc/wiki/ITDB02-2.2S

make sur level switch is on 3V3, because stm32f103c8 working voltage is 3v3 
so SPI between STM32 and TFT is 3v3
but TFT need 5v power supply

## Wire

| ESP8266 | TFT ILI9341 |
|---------|-------------|
| VIN     | VCC         |
| GND     | GND         |
| D4      | D/C         |
| D2      | RST         |
| D5      | SCK         |
| D6      | MISO        |
| D7      | MOSI        |
| D8      | CS          |
| VIN     | LED A       |

See also: https://easyeda.com/benabadji.mohammed.salim/ESP8266-TFT-ILI9341-ITDB02-2.2S

# Code source

https://github.com/salim97/STM32-Cookbook/tree/master/TFT%20ILI9341%20ITBD02-2.2S