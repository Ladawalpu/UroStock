# UroStock – ติดตั้ง

1. **Google Sheet + Apps Script**: สร้าง Google Sheet ใหม่ → ส่วนขยาย → Apps Script → วาง `Code.gs` → เปลี่ยน `ADMIN_PIN`
   → ทำให้ใช้งานได้ → เว็บแอป (ดำเนินการในฐานะ: ฉัน, ผู้มีสิทธิ์เข้าถึง: ทุกคน) → คัดลอก URL `/exec`
2. เปิด `index.html` ใส่ URL ในบรรทัด `const API_URL = '';`
3. อัปโหลดทุกไฟล์ (ยกเว้น Code.gs, README.md) ขึ้น GitHub repo ใหม่ เช่น `UroStock` → Settings → Pages → Deploy from branch `main`
4. เปิด https://<user>.github.io/UroStock/ บนมือถือ → แชร์ → เพิ่มลงหน้าจอโฮม
5. เข้า ตั้งค่า → ผู้ดูแล (ใส่ PIN) → “นำเข้าหลายรายการ” วางรายการจาก Excel: ชื่อ | หน่วย | ขั้นต่ำ | หมวด | รหัส | ยอดตั้งต้น

เมื่อแก้ไข Code.gs ภายหลัง ให้ “จัดการการทำให้ใช้งานได้” → แก้ไข → เวอร์ชันใหม่ (URL เดิมจะใช้ต่อได้)
ข้อมูลทั้งหมดอยู่ในชีต Items และ Transactions — ยกเลิกรายการแล้วจะไม่ถูกลบ แค่ติด voided=TRUE
