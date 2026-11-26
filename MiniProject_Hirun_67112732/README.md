# UNI FIX — ระบบแจ้งซ่อมภายในมหาวิทยาลัย

> Mini Project วิชา **CE306 โปรแกรมประยุกต์บนเว็บ** · อาจารย์ผู้สอน อ.หทัยรัตน์ เจนวิทยา
>
> ผู้จัดทำ: **หิรัญ สุขสมรัตน์** รหัสนักศึกษา **67112732**
>
> GitHub: https://github.com/your-username/unifix  <!-- แก้เป็นลิงก์จริงของคุณ -->

![หน้า Dashboard ของผู้ดูแลระบบ](screenshots/05_admin_dashboard.png)

เว็บแอปสำหรับแจ้งซ่อมภายในมหาวิทยาลัย ผู้ใช้แจ้งปัญหาพร้อมรูปภาพได้ ผู้ดูแลระบบมอบหมายงานให้ช่างที่ถนัด และช่างอัปเดตความคืบหน้าจนซ่อมเสร็จ ทุกขั้นตอนถูกบันทึกเป็นประวัติในฐานข้อมูล

มี 3 บทบาท ได้แก่ **ผู้ใช้ (USER)**, **ผู้ดูแลระบบ (ADMIN)** และ **ช่างซ่อม (TECHNICIAN)**

## วัตถุประสงค์

1. ให้ผู้ใช้แจ้งซ่อมพร้อมรูปภาพ และติดตามสถานะได้ทางออนไลน์
2. ให้ผู้ดูแลระบบมอบหมายงานให้ช่างที่ถนัด โดยเห็นภาระงานของช่างแต่ละคน
3. ให้ช่างอัปเดตความคืบหน้าและบันทึกผลการซ่อมได้ด้วยตัวเอง
4. เก็บข้อมูลและประวัติทุกขั้นตอนในฐานข้อมูลอย่างปลอดภัย ตรวจสอบย้อนหลังได้

## เทคโนโลยีที่ใช้

| ส่วน | เทคโนโลยี |
|---|---|
| Frontend | HTML5, CSS3 (Responsive), JavaScript (Vanilla, Fetch API) |
| Backend | Node.js 20+, Express 5, JSON Web Token, bcryptjs, Zod, Multer |
| Database | PostgreSQL 14+ (ใช้ constraint, trigger และ view), node-postgres (`pg`) |
| เครื่องมือ | Visual Studio Code, Git / GitHub, pgAdmin 4 |

## วิธีติดตั้งและรัน

ต้องมี **Node.js 20 ขึ้นไป** และ **PostgreSQL 14 ขึ้นไป**

### 1) สร้างฐานข้อมูลเปล่าชื่อ `unifix`

- **pgAdmin:** คลิกขวาที่ Databases → Create → Database... → ตั้งชื่อ `unifix` → Save
- **หรือ terminal:** `createdb -U postgres unifix`
  (บน Windows ถ้าไม่พบคำสั่ง ให้ใช้ path เต็ม เช่น `"C:\Program Files\PostgreSQL\17\bin\createdb.exe" -U postgres unifix`)

### 2) ติดตั้งและตั้งค่า backend

```bash
cd backend
npm install
cp .env.example .env        # Windows: copy .env.example .env
```

เปิดไฟล์ `.env` แล้วแก้รหัสผ่าน postgres ใน `DATABASE_URL` ให้ตรงกับเครื่อง

```
DATABASE_URL=postgresql://postgres:รหัสผ่านของคุณ@localhost:5432/unifix
JWT_SECRET=ข้อความสุ่มยาวอย่างน้อย-32-ตัวอักษร
```

### 3) สร้างตาราง + ข้อมูลตัวอย่าง แล้วเปิดเซิร์ฟเวอร์

```bash
npm run db:setup            # รันซ้ำได้ จะล้างข้อมูลเก่าทุกครั้ง
npm run dev
```

เปิด **http://localhost:3000** (backend เปิดหน้าเว็บให้ด้วย ไม่ต้องเปิด `index.html` เอง)

> **Windows PowerShell** ถ้าเจอ `running scripts is disabled on this system` ให้ใช้ `npm.cmd` แทน `npm`
> หรือรัน `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` ครั้งเดียว

### บัญชีทดลอง

| บัญชี | รหัสผ่าน | บทบาท |
|---|---|---|
| `admin` | `admin123` | ผู้ดูแลระบบ |
| `user` | `user123` | ผู้ใช้งาน |
| `tech1` / `tech2` / `tech3` | `tech123` | ช่างไฟฟ้า / ช่างประปา-อาคาร / ช่างคอม-เน็ต |

