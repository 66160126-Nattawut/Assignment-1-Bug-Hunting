## 📋 ข้อมูลพื้นฐาน (Basic Information)

**Bug ID:** Bug-001
**วันที่รายงาน:** 18/12/2025 
**ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น 
**เวอร์ชันระบบ:** 1.0

### ลำดับความสำคัญ (Severity)
- **🟠 High** 

### ลำดับความเร่งด่วน (Priority)
- **P2** - แก้ในสัปดาห์นี้ (สำคัญ)

### ประเภท Bug (Bug Type)
- **Security Vulnerability** - ช่องโหว่ด้านความปลอดภัย 

## 🌍 สภาพแวดล้อม (Environment)
### ข้อมูลทั้วไป
- **URL ที่เกิดปัญหา:** [เช่น http://localhost:8080/books.php]
- **ชื่อฟีเจอร์:** [Search Books]
- **Module:** [Books Search]

### ข้อมูลระบบ
- **OS:**  Windows 11
- **Browser:**  Chrome 
- **Browser Version:** 140.0.7339.128
- **Database:** MySQL 8.0
- **PHP Version:** 8.1
- **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)

### ข้อมูลผู้ใช้
- **User Role:**  Admin , Librarian 

### ค้นหาหนังสือในหน้า Books ด้วย ‘ แล้วขึ้น Fatal error


- Fatal Error
- ขึ้น error แทนที่จะขึ้นไม่พบรายการ

### คำอธิบายรายละเอียด (Description)

เมื่อผู้ใช้พยายามจะค้นหาหนังสือด้วยตัวอักษรพิเศษ : ' แล้วเจอบัค
ในขณะที่ตัวอักษรตัวอื่นไม่เจอบัค อาทิ เช่น " ; :
แสดงว่ามี error ในส่วนของการ search
```

### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)

1. เปิด http://localhost:8080/books.php
2. กรอก ' ใน ช่อง Search by title, author, or ISBN
4. คลิก Search Button
5. สังเกตพฤติกรรม
```

### เงื่อนไขเบื้องต้น (Pre-conditions)
[สิ่งที่ต้องมีหรือทำไว้ก่อน จึงจะเกิด Bug ได้]

- ระบบ Library ทำงานปกติ
- สามารถค้นหาด้วยตัวอักษรอื่นได้

---

## 🔍 ผลลัพธ์ (Results)

### ผลลัพธ์ที่คาดหวัง (Expected Result)
```
ระบบควรแสดงช่องว่างในกรณีที่ไม่ตัวอักษรนั้นอยู่ในการค้นหาแทนที่การขึ้น error
```

### ผลลัพธ์ที่แท้จริง (Actual Result)
```
ระบบขึ้นแจ้ง Fatal Error
```

### ความแตกต่าง (What's Different?)
[อธิบายความแตกต่างระหว่าง Expected กับ Actual]
Expected คือสิ่งที่ควรจะเป็นก็คือควรที่จะแสดงรายการที่ว่างเปล่า 
ส่วน Actual คือสิ่งที่เกิดขึ้นก็คือขึ้น Fatal Error

### Error Messages
Fatal error: Uncaught mysqli_sql_exception: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '%' OR author LIKE '%'%' OR isbn LIKE '%'%'' at line 1 in /var/www/html/books.php:17 Stack trace: #0 /var/www/html/books.php(17): mysqli_query(Object(mysqli), 'SELECT * FROM b...') #1 {main} thrown in /var/www/html/books.php on line 17

## 💾 ข้อมูลการทดสอบ (Test Data)

### ข้อมูลที่ใช้ในการทดสอบ

| ฟิลด์        | ค่า                          |
| ------------ | ---------------------------- |
| Search     | [']    |

---

## 🔧 ระบุตำแหน่ง Bug (Source Code Location)

### ไฟล์ที่เกี่ยวข้อง

- **Filename:** [src/books.php]
- **Line Number:** [Line 12]
- **Function/Method:** [$search]

### Code Snippet

[คัดลอก Code ที่เกี่ยวข้อง]

```php
$sql = "SELECT * FROM books WHERE title LIKE '%$search%' OR author LIKE '%$search%' OR isbn LIKE '%$search%'";
```

### ความรุนแรงของ Code

- Single line error

---

## 💡 การแนะนำการแก้ไข (Suggested Fix)

```php
$search_escaped = mysqli_real_escape_string($conn, $search);
$sql = "SELECT * FROM books WHERE title LIKE '%$search_escaped%' OR author LIKE '%$search_escaped%' OR isbn LIKE '%$search_escaped%'";
```
## 📊 Impact Assessment (ประเมินผลกระทบ)

### ผลกระทบต่อระบบ

- [ ] ระบบค้นหาหนังเฉพาะ ' ใช้ไม่ได้

### ผลกระทบต่อผู้ใช้

- ผู้ใช้ไม่สามารถค้นหาหนังที่มีอักษร ' ด้วยตัวย่อ ' ได้
---

### 📋 ข้อมูลพื้นฐาน (Basic Information)
**Bug ID:** Bug-002
**วันที่รายงาน:** 18/12/2025
**ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น
**เวอร์ชันระบบ:** 1.0

---
## 🎯 การจำแนก Bug (Bug Classification)
### ลำดับความสำคัญ (Severity)
**🟠 High** 

### ลำดับความเร่งด่วน (Priority)
- **P2** - แก้ในสัปดาห์นี้ (สำคัญ)
ประเภท Bug (Bug Type)
- **Business Logic Error** - ตรรกะทางธุรกิจผิด

## 🌍 สภาพแวดล้อม (Environment)
### ข้อมูลทั้วไป
- **URL ที่เกิดปัญหา:** http://localhost:8080/books.php
- **ชื่อฟีเจอร์:** Add New Book
- **Module:** Books Management

### ข้อมูลระบบ
- **OS:** Windows 11
- **Browser:** Chrome
- **Browser Version:** 140.0.7339.128
- **Database:** MySQL 8.0
- **PHP Version:** 8.1
- **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)

### ข้อมูลผู้ใช้
- **User Role:** Admin , Librarian
### เพิ่มหนังสือด้วยจำนวนติดลบได้

### คำอธิบายรายละเอียด (Description)

เมื่อผู้ใช้พยายามเพิ่มหนังสือใหม่ ระบบอนุญาตให้กรอกจำนวนหนังสือ (Total Copies) เป็นจำนวนติดลบได้ เช่น -1, -5 ซึ่งไม่สมเหตุสมผลในทางธุรกิจ เนื่องจากไม่สามารถมีหนังสือติดลบได้ ระบบควรตรวจสอบและไม่อนุญาตให้กรอกค่าติดลบ

### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)
1.เปิด http://localhost:8080/books.php
2.คลิกปุ่ม "Add New Book"
3.กรอกข้อมูลหนังสือ
4.ในช่อง "Total Copies" กรอกค่า -1 หรือจำนวนติดลบอื่นๆ
5.คลิกปุ่ม "Add Book"
6.สังเกตพฤติกรรม
7.เงื่อนไขเบื้องต้น (Pre-conditions)
8.ระบบ Library ทำงานปกติ
9.ผู้ใช้ Login แล้ว
10.มีสิทธิ์ในการเพิ่มหนังสือ

##🔍 ผลลัพธ์ (Results)
### ผลลัพธ์ที่คาดหวัง (Expected Result)

ระบบควรตรวจสอบและไม่อนุญาตให้กรอกจำนวนหนังสือเป็นค่าติดลบควรแสดงข้อความแจ้งเตือนว่า "จำนวนหนังสือต้องมากกว่าหรือเท่ากับ 0"และบันทึกค่าติดลบได้### Error Messagesไม่มี error message แต่ข้อมูลที่บันทึกไม่ถูกต้อง## 💾 ข้อมูลการทดสอบ (Test Data)

### ข้อมูลที่ใช้ในการทดสอบ
| ฟิลด์        | ค่า                          |
| ------------ | ---------------------------- |
| ISBN     | 978-1234567890    |
| Title     | Test Book    |
| Author     | Test Author    |
| Total Copies     | -1    |
---
## 🔧 ระบุตำแหน่ง Bug (Source Code Location)
### ไฟล์ที่เกี่ยวข้อง
- **Filename:** src/book_add.php
- **Line Number:** Line 16, 19-20
- **Function/Method:** $_POST['total_copies']

### Code Snippet$total_copies = $_POST['total_copies'];// ...$sql = "INSERT INTO books (isbn, title, author, publisher, publication_year, category, total_copies, available_copies, shelf_location)         VALUES ('$isbn', '$title', '$author', '$publisher', $publication_year, '$category', $total_copies, $total_copies, '$shelf_location')";
### ความรุนแรงของ Code- Single line error
---
## 💡 การแนะนำการแก้ไข (Suggested Fix)$total_copies = intval($_POST['total_copies']);if ($total_copies < 0) {    die("Error: Total copies cannot be negative");}// หรือใช้ HTML5 validation// <input type="number" class="form-control" name="total_copies" value="1" min="0" required>

## 📊 Impact Assessment (ประเมินผลกระทบ)
### ผลกระทบต่อระบบ
- [x] ข้อมูลผิดพลาด 
- จำนวนหนังสือติดลบไม่สมเหตุสมผล
- [x] ฟีเจอร์หลักใช้ไม่ได้ 
- การจัดการจำนวนหนังสือผิดพลาด

### ผลกระทบต่อผู้ใช้
- ผู้ใช้สามารถเพิ่มข้อมูลที่ไม่ถูกต้องได้
- ข้อมูลในระบบไม่น่าเชื่อถือ

---
## 📋 ข้อมูลพื้นฐาน (Basic Information)
**Bug ID:** Bug-003
**วันที่รายงาน:** 18/12/2025 
**ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น 
**เวอร์ชันระบบ:** 1.0

### ลำดับความสำคัญ (Severity)
- **🟠 High** 

### ลำดับความเร่งด่วน (Priority)
- **P2** - แก้ในสัปดาห์นี้ (สำคัญ)

### ประเภท Bug (Bug Type)
- **Business Logic Error** - ตรรกะทางธุรกิจผิด

## 🌍 สภาพแวดล้อม (Environment)
### ข้อมูลทั้วไป
- **URL ที่เกิดปัญหา:** http://localhost:8080/reports.php
- **ชื่อฟีเจอร์:** Overdue Books Report
- **Module:** Reports

### ข้อมูลระบบ
- **OS:**  Windows 11
- **Browser:**  Chrome 
- **Browser Version:** 140.0.7339.128
- **Database:** MySQL 8.0
- **PHP Version:** 8.1
- **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)

### ข้อมูลผู้ใช้
- **User Role:**  Admin , Librarian 
### หน้า Reports ใน Overdue Books ไม่แสดงสมาชิกที่ status = 'overdue'

### คำอธิบายรายละเอียด (Description)
ในหน้า Reports ส่วน Overdue Books มีการ query เฉพาะ status = 'borrowed' เท่านั้น ไม่รวม status = 'overdue' ทำให้สมาชิกที่ถูกอัพเดท status เป็น 'overdue' ไม่แสดงในรายงาน เช่น สมาชิกสมชายที่มีหนังสือเกินกำหนดและ status = 'overdue' จะไม่ปรากฏในรายงาน

### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)
1. เปิด http://localhost:8080/reports.php
2. ไปที่ส่วน "Overdue Books"
3. ตรวจสอบรายการที่แสดง
4. เปรียบเทียบกับข้อมูลในฐานข้อมูลที่มี status = 'overdue'

### เงื่อนไขเบื้องต้น (Pre-conditions)
- ระบบ Library ทำงานปกติ
- มีข้อมูล borrowing ที่ status = 'overdue' ในฐานข้อมูล
- มีสมาชิกสมชายที่มีหนังสือเกินกำหนด
---

## 🔍 ผลลัพธ์ (Results)

### ผลลัพธ์ที่คาดหวัง (Expected Result)

### ผลลัพธ์ที่แท้จริง (Actual Result)
ระบบอนุญาตให้เพิ่มหนังสือด้วยจำนวนติดลบได้สำเร็จและบันทึกข้อมูลลงฐานข้อมูล
### ความแตกต่าง (What's Different?)
Expected คือระบบควรตรวจสอบและไม่อนุญาตให้กรอกค่าติดลบ
ส่วน Actual คือระบบอนุญาตให้กรอกและบันทึกค่าติดลบได้

### Error Messages
ไม่มี error message แต่ข้อมูลที่บันทึกไม่ถูกต้อง

## 💾 ข้อมูลการทดสอบ (Test Data)
ข้อมูลที่ใช้ในการทดสอบ
ฟิลด์	ค่า
ISBN	978-1234567890
Title	Test Book
Author	Test Author
Total Copies	-1
## 🔧 ระบุตำแหน่ง Bug (Source Code Location)
### ไฟล์ที่เกี่ยวข้อง
- **Filename:** src/book_add.php
- **Line Number:** Line 16, 19-20
- **Function/Method:** $POST['total_copies']

