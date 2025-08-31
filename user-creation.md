# การสร้างผู้ใช้และให้สิทธิ์พื้นฐาน 👤

คู่มือการสร้าง user ใหม่และให้สิทธิ์พื้นฐานใน PostgreSQL

## 🎯 การสร้าง User ใหม่

### สร้าง User พื้นฐาน
```sql
CREATE USER myuser WITH PASSWORD 'mypassword';
```

### ตัวเลือกเพิ่มเติมเมื่อสร้าง User
```sql
-- สร้าง user พร้อมตัวเลือกต่างๆ
CREATE USER myuser WITH 
    PASSWORD 'mypassword'
    CREATEDB          -- สามารถสร้าง database ได้
    CREATEROLE        -- สามารถสร้าง role ได้
    LOGIN             -- สามารถ login ได้ (default)
    CONNECTION LIMIT 10;  -- จำกัดการเชื่อมต่อ
```

## 🔐 การให้สิทธิ์พื้นฐาน

### 1. สิทธิ์เชื่อมต่อ Database
```sql
GRANT CONNECT ON DATABASE testEnviroments TO myuser;
```

### 2. สิทธิ์ใช้งาน Schema
```sql
GRANT USAGE ON SCHEMA public TO myuser;
```

### 3. สิทธิ์จัดการตาราง (ครบชุด)
```sql
-- ให้สิทธิ์ SELECT, INSERT, UPDATE บนตารางที่มีอยู่
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO myuser;

-- ให้สิทธิ์สร้างตาราง
GRANT CREATE ON SCHEMA public TO myuser;
```

### 4. สิทธิ์สำหรับตารางใหม่ (อนาคต)
```sql
-- ตั้งค่าให้สิทธิ์อัตโนมัติสำหรับตารางใหม่
ALTER DEFAULT PRIVILEGES IN SCHEMA public 
    GRANT SELECT, INSERT, UPDATE ON TABLES TO myuser;
```

## 📋 Script ครบชุด

```sql
-- สร้าง user
CREATE USER myuser WITH PASSWORD 'mypassword';

-- ให้สิทธิ์เชื่อมต่อ database
GRANT CONNECT ON DATABASE testEnviroments TO myuser;

-- ให้สิทธิ์ใช้งาน schema public
GRANT USAGE ON SCHEMA public TO myuser;

-- ให้สิทธิ์ select, insert, update บนตารางที่มีอยู่
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO myuser;

-- ให้สิทธิ์สร้างตาราง
GRANT CREATE ON SCHEMA public TO myuser;

-- ให้สิทธิ์อัตโนมัติสำหรับตารางใหม่
ALTER DEFAULT PRIVILEGES IN SCHEMA public 
    GRANT SELECT, INSERT, UPDATE ON TABLES TO myuser;
```

## ⚠️ ข้อควรระวัง

- **รหัสผ่าน**: ใช้รหัสผ่านที่แข็งแรง
- **ชื่อ Database**: เปลี่ยน `testEnviroments` เป็นชื่อ database ที่ต้องการ
- **Schema**: ถ้าไม่ใช่ `public` ให้เปลี่ยนตามต้องการ
- **สิทธิ์**: พิจารณาว่าต้องการสิทธิ์อะไรจริงๆ

## 🔄 การแก้ไขหรือลบ User

### เปลี่ยนรหัสผ่าน
```sql
ALTER USER myuser WITH PASSWORD 'newpassword';
```

### เปลี่ยนชื่อ User
```sql
ALTER USER myuser RENAME TO newusername;
```

### ลบ User
```sql
-- ต้อง revoke สิทธิ์ก่อน
DROP USER myuser;
```

## ✅ ตรวจสอบว่าสร้างสำเร็จ
```sql
-- ดู user ที่มีอยู่
\du

-- ทดสอบเชื่อมต่อ (ใน terminal ใหม่)
psql -h localhost -U myuser -d testEnviroments
```

---
[← กลับหน้าหลัก](README.md) | [จัดการสิทธิ์แบบเฉพาะเจาะจง →](privilege-management.md)
