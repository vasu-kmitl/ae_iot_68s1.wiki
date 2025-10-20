## Specifications
ภายในตัวเซนเซอร์จะมี สารกึ่งตัวนำชนิด SnO₂ (Tin Dioxide) เคลือบบนฐานเซรามิก พร้อมลวดความร้อน (heater coil) ที่ใช้ให้ความร้อนกับสารนี้เพื่อให้ทำงานได้ในอุณหภูมิที่เหมาะสม (ประมาณ 200–400 °C)<br><br>
ใน อากาศบริสุทธิ์ (Clean Air) พื้นผิวของ SnO₂ จะดูดซับออกซิเจน (O₂) จากอากาศ ทำให้เกิดไอออน O⁻, O²⁻ ซึ่งจะดึงอิเล็กตรอนออกจากชั้นนำไฟฟ้าของ SnO₂ → ความต้านทานสูง
เมื่อมี ก๊าซที่รีดิวซ์ได้ (Reducing Gas) เช่น แอมโมเนีย (NH₃), เบนซีน, คาร์บอนไดออกไซด์บางชนิด, คาร์บอนมอนอกไซด์, ไฮโดรเจน ฯลฯ เข้ามา<br>
→ ก๊าซเหล่านี้จะทำปฏิกิริยากับออกซิเจนที่ดูดซับไว้บนผิว SnO₂<br>
→ ปล่อยอิเล็กตรอนกลับคืนสู่สารกึ่งตัวนำ<br>
→ ทำให้ ความต้านทานไฟฟ้าของ SnO₂ ลดลง<br>
* https://www.winsen-sensor.com/d/files/PDF/Semiconductor%20Gas%20Sensor/MQ135%20(Ver1.4)%20-%20Manual.pdf
* https://www.olimex.com/Products/Components/Sensors/Gas/SNS-MQ135/resources/SNS-MQ135.pdf

<img width="787" height="551" alt="image" src="https://github.com/user-attachments/assets/86ff9fbc-3c77-4f2e-81d0-e21063c4c5a7" />
<img width="782" height="272" alt="image" src="https://github.com/user-attachments/assets/60df12b8-64e8-40c6-9b5a-a7e4f48ce8d7" />
<img width="240" height="168" alt="image" src="https://github.com/user-attachments/assets/118f7e0f-ba6f-40e2-92d6-d7f3dca50f2a" />

# Schematic Diagram
<img width="562" height="277" alt="image" src="https://github.com/user-attachments/assets/3c557f01-208e-44ab-8a7c-8aec841fccf0" /><br>
<img width="556" height="244" alt="image" src="https://github.com/user-attachments/assets/8c65df54-6e85-424e-8421-cf4c873dc14b" /><br>
* พิจารณาเฉพาะส่วนที่อ่านค่าแก๊ส<br>
<img width="506" height="396" alt="image" src="https://github.com/user-attachments/assets/3dd98487-9b9a-4c9e-8015-8d22c1ff5fbb" /><br>
<img width="419" height="375" alt="image" src="https://github.com/user-attachments/assets/d9b876de-1b4b-449f-b5b5-5b4f5a85f067" /><br>
<img width="226" height="142" alt="image" src="https://github.com/user-attachments/assets/79b22aa3-0998-4874-a6d1-d70bfb75bd11" /><br>
* บอร์ดที่ใช้ ใส่ RL = 1 kOhm<br>
* จาก datasheet พบว่า Rs สำหรับ Ammonia มีค่าในช่วง 30k-200k Ohm<br>
* จึงควรเปลี่ยน RL เป็น 20 kOhm เพื่อให้ได้ย่ายของ Vout ที่เหมาะสม<br>
<img width="247" height="134" alt="image" src="https://github.com/user-attachments/assets/7c1364d4-2518-48a3-aa8a-4a46133fb01b" /><br>


## การแปลงเป็นสัญญาณไฟฟ้า
* ตัวเซนเซอร์จะต่อเป็นวงจรแบ่งแรงดัน (Voltage Divider) กับ ตัวต้านทานภายนอก (Load Resistor, RL)<br>
* เมื่อความต้านทานของ SnO₂ (Rs) เปลี่ยน → แรงดันตกคร่อม RL ก็เปลี่ยน<br>
* เราสามารถวัดแรงดันที่ RL แล้วนำไปคำนวณค่าความเข้มข้นของก๊าซได้จากสัดส่วน<br><br>

Rs/Ro = Gas Concentration<br><br>

โดย Ro คือค่าความต้านทานของเซนเซอร์ใน Clean Air (ไม่มีก๊าซที่ต้องการตรวจจับ)<br>