### Code Snippet
$total_copies = $_POST['total_copies'];// ...$sql = "INSERT INTO books (isbn, title, author, publisher, publication_year, category, total_copies, available_copies, shelf_location)         VALUES ('$isbn', '$title', '$author', '$publisher', $publication_year, '$category', $total_copies, $total_copies, '$shelf_location')";---------------------------- || Member Name     | สมชาย    |
| Status     | overdue    || Due Date     | วันที่ผ่านมาแล้ว    |

---
## 🔧 ระบุตำแหน่ง Bug (Source Code Location)
### ไฟล์ที่เกี่ยวข้อง
- **Filename:** src/reports.php
- **Line Number:** Line 34
- **Function/Method:** $overdue_sql
### Code Snippet
$overdue_sql = "SELECT b.borrow_id, m.member_code, m.full_name, 
bk.title,                        
b.borrow_date, b.due_date, b.fine_amount,                       DATEDIFF(CURDATE(), b.due_date) as days_overdue                FROM borrowing b                
JOIN members m ON b.member_id = m.member_id                
JOIN books bk ON b.book_id = bk.book_id                
WHERE b.status = 'borrowed' AND b.due_date < CURDATE()                
ORDER BY days_overdue DESC";

### ความรุนแรงของ Code
- Single line error

---

## 💡 การแนะนำการแก้ไข (Suggested Fix)
$overdue_sql = "SELECT b.borrow_id, m.member_code, m.full_name, bk.title,                        
b.borrow_date, b.due_date, b.fine_amount,                       DATEDIFF(CURDATE(), b.due_date) as days_overdue                FROM borrowing b                
JOIN members m ON b.member_id = m.member_id               
 JOIN books bk ON b.book_id = bk.book_id                
 WHERE (b.status = 'borrowed' OR b.status = 'overdue') AND b.due_date < CURDATE()                
 ORDER BY days_overdue DESC";

 ## 📊 Impact Assessment (ประเมินผลกระทบ)
 ### ผลกระทบต่อระบบ
 - [x] ฟีเจอร์หลักใช้ไม่ได้ 
 - รายงานไม่ครบถ้วน- [x] ข้อมูลผิดพลาด 
 - ไม่แสดงข้อมูลที่ถูกต้อง
 ### ผลกระทบต่อผู้ใช้
 - ผู้ใช้ไม่สามารถเห็นรายการ overdue books ที่ครบถ้วน
 - การติดตามหนังสือที่เกินกำหนดไม่ถูกต้อง

 ---
 ## 📋 ข้อมูลพื้นฐาน (Basic Information)
 **Bug ID:** Bug-004
 **วันที่รายงาน:** 18/12/2025 
 **ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น 
 **เวอร์ชันระบบ:** 1.0

 ### ลำดับความสำคัญ (Severity)
 - **🟡 Medium** 

 ### ลำดับความเร่งด่วน (Priority)
 - **P3** - แก้ในอนาคต (ปกติ)

 ### ประเภท Bug (Bug Type)
 - **Business Logic Error** - ตรรกะทางธุรกิจผิด
 - **UI/UX Issue** - ปัญหาด้านอินเตอร์เฟส
 
 ## 🌍 สภาพแวดล้อม (Environment)### ข้อมูลทั้วไป
 - **URL ที่เกิดปัญหา:** http://localhost:8080/members.php
 - **ชื่อฟีเจอร์:** Add New Member
 - **Module:** Members Management

 ### ข้อมูลระบบ
 - **OS:**  Windows 11
 - **Browser:**  Chrome 
 - **Browser Version:** 140.0.7339.128
 - **Database:** MySQL 8.0
 - **PHP Version:** 8.1
 - **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)### ### ข้อมูลผู้ใช้
 - **User Role:**  Admin , Librarian 
 ### ไม่มีการใส่รหัสสมาชิกอัตโนมัติตอน add new member

 ### คำอธิบายรายละเอียด (Description)

 เมื่อเพิ่มสมาชิกใหม่ ระบบต้องให้ผู้ใช้กรอกรหัสสมาชิก (Member Code) เองทุกครั้ง ไม่มีการสร้างรหัสสมาชิกอัตโนมัติ ซึ่งทำให้ผู้ใช้ต้องคิดรหัสเองและอาจเกิดรหัสซ้ำหรือไม่เป็นมาตรฐาน ระบบควรสร้างรหัสสมาชิกอัตโนมัติตามรูปแบบที่กำหนด เช่น M001, M002, M003

 ### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)
 1. เปิด http://localhost:8080/members.php
 2. คลิกปุ่ม "Add New Member"
 3. สังเกตช่อง "Member Code" ต้องกรอกเอง
 4. กรอกข้อมูลสมาชิก
 5. คลิก "Add Member"

 ### เงื่อนไขเบื้องต้น (Pre-conditions)
 - ระบบ Library ทำงานปกติ- ผู้ใช้ Login แล้ว
 - มีสิทธิ์ในการเพิ่มสมาชิก
 ---

 ## 🔍 ผลลัพธ์ (Results)
 ### ผลลัพธ์ที่คาดหวัง (Expected Result)
## ความรุนแรงของ Code
Single line error
## 💡 การแนะนำการแก้ไข (Suggested Fix)
$total_copies = intval($_POST['total_copies']);
if ($total_copies < 0) {    
    die("Error: Total copies cannot be negative");}// หรือใช้ HTML5 validation// <input type="number" class="form-control" name="total_copies" value="1" min="0" required>

## 📊 Impact Assessment (ประเมินผลกระทบ)
ผลกระทบต่อระบบ
[x] ข้อมูลผิดพลาด - จำนวนหนังสือติดลบไม่สมเหตุสมผล
[x] ฟีเจอร์หลักใช้ไม่ได้ - การจัดการจำนวนหนังสือผิดพลาด

ผลกระทบต่อผู้ใช้
- ผู้ใช้สามารถเพิ่มข้อมูลที่ไม่ถูกต้องได้
- ข้อมูลในระบบไม่น่าเชื่อถือ

---
## 📋 ข้อมูลพื้นฐาน (Basic Information)
**Bug ID:** Bug-005
**วันที่รายงาน:** 18/12/2025 
**ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น 
**เวอร์ชันระบบ:** 1.0
### ลำดับความสำคัญ (Severity)
- **🟠 High** 
### ลำดับความเร่งด่วน (Priority)
- **P2** - แก้ในสัปดาห์นี้ (สำคัญ)
### ประเภท Bug (Bug Type)
- **Data Validation Issue** 
- ตรวจสอบข้อมูลไม่ถูกต้อง
- **Error Handling** 
- การจัดการข้อผิดพลาด

