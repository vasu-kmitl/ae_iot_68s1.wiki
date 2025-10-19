## Pinouts

Capacitive Moisture Sensor is a soil moisture sensor based on capacitance changes.
* https://wiki.seeedstudio.com/Grove-Capacitive_Moisture_Sensor-Corrosion-Resistant/

<img height="300" alt="image" src="https://github.com/user-attachments/assets/4e165800-6559-4daf-b28a-896f88eadf62" />

* เนื่องจาก output เป็น analog voltage สามารถใช้ analog channel เพื่ออ่านค่าได้

```
from machine import ADC, Pin
from time import sleep

adc = ADC(Pin(36))       # A1 Channel on Artron Farm One Board
adc.atten(ADC.ATTN_11DB) # for 3.3V Full range

while True:
    d = adc.read()
    print(d)
    sleep(1)
```

* อย่างไรก็ตาม Artron Farm One Board ใช้จงจรเพื่อขยาย maximum voltage ขึ้นไป 3 เท่า (ดูจาก sheet รายวิชาที่อธิบายบอร์ดนี้) ทำให้สามารถรับสัญญาณสูงสุดได้ถึง 9.9V (จากปกติ 3.3V ใน ESP32 โดยทั่วไป) แต่ก็ส่งผลให้ output จากวงจรวัดทั่วไปที่ใช้แหล่งจ่ายไฟ 3.3V ซึ่งมี output ไม่เกิน 3.3V หรือ 5V มี resolution ลดลง 3 หรือ 2 เท่า ตามลำดับ คือแสดงค่า digital สูงสุดได้เพียง 4096/3 หรือ 4096/2 จากค่าเต็มสเกลที่ 4096
* พบว่าบอร์ด Artron Farm One มี header ที่เชื่อมต่อกับ IO pin ปกติ ไว้ด้วย ดังภาพ

<img height="400" alt="image" src="https://github.com/user-attachments/assets/fe9232e8-7ac7-4fac-bc7a-feaedd6e77d2" />

* โดยมี pin ที่เชื่อมกับ ADC อยู่ 2 pins คือ 27 และ 32 ซึ่งทั้ง 2 ขานี้จะได้ resolution และ sensitivity มาตรฐานของ ESP32 คือ 3.3V = 2^12 = 4096

```
from machine import ADC, Pin
from time import sleep

adc = ADC(Pin(32))       # IO32 (Native ESP32 port / No extra circuit on Artron Farm One Board)
adc.atten(ADC.ATTN_11DB) # for 3.3V Full range

while True:
    d = adc.read()
    print(d)
    sleep(1)
```

* นอกจากนี้ สิ่งที่ต้องพิจารณาในการใช้ ADC บน MicroPython คือการกำหนด Attenuation ที่เหมาะสม
* เนื่องจากที่จริงแล้ว ADC บน ESP32 ใช้ Vref = 1.1V

$$ \text{Attenuation (dB)} = 20 \times \log_{10} \left( \frac{V_{in}}{V_{out}} \right) $$
$$ \frac{V_{in}}{V_{out}} = 10^{\text{dB}/20} = \text{Ratio} $$

* โดย  
\- Vin คือ แรงดันที่ป้อนให้กับ ESP32 เพื่อแปลงเป็นค่า digital  
\- Vout คือ แรงดันที่ ADC ได้รับ  
\- Ratio หรือ สัดส่วนระหว่าง Vin/Vout คืออัตราการลดทอนสัญญาณ  

* ที่ Attn = 0dB (ไม่มีการลดขนาดสัญญาณ) ค่า digital 4096 = 1.1V
* ESP32 สามารถตั้งค่า Attn เป็น -2.5dB -6dB และ -11dB เพื่อให้สามารถวัดแรงดันที่สูงกว่า 1.1V ได้  

<img width="495" height="122" alt="image" src="https://github.com/user-attachments/assets/a3290d4b-96de-4f5a-857c-8b6764bc18c3" /><br>

\*  Vin = Vout * Ratio โดย Vin (max) = 1.1 * Ratio คือ Vin ที่ป้อนแล้วได้แรงดันที่ ADC 1.1V (maximum ADC voltage)  
\** Vin สูงสุดที่ Attn 11 dB คำนวณได้ 3.9V แต่ ESP32 รับแรงดันได้เพียง 3.3V ส่งผลให้ช่วงปลายของย่านนี้ มีปัญหา saturation และ nonlinearity


 