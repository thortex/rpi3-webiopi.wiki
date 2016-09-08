# Supported Devices

## Bus Interface
* UART
* I2C
* SPI
* 1-Wire

## Analog

## Digital

## Sensors

 | Name   | Bus | Descriptions                               | Author(s)      | Link      |
 | ---    | --- | ---                                        | ---            | --- |
 | BMP085 | I2C | Temperature, Humidity, and Pressure sensors| Evil Asvachin  | [Evil's HP](https://mrevil.asvachin.eu/electronics/weather_station/) |
 | MCP9808| I2C | Temperature sensor                         | Andreas Riegg  | [Forum](https://groups.google.com/d/topic/webiopi/Jv4bw9IL-w4/discussion) |
 | HT21D  | I2C | Temperature and Humidity sensors           | Zoltán Zörgő   | [trouch](http://webiopi.trouch.com/issues/92/) |

## Hats

## RTC

## Memory


### MCP3424 ADC driver
Added Microchip MC3424 ADC driver written by Justin Miller. Please refer to https://groups.google.com/d/topic/webiopi/v8xuijB8yyk/discussion for the original resources.

### Analog Devices Digital Potentionmeter 
Added Analog Devices Digital Potentionmeter driver written by Andreas Riegg. Please refer to https://groups.google.com/d/topic/webiopi/8NvzHB-4s98/discussion for the original resources.

* Supported: AD5161I, AD5241, AD5242, AD5243, AD5245, AD5246, AD5247, AD5248, AD5263I, AD5280, AD5282

### PCA953X/PCA9555 IO Expander driver
Added PCA953X series IO Expaner driver written by Andreas Riegg. Plase refer to http://webiopi.trouch.com/issues/122/ for the original resources.

### DS1307 series / MCP7940 RTC driver
Added DS1307, DS1337, DS1338, DS3231 and MCP7940 RTC driver written by Andreas Riegg. Please refer to http://webiopi.trouch.com/issues/116/ for the original resources.

### AT24C compatible 16-bit addressing EEPROM driver 
Added AT24C copatible 16-bit addressing EEPROM driver written by Andreas Riegg. Please refer to http://webiopi.trouch.com/issues/132/ for the original resources.


## SPI

### Analog Devivces Digital Potentionmeter
Added Analog Devices Digital Potentionmeter driver written by Andreas Riegg.

* Supported: AD5160, AD5161S, AD5162, AD5165, AD5200, AD5201, AD5204, AD5206, AD5263S, AD5290, AD8400, AD8402, AD8403

### Analog Devices 5204 family Digital Potentionmeter
Added Analog Devices Digital Potentionmeter driver written by Andreas Riegg.

* Supported: AD5204DC, AD5161DC, AD5263DC, AD5290DC, AD8403DC

# for Developers
Please refer to WebIOPi Device Driver Guide by Andreas Riegg; http://www.t-h-i-n-x.net/resources/WebIOPi-Driver-120.pdf, if you would like to develop a new driver.