## 🌍 สภาพแวดล้อม (Environment)
### ข้อมูลทั้วไป
- **URL ที่เกิดปัญหา:** http://localhost:8080/members.php
- **ชื่อฟีเจอร์:** Add New Member
- **Module:** Members Management### ข้อมูลระบบ
- **OS:**  Windows 11
- **Browser:**  Chrome 
- **Browser Version:** 140.0.7339.128
- **Database:** MySQL 8.0- **PHP Version:** 8.1
- **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)

### ข้อมูลผู้ใช้
- **User Role:**  Admin , Librarian 

### พิมพ์ Member code ซ้ำขึ้น Fatal Error

### คำอธิบายรายละเอียด (Description)เมื่อผู้ใช้พยายามเพิ่มสมาชิกใหม่ด้วยรหัสสมาชิกที่ซ้ำกับที่มีอยู่แล้วในระบบ ระบบจะขึ้น Fatal Error แทนที่จะแสดงข้อความแจ้งเตือนที่เหมาะสมว่า "รหัสสมาชิกซ้ำ" หรือ "Member code already exists" ซึ่งทำให้ผู้ใช้ไม่ทราบสาเหตุและระบบดูไม่เป็นมืออาชีพ

### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)
1. เปิด http://localhost:8080/members.php
2. คลิกปุ่ม "Add New Member"
3. กรอกรหัสสมาชิกที่ซ้ำกับที่มีอยู่แล้ว เช่น M001
4. กรอกข้อมูลอื่นๆ
5. คลิก "Add Member"
6. สังเกตพฤติกรรม

### เงื่อนไขเบื้องต้น (Pre-conditions)
- ระบบ Library ทำงานปกติ
- มีสมาชิกที่มีรหัส M001 อยู่แล้วในระบบ
- ผู้ใช้ Login แล้ว

---

## 🔍 ผลลัพธ์ (Results)

### ผลลัพธ์ที่คาดหวัง (Expected Result)

### ผลลัพธ์ที่แท้จริง (Actual Result)
ระบบแสดงเฉพาะรายการที่ status = 'borrowed' และ due_date < CURDATE()ไม่แสดงรายการที่ status = 'overdue'สมาชิกสมชายไม่ปรากฏในรายงาน
ความแตกต่าง (What's Different?)

### Expected คือควรแสดง overdue books ทั้งหมดไม่ว่าจะ status เป็นอะไร
ส่วน Actual คือแสดงเฉพาะ status = 'borrowed' เท่านั้น

### Error Messages
ไม่มี error message
## 💾 ข้อมูลการทดสอบ (Test Data)
ข้อมูลที่ใช้ในการทดสอบ
ฟิลด์	ค่า
Member Name	สมชาย
Status	overdue
Due Date	วันที่ผ่านมาแล้ว

## 🔧 ระบุตำแหน่ง Bug (Source Code Location)
### ไฟล์ที่เกี่ยวข้อง
- **Filename:**  src/reports.php
- **Line Number:** Line 34
- **Function/Method:** $overdue_sql

### Code Snippet
$overdue_sql = "SELECT b.borrow_id, m.member_code, m.full_name, bk.title,                        
b.borrow_date, b.due_date, b.fine_amount,                       DATEDIFF(CURDATE(), b.due_date) as days_overdue                FROM borrowing b                
JOIN members m ON b.member_id = m.member_id                
JOIN books bk ON b.book_id = bk.book_id                
WHERE b.status = 'borrowed' AND b.due_date < CURDATE()                
ORDER BY days_overdue DESC";สมชาย    |
---
## 🔧 ระบุตำแหน่ง Bug (Source Code Location)
### ไฟล์ที่เกี่ยวข้อง
- **Filename:** [src/member_add.php]
- **Line Number:** Line 24-27
- **Function/Method:** mysqli_query()

### Code Snippet$sql = "INSERT INTO members (member_code, full_name, email, phone, member_type, registration_date, max_books)         
VALUES ('$member_code', '$full_name', '$email', '$phone', '$member_type', '$registration_date', $max_books)";mysqli_query($conn, $sql);### ความรุนแรงของ Code- Function/Method level error---## 💡 การแนะนำการแก้ไข (Suggested Fix)// ตรวจสอบก่อน INSERT$check_sql = "SELECT member_code FROM members WHERE member_code = '$member_code'";$check_result = mysqli_query($conn, $check_sql);if (mysqli_num_rows($check_result) > 0) {    
    $_SESSION['error'] = "Member code already exists. Please use a different code.";    
    header('Location: members.php');    
    exit();}// หรือใช้ try-catchtry {    
        mysqli_query($conn, $sql);} catch (mysqli_sql_exception $e) {    
            if (strpos($e->getMessage(), 'Duplicate') !== false) {        
                $_SESSION['error'] = "Member code already exists. Please use a different code.";        header('Location: members.php');        exit();    }    throw $e;}
## 📊 Impact Assessment (ประเมินผลกระทบ)
### ผลกระทบต่อระบบ
- [x] ระบบใช้ไม่ได้ 
- เกิด Fatal Error
- [x] ฟีเจอร์หลักใช้ไม่ได้ 
- ไม่สามารถเพิ่มสมาชิกได้

### ผลกระทบต่อผู้ใช้
- ผู้ใช้ไม่ทราบสาเหตุของ error
- ระบบดูไม่เป็นมืออาชีพ

---
## 📋 ข้อมูลพื้นฐาน (Basic Information)
**Bug ID:** Bug-006
**วันที่รายงาน:** 18/12/2025 
**ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น 
**เวอร์ชันระบบ:** 1.0
### ลำดับความสำคัญ (Severity)
- **🟡 Medium** 
### ลำดับความเร่งด่วน (Priority)
- **P3** - แก้ในอนาคต (ปกติ)
### ประเภท Bug (Bug Type)
- **Data Validation Issue** 
- ตรวจสอบข้อมูลไม่ถูกต้อง
## 🌍 สภาพแวดล้อม (Environment)
### ข้อมูลทั้วไป
- **URL ที่เกิดปัญหา:** http://localhost:8080/members.php
- **ชื่อฟีเจอร์:** Add New Member
- **Module:** Members Management### ข้อมูลระบบ
- **OS:**  Windows 11
- **Browser:**  Chrome 
- **Browser Version:** 140.0.7339.128
- **Database:** MySQL 8.0
- **PHP Version:** 8.1
- **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)

### ข้อมูลผู้ใช้
- **User Role:**  Admin , Librarian 

### Phone สามารถใส่ตัวอักษรได้ตอน add new member
### คำอธิบายรายละเอียด (Description)
เมื่อเพิ่มสมาชิกใหม่ ในช่อง Phone ระบบอนุญาตให้กรอกตัวอักษรได้ เช่น "abc", "123abc" ซึ่งไม่ถูกต้อง เนื่องจากหมายเลขโทรศัพท์ควรเป็นตัวเลขเท่านั้น ระบบควรตรวจสอบและไม่อนุญาตให้กรอกตัวอักษร

### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)
1. เปิด http://localhost:8080/members.php
2. คลิกปุ่ม "Add New Member"
3. ในช่อง "Phone" กรอกตัวอักษร เช่น "abc" หรือ "123abc"
4. กรอกข้อมูลอื่นๆ
5. คลิก "Add Member"
6. สังเกตพฤติกรรม

### เงื่อนไขเบื้องต้น (Pre-conditions)
- ระบบ Library ทำงานปกติ- ผู้ใช้ Login แล้ว
- มีสิทธิ์ในการเพิ่มสมาชิก
---
## 🔍 ผลลัพธ์ (Results)

### ผลลัพธ์ที่คาดหวัง (Expected Result)

## ความรุนแรงของ Code
Single line error
## 💡 การแนะนำการแก้ไข (Suggested Fix)
 "SELECT b.borrow_id, m.member_code, m.full_name, bk.title,b.borrow_date, b.due_date,fine_amount,                       DATEDIFF(CURDATE(), b.due_date) as days_overdue                FROM borrowing b JOIN members m ON b.member_id = m.member_id JOIN books bk ON b.book_id = bk.book_id WHERE (b.status = 'borrowed' OR b.status = 'overdue') AND b.due_date < CURDATE() ORDER BY days_overdue DESC";

## 📊 Impact Assessment (ประเมินผลกระทบ)
## ผลกระทบต่อระบบ
[x] ฟีเจอร์หลักใช้ไม่ได้ - รายงานไม่ครบถ้วน
[x] ข้อมูลผิดพลาด - ไม่แสดงข้อมูลที่ถูกต้อง

## ผลกระทบต่อผู้ใช้
ผู้ใช้ไม่สามารถเห็นรายการ overdue books ที่ครบถ้วน
การติดตามหนังสือที่เกินกำหนดไม่ถูกต้อง

---
## 📋 ข้อมูลพื้นฐาน (Basic Information)
**Bug ID:** Bug-007
**วันที่รายงาน:** 18/12/2025 
**ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น 
**เวอร์ชันระบบ:** 1.0
### ลำดับความสำคัญ (Severity)
- **🟡 Medium** ### ลำดับความเร่งด่วน (Priority)
- **P3** - แก้ในอนาคต (ปกติ)
### ประเภท Bug (Bug Type)
- **Data Validation Issue**
- ตรวจสอบข้อมูลไม่ถูกต้อง

## 🌍 สภาพแวดล้อม (Environment)
### ข้อมูลทั้วไป
- **URL ที่เกิดปัญหา:** http://localhost:8080/members.php
- **ชื่อฟีเจอร์:** Add New Member
- **Module:** Members Management### ข้อมูลระบบ
- **OS:**  Windows 11
- **Browser:**  Chrome 
- **Browser Version:** 140.0.7339.128
- **Database:** MySQL 8.0
- **PHP Version:** 8.1
- **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)
### ข้อมูลผู้ใช้
- **User Role:**  Admin , Librarian 

### ในส่วนของการเพิ่ม Email สามารถใช้งานได้โดยไม่ต้องใส่ @

### คำอธิบายรายละเอียด (Description)เมื่อเพิ่มสมาชิกใหม่ ในช่อง Email ระบบอนุญาตให้กรอกข้อมูลที่ไม่มี @ ได้ เช่น "testemail" หรือ "test.com" ซึ่งไม่ถูกต้อง เนื่องจากอีเมลควรมีรูปแบบที่ถูกต้อง เช่น "test@example.com" ระบบควรตรวจสอบรูปแบบอีเมลและไม่อนุญาตให้กรอกอีเมลที่ไม่ถูกต้อง

### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)
1. เปิด http://localhost:8080/members.php
2. คลิกปุ่ม "Add New Member"
3. ในช่อง "Email" กรอกข้อมูลที่ไม่มี @ เช่น "testemail" หรือ "test.com"
4. กรอกข้อมูลอื่นๆ
5. คลิก "Add Member"
6. สังเกตพฤติกรรม

### เงื่อนไขเบื้องต้น (Pre-conditions)
- ระบบ Library ทำงานปกติ- ผู้ใช้ Login แล้ว
- มีสิทธิ์ในการเพิ่มสมาชิก
---
## 🔍 ผลลัพธ์ (Results)

### ผลลัพธ์ที่คาดหวัง (Expected Result)

### ผลลัพธ์ที่แท้จริง (Actual Result)
ระบบต้องให้ผู้ใช้กรอกรหัสสมาชิกเองทุกครั้งช่อง Member Code เป็น input ที่ต้องกรอก

### ความแตกต่าง (What's Different?)
Expected คือระบบควรสร้างรหัสอัตโนมัติ
ส่วน Actual คือผู้ใช้ต้องกรอกเอง

###Error Messages
ไม่มี error message

## 💾 ข้อมูลการทดสอบ (Test Data)
ข้อมูลที่ใช้ในการทดสอบ
ฟิลด์	ค่า
Member Code	M001 (ต้องกรอกเอง)
Full Name	สมชาย

## 🔧 ระบุตำแหน่ง Bug (Source Code Location)
ไฟล์ที่เกี่ยวข้อง
- **Filename:** src/member_add.php, src/members.php
- **Line Number:** Line 10 (member_add.php), 
Line 130-132 (members.php)
- **Function/Method:** $POST['member_code']
Code Snippet
// member_add.php$member_code = $_POST['member_code'];// members.php<input type="text" class="form-control" name="member_code" required>ไม่มี error message
## 💾 ข้อมูลการทดสอบ (Test Data)
### ข้อมูลที่ใช้ในการทดสอบ
| ฟิลด์        | ค่า                          |
| ------------ | ---------------------------- |
| Email     | testemail หรือ test.com    |
| Full Name     | สมชาย    |
---

## 🔧 ระบุตำแหน่ง Bug (Source Code Location)
### ไฟล์ที่เกี่ยวข้อง
- **Filename:** src/members.php
- **Line Number:** Line 139-141
- **Function/Method:** Email input field
### Code Snippet
<div class="mb-3">    
<label class="form-label">Email</label>    
<input type="text" class="form-control" name="email"></div>
### ความรุนแรงของ Code
- Single line error
---
## 💡 การแนะนำการแก้ไข (Suggested Fix)// ใน members.php
<input type="email" class="form-control" name="email" required>// หรือใน member_add.php เพิ่ม validationif (!empty($email) && !filter_var($email, FILTER_VALIDATE_EMAIL)) {    $_SESSION['error'] = "Please enter a valid email address";    header('Location: members.php');    exit();}

