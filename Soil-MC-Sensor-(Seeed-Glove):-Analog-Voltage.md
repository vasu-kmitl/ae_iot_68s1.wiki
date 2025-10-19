## Pinouts

Capacitive Moisture Sensor is a soil moisture sensor based on capacitance changes.
* https://wiki.seeedstudio.com/Grove-Capacitive_Moisture_Sensor-Corrosion-Resistant/

<img height="300" alt="image" src="https://github.com/user-attachments/assets/4e165800-6559-4daf-b28a-896f88eadf62" />

* เนื่องจาก output เป็น analog voltage สามารถใช้ analog channel เพื่ออ่านค่าได้

## Code 1: ADC Reading on Artron Farm One's Analog Input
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
<img width="563" height="1000" alt="image" src="https://github.com/user-attachments/assets/a3169b72-ce0e-49c2-adc9-4e1c17b148a3" />


* โดยมี pin ที่เชื่อมกับ ADC อยู่ 2 pins คือ 27 และ 32 ซึ่งทั้ง 2 ขานี้จะได้ resolution และ sensitivity มาตรฐานของ ESP32 คือ 3.3V = 2^12 = 4096

## Code 1: ADC Reading on Artron Farm One's Native Analog Input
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
## ADC Attenuation (Optional)
* สิ่งที่ต้องพิจารณาในการใช้ ADC อย่างมีประสิทธิภาพบน MicroPython คือการกำหนด Attenuation ที่เหมาะสม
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

## Calibration
* ในการใช้งานที่ถูกต้อง จำเป็นต้องมีการ calibrate ค่าของ sensor ให้สัมพันธ์กับค่าทางกายภาพจริงที่ต้องการอ่าน
* ในกรณีนี้ เป็นการใช้เซนเซอร์เพื่อวัดค่าความชื้น จึงต้องทำการ calibrate ค่าของเซนเซอร์กับความชื้นดิน
* ตัวอย่างส่วนใหญ่นิยมอ่านค่าเซนเซอร์จุ่มน้ำแทนความชื้น 100% และเซนเซอร์ในอากาศแทนความชื้น 0% ซึ่ง 
* แนวคิดข้างต้น "ผิด" เนื่องจากสิ่งที่ต้องการวัดที่จริง คือ ความชื้นใน "ดิน" โดยการอ่านค่า capacitance ซึ่งวิธีข้างต้นไม่มีดิน ค่าที่ได้จึงเป็นเพียงตัวแทน capacitance ของน้ำและอากาศ
* วิธีที่ถูกต้องคือการเตรียมตัวอย่างดินที่ความชื้นต่างๆกัน ตั้งแต่แห้งสนิท (ด้วยตู้อบลมร้อน) ไปจนถึงเปียกที่ field capacity (อิ่มตัวด้วยน้ำ/อุ้มน้ำโดยไม่หยดหรือล้นออกมา) ทำแล้ววัดค่า digital number ที่สัมพันธ์กับ capacitance ที่ความชื้นที่ต่างกันนั้น
* ควรทดลองโดยมีค่าความชื้น 4-5 ระดับ และแต่ละระดับ มีจำนวนตัวอย่าง 3 ซ้ำเป็นอย่างน้อย
* หลังจากการวัด ให้นำดินไปอบในตู้อบลมร้อน ชั่งมวลดินทั้งเปียกและแห้ง แล้วคำนวณค่าความชื้น ดังนี้<br>

**MC=(w−d)/w∗100<br>**
where <br>
\- MC is the moisture content (% dry basis)<br>
\- w is the weight while wet<br>
\- d is the weight while dry<br>

* จากนั้นนำไป plot graph แล้วหาสมการ regression เพื่อใช้ในการคำนวณค่าความชื้นจากค่า digital number ที่ได้
<img width="573" height="384" alt="image" src="https://github.com/user-attachments/assets/61eee3fd-a25c-4623-9a26-cf307129051a" />

