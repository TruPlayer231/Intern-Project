# SYSTEM SPECIFICATION
## University Building Asset Management System
**Version:** 1.0  
**Project Type:** Web Application  
**Scope:** Single Building / 9 Floors  
**Development Stage:** MVP

---

# 1. PROJECT OVERVIEW

## 1.1 วัตถุประสงค์

พัฒนาเว็บไซต์สำหรับตรวจสอบและจัดการข้อมูลครุภัณฑ์ภายในอาคารของคณะมหาวิทยาลัย จำนวน 1 อาคาร มีทั้งหมด 9 ชั้น

ผู้ใช้งานสามารถดูแผนผังอาคารแบบ 2D มองจากด้านข้าง (Building Side Elevation) โดยแสดงทุกชั้นพร้อมกัน และสามารถคลิกเลือกห้องเพื่อดูข้อมูลครุภัณฑ์ภายในห้องนั้นได้

## 1.2 เป้าหมายหลัก

1. แสดงภาพอาคาร 2D จำนวน 9 ชั้น
2. แสดงห้องต่าง ๆ ในแต่ละชั้น
3. รองรับจำนวนห้องที่แตกต่างกันในแต่ละชั้น
4. คลิกห้องเพื่อดูรายการครุภัณฑ์
5. ตรวจสอบรหัสและรายละเอียดครุภัณฑ์
6. บันทึกและตรวจสอบสภาพครุภัณฑ์
7. จัดการข้อมูลครุภัณฑ์โดยผู้มีสิทธิ์

# 2. PROJECT SCOPE

## 2.1 สิ่งที่อยู่ในขอบเขต

- อาคารเพียง 1 อาคาร
- ชั้น 1 ถึงชั้น 9
- ห้องต่าง ๆ ภายในอาคาร
- แผนผังอาคารแบบ 2D Side Elevation
- ระบบ Login
- ระบบจัดการผู้ใช้งานและสิทธิ์
- ระบบจัดการข้อมูลห้อง
- ระบบจัดการครุภัณฑ์
- ระบบค้นหาครุภัณฑ์
- ระบบตรวจสอบสภาพครุภัณฑ์
- ประวัติการตรวจสอบ

## 2.2 สิ่งที่ไม่อยู่ในขอบเขต

- ระบบหลายอาคาร
- ระบบหลายคณะ
- ระบบบริหารครุภัณฑ์ทั้งมหาวิทยาลัย
- ระบบจัดซื้อจัดจ้าง
- ระบบบัญชีและงบประมาณ
- ระบบ Floor Plan Editor แบบลากวาง
- แอปพลิเคชันมือถือแยกต่างหาก

# 3. USER ROLES & PERMISSIONS

มีผู้ใช้งาน 3 บทบาท

## 3.1 Admin

สิทธิ์:
- เข้าดูข้อมูลทั้งหมด
- เพิ่ม แก้ไข และลบข้อมูลห้อง
- เพิ่ม แก้ไข และจัดการครุภัณฑ์
- จัดการบัญชีผู้ใช้
- กำหนดสิทธิ์ผู้ใช้งาน
- ตรวจสอบประวัติการทำงาน
- ดูรายงานการตรวจสอบ

## 3.2 Staff (เจ้าหน้าที่)

สิทธิ์:
- ดูข้อมูลอาคารและห้อง
- เพิ่มครุภัณฑ์
- แก้ไขข้อมูลครุภัณฑ์
- จัดการตำแหน่งครุภัณฑ์
- บันทึกผลการตรวจสอบ
- ดูประวัติครุภัณฑ์

ไม่สามารถจัดการบัญชี Admin หรือเปลี่ยนสิทธิ์ของผู้ใช้งานได้

## 3.3 Teacher (อาจารย์)

สิทธิ์:
- Login
- ดูแผนผังอาคาร
- เลือกชั้นและห้อง
- ดูรายการครุภัณฑ์
- ดูรายละเอียดครุภัณฑ์
- บันทึกผลตรวจสอบสภาพครุภัณฑ์
- ดูประวัติการตรวจสอบตามสิทธิ์

ไม่สามารถแก้ไขข้อมูลหลักของครุภัณฑ์ได้

# 4. SYSTEM MODULES

## Module 1: Authentication

- Login ด้วยบัญชีผู้ใช้
- Logout
- ตรวจสอบสิทธิ์ผู้ใช้
- ป้องกันหน้าที่ไม่มีสิทธิ์เข้าถึง

## Module 2: Building Elevation

เป็นหัวใจหลักของระบบ

