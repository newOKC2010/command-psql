# การตรวจสอบและดูสิทธิ์ 🔍

คู่มือการตรวจสอบสิทธิ์และ privileges ใน PostgreSQL

## 🔎 คำสั่งดูสิทธิ์พื้นฐาน

### ดูสิทธิ์ Table (แบบละเอียด)
```sql
\dp
```

### ดูสิทธิ์ของ User เฉพาะ
```sql
\dp *.*myuser*
```

### ดูสิทธิ์ Database
```sql
\l+ testEnviroments
```

### ดู Users และ Roles ทั้งหมด
```sql
\du
```

## 📋 คำสั่ง SQL แบบละเอียด

### ดูสิทธิ์ Table ของ User เฉพาะ
```sql
SELECT grantee, privilege_type, table_name 
FROM information_schema.table_privileges 
WHERE grantee = 'myuser';
```

### ดูสิทธิ์ Schema
```sql
SELECT schema_name, schema_owner, 
       has_schema_privilege('myuser', schema_name, 'USAGE') as usage,
       has_schema_privilege('myuser', schema_name, 'CREATE') as create
FROM information_schema.schemata;
```

### ดูสิทธิ์ Database ทั้งหมด
```sql
SELECT datname, datacl 
FROM pg_database 
WHERE datname = 'testEnviroments';
```

### ดู Default Privileges
```sql
SELECT defaclrole::regrole, defaclnamespace::regnamespace, defaclobjtype, defaclacl
FROM pg_default_acl;
```

## 🎯 ตรวจสอบสิทธิ์เฉพาะเจาะจง

### เช็คว่า User เชื่อมต่อ Database ได้ไหม
```sql
SELECT has_database_privilege('myuser', 'testEnviroments', 'CONNECT');
```

### เช็คสิทธิ์ Table เฉพาะ
```sql
SELECT has_table_privilege('myuser', 'users', 'SELECT');
SELECT has_table_privilege('myuser', 'users', 'INSERT');
SELECT has_table_privilege('myuser', 'users', 'UPDATE');
SELECT has_table_privilege('myuser', 'users', 'DELETE');
```

### เช็คสิทธิ์ Schema
```sql
SELECT has_schema_privilege('myuser', 'public', 'USAGE');
SELECT has_schema_privilege('myuser', 'public', 'CREATE');
```

## 📊 รายงานสิทธิ์แบบสวย

### สรุปสิทธิ์ User (Query ครบชุด)
```sql
-- สรุปสิทธิ์ของ myuser
SELECT 
    'Database' as object_type,
    datname as object_name,
    has_database_privilege('myuser', datname, 'CONNECT') as connect,
    has_database_privilege('myuser', datname, 'CREATE') as create
FROM pg_database 
WHERE datname = current_database()

UNION ALL

SELECT 
    'Schema' as object_type,
    schema_name as object_name,
    has_schema_privilege('myuser', schema_name, 'USAGE') as usage,
    has_schema_privilege('myuser', schema_name, 'CREATE') as create
FROM information_schema.schemata 
WHERE schema_name = 'public';
```

### ดู Table Privileges แบบอ่านง่าย
```sql
SELECT 
    table_name,
    string_agg(privilege_type, ', ') as privileges
FROM information_schema.table_privileges 
WHERE grantee = 'myuser'
  AND table_schema = 'public'
GROUP BY table_name
ORDER BY table_name;
```

## 🚨 การ Debug สิทธิ์

### ทดสอบเชื่อมต่อ (ใน Terminal)
```bash
# ทดสอบเชื่อมต่อพื้นฐาน
psql -h localhost -U myuser -d testEnviroments

# ทดสอบด้วย SSL
psql "host=localhost user=myuser dbname=testEnviroments sslmode=require"
```

### ทดสอบสิทธิ์ใน psql
```sql
-- หลังจาก login ด้วย user ที่ต้องการทดสอบ
SELECT current_user;
SELECT session_user;

-- ทดสอบ SELECT
SELECT * FROM users LIMIT 1;

-- ทดสอบ INSERT
INSERT INTO users (name) VALUES ('test') RETURNING id;

-- ทดสอบ UPDATE
UPDATE users SET name = 'test2' WHERE id = (last_insert_id);

-- ทดสอบ CREATE TABLE
CREATE TABLE test_table (id INT);
```

## 📋 Checklist การตรวจสอบ

### ✅ สิทธิ์พื้นฐาน
- [ ] เชื่อมต่อ Database ได้
- [ ] ใช้ Schema ได้ (USAGE)
- [ ] อ่านตารางได้ (SELECT)
- [ ] เขียนข้อมูลได้ (INSERT/UPDATE)

### ✅ สิทธิ์ขั้นสูง
- [ ] สร้างตารางได้ (CREATE)
- [ ] ลบข้อมูลได้ (DELETE) - ถ้าต้องการ
- [ ] ใช้ Sequence ได้ (USAGE ON SEQUENCES)
- [ ] Default Privileges ตั้งค่าแล้ว

### ✅ ความปลอดภัย
- [ ] ไม่มีสิทธิ์เกินความจำเป็น
- [ ] ไม่เข้าถึงตารางลับได้
- [ ] รหัสผ่านแข็งแรง
- [ ] Connection limit เหมาะสม

## 🔧 คำสั่งมีประโยชน์

### ดู Current User
```sql
SELECT current_user, session_user, current_database();
```

### ดูการเชื่อมต่อปัจจุบัน
```sql
SELECT pid, usename, application_name, client_addr, state
FROM pg_stat_activity
WHERE usename = 'myuser';
```

### ดู Log การเข้าถึง (ถ้าเปิด logging)
```sql
SHOW log_statement;
SHOW log_connections;
```

---
[← จัดการสิทธิ์เฉพาะ](privilege-management.md) | [กลับหน้าหลัก](README.md) | [อธิบาย Privileges →](privileges-explained.md)