หรือกด **สมัครสมาชิก** ที่หน้าเข้าสู่ระบบเพื่อสร้างบัญชีผู้ใช้ใหม่

## วิธีใช้งาน

1. **สมัครสมาชิก / เข้าสู่ระบบ** → ผู้ใช้กด "แจ้งซ่อมใหม่" กรอกปัญหา เลือกประเภทและอาคาร แนบรูป → สถานะ **รอรับเรื่อง**
2. **admin** เปิดรายละเอียด → เลือกช่าง (★ = ถนัดงานประเภทนั้น พร้อมจำนวนงานค้าง) → สถานะเป็น **รับเรื่องแล้ว** อัตโนมัติ
3. **ช่าง** เข้าหน้า "งานของฉัน" → กด **เริ่มซ่อม** → กด **แจ้งซ่อมเสร็จ** พร้อมบันทึกสิ่งที่ซ่อม
4. ผู้แจ้งเปิดรายละเอียดดู **ประวัติสถานะ** ครบทุกขั้น (ใคร · เมื่อไร · หมายเหตุ)

## สิทธิ์ของแต่ละบทบาท

| | USER | TECHNICIAN | ADMIN |
|---|---|---|---|
| เห็นรายการ | เฉพาะที่ตัวเองแจ้ง | เฉพาะงานที่ได้รับมอบหมาย | ทั้งหมด |
| แจ้งซ่อม | ✅ (ในนามตัวเอง) | ❌ | ✅ (แจ้งแทนคนอื่นได้) |
| เปลี่ยนสถานะ | ยกเลิกได้ ถ้ายัง "รอรับเรื่อง" | ทีละขั้น: รับเรื่องแล้ว → กำลังดำเนินการ → ซ่อมเสร็จ | ทุกสถานะ (ต้องมีช่างก่อนจึงเริ่มซ่อมได้) |
| มอบหมายช่าง / ลบรายการ / จัดการช่าง | ❌ | ❌ | ✅ |

สิทธิ์ทั้งหมดตรวจที่ **backend** ทุกคำขอ หน้าเว็บแค่ซ่อนเมนูที่ใช้ไม่ได้

## โครงสร้างระบบ

```
Browser (HTML/CSS/JS) ──HTTP + JSON + Bearer token──▶ Express (พอร์ต 3000) ──SQL──▶ PostgreSQL
                                                         │
                                                         └── uploads/ (ไฟล์รูป)
```

คำขอหนึ่งครั้งใน backend เดินผ่าน
**Route → Middleware (authenticate → authorize → validate) → Controller → Service → Repository → PostgreSQL**
ถ้าผิดที่ชั้นไหน จะไปที่ `error-handler` ที่เดียว และตอบรูปแบบ `{ "error": { "code", "message" } }`

### ฐานข้อมูล (8 ตาราง)

| ตาราง | เก็บอะไร |
|---|---|
| `users` | บัญชีผู้ใช้ทุกบทบาท (รหัสผ่านเก็บเป็น bcrypt hash) |
| `technicians` | ข้อมูลช่าง ผูกกับ `users` แบบ 1:1 |
| `technician_skills` | ช่างถนัดงานประเภทไหน (N:M) |
| `categories`, `buildings` | ประเภทงาน และอาคาร |
| `repair_requests` | รายการแจ้งซ่อม (ตารางหลัก) รหัส `UR-1001` สร้างอัตโนมัติ |
| `request_images` | path ของรูปประกอบ |
| `request_status_history` | ประวัติการเปลี่ยนสถานะ (บันทึกอัตโนมัติด้วย trigger) |

กฎที่ฐานข้อมูลบังคับเอง เช่น จะ "กำลังดำเนินการ" หรือ "ซ่อมเสร็จ" ได้ต้องมีช่างก่อน (CHECK), ลบช่างที่มีงานผูกอยู่ไม่ได้ (FK RESTRICT)

## API

ทุกเส้น (ยกเว้นสมัครสมาชิกและเข้าสู่ระบบ) ต้องแนบ `Authorization: Bearer <token>`