ข้อกำหนด:
- แสดงอาคารแบบ 2D มองจากด้านข้าง
- แสดงชั้น 1–9 ในภาพเดียว
- แต่ละชั้นมีห้องตามจำนวนจริง
- ห้องแต่ละห้องสามารถคลิกได้
- แสดงลิฟต์และพื้นที่ส่วนกลางตามข้อมูลอาคาร
- แสดงหมายเลขชั้นให้ชัดเจน
- รองรับห้องที่มีขนาดและตำแหน่งแตกต่างกัน
- Responsive สำหรับหน้าจอคอมพิวเตอร์และแท็บเล็ต

เทคโนโลยีที่ใช้แนะนำ: SVG

ข้อกำหนดเพิ่มเติม:
- ห้องแต่ละห้องต้องเป็น SVG Element ที่มี Event สำหรับเลือกห้อง
- ใช้ room_id เชื่อมโยงกับฐานข้อมูล
- ห้ามผูกข้อมูลห้องเข้ากับตำแหน่งตายตัวในโค้ด
- แผนผังต้องรองรับข้อมูลห้องที่เปลี่ยนแปลงได้

## Module 3: Room Management

ข้อมูลห้อง:
- Room ID
- Room Code
- Room Name
- Floor Number
- Room Type
- Room Description
- SVG Position X
- SVG Position Y
- Width
- Height
- Active Status

Admin และ Staff สามารถจัดการข้อมูลห้องได้

## Module 4: Asset Management

ข้อมูลครุภัณฑ์:
- Asset ID
- Asset Code (รหัสครุภัณฑ์)
- Asset Name
- Category
- Brand
- Model
- Serial Number
- Description
- Room ID
- Condition
- Status
- Image
- Purchase Date (ถ้ามีข้อมูล)
- Last Inspection Date

ข้อกำหนด:
- Asset Code ต้องไม่ซ้ำ
- ครุภัณฑ์ต้องเชื่อมโยงกับห้อง
- รองรับการค้นหาด้วยรหัสครุภัณฑ์
- รองรับการค้นหาด้วยชื่อ
- รองรับการกรองตามประเภท
- รองรับการย้ายครุภัณฑ์ระหว่างห้อง
- ต้องบันทึกประวัติการย้ายตำแหน่ง

## Module 5: Inspection

ระบบตรวจสอบสภาพครุภัณฑ์

สถานะสภาพ:
- Good: ปกติ
- Fair: ชำรุดเล็กน้อย / ต้องติดตาม
- Damaged: ชำรุด
- Unusable: ไม่สามารถใช้งานได้

ข้อมูลการตรวจสอบ:
- Inspection ID
- Asset ID
- Inspector ID
- Inspection Date
- Condition
- Note
- Image (Optional)

ผู้ตรวจสอบสามารถบันทึกผลตรวจสอบได้

ต้องเก็บประวัติทุกครั้งที่ตรวจสอบ ไม่เขียนทับข้อมูลเดิม

## Module 6: Dashboard

แสดงข้อมูลสรุป:
- จำนวนครุภัณฑ์ทั้งหมด
- จำนวนห้องทั้งหมด
- จำนวนครุภัณฑ์ที่ปกติ
- จำนวนครุภัณฑ์ที่ชำรุด
- จำนวนครุภัณฑ์ที่ยังไม่ได้ตรวจสอบ
- รายการตรวจสอบล่าสุด

# 5. UI/UX STRUCTURE

## Page 1: Login
- Username / Email
- Password
- Login Button

## Page 2: Dashboard
- Sidebar
- Top Navigation
- Summary Statistics
- Recent Inspections
- Asset Search

## Page 3: Building Elevation

หน้าหลักของระบบ

แสดงภาพอาคารด้านข้าง ชั้น 1–9

แต่ละชั้นแบ่งเป็นห้องตามแผนผังจริง

เมื่อผู้ใช้คลิกห้อง ให้เปิดรายละเอียดห้อง

## Page 4: Room Details

แสดง:
- ชื่อห้อง
- รหัสห้อง
- ชั้น
- จำนวนครุภัณฑ์
- รายการครุภัณฑ์ทั้งหมด

## Page 5: Asset Details

แสดง:
- รหัสครุภัณฑ์
- ชื่ออุปกรณ์
- ประเภท
- ยี่ห้อและรุ่น
- Serial Number
- ตำแหน่งห้อง
- สภาพ
- รูปภาพ
- วันที่ตรวจสอบล่าสุด

## Page 6: Asset Inspection

แสดงข้อมูลครุภัณฑ์ที่ต้องตรวจสอบ

สามารถ:
- เลือกสภาพ
- เขียนหมายเหตุ
- แนบรูปภาพ
- บันทึกผลตรวจสอบ

