## Working Principle
<img width="1016" height="358" alt="image" src="https://github.com/user-attachments/assets/d4bc2418-a6c3-4672-ab72-7a61186177b1" />

## Specifications
<img width="1091" height="495" alt="image" src="https://github.com/user-attachments/assets/fc9556df-0ffb-4d49-929f-0b43f07eaff0" />

## Schematic for Digital Input on Artron Farm One Board
<img width="772" height="376" alt="image" src="https://github.com/user-attachments/assets/e49a6f36-f730-4f42-8ab0-1fd320be5420" />

## Schematic on the Flow Meter
<img width="549" height="454" alt="image" src="https://github.com/user-attachments/assets/74656c32-b5ac-468e-8e5a-7d2c8887a429" />

## Wiring
* Red    --> 5V
* Black  --> GND
* Yellow --> D1A (IO34)
* Also, connect other GND to D1B 

## Code 1: Test the Magnetic Pickup Sensor to count the Pulse
```
# Board Artron Farm One
# Flow Meter: AICHI OF05ZAT
# Wiring:
#  Rwd    --> 5V
#  Black  --> GND
#  Yellow --> D1a (IO34)
#  Also Connect Other GND to D1b

from machine import Pin 
from time import sleep_ms

D1 = 34   # Use D1 Channel to read the pulse
i = 0     # Pulse counter

def counter(pin):
    global i
    i = i+1
    print(i)

tick = Pin(D1, Pin.IN)
tick.irq(trigger=Pin.IRQ_FALLING, handler=counter)

while True:
    pass
```