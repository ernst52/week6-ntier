# สถาปัตยกรรมระบบ Task Board - N-Tier Architecture

## 📋 สารบัญ

1. [ภาพรวมสถาปัตยกรรม](#ภาพรวมสถาปัตยกรรม)
2. [N-Tier Architecture Pattern](#n-tier-architecture-pattern)
3. [โครงสร้างชั้นต่างๆ](#โครงสร้างชั้นต่างๆ)
4. [การไหลของข้อมูล](#การไหลของข้อมูล)
5. [เทคโนโลยีที่ใช้](#เทคโนโลยีที่ใช้)
6. [การออกแบบฐานข้อมูล](#การออกแบบฐานข้อมูล)
7. [API Design](#api-design)
8. [ข้อดีของสถาปัตยกรรมนี้](#ข้อดีของสถาปัตยกรรมนี้)

## 🏛️ ภาพรวมสถาปัตยกรรม

โปรเจกต์นี้ใช้แนวคิด **N-Tier Architecture** (สถาปัตยกรรมแบบหลายชั้น) โดยแบ่งระบบออกเป็นชั้นต่างๆ ที่มีหน้าที่เฉพาะเจาะจง เพื่อให้ระบบมีความยืดหยุ่น บำรุงรักษาง่าย และสามารถขยายได้

### สถาปัตยกรรมภาพรวม

```
┌─────────────────────────────────────────────────────┐
│                    Client Browser                    │
│                   (HTML/CSS/JS)                      │
└────────────────────┬────────────────────────────────┘
                     │ HTTP Request
                     ▼
┌─────────────────────────────────────────────────────┐
│                   Nginx (Port 80)                    │
│              Reverse Proxy / Web Server              │
└────────────────────┬────────────────────────────────┘
                     │ Proxy Pass
                     ▼
┌─────────────────────────────────────────────────────┐
│              Node.js/Express (Port 3000)             │
│                                                      │
│  ┌────────────────────────────────────────────┐    │
│  │         Presentation Layer                  │    │
│  │         - Routes (taskRoutes.js)           │    │
│  │         - Controllers (taskController.js)  │    │
│  └──────────────────┬─────────────────────────┘    │
│                     │                               │
│  ┌──────────────────▼─────────────────────────┐    │
│  │         Business Logic Layer                │    │
│  │         - Services (taskService.js)        │    │
│  │         - Validation & Business Rules      │    │
│  └──────────────────┬─────────────────────────┘    │
│                     │                               │
│  ┌──────────────────▼─────────────────────────┐    │
│  │         Data Access Layer                   │    │
│  │         - Repository (taskRepository.js)   │    │
│  │         - SQL Queries                      │    │
│  └──────────────────┬─────────────────────────┘    │
│                     │                               │
└─────────────────────┼───────────────────────────────┘
                      │ SQL
                      ▼
┌─────────────────────────────────────────────────────┐
│              PostgreSQL Database                     │
│                  (Port 5432)                         │
│         - tasks table                                │
└─────────────────────────────────────────────────────┘
```

## 🎯 N-Tier Architecture Pattern

### 1. **Presentation Layer (ชั้นนำเสนอ)**

**ไฟล์ที่เกี่ยวข้อง:**
- `src/routes/taskRoutes.js` - กำหนด API endpoints
- `src/controllers/taskController.js` - จัดการ HTTP request/response
- `public/` - ไฟล์ frontend (HTML, CSS, JavaScript)

**หน้าที่:**
- รับ HTTP requests จากผู้ใช้
- ตรวจสอบความถูกต้องของ input เบื้องต้น
- แปลง request เป็นรูปแบบที่ Business Layer เข้าใจ
- ส่ง response กลับไปยัง client
- ไม่มีการเขียน business logic หรือเข้าถึงฐานข้อมูลโดยตรง

**ตัวอย่างโค้ด:**
```javascript
// taskController.js
async getAllTasks(req, res, next) {
  try {
    const tasks = await taskService.getAllTasks();
    res.json(tasks);
  } catch (error) {
    next(error);
  }
}
```

### 2. **Business Logic Layer (ชั้นตัดสินใจทางธุรกิจ)**

**ไฟล์ที่เกี่ยวข้อง:**
- `src/services/taskService.js` - Business logic
- `src/middleware/validator.js` - การตรวจสอบข้อมูล

**หน้าที่:**
- ประมวลผลตรรกะทางธุรกิจ
- ตรวจสอบกฎเกณฑ์ทางธุรกิจ (Business Rules)
- ประสานงานระหว่าง Controllers และ Repositories
- จัดการ transactions ที่ซับซ้อน
- ไม่สนใจว่าข้อมูลมาจากไหนหรือจะส่งไปทางไหน

**ตัวอย่างโค้ด:**
```javascript
// taskService.js
async createTask(taskData) {
  // Business validation
  if (!taskData.title || taskData.title.trim().length === 0) {
    throw new Error('Title is required');
  }
  
  // Business logic
  const task = {
    title: taskData.title.trim(),
    description: taskData.description || '',
    status: 'pending',
    created_at: new Date()
  };
  
  return await taskRepository.create(task);
}
```

### 3. **Data Access Layer (ชั้นเข้าถึงข้อมูล)**

**ไฟล์ที่เกี่ยวข้อง:**
- `src/repositories/taskRepository.js` - Database operations
- `src/models/Task.js` - Data models
- `src/config/database.js` - Database connection

**หน้าที่:**
- จัดการการเชื่อมต่อฐานข้อมูล
- ดำเนินการ CRUD operations
- แปลงข้อมูลระหว่าง database และ application
- ซ่อน SQL queries ไม่ให้ชั้นบนเห็น
- จัดการ connection pooling

**ตัวอย่างโค้ด:**
```javascript
// taskRepository.js
async findAll() {
  const result = await pool.query(
    'SELECT * FROM tasks ORDER BY created_at DESC'
  );
  return result.rows;
}

async create(task) {
  const result = await pool.query(
    'INSERT INTO tasks (title, description, status) VALUES ($1, $2, $3) RETURNING *',
    [task.title, task.description, task.status]
  );
  return result.rows[0];
}
```

### 4. **Database Layer (ชั้นฐานข้อมูล)**

**ไฟล์ที่เกี่ยวข้อง:**
- `database/init.sql` - Database schema
- PostgreSQL Database

**หน้าที่:**
- เก็บข้อมูลถาวร (Persistent Storage)
- จัดการความสัมพันธ์ของข้อมูล
- รับประกัน Data Integrity
- Indexing สำหรับการค้นหาที่รวดเร็ว

## 🔄 การไหลของข้อมูล

### Request Flow (การรับคำขอ)

```
1. Client → Nginx
   - ผู้ใช้เข้าถึง http://vm-ip/
   - Nginx รับ request

2. Nginx → Express Server
   - Nginx forward request ไปยัง localhost:3000
   - Express middleware ประมวลผล request

3. Routes → Controller
   - Route ระบุ controller function ที่เหมาะสม
   - Controller รับ req, res objects

4. Controller → Service
   - Controller เรียก service method
   - ส่ง parameters ที่จำเป็น

5. Service → Repository
   - Service ประมวลผล business logic
   - เรียก repository สำหรับข้อมูล

6. Repository → Database
   - Repository execute SQL query
   - Database ส่งผลลัพธ์กลับ

7. Database → Repository → Service → Controller → Client
   - ข้อมูลไหลกลับผ่านแต่ละชั้น
   - แต่ละชั้นแปลงข้อมูลตามที่เหมาะสม
   - Client ได้รับ JSON response
```

### ตัวอย่างการไหลของข้อมูลสำหรับ "สร้าง Task ใหม่"

```javascript
// 1. Client ส่ง POST request
fetch('/api/tasks', {
  method: 'POST',
  body: JSON.stringify({
    title: 'เรียน Node.js',
    description: 'ศึกษา N-Tier Architecture'
  })
})

// 2. Route รับ request
router.post('/', taskController.createTask);

// 3. Controller ประมวลผล
async createTask(req, res, next) {
  const task = await taskService.createTask(req.body);
  res.status(201).json(task);
}

// 4. Service ตรวจสอบ business logic
async createTask(taskData) {
  // Validate & process
  return await taskRepository.create(processedData);
}

// 5. Repository บันทึกลงฐานข้อมูล
async create(task) {
  const result = await pool.query('INSERT INTO tasks...');
  return result.rows[0];
}

// 6. Response กลับไปยัง Client
// { id: 1, title: 'เรียน Node.js', status: 'pending', ... }
```

## 🛠️ เทคโนโลยีที่ใช้

### Frontend
- **HTML5** - โครงสร้างหน้าเว็บ
- **CSS3** - การออกแบบและ styling
- **Vanilla JavaScript** - การโต้ตอบกับผู้ใช้และ AJAX

### Backend
- **Node.js** - JavaScript runtime environment
- **Express.js** - Web application framework
- **pg (node-postgres)** - PostgreSQL client

### Database
- **PostgreSQL** - Relational database management system

### Infrastructure
- **Nginx** - Reverse proxy และ web server
- **PM2** (optional) - Process manager สำหรับ production
- **Linux VM** - Server environment

### Development Tools
- **dotenv** - Environment variable management
- **nodemon** (dev) - Auto-restart server

## 💾 การออกแบบฐานข้อมูล

### ER Diagram

```
┌─────────────────────────────────┐
│            tasks                 │
├─────────────────────────────────┤
│ id (PK)          SERIAL          │
│ title            VARCHAR(255)    │
│ description      TEXT            │
│ status           VARCHAR(50)     │
│ created_at       TIMESTAMP       │
│ updated_at       TIMESTAMP       │
└─────────────────────────────────┘
```

### Schema Definition

```sql
CREATE TABLE tasks (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    status VARCHAR(50) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_tasks_created_at ON tasks(created_at DESC);
```

### ข้อจำกัดและกฎเกณฑ์

- `id`: Primary key, auto-increment
- `title`: ห้ามเป็น NULL, ความยาวสูงสุด 255 ตัวอักษร
- `status`: มีค่าเป็น 'pending' หรือ 'completed' เท่านั้น
- `created_at`, `updated_at`: ตั้งค่าอัตโนมัติเมื่อสร้าง/แก้ไข

## 🔌 API Design

### RESTful API Endpoints

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| GET | `/api/tasks` | ดึงข้อมูล tasks ทั้งหมด | - | Array of tasks |
| GET | `/api/tasks/:id` | ดึงข้อมูล task ตาม ID | - | Task object |
| POST | `/api/tasks` | สร้าง task ใหม่ | `{title, description}` | Created task |
| PUT | `/api/tasks/:id` | อัปเดต task | `{title?, description?, status?}` | Updated task |
| DELETE | `/api/tasks/:id` | ลบ task | - | `{message}` |

### Request/Response Examples

**สร้าง Task:**
```http
POST /api/tasks
Content-Type: application/json

{
  "title": "ทำการบ้าน",
  "description": "ทำ Assignment Week 6"
}

Response: 201 Created
{
  "id": 1,
  "title": "ทำการบ้าน",
  "description": "ทำ Assignment Week 6",
  "status": "pending",
  "created_at": "2024-01-19T10:30:00Z",
  "updated_at": "2024-01-19T10:30:00Z"
}
```

**อัปเดต Status:**
```http
PUT /api/tasks/1
Content-Type: application/json

{
  "status": "completed"
}

Response: 200 OK
{
  "id": 1,
  "title": "ทำการบ้าน",
  "status": "completed",
  ...
}
```

### Error Handling

รูปแบบ error response:
```json
{
  "error": {
    "message": "Task not found",
    "status": 404,
    "timestamp": "2024-01-19T10:30:00Z"
  }
}
```

HTTP Status Codes ที่ใช้:
- `200 OK` - สำเร็จ
- `201 Created` - สร้างสำเร็จ
- `400 Bad Request` - ข้อมูลไม่ถูกต้อง
- `404 Not Found` - ไม่พบข้อมูล
- `500 Internal Server Error` - เกิดข้อผิดพลาดในระบบ

## ✅ ข้อดีของสถาปัตยกรรมนี้

### 1. **Separation of Concerns (แยกหน้าที่ความรับผิดชอบ)**
- แต่ละชั้นมีหน้าที่เฉพาะเจาะจง
- ง่ายต่อการทำความเข้าใจและบำรุงรักษา
- ลดการพึ่งพาระหว่างส่วนต่างๆ

### 2. **Maintainability (บำรุงรักษาง่าย)**
- แก้ไขโค้ดในชั้นใดชั้นหนึ่งโดยไม่กระทบชั้นอื่น
- ค้นหาและแก้ไข bugs ได้รวดเร็ว
- โค้ดมีโครงสร้างชัดเจน

### 3. **Scalability (ขยายตัวได้)**
- สามารถ scale แต่ละชั้นแยกกันได้
- เพิ่ม database server โดยไม่ต้องแก้ business logic
- Deploy frontend และ backend แยกกันได้

### 4. **Testability (ทดสอบง่าย)**
- ทดสอบแต่ละชั้นแยกกันได้ (Unit Testing)
- Mock dependencies ได้ง่าย
- เขียน integration tests ได้ชัดเจน

### 5. **Reusability (นำกลับมาใช้ได้)**
- Service layer สามารถใช้ซ้ำใน controllers หลายตัว
- Repository สามารถใช้ใน services หลายตัว
- Components สามารถนำไปใช้ใน projects อื่นได้

### 6. **Security (ความปลอดภัย)**
- แยก validation ในหลายชั้น
- Database ไม่เปิดให้เข้าถึงโดยตรงจาก client
- Nginx ทำหน้าที่เป็น reverse proxy ป้องกันโจมตี

### 7. **Flexibility (ความยืดหยุ่น)**
- เปลี่ยน database จาก PostgreSQL เป็นตัวอื่นได้โดยแก้เฉพาะ Repository
- เปลี่ยน frontend framework ได้โดยไม่แก้ backend
- เพิ่มฟีเจอร์ใหม่ได้ง่าย

## 🔐 Security Considerations

### 1. **Input Validation**
- Validate ทุก input ใน middleware
- Sanitize ข้อมูลก่อนเข้า database
- ป้องกัน SQL Injection ด้วย parameterized queries

### 2. **Database Security**
- ใช้ connection pooling
- จำกัด privileges ของ database user
- เก็บ credentials ใน environment variables

### 3. **Network Security**
- Nginx ทำหน้าที่ reverse proxy
- ซ่อน internal ports
- สามารถเพิ่ม SSL/TLS ได้

### 4. **Error Handling**
- ไม่แสดง stack trace ให้ client
- Log errors สำหรับการ debug
- ส่ง generic error messages

## 📈 Performance Optimization

### 1. **Database**
- Indexing สำหรับ columns ที่ query บ่อย
- Connection pooling
- Prepared statements

### 2. **Application**
- Async/await สำหรับ non-blocking operations
- Caching (สามารถเพิ่ม Redis)
- Compression middleware

### 3. **Frontend**
- Minify CSS/JS
- Lazy loading
- Debounce user inputs

## 🚀 Future Enhancements

1. **Authentication & Authorization**
   - User login/register
   - JWT tokens
   - Role-based access control

2. **Advanced Features**
   - Task categories/tags
   - Due dates และ reminders
   - File attachments
   - Comments และ collaboration

3. **Performance**
   - Redis caching
   - Rate limiting
   - CDN สำหรับ static files

4. **Monitoring**
   - Application logging (Winston)
   - Performance monitoring
   - Error tracking (Sentry)

5. **Deployment**
   - Docker containerization
   - CI/CD pipeline
   - Auto-scaling

## 📚 สรุป

สถาปัตยกรรม N-Tier ที่ใช้ในโปรเจกต์นี้ช่วยให้:
- โค้ดมีโครงสร้างชัดเจนและเป็นระเบียบ
- พัฒนาและบำรุงรักษาได้ง่าย
- ขยายระบบได้ในอนาคต
- ทำงานร่วมกันเป็นทีมได้ดี
- ปฏิบัติตาม best practices ของวงการ

สถาปัตยกรรมนี้เป็นรากฐานสำคัญสำหรับการพัฒนา web applications ที่มีคุณภาพและสามารถขยายตัวได้ในระยะยาว