## 📊 Impact Assessment (ประเมินผลกระทบ)
### ผลกระทบต่อระบบ
- [ ] ข้อมูลผิดพลาด 
- อีเมลไม่ถูกต้อง

### ผลกระทบต่อผู้ใช้
- ผู้ใช้สามารถกรอกอีเมลที่ไม่ถูกต้องได้
- ไม่สามารถติดต่อสมาชิกทางอีเมลได้
---
## 📋 ข้อมูลพื้นฐาน (Basic Information)
**Bug ID:** Bug-008
**วันที่รายงาน:** 18/12/2025 
**ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น 
**เวอร์ชันระบบ:** 1.0
### ลำดับความสำคัญ (Severity)
- **🟢 Low** 
### ลำดับความเร่งด่วน (Priority)
- **P3** - แก้ในอนาคต (ปกติ)
### ประเภท Bug (Bug Type)
- **UI/UX Issue** 
- ปัญหาด้านอินเตอร์เฟส
## 🌍 สภาพแวดล้อม (Environment)
### ข้อมูลทั้วไป
- **URL ที่เกิดปัญหา:** http://localhost:8080/books.php, http://localhost:8080/members.php, etc.
- **ชื่อฟีเจอร์:** Navigation Bar
- **Module:** UI/UX### ข้อมูลระบบ
- **OS:**  Windows 11
- **Browser:**  Chrome 
- **Browser Version:** 140.0.7339.128
- **Database:** MySQL 8.0
- **PHP Version:** 8.1
- **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)

### ข้อมูลผู้ใช้
- **User Role:**  Admin , Librarian 

### (admin)กับ(librarian)ที่ต่อท้ายชื่อหายในหน้าอื่น

### คำอธิบายรายละเอียด (Description)ในหน้า index.php (Dashboard) จะแสดงชื่อผู้ใช้พร้อม role ในรูปแบบ "ชื่อ (role)" เช่น "สมชาย (admin)" แต่ในหน้าอื่นๆ เช่น books.php, members.php จะแสดงเฉพาะชื่อผู้ใช้เท่านั้น ไม่มี role ต่อท้าย ทำให้ไม่สอดคล้องกันและผู้ใช้ไม่ทราบ role ของตัวเองในหน้าอื่นๆ

### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)
1. Login เข้าระบบด้วย admin หรือ librarian
2. ไปที่หน้า Dashboard (index.php) สังเกตชื่อผู้ใช้แสดง "ชื่อ (role)"
3. ไปที่หน้า Books (books.php) สังเกตชื่อผู้ใช้แสดงเฉพาะชื่อ
4. ไปที่หน้า Members (members.php) สังเกตชื่อผู้ใช้แสดงเฉพาะชื่อ
5. เปรียบเทียบความแตกต่าง

### เงื่อนไขเบื้องต้น (Pre-conditions)
- ระบบ Library ทำงานปกติ
- ผู้ใช้ Login แล้ว
---
## 🔍 ผลลัพธ์ (Results)

### ผลลัพธ์ที่คาดหวัง (Expected Result)

ความรุนแรงของ Code
Function/Method level error
💡 การแนะนำการแก้ไข (Suggested Fix)
// ใน member_add.php เพิ่มก่อน INSERT$last_code_sql = "SELECT member_code FROM members ORDER BY member_id DESC LIMIT 1";$last_result = mysqli_query($conn, $last_code_sql);if ($last_row = mysqli_fetch_assoc($last_result)) {    
    $last_num = intval(substr($last_row['member_code'], 1));    $member_code = 'M' . str_pad($last_num + 1, 3, '0', STR_PAD_LEFT);} else {    $member_code = 'M001';}
// ใน members.php<input type="text" class="form-control" name="member_code" value="<?php echo $auto_code; ?>" readonly>
## 📊 Impact Assessment (ประเมินผลกระทบ)
### ผลกระทบต่อระบบ
- ฟีเจอร์เสริมใช้ไม่ได้ 
- ไม่สะดวกในการใช้งาน
### ผลกระทบต่อผู้ใช้
- ผู้ใช้ต้องกรอกรหัสสมาชิกเองทุกครั้ง
- อาจเกิดรหัสซ้ำหรือไม่เป็นมาตรฐาน

---
## 📋 ข้อมูลพื้นฐาน (Basic Information)
**Bug ID:** Bug-009
**วันที่รายงาน:** 18/12/2025 
**ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น 
**เวอร์ชันระบบ:** 1.0
### ลำดับความสำคัญ (Severity)
- **🟠 High** 
### ลำดับความเร่งด่วน (Priority)
- **P2** - แก้ในสัปดาห์นี้ (สำคัญ)
### ประเภท Bug (Bug Type)
- **UI/UX Issue** 
- ปัญหาด้านอินเตอร์เฟส
- **Functional** 
- ฟังก์ชันการทำงาน
## 🌍 สภาพแวดล้อม (Environment)
### ข้อมูลทั้วไป
- **URL ที่เกิดปัญหา:** http://localhost:8080/books.php
- **ชื่อฟีเจอร์:** View Book, Edit Book
- **Module:** Books Management### ข้อมูลระบบ
- **OS:**  Windows 11
- **Browser:**  Chrome 
- **Browser Version:** 140.0.7339.128
- **Database:** MySQL 8.0
- **PHP Version:** 8.1
- **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)

### ข้อมูลผู้ใช้
- **User Role:**  Admin , Librarian 
### view และ edit ใช้งานไม่ได้ในหน้า Books

### คำอธิบายรายละเอียด (Description)
ในหน้า Books มีปุ่ม "View" และ "Edit" สำหรับแต่ละหนังสือ แต่เมื่อคลิกปุ่มเหล่านี้ ระบบจะพยายามไปที่ book_view.php และ book_edit.php ซึ่งไม่มีไฟล์เหล่านี้ในระบบ ทำให้เกิด 404 Not Found หรือ error ฟังก์ชัน View และ Edit จึงใช้งานไม่ได้

### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)
1. เปิด http://localhost:8080/books.php
2. คลิกปุ่ม "View" ของหนังสือใดๆ
3. สังเกตพฤติกรรม
4. กลับมาหน้า Books
5. คลิกปุ่ม "Edit" ของหนังสือใดๆ
6. สังเกตพฤติกรรม

### เงื่อนไขเบื้องต้น (Pre-conditions)
- ระบบ Library ทำงานปกติ
- ผู้ใช้ Login แล้ว
- มีข้อมูลหนังสือในระบบ
---
## 🔍 ผลลัพธ์ (Results)
### ผลลัพธ์ที่คาดหวัง (Expected Result)

