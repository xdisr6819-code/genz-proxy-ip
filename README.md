# Genz Proxy IP Lookup — Full Edition

เว็บไซต์ Static HTML/CSS/JavaScript ใช้งานกับ GitHub Pages ได้ ไม่ต้องติดตั้ง backend

## ติดตั้ง
1. แตกไฟล์ ZIP
2. สร้าง GitHub repository เช่น `genz-proxy-ip-lookup`
3. อัปโหลด `index.html` ไปไว้ที่ root ของ repository
4. ไปที่ Settings → Pages
5. เลือก Deploy from a branch → `main` → `/ (root)` → Save
6. เปิด URL ที่ GitHub Pages แจ้งให้

## ฟีเจอร์
- ค้นหา IP ที่ระบุและตรวจสอบ IP ปัจจุบันของผู้เข้าชม
- IPv4 / IPv6 (ขึ้นกับ API)
- แสดงข้อมูลประเทศ เมือง ภูมิภาค พิกัด เขตเวลา ISP และ ASN
- แท็บภาพรวม / ตำแหน่ง / เครือข่าย
- คัดลอก IP และ JSON report
- ประวัติการค้นหาล่าสุดเก็บใน localStorage ของเบราว์เซอร์
- แสดง JSON ต้นฉบับจาก API
- Responsive สำหรับมือถือและคอมพิวเตอร์

## API และข้อจำกัด
ใช้ `https://ipwho.is/` แบบไม่ต้องใช้ API key สำหรับข้อมูล IP lookup เบื้องต้น.
เวอร์ชันนี้ไม่มีระบบตรวจจับ VPN / Proxy / Tor.
พิกัด IP เป็นเพียงค่าประมาณ ไม่ใช่ GPS หรือที่อยู่บ้าน.
การเรียก API จากหน้าเว็บอาจอยู่ภายใต้ rate limit และข้อกำหนดของผู้ให้บริการ.

## ความเป็นส่วนตัว
- ประวัติการค้นหาเก็บเฉพาะใน localStorage ของเบราว์เซอร์ผู้ใช้
- คำขอค้นหา IP จะถูกส่งไปยัง ipwho.is
- ไม่มี backend และไม่มีฐานข้อมูลของเจ้าของเว็บไซต์ในเวอร์ชันนี้
