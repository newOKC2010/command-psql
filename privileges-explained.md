# อธิบาย Privileges แบบง่าย ๆ 🏠

คู่มือทำความเข้าใจ privileges ใน PostgreSQL ด้วยคำอธิบายแบบบ้าน ๆ

## 🏠 เปรียบเทียบแบบง่าย ๆ

**ลองนึกภาพ Database เหมือนบ้านหลังใหญ่**

- **Database** = บ้านหลัง 
- **Schema** = ชั้นของบ้าน (เช่น ชั้น 1, ชั้น 2)
- **Table** = ห้องในแต่ละชั้น
- **Column** = ตู้เสื้อผ้าในห้อง
- **Row** = ของแต่ละชิ้นในตู้

## 🔑 สิทธิ์แต่ละแบบคืออะไร

### **CONNECT** = กุญแจเข้าบ้าน 🗝️
```sql
GRANT CONNECT ON DATABASE myhouse TO visitor;
```
- **ความหมาย**: เข้าบ้านได้
- **เหมือน**: มีกุญแจหรือรหัสประตู
- **ถ้าไม่มี**: ไม่สามารถเข้าบ้านได้เลย

### **USAGE** = บัตรผ่านแต่ละชั้น 🎫
```sql
GRANT USAGE ON SCHEMA public TO visitor;
```
- **ความหมาย**: เข้าชั้นที่ระบุได้
- **เหมือน**: มีบัตรกดลิฟต์ไปชั้นนั้น
- **ถ้าไม่มี**: ติดอยู่ในล็อบบี้

### **SELECT** = ดูของในห้องได้ 👀
```sql
GRANT SELECT ON users TO visitor;
```
- **ความหมาย**: อ่านข้อมูลได้
- **เหมือน**: เปิดตู้ดูของได้ แต่ห้ามจับ
- **ถ้าไม่มี**: เข้าห้องแล้วแต่มืดมิด

### **INSERT** = เอาของใหม่เข้าตู้ได้ ➕
```sql
GRANT INSERT ON users TO visitor;
```
- **ความหมาย**: เพิ่มข้อมูลใหม่ได้
- **เหมือน**: ซื้อเสื้อผ้าใหม่มาแขวนในตู้
- **ถ้าไม่มี**: ดูได้แต่เพิ่มของไม่ได้

### **UPDATE** = แก้ไขของที่มีอยู่ได้ ✏️
```sql
GRANT UPDATE ON users TO visitor;
```
- **ความหมาย**: แก้ไขข้อมูลได้
- **เหมือน**: เปลี่ยนป้ายราคา หรือย้ายของใหม่
- **ถ้าไม่มี**: ของอยู่แล้วแต่แก้ไขไม่ได้

### **DELETE** = ทิ้งของได้ 🗑️
```sql
GRANT DELETE ON users TO visitor;
```
- **ความหมาย**: ลบข้อมูลได้
- **เหมือน**: โยนเสื้อผ้าเก่าทิ้ง
- **ถ้าไม่มี**: มองเห็น แต่ทิ้งไม่ได้

### **CREATE** = สร้างห้องใหม่ได้ 🔨
```sql
GRANT CREATE ON SCHEMA public TO visitor;
```
- **ความหมาย**: สร้างตารางใหม่ได้
- **เหมือน**: ต่อเติมห้องใหม่ หรือเพิ่มตู้ใหม่
- **ถ้าไม่มี**: ใช้ห้องที่มีอยู่ได้แต่สร้างใหม่ไม่ได้

## 📋 ตัวอย่างสถานการณ์จริง

### **พนักงานทั่วไป** 👨‍💼
```sql
GRANT SELECT, INSERT, UPDATE ON users TO employee;
```
- ดูข้อมูลได้ ✅
- เพิ่มข้อมูลได้ ✅  
- แก้ไขได้ ✅
- ลบไม่ได้ ❌
- สร้างตารางไม่ได้ ❌