### ผลลัพธ์ที่แท้จริง (Actual Result)
ระบบขึ้น Fatal Error เกี่ยวกับ duplicate key หรือ constraint violationไม่มีข้อความแจ้งเตือนที่เหมาะสม

### ความแตกต่าง (What's Different?)
Expected คือควรแสดงข้อความแจ้งเตือนที่เข้าใจง่าย
ส่วน Actual คือขึ้น Fatal Error ที่ผู้ใช้ไม่เข้าใจ
### Error Messages
Fatal error: Duplicate entry 'M001' for key 'PRIMARY' หรือ similar database constraint error
## 💾 ข้อมูลการทดสอบ (Test Data)
ข้อมูลที่ใช้ในการทดสอบ
ฟิลด์	ค่า
Member Code	M001 (ซ้ำกับที่มีอยู่)
Full Name	สมชาย
## 🔧 ระบุตำแหน่ง Bug (Source Code Location)
ไฟล์ที่เกี่ยวข้อง
- **Filename:** src/member_add.php
- **Line Number:** Line 24-27
- **Function/Method:** mysqli_query()

### Code Snippet
$sql = "INSERT INTO members (member_code, full_name, email, phone, member_type, registration_date, max_books)         VALUES ('$member_code', '$full_name', '$email', '$phone', '$member_type', '$registration_date', $max_books)";mysqli_query($conn, $sql);
### ข้อมูลที่ใช้ในการทดสอบ
| ฟิลด์        | ค่า                          |
| ------------ | ---------------------------- |
| Book ID     | 1 หรือ ID ใดๆ    |
---
## 🔧 ระบุตำแหน่ง Bug (Source Code Location)
### ไฟล์ที่เกี่ยวข้อง-
- **Filename:** src/books.php
- **Line Number:** Line 127-132, 199-205
- **Function/Method:** viewBook(), editBook()
### Code Snippet
<button class="btn btn-sm btn-info" onclick="viewBook(<?php echo $book['book_id']; ?>)">    View</button><button class="btn btn-sm btn-warning" onclick="editBook(<?php echo $book['book_id']; ?>)">    Edit</button><script>function viewBook(id) {    window.location.href = 'book_view.php?id=' + id;}function editBook(id) {    window.location.href = 'book_edit.php?id=' + id;}</script>

### ความรุนแรงของ Code
- File/Module level error
---
## 💡 การแนะนำการแก้ไข (Suggested Fix)
// ต้องสร้างไฟล์ book_view.php และ book_edit.php// หรือลบปุ่ม View และ Edit ออกถ้ายังไม่พร้อมใช้งาน// หรือสร้าง modal แทนการ redirect

## 📊 Impact Assessment (ประเมินผลกระทบ)
### ผลกระทบต่อระบบ
- [x] ฟีเจอร์หลักใช้ไม่ได้ 
- ไม่สามารถดูและแก้ไขข้อมูลหนังสือได้

### ผลกระทบต่อผู้ใช้
- ผู้ใช้ไม่สามารถดูรายละเอียดหนังสือได้
- ผู้ใช้ไม่สามารถแก้ไขข้อมูลหนังสือได้
---
## 📋 ข้อมูลพื้นฐาน (Basic Information)
**Bug ID:** Bug-010
**วันที่รายงาน:** 18/12/2025 
**ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น 
**เวอร์ชันระบบ:** 1.0
### ลำดับความสำคัญ (Severity)- **🔴 Critical** 
### ลำดับความเร่งด่วน (Priority)
- **P0** - แก้ทันที (วันเดียวกัน)
### ประเภท Bug (Bug Type)
- **UI/UX Issue** - ปัญหาด้านอินเตอร์เฟส
- **Functional** - ฟังก์ชันการทำงาน
## 🌍 สภาพแวดล้อม (Environment)
### ข้อมูลทั้วไป
- **URL ที่เกิดปัญหา:** http://localhost:8080/members.php
- **ชื่อฟีเจอร์:** Members Management
- **Module:** Members Management### ข้อมูลระบบ
- **OS:**  Windows 11
- **Browser:**  Chrome 
- **Browser Version:** 140.0.7339.128
- **Database:** MySQL 8.0
- **PHP Version:** 8.1
- **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)
### ข้อมูลผู้ใช้
- **User Role:**  Admin , Librarian 

### หน้า Members ไม่มีแก้ไข ลบ ข้อมูล Member

### คำอธิบายรายละเอียด (Description)
ในหน้า Members Management มีเพียงการแสดงรายการสมาชิกและปุ่ม "Add New Member" เท่านั้น ไม่มีปุ่ม "Edit" และ "Delete" สำหรับแก้ไขหรือลบข้อมูลสมาชิก ทำให้ผู้ดูแลระบบไม่สามารถจัดการข้อมูลสมาชิกได้อย่างสมบูรณ์ ซึ่งเป็นฟีเจอร์พื้นฐานที่จำเป็นสำหรับระบบจัดการห้องสมุด

### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)
1. เปิด http://localhost:8080/members.php
2. สังเกตตารางแสดงรายการสมาชิก
3. ตรวจสอบว่ามีปุ่ม "Edit" และ "Delete" หรือไม่
4. พยายามแก้ไขข้อมูลสมาชิก
5. พยายามลบข้อมูลสมาชิก
### เงื่อนไขเบื้องต้น (Pre-conditions)
- ระบบ Library ทำงานปกติ
- ผู้ใช้ Login แล้ว
- มีข้อมูลสมาชิกในระบบ
---
## 🔍 ผลลัพธ์ (Results)
### ผลลัพธ์ที่คาดหวัง (Expected Result)
ความรุนแรงของ Code
Function/Method level error
##💡 การแนะนำการแก้ไข (Suggested Fix)
// ตรวจสอบก่อน INSERT$check_sql = "SELECT member_code FROM members WHERE member_code = '$member_code'";$check_result = mysqli_query($conn, $check_sql);if (mysqli_num_rows($check_result) > 0) {    $_SESSION['error'] = "Member code already exists. Please use a different code.";    header('Location: members.php');    exit();}// หรือใช้ try-catchtry {    mysqli_query($conn, $sql);} catch (mysqli_sql_exception $e) {    if (strpos($e->getMessage(), 'Duplicate') !== false) {        $_SESSION['error'] = "Member code already exists. Please use a different code.";        header('Location: members.php');        exit();    }    throw $e;}
📊 Impact Assessment (ประเมินผลกระทบ)
ผลกระทบต่อระบบ
[x] ระบบใช้ไม่ได้ - เกิด Fatal Error
[x] ฟีเจอร์หลักใช้ไม่ได้ - ไม่สามารถเพิ่มสมาชิกได้
ผลกระทบต่อผู้ใช้
ผู้ใช้ไม่ทราบสาเหตุของ error
ระบบดูไม่เป็นมืออาชีพ