| Method | Path | ใครใช้ได้ | หน้าที่ |
|---|---|---|---|
| POST | `/api/auth/register` | ทุกคน | สมัครสมาชิก (ได้บทบาท USER เสมอ) แล้วได้ token กลับมาเลย |
| POST | `/api/auth/login` | ทุกคน | เข้าสู่ระบบ ได้ token |
| GET | `/api/auth/me` | ล็อกอินแล้ว | ข้อมูลผู้ใช้ปัจจุบัน |
| GET | `/api/meta` | ล็อกอินแล้ว | ประเภทงาน + อาคาร |
| GET | `/api/dashboard` | ล็อกอินแล้ว | ตัวเลขสรุป + 5 รายการล่าสุด (ตามสิทธิ์) |
| GET | `/api/requests?search=&status=&categoryId=` | ล็อกอินแล้ว | รายการแจ้งซ่อม (ตามสิทธิ์) |
| GET | `/api/requests/:id` | ล็อกอินแล้ว | รายละเอียด + รูป + ประวัติ |
| POST | `/api/requests` | USER, ADMIN | แจ้งซ่อม (multipart/form-data, ช่องรูปชื่อ `image`) |
| PATCH | `/api/requests/:id/status` | ทุกบทบาท (กฎต่างกัน) | `{ status, note? }` |
| PATCH | `/api/requests/:id/assign` | ADMIN | `{ technicianId \| null, note? }` |
| DELETE | `/api/requests/:id` | ADMIN | ลบรายการ + ไฟล์รูป |
| GET | `/api/technicians?categoryId=&available=true` | ADMIN | รายชื่อช่าง + ภาระงาน |
| POST | `/api/technicians` | ADMIN | เพิ่มช่าง (สร้างบัญชีให้ด้วย) |
| PATCH | `/api/technicians/:id` | ADMIN | `{ isAvailable?, department?, categoryIds? }` |

Status code: 401 ไม่ได้ล็อกอิน · 403 ไม่มีสิทธิ์ · 404 ไม่พบ · 409 ขัดกับสถานะปัจจุบัน · 422 ข้อมูลไม่ผ่านการตรวจ

## ภาพหน้าจอ

| | |
|---|---|
| ![เข้าสู่ระบบ](screenshots/01_login.png) เข้าสู่ระบบ | ![สมัครสมาชิก](screenshots/02_register.png) สมัครสมาชิก |
| ![แจ้งซ่อม](screenshots/03_user_new_request.png) ผู้ใช้แจ้งซ่อมพร้อมรูป | ![รายการของฉัน](screenshots/04_user_my_requests.png) รายการของผู้ใช้ |
| ![Dashboard](screenshots/05_admin_dashboard.png) Dashboard ผู้ดูแลระบบ | ![กรองรายการ](screenshots/07_admin_filter.png) ค้นหาและกรองรายการ |
| ![มอบหมายช่าง](screenshots/08_admin_assign_technician.png) มอบหมายช่าง | ![จัดการช่าง](screenshots/09_admin_technicians.png) จัดการช่างซ่อม |
| ![งานของฉัน](screenshots/10_tech_my_jobs.png) หน้างานของช่าง | ![อัปเดตสถานะ](screenshots/11_tech_update_status.png) ช่างอัปเดตสถานะ |
| ![ประวัติสถานะ](screenshots/12_status_history.png) ประวัติสถานะครบทุกขั้น | ![มือถือ](screenshots/14_mobile_technician.png) แสดงผลบนมือถือ |

## โครงสร้างโปรเจกต์

```
frontend/
  index.html  style.css  script.js     หน้าเว็บ (เรียก API ด้วย fetch)
backend/
  db/schema.sql                        ตาราง, constraint, trigger, view
  db/seed.sql                          ข้อมูลตัวอย่าง
  scripts/setup-db.js                  npm run db:setup
  uploads/                             ไฟล์รูปที่อัปโหลด
  src/
    server.js  app.js                  เปิดพอร์ต / ประกอบ middleware + route
    routes/        บอกทาง + ด่านตรวจ (authenticate → authorize → validate)
    controllers/   แปลภาษา HTTP: หยิบข้อมูล → เรียก service → ตอบ status code
    services/      กฎของระบบ (ใครเปลี่ยนสถานะอะไรได้, มอบหมายช่าง, ...)
    repositories/  ชั้นเดียวที่เขียน SQL (parameterized query กัน SQL injection)
    schemas/       กฎตรวจข้อมูลขาเข้า (Zod)
    middlewares/   auth, validate, upload (multer), logger, error-handler
    lib/           เชื่อมฐานข้อมูล, JWT, error class
screenshots/                           ภาพหลักฐานการทำงานของระบบ
```

## แนวทางปรับปรุง

- แจ้งเตือนผ่าน LINE หรืออีเมลเมื่อสถานะเปลี่ยน
- ให้ผู้แจ้งประเมินความพึงพอใจหลังซ่อมเสร็จ
- รายงานสถิติรายเดือน และเวลาเฉลี่ยในการซ่อม
- ติด QR Code ที่ห้อง สแกนแล้วแจ้งซ่อมได้ทันที
- ตรวจสิทธิ์การเปิดดูรูป และจำกัดการล็อกอินผิดซ้ำ
- Deploy ขึ้น Cloud พร้อม HTTPS
