# Lab 02: Personal Smart Campus Assistant

ชื่อ-นามสกุล: ภาณัฏฐ์ศญา โชติ

รหัสนักศึกษา: 67160173

## 1. วิธีติดตั้งและรัน

ติดตั้ง dependencies ด้วย `python -m pip install -r 03_Starter_Code/requirements.txt` และ `python -m pip install -r 04_Mock_Services/requirements.txt` จากโฟลเดอร์หลักของงาน

เปิด Schedule Service และ Room Service ในสอง Terminal ด้วย `python schedule_service.py` และ `python room_service.py` จากโฟลเดอร์ `04_Mock_Services`

จากโฟลเดอร์ `03_Starter_Code` รัน `python main.py` และทดสอบด้วย `python -m pytest -v`

## 2. สิ่งที่ทำสำเร็จ / สิ่งที่ยังไม่สำเร็จ

- สำเร็จ: REST API Client สำหรับ Schedule และ Room, Controller บูรณาการทั้งสองระบบ, Rule-Based Intent Router และข้อผิดพลาดสำหรับ service ที่ไม่พร้อมใช้งาน
- สำเร็จ: จัดการกรณีไม่มีคาบเรียน, ไม่มีห้องว่าง, เวลาผิดรูปแบบ, รหัสนักศึกษาไม่ถูกต้อง และเวลาหลังปิดทำการ
- ส่วนเสริม Gemini ทำได้เท่าที่ระบบคีย์และ environment รองรับ

## 3. ผลการทดสอบ

รัน `python -m pytest -v` ผลการทดสอบล่าสุด:

`51 passed`

## 4. ลำดับการทำงานของคำถามข้อ 3

ผู้ใช้ส่งรหัสนักศึกษาและคำถามไปยัง Gradio UI จากนั้น Router ตรวจสอบคำสำคัญแล้วเลือก intent `integrated`

Controller เรียก Schedule Service เพื่อดึงคาบเรียนของรหัสนั้นในวันที่อ้างอิง 2026-12-02 และหาว่าเลิกเรียนช้าที่สุดเมื่อไร

ระบบคำนวณช่วงเวลาค้นหาเป็น `เลิกเรียน` ถึง `เลิกเรียน + 120 นาที` โดยไม่เกิน 20:00 จากนั้นส่งช่วงเวลานี้ไป Room Service และแปลงผลรายการห้องว่างเป็นข้อความภาษาไทย

## 5. ตอบคำถามหัวข้อ 4

### (ก) Schedule Service และ Room Service ต่างกันอย่างไร

Schedule Service เป็นระบบข้อมูลตารางเรียนโดยรับ `student_id` และ `date` เพื่อคืนชื่อนักศึกษาและคาบเรียน ส่วน Room Service เป็นระบบข้อมูลห้องและการจอง โดยรับ `date`, `start`, `end` เพื่อตรวจช่วงเวลาที่ทับการจองและคืนรายชื่อห้องที่ว่าง

### (ข) ทำไมคำถามข้อ 3 ใช้บริการเดียวไม่ได้

คำถามข้อ 3 ต้องรู้เวลาสิ้นสุดของคาบเรียนจากตารางนักศึกษาก่อน จึงต้องเรียก Schedule Service เพื่อหาเวลาที่เลิกเรียน จากนั้นนำเวลานั้นไปตรวจห้องว่างใน Room Service ดังนั้นต้องใช้ทั้งสองบริการและเชื่อมผลจากด้านข้างของ Service

## 6. ปัญหาที่พบและวิธีแก้

เมื่อติดตั้งครั้งแรกพบว่า Python environment ไม่มี `fastapi`, `requests` และแพ็กเกจที่จำเป็น จึงติดตั้ง dependencies จากไฟล์ requirements ของทั้ง mock services และ starter code ก่อนเริ่มรัน

## 7. ส่วนเสริม Gemini (ถ้าทำ)

โหมด Gemini มีหน้าที่ส่งคำถามให้โมเดลแยก intent และ fallback ไป Rule-Based Router เมื่อไม่มีคีย์ API, API ผิดพลาด หรือผลไม่อยู่ในรูปแบบที่อนุญาต Rule-Based Router จึงทำให้แอปไม่พังและตอบคำถามพื้นฐานได้อย่างน่าเชื่อถือ
