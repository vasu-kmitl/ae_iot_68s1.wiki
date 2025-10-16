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

D1 = 34   # Use D1 Channel to read the pulse
i = 0     # Pulse counter

def counter_irq(pin):
    global i
    i = i+1
    print(i)

pulse_check = Pin(D1, Pin.IN)
pulse_check.irq(trigger=Pin.IRQ_FALLING, handler=counter_irq)

while True:
    pass
```

ต่อไป เพิ่ม Timer เพื่อแสดงผลตามรอบเวลา (interval) ที่กำหนด

### เพิ่ม
* from machine import Timer
* ฟังก์ชั่น timer_irq
* สร้าง Timer object
* กำหนดการใช้งาน เช่น ระยะเวลา และชื่อฟังก์ชั่นที่จะให้ไปทำงาน (timer_irq)

## Code 2: เพิ่ม Timer
```
from machine import Pin, Timer 

D1 = 34   # Use D1 Channel to read the pulse
i = 0     # Pulse counter

def counter_irq(pin):
    global i
    i = i+1

def timer_irq(timer):
    print(i)

pulse_check = Pin(D1, Pin.IN)
pulse_check.irq(trigger=Pin.IRQ_FALLING, handler=counter_irq)
tmr = Timer(0)
tmr.init(period = 5000, callback=timer_irq) # 5 second interval

while True:
    pass
```

อาจเพิ่มค่า maximum ไว้ reset counter
```
N = 500  # Set maximum value to reset the counter

def counter_irq(pin):
    global i
    i = i+1
    if i >= N:
        i = 0
        print('Counter has been reset.')
```
นอกจากนี้ ขั้นต่อไปให้เอาค่า volume per pulse (จาก datasheet) มาคำนวณหาปริมาตรน้ำที่ปั๊มได้ต่อไป
``
รวมถึงอาจเพิ่มเงื่อนไขถ้าค่า counter หรือปริมาตรไม่เปลี่ยน ก็ไม่ต้อง publish (ขึ้นกับความเหมาะสม)