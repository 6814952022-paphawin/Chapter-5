# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: การโปรแกรมเครือข่ายคอมพิวเตอร์
เสนอ: วสุพล เผือกนําผล
จัดทำโดย: นายปภาวิณ สืบวงษ์รุ่ง รหัสนักศึกษา 6814952022

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---



---

## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. การติดตั้งไลบรารีที่จำเป็น
```bash
# ติดตั้งสำหรับการทดสอบ Multithreading
pip install requests

# ติดตั้งสำหรับการทดสอบ Asynchronous
pip install aiohttp
```bash

<img width="431" height="396" alt="สกรีนช็อต 2026-12-17 095950" src="https://github.com/user-attachments/assets/321f7237-88b6-437e-a227-b800402c7324" />
<img width="952" height="165" alt="สกรีนช็อต 2026-12-17 100205" src="https://github.com/user-attachments/assets/7212d8a8-bc37-4561-b356-b13e6c0817c4" />