## Page 7: Management

สำหรับ Admin และ Staff

- จัดการห้อง
- จัดการครุภัณฑ์
- จัดการประเภทครุภัณฑ์
- จัดการแผนผังห้อง

# 6. DATABASE DESIGN

ใช้ PostgreSQL ผ่าน Supabase

ตารางหลัก:

### 1. profiles
- id
- full_name
- email
- role
- created_at

### 2. rooms
- id
- room_code
- room_name
- floor_number
- room_type
- description
- position_x
- position_y
- width
- height
- is_active
- created_at
- updated_at

### 3. asset_categories
- id
- category_name
- description

### 4. assets
- id
- asset_code
- asset_name
- category_id
- brand
- model
- serial_number
- description
- room_id
- condition
- status
- image_url
- purchase_date
- created_at
- updated_at

### 5. inspections
- id
- asset_id
- inspector_id
- condition
- note
- image_url
- inspection_date
- created_at

### 6. activity_logs
- id
- user_id
- action
- entity_type
- entity_id
- details
- created_at

ความสัมพันธ์:
- ห้องหนึ่งห้องมีครุภัณฑ์หลายชิ้น
- ครุภัณฑ์หนึ่งชิ้นอยู่ในห้องหนึ่งห้องในเวลาเดียวกัน
- ครุภัณฑ์หนึ่งชิ้นมีประวัติการตรวจสอบหลายรายการ
- ประเภทหนึ่งประเภทมีครุภัณฑ์หลายชิ้น
- ผู้ใช้งานหนึ่งคนสามารถตรวจสอบครุภัณฑ์ได้หลายรายการ

ข้อกำหนด:
- ใช้ UUID เป็น Primary Key
- Asset Code ต้องมี Unique Constraint
- Room Code ต้องไม่ซ้ำภายในอาคาร
- ใช้ Foreign Key
- ใช้ Timestamp สำหรับบันทึกเวลา
- ไม่ลบประวัติการตรวจสอบโดยอัตโนมัติ

หมายเหตุ: การย้ายครุภัณฑ์ต้องมีตาราง asset_transfers เพิ่มเติมสำหรับบันทึกห้องต้นทาง ห้องปลายทาง ผู้ดำเนินการ และวันที่ย้าย

# 7. BUILDING ELEVATION TECHNICAL DESIGN

ใช้ SVG เป็นเทคโนโลยีหลักในการวาดแผนผัง

หลักการ:
1. กำหนดพื้นที่ SVG สำหรับตัวอาคาร
2. แบ่งพื้นที่ตามชั้น 1–9
3. กำหนดตำแหน่งห้องแต่ละห้อง
4. สร้าง SVG Rectangle หรือ Polygon สำหรับแต่ละห้อง
5. กำหนด room_id ให้กับแต่ละห้อง
6. คลิกห้องเพื่อเปิด Room Details
7. ดึงรายการครุภัณฑ์จาก Database ด้วย room_id

ข้อกำหนดสำคัญ:
- แต่ละชั้นมีจำนวนห้องไม่เท่ากันได้
- แต่ละห้องมีขนาดไม่เท่ากันได้
- ต้องรองรับพื้นที่ลิฟต์และส่วนกลาง
- ไม่กำหนดว่าทุกชั้นต้องมีโครงสร้างเหมือนกัน
- ข้อมูลตำแหน่งห้องต้องสามารถแก้ไขได้
- SVG ต้องรองรับการย่อและขยายโดยไม่ทำให้สัดส่วนเสีย

สำหรับ MVP ให้ Admin และ Staff สามารถจัดการตำแหน่งห้องผ่านข้อมูลการตั้งค่าแผนผังหรือหน้า Management แบบง่ายได้ ยังไม่ต้องทำระบบลากวาง

# 8. TECHNOLOGY STACK

Frontend:
- Next.js
- TypeScript
- Tailwind CSS

UI:
- shadcn/ui
- Lucide Icons
- SVG

Backend:
- Next.js API / Server Actions

Database:
- PostgreSQL
- Supabase

Authentication:
- Supabase Auth

Storage:
- Supabase Storage สำหรับรูปภาพครุภัณฑ์

Version Control:
- GitHub

Deployment:
- เลือก Hosting ตามนโยบาย IT ของมหาวิทยาลัยและข้อกำหนดการเปิดใช้งานจริง

# 9. SECURITY REQUIREMENTS

