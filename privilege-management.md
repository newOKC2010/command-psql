# การจัดการสิทธิ์แบบเฉพาะเจาะจง 🎯

คู่มือการปรับแต่งและจัดการสิทธิ์แบบละเอียดใน PostgreSQL

## 🚫 การยกเลิกสิทธิ์เดิม

### วิธีที่ 1: ยกเลิกและให้ใหม่
```sql
-- ยกเลิกสิทธิ์เดิมก่อน
REVOKE SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public FROM myuser;

-- ให้สิทธิ์ SELECT เฉพาะตารางที่ต้องการ
GRANT SELECT ON users, products TO myuser;

-- ให้สิทธิ์ INSERT, UPDATE ทุกตาราง
GRANT INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO myuser;
```

### วิธีที่ 2: เอาสิทธิ์ออกตารางเฉพาะ
```sql
-- เอาสิทธิ์ SELECT ออกจากตารางที่ไม่ต้องการ
REVOKE SELECT ON sensitive_table, admin_table FROM myuser;

-- ให้ SELECT เฉพาะที่ต้องการ (ถ้ายังไม่มี)
GRANT SELECT ON users, products TO myuser;
```

## 🔧 การตั้งค่าสิทธิ์ตารางใหม่

### สำหรับตารางใหม่ (INSERT, UPDATE เท่านั้น)
```sql
-- ตั้งค่าสำหรับตารางใหม่
ALTER DEFAULT PRIVILEGES IN SCHEMA public 
    GRANT INSERT, UPDATE ON TABLES TO myuser;

-- ถ้าต้องการให้ SELECT ตารางใหม่ด้วย
ALTER DEFAULT PRIVILEGES IN SCHEMA public 
    GRANT SELECT, INSERT, UPDATE ON TABLES TO myuser;
```

### การให้สิทธิ์ SELECT ตารางใหม่ทีละตาราง
```sql
-- หลังจากสร้างตารางใหม่
CREATE TABLE new_table (id INT, name VARCHAR(100));

-- ให้ SELECT เฉพาะตารางนี้
GRANT SELECT ON new_table TO myuser;
```

## 📊 ตัวอย่างสถานการณ์จริง

### สถานการณ์: User อ่านได้เฉพาะตาราง users, products
```sql
-- 1. ยกเลิกสิทธิ์ SELECT ทั้งหมด
REVOKE SELECT ON ALL TABLES IN SCHEMA public FROM myuser;

-- 2. ให้ SELECT เฉพาะที่ต้องการ
GRANT SELECT ON users TO myuser;
GRANT SELECT ON products TO myuser;

-- 3. ให้ INSERT, UPDATE ทุกตาราง (ถ้าต้องการ)
GRANT INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO myuser;
```

### สถานการณ์: User ห้าม DELETE ทุกตาราง
```sql
-- ให้สิทธิ์พื้นฐาน (ไม่มี DELETE)
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO myuser;

-- ถ้าเคยให้ DELETE ไว้แล้ว ให้ยกเลิก
REVOKE DELETE ON ALL TABLES IN SCHEMA public FROM myuser;
```

### สถานการณ์: Read-Only User
```sql
-- ให้อ่านได้อย่างเดียว
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;

-- ตั้งค่าให้ตารางใหม่เป็น read-only ด้วย
ALTER DEFAULT PRIVILEGES IN SCHEMA public 
    GRANT SELECT ON TABLES TO readonly_user;
```

## 🔄 การจัดการสิทธิ์ Sequences

### ให้สิทธิ์ใช้ SEQUENCE (สำหรับ AUTO INCREMENT)
```sql
-- ให้สิทธิ์ใช้ sequence ทั้งหมด
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO myuser;

-- ตั้งค่าสำหรับ sequence ใหม่
ALTER DEFAULT PRIVILEGES IN SCHEMA public 
    GRANT USAGE ON SEQUENCES TO myuser;
```

## 🗃️ การจัดการสิทธิ์หลาย Schema

### ให้สิทธิ์หลาย Schema
```sql
-- Schema แรก
GRANT USAGE ON SCHEMA schema1 TO myuser;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA schema1 TO myuser;

-- Schema สอง
GRANT USAGE ON SCHEMA schema2 TO myuser;
GRANT SELECT ON ALL TABLES IN SCHEMA schema2 TO myuser;  -- อ่านอย่างเดียว
```

### ยกเลิกสิทธิ์ทั้ง Schema
```sql
-- ยกเลิกสิทธิ์ทั้งหมดใน schema นั้น
REVOKE ALL PRIVILEGES ON ALL TABLES IN SCHEMA public FROM myuser;
REVOKE USAGE ON SCHEMA public FROM myuser;
```

## ⚠️ ข้อควรระวัง

- **ลำดับคำสั่ง**: REVOKE ก่อน แล้วค่อย GRANT
- **Default Privileges**: ต้องตั้งค่าทุกครั้งที่สร้าง user ใหม่
- **Schema Owner**: เจ้าของ schema มีสิทธิ์เต็ม ไม่สามารถ REVOKE ได้
- **Superuser**: มีสิทธิ์ทุกอย่าง ไม่ต้องตั้งค่า

## 💡 Tips เพิ่มเติม

### ใช้ Role แทน User
```sql
-- สร้าง role
CREATE ROLE app_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_readonly;

-- เอา user เข้า role
GRANT app_readonly TO myuser;
```

### ตั้งชื่อให้เป็นระบบ
```sql
-- ตัวอย่างการตั้งชื่อ
CREATE USER app_read_user WITH PASSWORD 'xxx';      -- อ่านอย่างเดียว
CREATE USER app_write_user WITH PASSWORD 'xxx';     -- เขียนได้
CREATE USER app_admin_user WITH PASSWORD 'xxx';     -- admin
```

---
[← การสร้าง User](user-creation.md) | [กลับหน้าหลัก](README.md) | [ตรวจสอบสิทธิ์ →](check-privileges.md)
