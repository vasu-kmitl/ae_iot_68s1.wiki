# NDIR Infrared Carbon Dioxide (CO2) Sensor Module (MH-Z19B)
* https://www.winsen-sensor.com/d/files/infrared-gas-sensor/mh-z19b-co2-ver1_0.pdf
* https://medium.com/tichise/m5stackで家とオフィスの二酸化炭素濃度を計測した-3553f7a1434d

## Specifications
<img width="326" height="578" alt="image" src="https://github.com/user-attachments/assets/eb5f7a0d-1778-46fa-9d07-3e4d90321452" /><br>
<img width="604" height="249" alt="image" src="https://github.com/user-attachments/assets/07735d18-6548-4137-832a-4da376a51afe" /><br>

## Pinout
<img height="200" alt="image" src="https://github.com/user-attachments/assets/9b0ce6d2-e627-4ebf-b5ab-face064e1eb4" /><br>
<img height="200" alt="image" src="https://github.com/user-attachments/assets/6e881a32-5fcc-424f-9924-f69e31a03bec" /><br>

<img height="200" alt="image" src="https://github.com/user-attachments/assets/c7bcd7f9-83f0-4b62-8981-be4ab8dd2e73" />
<img height="200" alt="image" src="https://github.com/user-attachments/assets/00cc5706-750a-4ce5-b02b-549f159b7385" /><br>
<img height="200" alt="image" src="https://github.com/user-attachments/assets/c6c5c272-fc58-4524-9a8f-7c831e9fe092" /><br>

## Read CO2 Concentration from UART
<img width="800" height="444" alt="image" src="https://github.com/user-attachments/assets/a4ffc484-4fd9-4ae3-b7bc-62b0833efed0" /><br>
<img width="1069" height="422" alt="image" src="https://github.com/user-attachments/assets/963d63a7-f501-4d3f-b39d-58140bf5d95d" /><br>
* ถ้าต้องการคำนวณ Checksum เพื่อดูความถูกต้องของการรับส่งข้อมูล (optional และดูคู่มือประกอบเพิ่มเติม)<br>
<img width="1070" height="352" alt="image" src="https://github.com/user-attachments/assets/acade218-06b6-430b-82fa-9887cc8512f8" /><br>

* ตัวอย่างบน MicroPython ที่ดีมาก แต่เป็นภาษาญี่ปุ่น<br>
\- https://medium.com/tichise/m5stackで家とオフィスの二酸化炭素濃度を計測した-3553f7a1434d<br>

# Connection
MHZ19B <---> Artron Farm1<br>
RX  <---> TX2 (IO17 / In Header)<br>
TX  <---> RX2 (IO16 / In Header)<br>
5V  <---> 5V<br>
GND <---> GND<br>
<img height="500" alt="image" src="https://github.com/user-attachments/assets/e7a09ccf-ca45-4845-ace8-19bf5fe2d439" /><br>

# Code
```
# MH-Z19B CO2 Sensor
# https://www.winsen-sensor.com/d/files/infrared-gas-sensor/mh-z19b-co2-ver1_0.pdf
# https://medium.com/tichise/m5stackで家とオフィスの二酸化炭素濃度を計測した-3553f7a1434d

from machine import UART, Pin
from time import sleep

uart = UART(tx=17, rx=16)
uart.init(9600, bits=8, parity=None, stop=1)

while True:
    request  = bytearray(b'\xff\x01\x86\x00\x00\x00\x00\x00\x79') # Read CO2 ppm Command
    response = bytearray(9)  # Prepare an array to store the response
    uart.flush()             # Clean unnecessary data on UART port 

    uart.write(request)         # Send the request
    uart.readinto(response, 9)  # Read the response (know that there are 9 bytes from manual)

    ppm = response[2]*256 + response[3]  # CO2 concentration = HIGH*256 + LOW 
    print (ppm)

    sleep(5)
```