---
## 📋 ข้อมูลพื้นฐาน (Basic Information)
**Bug ID:** Bug-011
**วันที่รายงาน:** 18/12/2025 
**ผู้รายงาน:** ณัฐวุฒิ ชื่นกลิ่น 
**เวอร์ชันระบบ:** 1.0

### ลำดับความสำคัญ (Severity)
- **🟠 High** 

### ลำดับความเร่งด่วน (Priority)
- **P2** - แก้ในสัปดาห์นี้ (สำคัญ)
### ประเภท Bug (Bug Type)
- **Documentation Error** 
- ข้อมูลในเอกสารผิด
- **Other** 
- อื่นๆ

## 🌍 สภาพแวดล้อม (Environment)### ข้อมูลทั้วไป
- **URL ที่เกิดปัญหา:** http://localhost:8080/login.php
- **ชื่อฟีเจอร์:** Login Page
- **Module:** Authentication### ข้อมูลระบบ
- **OS:**  Windows 11
- **Browser:**  Chrome 
- **Browser Version:** 140.0.7339.128
- **Database:** MySQL 8.0
- **PHP Version:** 8.1
- **Docker:** Docker Desktop (ระบุเวอร์ชัน): 4.47.0 (206054)
### ข้อมูลผู้ใช้
- **User Role:**  Guest (ยังไม่ Login)
### ไม่มีปุ่ม Register
### คำอธิบายรายละเอียด (Description)
ในหน้า Login ไม่มีปุ่ม "Register" หรือลิงก์ไปยังหน้าสมัครสมาชิก ตามที่ระบุในเอกสารหรือความคาดหวังของระบบ ควรมีปุ่ม Register เพื่อให้ผู้ใช้ใหม่สามารถสมัครสมาชิกได้ หรือถ้าไม่ต้องการให้มี Register ก็ควรระบุในเอกสารว่าเป็นระบบสำหรับผู้ดูแลระบบเท่านั้น

### ขั้นตอนการทำให้เกิด Bug (Steps to Reproduce)
1. เปิด http://localhost:8080/login.php
2. สังเกตหน้า Login
3. ตรวจสอบว่ามีปุ่ม "Register" หรือลิงก์สมัครสมาชิกหรือไม่
4. เปรียบเทียบกับเอกสารหรือความคาดหวัง
### เงื่อนไขเบื้องต้น (Pre-conditions)
- ระบบ Library ทำงานปกติ
- ยังไม่ Login
---
## 🔍 ผลลัพธ์ (Results)
### ผลลัพธ์ที่คาดหวัง (Expected Result)

### ผลลัพธ์ที่แท้จริง (Actual Result)
ระบบอนุญาตให้กรอกตัวอักษรในช่อง Phone ได้และบันทึกข้อมูลลงฐานข้อมูล

### ความแตกต่าง (What's Different?)
Expected คือควรตรวจสอบและไม่อนุญาตให้กรอกตัวอักษร
ส่วน Actual คืออนุญาตให้กรอกและบันทึกได้

### Error Messages
ไม่มี error message
## 💾 ข้อมูลการทดสอบ (Test Data)
ข้อมูลที่ใช้ในการทดสอบ
ฟิลด์	ค่า
Phone	abc หรือ 123abc
Full Name	สมชาย
## 🔧 ระบุตำแหน่ง Bug (Source Code Location)

ไฟล์ที่เกี่ยวข้อง
- **Filename:** src/members.php
- **Line Number:** Line 144-145
- **Function/Method:** Phone input field

### Code Snippet
<div class="mb-3">    
<label class="form-label">Phone</label>    
<input type="text" class="form-control" name="phone"></div>
### Error Messages
ไม่มี error message แต่ฟีเจอร์ขาดหายไป

## 💾 ข้อมูลการทดสอบ (Test Data)### ข้อมูลที่ใช้ในการทดสอบ
| ฟิลด์        | ค่า                          |
| ------------ | ---------------------------- |
| Page     | login.php    |
---
## 🔧 ระบุตำแหน่ง Bug (Source Code Location)
### ไฟล์ที่เกี่ยวข้อง
- **Filename:** src/login.php
- **Line Number:** Line 53-65 (ฟอร์ม Login)
- **Function/Method:** Login form
### Code Snippet
<form method="POST">    
<div class="mb-3">        
<label for="username" class="form-label">Username</label>        <input type="text" class="form-control" id="username" name="username" required>    </div>        
<div class="mb-3">        
<label for="password" class="form-label">Password</label>        <input type="password" class="form-control" id="password" name="password" required>    </div>        
<button type="submit" class="btn btn-primary w-100">Login</button></form><!-- ไม่มีปุ่ม Register -->
### ความรุนแรงของ Code
- File/Module level error
---
## 💡 การแนะนำการแก้ไข (Suggested Fix)
// เพิ่มปุ่ม Register หรือลิงก์<div class="mt-3 text-center">    <p class="text-muted">Don't have an account?         
<a href="register.php">Register here</a>    </p></div>// หรือเพิ่มปุ่ม<button type="button" class="btn btn-secondary w-100 mt-2" onclick="window.location.href='register.php'">    Register</button>// และสร้างไฟล์ register.php สำหรับสมัครสมาชิก

## 📊 Impact Assessment (ประเมินผลกระทบ)
### ผลกระทบต่อระบบ
- [x] ฟีเจอร์หลักใช้ไม่ได้ 
- ไม่สามารถสมัครสมาชิกได้
- [x] ข้อมูลในเอกสารผิด 
- ไม่สอดคล้องกับเอกสาร
### ผลกระทบต่อผู้ใช้
- ผู้ใช้ใหม่ไม่สามารถสมัครสมาชิกได้- ต้องมี admin สร้าง account ให้เท่านั้น
ความรุนแรงของ Code

Single line error
💡 การแนะนำการแก้ไข (Suggested Fix)
// ใน members.php<input type="tel" class="form-control" name="phone" pattern="[0-9]+" title="Phone number must contain only digits">// หรือใน member_add.php เพิ่ม validationif (!preg_match('/^[0-9]+$/', $phone)) {    $_SESSION['error'] = "Phone number must contain only digits";    header('Location: members.php');    exit();}
## 📊 Impact Assessment (ประเมินผลกระทบ)
### ผลกระทบต่อระบบ
- ข้อมูลผิดพลาด 
- หมายเลขโทรศัพท์ไม่ถูกต้อง
### ผลกระทบต่อผู้ใช้
ผู้ใช้สามารถกรอกข้อมูลที่ไม่ถูกต้องได้
ข้อมูลในระบบไม่น่าเชื่อถือ