### **แอดมิน** 👨‍💻
```sql
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO admin;
```
- ทำอะไรก็ได้หมด ✅
- เหมือนเจ้าของบ้าน

### **ลูกค้า (อ่านอย่างเดียว)** 👥
```sql
GRANT SELECT ON products TO customer;
```
- ดูสินค้าได้ ✅
- เปลี่ยนแปลงอะไรไม่ได้ ❌
- เหมือนเข้าร้านดูของแต่ไม่ให้จับ

## 🔒 Database vs Schema vs Table Privileges

| ระดับ | สิทธิ์ | ความหมาย |
|-------|--------|----------|
| **Database** | `CONNECT` | เข้าบ้านได้ |
| **Schema** | `USAGE` | เข้าชั้นได้ |
| **Schema** | `CREATE` | สร้างห้องใหม่ได้ |
| **Table** | `SELECT` | ดูของในห้องได้ |
| **Table** | `INSERT/UPDATE/DELETE` | จัดการของในห้อง |

## 🎭 Role vs User - อะไรต่างกัน?

### **User** = บุคคล 👤
```sql
CREATE USER john WITH PASSWORD 'xxx';
```
- คนจริง ที่มี username/password
- login ได้

### **Role** = ตำแหน่ง 👔  
```sql
CREATE ROLE manager;
GRANT manager TO john;
```
- เหมือนหมวกที่สวมได้
- john สวมหมวก manager = john มีสิทธิ์ manager

## 💡 Default Privileges คืออะไร?

### **แบบปกติ**
```sql
-- สร้างตารางใหม่
CREATE TABLE new_product (id INT, name TEXT);

-- ต้องให้สิทธิ์ทีหลัง
GRANT SELECT ON new_product TO employee;
```

### **แบบ Default Privileges**
```sql
-- ตั้งค่าไว้ก่อน
ALTER DEFAULT PRIVILEGES GRANT SELECT ON TABLES TO employee;

-- สร้างตารางใหม่
CREATE TABLE new_product (id INT, name TEXT);
-- employee มีสิทธิ์ SELECT อัตโนมัติ ✨
```

**เปรียบเทียบ**: เหมือนตั้งกฎว่า "ห้องไหนที่สร้างใหม่ ให้คนนี้เข้าได้เลย"

## ⚠️ ข้อควรระวัง

### **Superuser** = เจ้าของบ้าน 👑
```
\du
                 List of roles
 Role name |                   Attributes                   
-----------+------------------------------------------------
 postgres  | Superuser, Create role, Create DB, Replication
```
- ทำอะไรก็ได้หมด
- ไม่ต้องขอ permission
- ระวัง!! อย่าให้ superuser กับคนทั่วไป

### **Schema Owner** = เจ้าของชั้น 🏠
- เจ้าของ schema มีสิทธิ์เต็มในชั้นนั้น
- REVOKE ไม่ได้

### **Table Owner** = เจ้าของห้อง 🚪
- คนที่สร้างตาราง = เจ้าของ
- มีสิทธิ์เต็ม ลบตารางได้

## 🎯 Tips สำคัญ

1. **เริ่มจากน้อยแล้วค่อยเพิ่ม** 📈
   ```sql
   -- ให้ SELECT ก่อน ทดสอบ
   GRANT SELECT ON users TO newuser;
   
   -- ถ้าโอเค ค่อยเพิ่ม INSERT
   GRANT INSERT ON users TO newuser;
   ```

2. **ใช้ Role แทน User โดยตรง** 🎭
   ```sql
   CREATE ROLE app_reader;
   GRANT SELECT ON ALL TABLES TO app_reader;
   GRANT app_reader TO user1, user2, user3;
   ```

3. **ตรวจสอบเสมอ** 🔍
   ```sql
   \dp  -- ดูสิทธิ์
   ```

---
[← ตรวจสอบสิทธิ์](check-privileges.md) | [กลับหน้าหลัก](README.md)
