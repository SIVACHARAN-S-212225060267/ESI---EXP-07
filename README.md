# ESI---EXP-07

# EXP 07 – INTERFACING A 16×2 LCD WITH ARDUINO USING AN I2C MODULE FOR SENSOR DATA DISPLAY

**Name:** SIVACHARAN S
**Register Number:** 212225060267

## AIM
To interface a 16×2 LCD with an Arduino UNO using an I2C module and display the temperature and humidity read from a DHT11 sensor.

## OBJECTIVES
- To understand how a 16×2 LCD works.
- To interface the LCD with Arduino through an I2C module.
- To reduce the number of GPIO pins needed for the LCD.
- To interface a DHT11 temperature and humidity sensor.
- To display the sensor readings on the LCD.

## TOOLS REQUIRED
### Hardware
1. Arduino UNO
2. 16×2 LCD
3. I2C LCD module (PCF8574)
4. DHT11 temperature and humidity sensor
5. Breadboard
6. Jumper wires
7. USB cable

### Software
1. Arduino IDE / Wokwi simulator
2. `LiquidCrystal_I2C` library
3. `DHT` sensor library

## COMPONENTS
**Arduino UNO** – reads the DHT11 data and sends it to the LCD.

**16×2 LCD** – shows 16 characters on each of its 2 rows; used here for temperature and humidity.

**I2C module** – lets the LCD be driven with only two signal lines: SDA (data) on A4 and SCL (clock) on A5.

**DHT11** – measures temperature and relative humidity and sends them on a single digital data pin.

## CIRCUIT CONNECTIONS
### I2C LCD to Arduino UNO
| I2C LCD Pin | Arduino UNO |
| ----------- | ----------- |
| VCC         | 5V          |
| GND         | GND         |
| SDA         | A4          |
| SCL         | A5          |

### DHT11 to Arduino UNO
| DHT11 Pin | Arduino UNO |
| --------- | ----------- |
| VCC       | 5V          |
| DATA      | D2          |
| GND       | GND         |

## BLOCK DIAGRAM
**DHT11 Sensor → Arduino UNO → I2C Module → 16×2 LCD**

## WORKING PRINCIPLE
1. The DHT11 measures temperature and humidity.
2. The Arduino reads the values from the DHT11 data pin.
3. The values are sent to the LCD over I2C.
4. Temperature is shown on the first row and humidity on the second.
5. The readings are refreshed every 2 seconds.

## ALGORITHM
1. Start.
2. Initialise the LCD over I2C and turn on the backlight.
3. Initialise the DHT11 sensor.
4. Read temperature and humidity.
5. If the reading fails, display "Sensor Error".
6. Otherwise, display temperature on row 1 and humidity on row 2.
7. Wait 2 seconds and repeat.

## PROGRAM
```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <DHT.h>

#define DHTPIN 2
#define DHTTYPE DHT11

LiquidCrystal_I2C lcd(0x27, 16, 2);
DHT dht(DHTPIN, DHTTYPE);

void setup()
{
  lcd.init();
  lcd.backlight();
  dht.begin();

  lcd.setCursor(0, 0);
  lcd.print("Sensor Monitor");
  delay(2000);
  lcd.clear();
}

void loop()
{
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  if (isnan(temperature) || isnan(humidity))
  {
    lcd.clear();
    lcd.setCursor(0, 0);
    lcd.print("Sensor Error");
    delay(2000);
    return;
  }

  lcd.clear();

  lcd.setCursor(0, 0);
  lcd.print("Temp: ");
  lcd.print(temperature);
  lcd.print((char)223);
  lcd.print("C");

  lcd.setCursor(0, 1);
  lcd.print("Humidity: ");
  lcd.print(humidity);
  lcd.print("%");

  delay(2000);
}
```

## PROCEDURE
1. Open Arduino IDE or Wokwi and create a new Arduino UNO project.
2. Add the Arduino UNO, DHT11 and 16×2 LCD with I2C module.
3. Connect DHT11 DATA to D2, LCD SDA to A4 and LCD SCL to A5.
4. Connect VCC and GND for both modules.
5. Install/include the `DHT` and `LiquidCrystal_I2C` libraries.
6. Upload or run the program.
7. Observe the temperature and humidity on the LCD.

## OBSERVATION
| S.No | Temperature (°C) | Humidity (%) |
| ---: | ---------------: | -----------: |
| 1    | 25               | 60           |
| 2    | 26               | 62           |
| 3    | 27               | 64           |

## OUTPUT
<img width="516" height="387" alt="Output" src="https://github.com/user-attachments/assets/5e280bf9-7ae5-4da1-aa09-8c85631263d7" />

The LCD shows readings such as:
```text
Temp: 28.0°C
Humidity: 56.0%
```

## RESULT
Thus, the 16×2 LCD was interfaced with the Arduino UNO using an I2C module, and the temperature and humidity from the DHT11 sensor were displayed on the LCD successfully.