- ใช้ Authentication ก่อนเข้าถึงระบบ
- ใช้ Role-Based Access Control
- ใช้ Supabase Row Level Security (RLS)
- ไม่เปิดเผย Service Role Key ใน Frontend
- ตรวจสอบสิทธิ์ฝั่ง Server ทุกครั้งที่มีการแก้ไขข้อมูล
- ป้องกันผู้ใช้ทั่วไปแก้ไขข้อมูลหลัก
- ตรวจสอบข้อมูลก่อนบันทึก
- เก็บ Activity Logs
- มีระบบสำรองข้อมูล

# 10. DEVELOPMENT PHASES

Phase 1: Foundation
- สร้าง Next.js
- ตั้งค่า Supabase
- ตั้งค่า Database
- สร้าง Login
- สร้าง Role Permissions

Phase 2: Building Elevation
- วาดอาคาร SVG
- แสดงชั้น 1–9
- แสดงห้องแต่ละชั้น
- ทำระบบคลิกเลือกห้อง
- เชื่อมโยงกับ Database

Phase 3: Asset Management
- เพิ่มครุภัณฑ์
- แก้ไขข้อมูล
- ค้นหา
- แสดงรายการตามห้อง
- ดูรายละเอียด

Phase 4: Inspection
- บันทึกผลตรวจสอบ
- ประวัติการตรวจสอบ
- แนบรูปภาพ
- Activity Logs

Phase 5: Testing & Deployment
- ทดสอบทุกบทบาท
- ทดสอบฐานข้อมูล
- ทดสอบความปลอดภัย
- ทดสอบ Responsive
- Deploy

# 11. ACCEPTANCE CRITERIA

ระบบจะถือว่าผ่าน MVP เมื่อ:

1. ผู้ใช้งาน Login ได้
2. ระบบแยกสิทธิ์ Admin, Staff และ Teacher ได้
3. แสดงอาคาร 9 ชั้นในภาพ 2D เดียวได้
4. จำนวนห้องในแต่ละชั้นแตกต่างกันได้
5. สามารถคลิกเลือกห้องได้
6. ระบบแสดงครุภัณฑ์ของห้องที่เลือกได้ถูกต้อง
7. ค้นหาครุภัณฑ์ด้วยรหัสได้
8. เปิดดูรายละเอียดครุภัณฑ์ได้
9. Admin และ Staff เพิ่มและแก้ไขข้อมูลหลักได้
10. ผู้ตรวจสอบบันทึกผลตรวจสอบได้
11. สามารถดูประวัติการตรวจสอบย้อนหลังได้
12. ข้อมูลที่แก้ไขต้องบันทึกลง Database จริง

# 12. TEAM RESPONSIBILITIES

Member 1:
- UI/UX
- Dashboard
- Building Elevation SVG
- Room Interface
- Asset Display
- Frontend Integration

Member 2:
- Database Design
- Supabase
- Authentication
- API
- Asset CRUD
- Inspection System
- Security & RLS

Technical Advisor:
- ตรวจสอบ System Architecture
- ตรวจสอบ Database
- ตรวจสอบโครงสร้างโค้ด
- Review Pull Requests
- ตรวจสอบการทำงานในแต่ละ Phase

Claude:
- ลงมือเขียนโค้ดตาม Task
- รายงานไฟล์ที่สร้างและแก้ไข
- ทดสอบโค้ด
- รายงานปัญหา
- ไม่เปลี่ยนแปลง Scope หรือ Architecture โดยไม่ได้รับอนุมัติ

# 13. DEVELOPMENT RULES

1. ทำทีละ Phase
2. ห้ามข้าม Phase โดยไม่ผ่านการตรวจสอบ
3. ห้ามสร้างระบบหลายอาคาร
4. ห้ามสร้างฟีเจอร์ที่อยู่นอก Scope โดยไม่ได้รับอนุมัติ
5. ห้าม Hardcode รายการห้องและครุภัณฑ์ที่ควรอยู่ใน Database
6. ทุกฟีเจอร์ต้องทดสอบได้
7. ใช้ Git Branch สำหรับแยกงาน
8. ทุก Pull Request ต้องผ่าน Code Review
9. ต้องมี README.md
10. ต้องมี .env.example โดยไม่มี Secret จริง

**FINAL GOAL**

สร้างเว็บไซต์ตรวจสอบครุภัณฑ์สำหรับอาคารคณะเพียง 1 อาคาร จำนวน 9 ชั้น โดยมี Building Side Elevation แบบ 2D เป็นหน้าหลัก ผู้ใช้งานสามารถคลิกห้องเพื่อดูครุภัณฑ์ ตรวจสอบรหัส และบันทึกสภาพครุภัณฑ์ได้อย่างถูกต้องและสะดวก

ให้ยึดเอกสารนี้เป็น Single Source of Truth (SSOT) สำหรับการพัฒนา MVP
