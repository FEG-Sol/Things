# Arduino Code-Schnipsel

## LCD verwenden
### Ganz oben, vor setup()
```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
LiquidCrystal_I2C lcd(0x27, 16, 2);
```
### Setup
```cpp
lcd.init();
lcd.backlight();
```

### Im laufenden Code
```cpp
lcd.setCursor(0, 0);
lcd.print("Fertig!");
lcd.setCursor(0, 1);
lcd.print(dauer);

lcd.clear(); // Display löschen
```

## Auf Tastendruck warten
### Setup
```cpp
pinMode(4, INPUT_PULLUP);
```
### Im laufenden Code
```cpp
while (digitalRead(4) == 1) { }
while (digitalRead(4) == 0) { }
```

## Zählen
### Ganz oben, vor setup()
```cpp
int klicks;
```
### Im laufenden Code
```cpp
klicks = klicks + 1;
```

## Bedingung prüfen mit if()
### Im laufenden Code
```cpp
if (klicks == 10) {

}
```

## Zeit bestimmen
### Ganz oben, vor setup()
```cpp
unsigned long startzeit, endzeit, dauer;
```
### Im laufenden Code
```cpp
startzeit = millis();

endzeit = millis();
dauer = endzeit - startzeit;
```

## Pause machen
### Im laufenden Code
```cpp
delay(2000);
```

## Zufallszahlen
### Ganz oben, vor setup()
```cpp
int wurf;
```
### Setup
```cpp
randomSeed(analogRead(A1));
```
### Im laufenden Code
```cpp
wurf = random(1, 7);
```