## การทำงานของฮีตเตอร์ (Heater)
* ลวดความร้อน (H) ภายในเซนเซอร์ใช้แรงดัน 5 V เพื่อรักษาอุณหภูมิให้สาร SnO₂ ทำงานได้ดี
* หากฮีตเตอร์ทำงานไม่คงที่ → ค่า Rs จะไม่เสถียร → ต้องใช้แหล่งจ่ายไฟ 5 V ที่นิ่ง

## การนำไปใช้งานจริง
* ควรเผาไหม้หรือ pre-heat อย่างน้อย 24–48 ชั่วโมงก่อนใช้งานจริง
* ใช้กับไมโครคอนโทรลเลอร์ (Arduino, ESP32 ฯลฯ) โดยอ่านค่าแรงดันที่ขา analog
* การแปลงค่าความเข้มข้นต้องเทียบกับกราฟ Calibration จาก datasheet
* บางโมดูลมีขา Digital Output (DO) พร้อมวงจรเปรียบเทียบแรงดัน (Comparator) สำหรับการตั้งค่า threshold แบบง่าย

## Calibration Chart สำหรับ Ammonia
<img width="777" height="328" alt="image" src="https://github.com/user-attachments/assets/86169a5f-fbaa-4379-b408-cd4760c5e9c9" /><br>
* Rs คือ ความต้านทานของ sensor ที่วัดได้
* Ro คือ ความต้านทานของ sensor ที่วัดได้ใน clean air (ไม่มีแก๊สที่ต้องการวัด)
* Rso คือ ความต้านทานของ sensor ที่วัดที่ test condition (400 ppm)
* ในการศึกษาเบื้องต้นนี้ ยังไม่พิจารณาอิทธิพลจากอุณหถูมิและความชื้น <br><br>

* จากการนำกราฟข้างต้นมาหาสมการ regression สำหรับ ammonia โดย x = log(Rs/Ro), y = log(ppm)<br>
<img width="521" height="188" alt="image" src="https://github.com/user-attachments/assets/a6864a06-b335-446f-9cac-d85ba06f371b" /><br>
<img width="757" height="474" alt="image" src="https://github.com/user-attachments/assets/47d9f742-ed10-4544-82b1-bd1c464d65c8" /><br>
* ได้สมการ  log(ppm) = -2.25*log(Rs/Ro) + 0.659 <br>

## คำนวณ
<img width="721" height="586" alt="image" src="https://github.com/user-attachments/assets/e8646a9d-a720-4f6e-b4c7-cad4061b4d8f" /><br>
* ได้สมการ Rs/Ro = RL/Ro (Vc/Vo - 1) <br>
* เมื่อวัดค่า Vo ได้ ก็จะสามารถคำนวณ Rs/Ro และ ppm ได้ตามลำดับ
* พิจารณาที่ test condition 400ppm <br>
จากกราฟ Fig.3, จะได้ Rs/Ro = 0.135 <br>
จากกราฟ Fig.4, ที่อุณหภูมิ 30 degC, ความชื้น 60%RH จะได้ Rs/Ro = 1.0 <br>
จาก Rs/Ro = RL/Ro (Vc/Vo - 1)
ได้ 0.135 = 1k/Ro (1k/Ro -1)

## ADC Reading
```
from machine import ADC, Pin
from time import sleep

adc = ADC(Pin(32))       # IO32 (Native ESP32 port / No extra circuit on Artron Farm One Board)
adc.atten(ADC.ATTN_11DB) # for 3.3V Full range

while True:
    d  = adc.read()
    Vo = d/4096*3.3
    RsRo 
    print(d)
    sleep(1)
```

* https://www.modulemore.com/en/article/54/การใช้งานเซนเซอร์วัดแก๊ส-co2-ด้วย-mq135?srsltid=AfmBOopiczpgCA1LgSqvZnoD-b3V5HOuOlj-dVYVngfi_xA4N3Blybge
* https://github.com/rubfi/MQ135
* https://www.waveshare.com/wiki/MQ-135_Gas_Sensor
* https://files.waveshare.com/upload/6/62/MQ-135-Gas-Sensor-Schematic.pdf
* https://medium.com/@rubfi/measuring-co2-with-esp8266-and-micropython-41a599e927a6
* https://www.researchgate.net/publication/328875972_Influence_of_Temperature_and_Humidity_on_the_Output_Resistance_Ratio_of_the_MQ-135_Sensor
* https://www.codrey.com/electronic-circuits/how-to-use-mq-135-gas-sensor/
* https://easyeda.com/modules/MQ-135-Schematic-Module_14cf0a4bf8694912a79e60b4167deac0

