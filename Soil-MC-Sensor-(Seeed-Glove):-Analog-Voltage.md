
Capacitive Moisture Sensor is a soil moisture sensor based on capacitance changes.
* https://wiki.seeedstudio.com/Grove-Capacitive_Moisture_Sensor-Corrosion-Resistant/

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/4e165800-6559-4daf-b28a-896f88eadf62" />

* เนื่องจาก output เป็น analog voltage สามารถใช้ analog channel เพื่ออ่านค่าได้
* อย่างไรก็ตาม Artron Farm One Board ใช้จงจรเพื่อขยาย maximum voltage ขึ้นไป 3 เท่า (ดูจาก sheet รายวิชาที่อธิบายบอร์ดนี้) ทำให้สามารถรับสัญญาณสูงสุดได้ถึง 9.9V (จากปกติ 3.3V ใน ESP32 โดยทั่วไป) แต่ก็ส่งผลให้ output จากวงจรวัดทั่วไปที่ใช้แหล่งจ่ายไฟ 3.3V ซึ่งมี output ไม่เกิน 3.3V หรือ 5V มี resolution ลดลง 3 หรือ 2 เท่า ตามลำดับ คือแสดงค่า digital สูงสุดได้เพียง 4096/3 หรือ 4096/2 จากค่าเต็มสเกลที่ 4096
* พบว่าบอร์ด Artron Farm One มี header ที่เชื่อมต่อกับ IO pin ปกติ ไว้ด้วย ดังภาพ
<img width="1354" height="628" alt="image" src="https://github.com/user-attachments/assets/fe9232e8-7ac7-4fac-bc7a-feaedd6e77d2" />
* โดยมี pin ที่เชื่อมกับ ADC อยู่ 2 pins คือ 27 และ 32 ซึ่งทั้ง 2 ขานี้จะได้ resolution และ sensitivity มาตรฐานของ ESP32 คือ 3.3V = 2^12 = 4096
* นอกจากนี้ สิ่งที่ต้องพิจารณาในการใช้ ADC บน MicroPython คือการกำหนด Attenuation ที่เหมาะสม
<img width="1121" height="650" alt="image" src="https://github.com/user-attachments/assets/e37e9b6e-da11-47ed-ba04-5e17856eb059" />
* เนื่องจากที่จริงแล้ว ADC บน ESP32 ใช้ Vref = 1.1V
* ดังนั้น ที่ Attn = 0dB (ไม่มีการลดขนาดสัญญาณ) ค่า digital 4096 = 1.1V
* ESP32 สามารถตั้งค่า Attn เป็น -2.5dB -6dB และ -11dB เพื่อให้ผู้ใช้กำหนดค่า Vref เป็น