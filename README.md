# 🌸 PinkPitch – Football Jersey Store

<p align="center">
  <img src="client/public/logo.png" alt="PinkPitch Logo" width="180" style="border-radius: 20px; box-shadow: 0 8px 24px rgba(232, 62, 140, 0.25);" />
</p>

<p align="center">
  <strong>ระบบร้านค้าออนไลน์จำหน่ายเสื้อฟุตบอลแท้ ธีมสีชมพูหรูหรา (Pastel Pink Luxury)</strong><br />
  ขับเคลื่อนด้วยสถาปัตยกรรม Full-Stack Modern Web Application
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-Vue%203%20%2B%20Vite-42b883?style=for-the-badge&logo=vue.js&logoColor=white" alt="Vue 3" />
  <img src="https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL%2012%2B-4169e1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Auth-JWT%20%2B%20bcrypt-ff69b4?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/API_Docs-OpenAPI%20%2F%20Swagger-85ea2d?style=for-the-badge&logo=swagger&logoColor=black" alt="Swagger" />
</p>

---

## 📌 สารบัญ (Table of Contents)

1. [ภาพรวมระบบ (Overview)](#-ภาพรวมระบบ-overview)
2. [ลิงก์ใช้งานระบบ (System URLs)](#-ลิงก์ใช้งานระบบ-system-urls)
3. [สิ่งที่ต้องติดตั้งก่อนเริ่ม (Prerequisites)](#-สิ่งที่ต้องติดตั้งก่อนเริ่ม-prerequisites)
4. [⚡ เริ่มต้นใช้งานแบบด่วน (Quick Start)](#-เริ่มต้นใช้งานแบบด่วน-quick-start)
5. [โครงสร้างโปรเจกต์ (Project Structure)](#-โครงสร้างโปรเจกต์-project-structure)
6. [การตั้งค่าฐานข้อมูล PostgreSQL & pgAdmin](#-การตั้งค่าฐานข้อมูล-postgresql--pgadmin)
7. [บัญชีผู้ใช้สำหรับทดสอบ (Test Accounts)](#-บัญชีผู้ใช้สำหรับทดสอบ-test-accounts)
8. [รวมคำสั่งทั้งหมด (NPM Scripts)](#-รวมคำสั่งทั้งหมด-npm-scripts)
9. [การทดสอบ API & Swagger](#-การทดสอบ-api--swagger)
10. [การรันชุดทดสอบอัตโนมัติ (Automated Testing)](#-การรันชุดทดสอบอัตโนมัติ-automated-testing)
11. [คำถามที่พบบ่อยและการแก้ปัญหา (Troubleshooting)](#-คำถามที่พบบ่อยและการแก้ปัญหา-troubleshooting)

---

## 📖 ภาพรวมระบบ (Overview)

**PinkPitch** เป็นระบบร้านค้าออนไลน์จำหน่ายเสื้อฟุตบอลเกรด Authentic 100% ออกแบบเน้นความหรูหรา ใช้งานง่าย และตอบสนองรวดเร็ว:

- 🎨 **Frontend:** พัฒนาด้วย **Vue 3 (Composition API)** ร่วมกับ **Vite** และ **Vue Router** ใช้ Axios ในการดึงข้อมูล และตกแต่งด้วยโทนสีชมพูพรีเมียม
- ⚙️ **Backend:** พัฒนาด้วย **Node.js (Express)** ให้บริการ **RESTful API** พร้อมระบบความปลอดภัยด้วย Helmet, CORS, Rate Limiting และ Zod Validation
- 🗄️ **Database:** ใช้ **PostgreSQL** จัดเก็บข้อมูลจริงทั้งหมด (สมาชิก, สินค้า, สต็อก, คำสั่งซื้อ) ไม่มีโหมด Mock
- 🔐 **Authentication:** ยืนยันตัวตนด้วย **JSON Web Token (JWT)** และเข้ารหัสผ่านด้วย **bcrypt** แยกสิทธิ์ชัดเจนระหว่างผู้ดูแลระบบ (Admin) และลูกค้า (Customer)
- 📄 **API Documentation:** มีเอกสาร API มาตรฐาน **OpenAPI 3.0 (Swagger UI)** ทดสอบยิง API ได้ทันทีผ่านเบราว์เซอร์

---

## 🔗 ลิงก์ใช้งานระบบ (System URLs)

เมื่อเริ่มรันโปรเจกต์แล้ว สามารถเข้าใช้งานส่วนต่างๆ ได้จาก URL ดังนี้:

| ส่วนงาน | URL | คำอธิบาย |
| :--- | :--- | :--- |
| 🌐 **Frontend (เว็บไซต์)** | [http://localhost:5173](http://localhost:5173) | หน้าร้านค้าสำหรับลูกค้า และระบบจัดการหลังบ้านสำหรับ Admin |
| 🔌 **Backend REST API** | [http://localhost:3000/api](http://localhost:3000/api) | API Base URL สำหรับเชื่อมต่อข้อมูล |
| 📑 **Swagger API Docs** | [http://localhost:3000/api-docs](http://localhost:3000/api-docs) | หน้าเอกสาร API แบบ Interactive ทดสอบยิง Request ได้ |
| 🩺 **Health Check** | [http://localhost:3000/api/health](http://localhost:3000/api/health) | ตรวจสอบสถานะการทำงานของเซิร์ฟเวอร์และการเชื่อมต่อ Database |

---

## 💻 สิ่งที่ต้องติดตั้งก่อนเริ่ม (Prerequisites)

| โปรแกรม | เวอร์ชันที่แนะนำ | วิธีตรวจสอบบนเครื่อง | ดาวน์โหลด |
| :--- | :--- | :--- | :--- |
| **Node.js** | 18.x ขึ้นไป (แนะนำ 20 LTS หรือ 22) | `node -v` และ `npm -v` | [nodejs.org](https://nodejs.org/) |
| **PostgreSQL** | 12.x ขึ้นไป (รองรับ 16, 17, 18) | `psql --version` หรือเปิด pgAdmin | [postgresql.org](https://www.postgresql.org/download/) |

> [!IMPORTANT]
> ระหว่างติดตั้ง PostgreSQL กรุณาจำรหัสผ่านของผู้ใช้ `postgres` เพื่อนำมากรอกในไฟล์ตั้งค่า `.env`

---

## ⚡ เริ่มต้นใช้งานแบบด่วน (Quick Start)

รันโปรเจกต์ได้ง่ายๆ ใน 3 ขั้นตอน:

### 1️⃣ ติดตั้ง Dependencies ทั้งหมด

เปิด Terminal ในโฟลเดอร์โปรเจกต์ แล้วรันคำสั่ง:

```bash
npm run install:all
```
*(คำสั่งนี้จะติดตั้งแพ็กเกจให้ทั้งโฟลเดอร์ `server` และ `client` พร้อมกัน)*

---

### 2️⃣ ตั้งค่าไฟล์ Environment (`.env`)

#### ฝั่ง Backend (`server/.env`):
คัดลอกไฟล์ตัวอย่างและแก้ไข:

```bash
# บน Windows PowerShell
copy server\.env.example server\.env

# บน macOS / Linux
cp server/.env.example server/.env
```

เปิดไฟล์ `server/.env` แล้วตรวจสอบค่าสำคัญ:
```env
PORT=3000
NODE_ENV=development

# แก้ YOUR_PASSWORD ให้เป็นรหัสผ่าน postgres บนเครื่องของคุณ
# (หากรหัสผ่านมีอักขระพิเศษ เช่น @ ให้แปลงเป็น URL-encode เช่น @ -> %40)
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/pinkpitch

# สุ่ม Secret Key สำหรับ JWT (ต้องเปลี่ยนจากค่าเริ่มต้น)
JWT_SECRET=820158bfe4ba01d6b3e5998f01ae61b8a4abf0d2479edc507625827d720b472fb894251ae1af33225200531303923901
JWT_EXPIRES_IN=1d

CLIENT_URL=http://localhost:5173

# ข้อมูลสร้างบัญชีผู้ดูแลระบบ (Admin)
ADMIN_NAME=PinkPitch Admin
ADMIN_EMAIL=admin@pinkpitch.com
ADMIN_PASSWORD=AdminPinkPitch123!
```

> [!TIP]
> หากต้องการสร้างค่า `JWT_SECRET` แบบสุ่มเอง สามารถรันคำสั่ง:  
> `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`

#### ฝั่ง Frontend (`client/.env`):
```bash
# บน Windows PowerShell
copy client\.env.example client\.env

# บน macOS / Linux
cp client/.env.example client/.env
```
ตรวจสอบให้มีค่า:
```env
VITE_API_BASE_URL=http://localhost:3000/api
```

---

### 3️⃣ สร้างฐานข้อมูลและเริ่มรันระบบ

1. **สร้างฐานข้อมูล `pinkpitch`** (ทำครั้งเดียว):
   ```bash
   psql -U postgres -c "CREATE DATABASE pinkpitch;"
   ```
   *(หรือคลิกขวาที่ Databases ในโปรแกรม pgAdmin แล้วเลือก Create Database ชื่อ `pinkpitch`)*

2. **เปิดระบบทั้งหมดด้วยคำสั่งเดียว**:
   ```bash
   npm run dev
   ```

ระบบจะเปิดทำงานพร้อมกันทั้ง **Backend (Port 3000)** และ **Frontend (Port 5173)** ทันที!  
ตารางฐานข้อมูลและสินค้าเริ่มต้น **34 รายการ** จะถูกสร้างให้อัตโนมัติในครั้งแรกที่เปิดเซิร์ฟเวอร์

---

## 📁 โครงสร้างโปรเจกต์ (Project Structure)

```text
pinkpitch/
├── client/                     # ส่วนหน้าเว็บ (Frontend: Vue 3 + Vite)
│   ├── public/                 # รูปภาพและ Asset สาธารณะ (โลโก้, favicon)
│   ├── src/
│   │   ├── assets/             # ไฟล์ CSS สไตล์ส่วนกลางและตัวแปรสีธีมชมพู
│   │   ├── components/         # คอมโพเนนต์ที่ใช้ซ้ำ (Navbar, Footer, Card, Spinner, Modal)
│   │   ├── layouts/            # โครงสร้าง Layout (MainLayout, AdminLayout)
│   │   ├── router/             # กำหนดเส้นทางหน้าเว็บ (Vue Router + Route Guards)
│   │   ├── services/           # Service ติดต่อ REST API ผ่าน Axios
│   │   ├── stores/             # จัดการ State ส่วนกลาง (authStore, cartStore, toastStore)
│   │   ├── utils/              # ฟังก์ชันช่วยเหลือ (จัดฟอร์แมตเงินบาท, ตรวจสอบฟอร์ม)
│   │   └── views/              # หน้าจอต่างๆ (Home, Products, Cart, Checkout, Admin)
│   ├── .env.example            # ตัวอย่างค่า Environment ฝั่ง Client
│   └── package.json            # รายการ Dependencies ฝั่ง Client
│
├── server/                     # ส่วนเซิร์ฟเวอร์ (Backend: Express + PostgreSQL)
│   ├── database/
│   │   ├── schema.sql          # สคริปต์สร้างตารางฐานข้อมูล (users, products, transactions)
│   │   └── seed.sql            # ข้อมูลสินค้าเสื้อฟุตบอลเริ่มต้น 34 รายการ
│   ├── scripts/                # สคริปต์จัดการ DB (initDb, createAdmin, createDemoUser)
│   ├── src/
│   │   ├── config/             # ตั้งค่า Database Connection Pool และ Environment
│   │   ├── controllers/        # ควบคุม Logic การรับ Request และตอบกลับ Response
│   │   ├── docs/openapi.yaml   # เอกสารสเปก API มาตรฐาน OpenAPI 3.0
│   │   ├── middleware/         # Middleware ตรวจสิทธิ์ (auth, admin, validation, error)
│   │   ├── routes/             # กำหนด Endpoint URL แยกตามโมดูล
│   │   ├── services/           # Business Logic และ Query ฐานข้อมูล SQL
│   │   ├── utils/              # คลาสจัดการข้อผิดพลาด (AppError, mappers)
│   │   ├── validators/         # Schema ตรวจสอบข้อมูลนำเข้าด้วย Zod
│   │   ├── app.js              # Express Application Config
│   │   └── server.js           # จุดเริ่มต้นรันเซิร์ฟเวอร์
│   ├── tests/                  # ชุดทดสอบอัตโนมัติ (Integration Tests 33 ข้อ)
│   ├── .env.example            # ตัวอย่างค่า Environment ฝั่ง Server
│   └── package.json            # รายการ Dependencies ฝั่ง Server
│
├── dev.js                      # สคริปต์รันเซิร์ฟเวอร์และหน้าเว็บพร้อมกัน
├── package.json                # สคริปต์ควบคุมหลักจาก Root
└── README.md                   # เอกสารประกอบการใช้งานโปรเจกต์
```

---

## 🗄️ การตั้งค่าฐานข้อมูล PostgreSQL & pgAdmin

### ตารางในฐานข้อมูล (Database Schema)

ระบบจะสร้างตารางให้อัตโนมัติเมื่อเริ่ม Backend โดยใช้สคริปต์ `server/database/schema.sql`:

```mermaid
erDiagram
    users ||--o{ transactions : "places"
    transactions ||--|{ transaction_items : "contains"
    products ||--o{ transaction_items : "referenced in"

    users {
        int id PK
        varchar full_name
        varchar email UK
        varchar password_hash
        varchar role "customer | admin"
        text avatar_url
        timestamp created_at
    }

    products {
        int id PK
        varchar name
        varchar team_name
        varchar category "Club | National"
        varchar season
        numeric price
        int stock
        text description
        text image_url
        boolean is_active
        timestamp created_at
    }

    transactions {
        int id PK
        int user_id FK
        numeric total_amount
        varchar status "pending | completed | cancelled"
        timestamp created_at
    }

    transaction_items {
        int id PK
        int transaction_id FK
        int product_id FK
        varchar product_name
        numeric price
        int quantity
    }
```

### การตรวจสอบข้อมูลผ่าน pgAdmin 4

1. เปิดโปรแกรม **pgAdmin 4**
2. เชื่อมต่อเข้าไปที่ Server: `localhost:5432`
3. ไปที่ `Databases` ➔ `pinkpitch` ➔ `Schemas` ➔ `public` ➔ `Tables`
4. คลิกขวาที่ตาราง (เช่น `products` หรือ `users`) ➔ เลือก **View/Edit Data ➔ All Rows**
5. หรือเปิด **Query Tool (F5)** เพื่อพิมพ์คำสั่ง SQL เช่น:

```sql
-- ดูรายชื่อสมาชิกทั้งหมด
SELECT id, full_name, email, role, created_at FROM users ORDER BY id;

-- ดูรายการสินค้าและจำนวนสต็อกคงเหลือ
SELECT id, team_name, name, price, stock, is_active FROM products ORDER BY id;

-- ดูประวัติคำสั่งซื้อทั้งหมด
SELECT id, user_id, total_amount, status, created_at FROM transactions ORDER BY id DESC;
```

---

## 👤 บัญชีผู้ใช้สำหรับทดสอบ (Test Accounts)

| บทบาท (Role) | อีเมล (Email) | รหัสผ่าน (Password) | สิทธิ์การใช้งาน |
| :--- | :--- | :--- | :--- |
| 🛡️ **ผู้ดูแลระบบ (Admin)** | `admin@pinkpitch.com`<br>*(หรือตามที่ตั้งใน `.env`)* | `AdminPinkPitch123!`<br>*(หรือตามที่ตั้งใน `.env`)* | จัดการสินค้า, อัปเดตสต็อก, ดูคำสั่งซื้อทั้งหมด, ดูรายชื่อสมาชิก |
| 🛍️ **ลูกค้าทดสอบ (Demo)** | `demo@pinkpitch.test` | `Demo@12345` | สั่งซื้อสินค้า, จัดการตะกร้า, ดูประวัติการสั่งซื้อ |
| 👤 **ลูกค้าทั่วไป** | สมัครสมาชิกใหม่ได้เองที่หน้า `/register` | ตั้งเองขณะสมัคร | เป็นสิทธิ์ Customer เสมอ |

> [!NOTE]
> หากต้องการสร้างบัญชี Demo Customer เพิ่มเติม ให้รันคำสั่ง:  
> `npm run db:demo`

---

## 🛠️ รวมคำสั่งทั้งหมด (NPM Scripts)

### คำสั่งหลักที่รันจาก Root Directory:

| คำสั่ง | การทำงาน |
| :--- | :--- |
| `npm run dev` | **⚡ แนะนำ:** รันทั้ง Backend (3000) และ Frontend (5173) พร้อมกันในหน้าต่างเดียว |
| `npm run install:all` | ติดตั้ง npm dependencies ให้ทั้งฝั่ง Server และ Client ในครั้งเดียว |
| `npm run db:init` | สั่งรันสคริปต์สร้างตารางและเติมสินค้า 34 รายการลง PostgreSQL |
| `npm run db:admin` | สร้างบัญชี Admin จากข้อมูลที่ระบุใน `server/.env` |
| `npm run db:demo` | สร้างบัญชีลูกค้าทดสอบ `demo@pinkpitch.test` |
| `npm run build` | ทำการ Build Source Code ฝั่ง Frontend สำหรับ Production (`client/dist`) |
| `npm test` | รันชุดทดสอบอัตโนมัติ (ต้องตั้งค่า `TEST_DATABASE_URL` ก่อน) |

---

## 🧪 การทดสอบ API & Swagger

### 1. ทดสอบผ่าน Swagger Interactive UI
เปิดเบราว์เซอร์ไปที่: **[http://localhost:3000/api-docs](http://localhost:3000/api-docs)**  
สามารถทดสอบเรียก Endpoint ต่างๆ ได้โดยตรงผ่านหน้าเว็บ (หากเป็น Endpoint ที่ต้องใช้สิทธิ์ ให้กดปุ่ม **Authorize** แล้ววาง JWT Token)

### 2. ตัวอย่างคำสั่ง cURL

```bash
# ตรวจสอบสถานะการเชื่อมต่อเซิร์ฟเวอร์
curl http://localhost:3000/api/health

# ดึงรายการสินค้าทั้งหมด (ค้นหาคำว่า real madrid)
curl "http://localhost:3000/api/products?search=real%20madrid"

# สมัครสมาชิกใหม่
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Nontawat Dev","email":"test@pinkpitch.test","password":"Password@1234"}'

# เข้าสู่ระบบ
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@pinkpitch.test","password":"Password@1234"}'
```

---

## 🤖 การรันชุดทดสอบอัตโนมัติ (Automated Testing)

ชุดทดสอบของ Backend ประกอบด้วย **33 Test Cases** ที่ทำงานกับ PostgreSQL จริง ครอบคลุม:
- สมัครสมาชิก / ตรวจสอบอีเมลซ้ำ / การแฮชรหัสผ่านด้วย bcrypt
- การยืนยันตัวตนด้วย JWT และการแบ่งสิทธิ์ Admin / Customer
- การทำ CRUD สินค้า และการตัดสต็อกเมื่อมีการสั่งซื้อ
- การป้องกันการซื้อเกินสต็อก และ Database Transaction Rollback

### วิธีรันชุดทดสอบ:
1. สร้างฐานข้อมูลสำหรับเทสต์แยกต่างหาก (ชื่อต้องมีคำว่า `test`):
   ```bash
   psql -U postgres -c "CREATE DATABASE pinkpitch_test;"
   ```
2. รันคำสั่งเทสต์:
   ```bash
   # บน Windows PowerShell
   $env:TEST_DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/pinkpitch_test"
   $env:JWT_SECRET="test-secret-key-at-least-32-chars-long"
   npm test

   # บน macOS / Linux
   TEST_DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/pinkpitch_test \
   JWT_SECRET=test-secret-key-at-least-32-chars-long \
   npm test
   ```

---

## ❓ คำถามที่พบบ่อยและการแก้ปัญหา (Troubleshooting)

<details>
<summary><strong>🔴 1. Backend แจ้ง "เชื่อมต่อ/เตรียมฐานข้อมูลไม่สำเร็จ (password authentication failed)"</strong></summary>

- **สาเหตุ:** รหัสผ่านผู้ใช้ `postgres` ใน `DATABASE_URL` ไม่ถูกต้อง
- **วิธีแก้:** ตรวจสอบรหัสผ่านที่ตั้งไว้ตอนติดตั้ง PostgreSQL หากรหัสผ่านมีอักขระพิเศษ เช่น `@` ให้แปลงเป็น `%40` ตัวอย่างเช่น `@Baifern` ➔ `%40Baifern`
</details>

<details>
<summary><strong>🔴 2. หน้าเว็บขึ้น "ไม่สามารถเชื่อมต่อฐานข้อมูลได้" หรือหมุนค้าง</strong></summary>

- **สาเหตุ:** Backend ยังไม่ได้เปิด หรือเชื่อมต่อ Database ไม่สำเร็จ
- **วิธีแก้:**
  1. ตรวจสอบว่า Service PostgreSQL ในเครื่องกำลังรันอยู่
  2. รัน `npm run dev` และตรวจดู Terminal ฝั่ง `[server]` ว่ามีข้อความ `✅ เชื่อมต่อฐานข้อมูลสำเร็จ` หรือไม่
  3. ทดสอบเข้า [http://localhost:3000/api/health](http://localhost:3000/api/health)
</details>

<details>
<summary><strong>🔴 3. ข้อผิดพลาด "Port 3000 is already in use" หรือ "Port 5173 is in use"</strong></summary>

- **สาเหตุ:** มีโปรเซสเดิมค้างอยู่บนพอร์ตดังกล่าว
- **วิธีแก้บน Windows PowerShell:**
  ```powershell
  # ค้นหา Process ID ที่ใช้งาน Port 3000
  Get-NetTCPConnection -LocalPort 3000 | Select-Object OwningProcess
  # สั่งหยุดโปรเซส (แทนที่ PID ด้วยตัวเลขที่ได้)
  Stop-Process -Id <PID> -Force
  ```
</details>

<details>
<summary><strong>🔴 4. เข้าสู่ระบบ Admin ไม่ได้</strong></summary>

- **วิธีแก้:** รันคำสั่งรีเซ็ตรหัสผ่าน Admin ใหม่ด้วย:
  ```bash
  npm run db:admin -- --reset-password
  ```
</details>

<details>
<summary><strong>🔴 5. รันสคริปต์ npm บน PowerShell แล้วติด Security Error (PSSecurityException)</strong></summary>

- **วิธีแก้:** รันคำสั่งปลดล็อกสิทธิ์ของ PowerShell ในฐานะผู้ใช้ปัจจุบัน:
  ```powershell
  Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force
  ```
</details>

---

<p align="center">
  พัฒนาด้วยความใส่ใจ 💖 เพื่อการเรียนรู้ระบบร้านค้าออนไลน์ Full-Stack คุณภาพสูง<br />
  <strong>PinkPitch © 2026 – Football Jersey Store</strong>
</p>
