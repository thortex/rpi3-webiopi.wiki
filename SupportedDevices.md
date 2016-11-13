# Supported Devices

## Bus Interface
* UART
* I2C
* SPI
* 1-Wire

## Analog

| Name    | Bus | Descriptions                               | Author(s)      | Link |
| ---     | --- | ---                                        | ---            | --- |
| ADS1014 <br> ADS1015 <br> ADS1114 <br> ADS1115 | I2C | ADC driver | Eric PTAK | [trouch](http://webiopi.trouch.com/ADS1000.html) |
| MCP3004 <br> MCP3008 <br> MCP3204 <br> MCP3208 | SPI | ADC | Eric PTAK | [trouch](http://webiopi.trouch.com/MCP3000.html) |
| MCP4725 | I2C | DAC | Eric PTAK | [trouch](http://webiopi.trouch.com/MCP4725.html) |
| MCP4921 <br> MCP4922 | SPI | DAC | Eric PTAK | [trouch](http://webiopi.trouch.com/MCP492x.html) |
| PCA9685 | I2C | PWM | Eric PTAK | [trouch](http://webiopi.trouch.com/PCA9685.html) |
| MCP3424 | I2C | ADC driver | Justin Miller | [Forum](https://groups.google.com/d/topic/webiopi/v8xuijB8yyk/discussion) |
| AD5161I<br>AD5241<br>AD5242<br>AD5243<br>AD5245<br>AD5246<br> AD5247<br> AD5248<br> AD5263I<br> AD5280<br> AD5282  | I2C | Potentionmeter | Andreas Riegg | [Forum](https://groups.google.com/d/topic/webiopi/8NvzHB-4s98/discussion) |
| AD5160<br> AD5161S<br> AD5162<br> AD5165<br> AD5200<br> AD5201<br> AD5204<br> AD5206<br> AD5263S<br> AD5290<br> AD8400<br> AD8402<br> AD8403 | SPI | Potentionmeter | Andreas Riegg | |
| AD5204DC<br> AD5161DC<br> AD5263DC<br> AD5290DC<br> AD8403DC | SPI | AD5204 family Potentionmeter | Andreas Riegg | |

## Digital

| Name   | Bus | Descriptions                               | Author(s)      | Link |
| ---    | --- | ---                                        | ---            | --- |
| DS2408 | 1-Wire | 8-channels Addressable Switch | Stuart Marsden | [trouch](http://webiopi.trouch.com/DS2408.html) |
| MCP23008 <br> MCP23009 <br> MCP23017 <br> MCP23018 | I2C | I/O Expander | Eric PTAK | [trouch](http://webiopi.trouch.com/MCP230xx.html) |
| MCP23S08 <br> MCP23S09 <br> MCP23S17 <br> MCP23S18 | SPI | I/O Expander | Eric PTAK | [trouch](http://webiopi.trouch.com/MCP23Sxx.html) |
| PCF8574 | I2C | I/O Expander | Eric PTAK | [trouch](http://webiopi.trouch.com/PCF8574.html) |
| PCA9530 | I2C | 2-bit I2C-bus LED dimmer | Andreas Riegg | [trouch](http://webiopi.trouch.com/issues/104/) |
| PCA9535<br>PCA9555 | I2C | PCA953X seriesIO Expander | Andreas Riegg | [trouch](http://webiopi.trouch.com/issues/122/) |
| PCA9698 | I2C | 40-bit Fm+ I2C-bug advanced I/O port | Andreas Riegg | [trouch](http://webiopi.trouch.com/issues/103/) |
| DS2408<br>DS2413 | 1-Wire | 1-Wire 8-Channel Addressable Switch | Andreas Riegg  | [trouch](http://webiopi.trouch.com/issues/95/) |


## Sensors

| Name   | Bus | Descriptions                               | Author(s)      | Link |
| ---    | --- | ---                                        | ---            | --- |
| BMP085 <br> BMP180 | I2C | Pressure and Temperature Sensors | Eric PTAK | [trouch](http://webiopi.trouch.com/BMP085.html) | 
| DS1822 <br> DS1825 <br> DS18B20 <br> DS18S20 <br> DS28EA00 | 1-Wire | Temperature sensors | Eric PTAK | [trouch](http://webiopi.trouch.com/OneWireTemp.html) | 
| TMP75 <br> TMP102 <br> TMP275 | I2C | Temperature sensor | Eric PTAK | [trouch](http://webiopi.trouch.com/TMPXXX.html) |
| TSL2561 | I2C | Luminosity sensor | Andreas Riegg | [trouch](http://webiopi.trouch.com/TSL2561.html) |
| TSL4531 | I2C | Luminosity sensor | Andreas Riegg | [trouch](http://webiopi.trouch.com/TSL4531.html) |
| VCNL4000 | I2C | Luminosity and Distance sensor with IR | Andreas Riegg | [trouch](http://webiopi.trouch.com/VCNL4000.html) |
| BME280 | I2C | Temperature, Humidity, and Pressure sensors| Evil Asvachin  | [Evil's HP](https://mrevil.asvachin.eu/electronics/weather_station/) |
| MCP9808| I2C | Temperature sensor                         | Andreas Riegg  | [Forum](https://groups.google.com/d/topic/webiopi/Jv4bw9IL-w4/discussion) |
| HT21D  | I2C | Temperature and Humidity sensors           | Zoltán Zörgő   | [trouch](http://webiopi.trouch.com/issues/92/) |

## Hats / Expansion Boards

| Name   | Bus | Descriptions                               | Author(s)      | Link |
| ---    | --- | ---                                        | ---            | --- |
| xxx | I2C | xxx | x | [HP](url) |

## RTC

| Name   | Bus | Descriptions                               | Author(s)      | Link |
| ---    | --- | ---                                        | ---            | --- |
| DS1307<br>DS1337<br>DS1338<br>DS3231 | I2C | RTC | Andreas Riegg | [trouch](http://webiopi.trouch.com/issues/116/) |
| MCP7940 | I2C | RTC | Andreas Riegg | [trouch](http://webiopi.trouch.com/issues/116/) |

## Memory

| Name   | Bus | Descriptions                               | Author(s)      | Link |
| ---    | --- | ---                                        | ---            | --- |
| AT24C | I2C | AT24C compatible 16-bit addressing EEPROM | Andreas Riegg | [trouch](http://webiopi.trouch.com/issues/132/) |

# for Developers
Please refer to WebIOPi Device Driver Guide by Andreas Riegg; http://www.t-h-i-n-x.net/resources/WebIOPi-Driver-120.pdf, if you would like to develop a new driver.

