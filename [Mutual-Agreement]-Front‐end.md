# Mutual Agreement of Front-end
ข้อตกลงในการทำงานร่วมกัน

## Overview
- [Mutual Agreement of Front-end](#mutual-agreement-of-front-end)
  - [Project Structure](#project-structure)
  - [Pages](#pages)
  - [Components](#components)
  - [Coding Standard](#coding-standard)
  - [API Standard](#api-standard)

---
## Project Structure
โครงสร้างข้อมูลมีดังนี้
![carbon (1).png](/.attachments/carbon%20(1)-a78e7313-7a4d-4e4b-9937-a5b8ff359e8f.png)

### Pages
Folder Pages ทำหน้าที่เป็น Components หลักในการแสดงผล โดย จะแยกตาม URL
Components ที่อยู่ใน Pages จะเป็น Components ที่ใช้ เฉพาะหน้านั่นๆ

### Components
Folder Components ทำหน้าที่เก็บ Components กลาง ไว้สำหรับ Share Components กัน
เงื่อนไขในการสร้างไฟล์ใน Components
1. จะต้องประกอบไปด้วยไฟล์ component และ readme.md ที่อธิบายวิธีการใช้งาน Component นั้นๆ
2. ต้องเป็น Stateless Components เท่านั้น

### Services
...

---

## Coding Standard

### 1. Folder
1. ชื่อ Folder เป็นแบบ First Upper CamelCase
2. เป็นคำนามเท่านั้น
```
ตัวอย่างเช่น

Header
MainLayout
SignInAccount
```

### 2. Class
....

### 3. Variables
....

---

## API Standard

### 1. Request

**GET Method**
ให้สำหรับเรียกข้อมูลเท่านั้น
```
URL: /path-name/:id
METHOD: GET
header: {
   Authentication: Bearer <token>,
   lang: String ['th', 'en'] [Optional]
},
body: {
   ...
}
```

**POST Method**
ให้สำหรับ Update ข้อมูลใหม่เท่านั้น
```
URL: /path-name
METHOD: POST
header: {
   Authentication: Bearer <token>,
   lang: String ['th', 'en'] [Optional]
},
body: {
   ...
}
```

### 2. Response
**Success**

200: Success
```
status: 200,

data: {
   ...
}
```

**Error**

401: Validation Error
```
status: 401,

data: {
   ...
}
```

404: URL Not found
```
status: 404,

data: {
   ...
}
```