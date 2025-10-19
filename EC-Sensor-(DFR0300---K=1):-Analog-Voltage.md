## Specifications
* https://www.dfrobot.com/product-1123.html

## Calibration Example
* เป็นตัวเลขโดยประมาณ ควรทดลองให้ได้ค่าที่แท้จริง  
* ในการ calibration ระวังการปนเบื้นของสารละลาย ล้างให้สะอาดและเช็ดให้แห้งทุกครั้ง
<img width="969" height="477" alt="image" src="https://github.com/user-attachments/assets/dea1450b-68f3-4634-ac83-6d422b2728de" />

## Code
```
from machine import ADC, Pin
from time import sleep

adc = ADC(Pin(36))

while True:
    d = adc.read()
    EC =  (d+50.8)/273.7
    print(d, EC)
    sleep(3)
```
* ให้ศึกษาเรื่อง ADC เพื่อให้อ่านค่าได้อย่างเหมาะสมแม่นยำ<br>
https://github.com/vasu-kmitl/ae_iot_68s1/wiki/ADC
