# Student API

REST API สำหรับจัดการข้อมูลนักศึกษาและรายวิชา พัฒนาด้วย Node.js + Express

## 📁 โครงสร้างโปรเจกต์

```
student-api/
├── routes/
│   ├── students.js    # Router สำหรับจัดการข้อมูลนักศึกษา
│   └── courses.js     # Router สำหรับจัดการข้อมูลรายวิชา
├── index.js           # จุดเริ่มต้นของเซิร์ฟเวอร์
├── package.json
├── .gitignore
└── README.md
```

## 🚀 การติดตั้งและรันโปรเจกต์

```bash
# ติดตั้ง dependencies
npm install

# รันเซิร์ฟเวอร์ (production)
npm start

# รันเซิร์ฟเวอร์ (development - auto reload)
npm run dev
```

เซิร์ฟเวอร์จะเริ่มทำงานที่ `http://localhost:3000`

## 📌 API Endpoints

### หน้าหลัก

| Method | Endpoint | รายละเอียด |
|--------|----------|-----------|
| GET | `/` | ตรวจสอบสถานะ API |

### Students (นักศึกษา)

| Method | Endpoint | รายละเอียด |
|--------|----------|-----------|
| GET | `/api/v1/students` | ดึงรายการนักศึกษาทั้งหมด |
| GET | `/api/v1/students?major=xxx` | กรองนักศึกษาตามสาขาวิชา |
| GET | `/api/v1/students/:id` | ดึงข้อมูลนักศึกษารายบุคคล |
| POST | `/api/v1/students` | เพิ่มนักศึกษาใหม่ |
| PUT | `/api/v1/students/:id` | แก้ไขข้อมูลนักศึกษา |
| DELETE | `/api/v1/students/:id` | ลบข้อมูลนักศึกษา |

### Courses (รายวิชา)

| Method | Endpoint | รายละเอียด |
|--------|----------|-----------|
| GET | `/api/v1/courses` | ดึงรายการรายวิชาทั้งหมด |
| GET | `/api/v1/courses/:id` | ดึงข้อมูลรายวิชารายตัว |
| POST | `/api/v1/courses` | เพิ่มรายวิชาใหม่ |
| PUT | `/api/v1/courses/:id` | แก้ไขข้อมูลรายวิชา |
| DELETE | `/api/v1/courses/:id` | ลบข้อมูลรายวิชา |

## 📝 ตัวอย่างการใช้งาน

### ดึงรายการนักศึกษาทั้งหมด

```
GET /api/v1/students
```

Response (`200 OK`):

```json
{
  "message": "สำเร็จ",
  "data": [
    { "id": 1, "name": "สมชาย ใจดี", "major": "วิทยาการคอมพิวเตอร์" },
    { "id": 2, "name": "สมหญิง รักเรียน", "major": "เทคโนโลยีสารสนเทศ" }
  ]
}
```

### กรองนักศึกษาตามสาขาวิชา

```
GET /api/v1/students?major=วิทยาการคอมพิวเตอร์
```

Response (`200 OK`):

```json
{
  "message": "สำเร็จ",
  "data": [
    { "id": 1, "name": "สมชาย ใจดี", "major": "วิทยาการคอมพิวเตอร์" }
  ]
}
```

### เพิ่มนักศึกษาใหม่

```
POST /api/v1/students
Content-Type: application/json

{
  "name": "สมศักดิ์ เรียนดี",
  "major": "วิศวกรรมซอฟต์แวร์"
}
```

Response (`201 Created`):

```json
{
  "message": "เพิ่มข้อมูลสำเร็จ",
  "data": { "id": 3, "name": "สมศักดิ์ เรียนดี", "major": "วิศวกรรมซอฟต์แวร์" }
}
```

### เพิ่มรายวิชาใหม่

```
POST /api/v1/courses
Content-Type: application/json

{
  "courseCode": "SE301",
  "courseName": "วิศวกรรมซอฟต์แวร์"
}
```

Response (`201 Created`):

```json
{
  "message": "เพิ่มข้อมูลสำเร็จ",
  "data": { "id": 3, "courseCode": "SE301", "courseName": "วิศวกรรมซอฟต์แวร์" }
}
```

## ⚠️ การตรวจสอบข้อมูล (Validation)

### Students

| กรณี | Status Code | ข้อความ |
|------|-------------|---------|
| ไม่ระบุ `name` หรือ `major` | `400` | กรุณาระบุ name และ major ให้ครบถ้วน |
| `name` สั้นกว่า 2 ตัวอักษร | `400` | name ต้องเป็นข้อความที่มีความยาวอย่างน้อย 2 ตัวอักษร |
| `name` ซ้ำกับที่มีอยู่แล้ว | `409` | มีนักศึกษาชื่อนี้อยู่ในระบบแล้ว |
| ไม่พบข้อมูลตาม `id` | `404` | ไม่พบข้อมูลนักศึกษา |

### Courses

| กรณี | Status Code | ข้อความ |
|------|-------------|---------|
| ไม่ระบุ `courseCode` หรือ `courseName` | `400` | กรุณาระบุ courseCode และ courseName ให้ครบถ้วน |
| ไม่พบข้อมูลตาม `id` | `404` | ไม่พบข้อมูลรายวิชา |

## 🛠️ เทคโนโลยีที่ใช้

- **Runtime**: Node.js
- **Framework**: Express.js
- **Dev Tool**: Nodemon (auto reload)
