# 📊 ANALYSIS.md - Week 6 N-Tier Architecture Analysis
## การวิเคราะห์และเปรียบเทียบ 4 Architectures (Week 3-6)

**ชื่อ-นามสกุล:** ปรานต์ มีเดช 
**รหัสนักศึกษา:** 67543210003-9
**วันที่ส่ง:** 1/19/2026
---

## คำถาม 1: เปรียบเทียบ 4 Architectures (15 คะแนน)

### ตารางเปรียบเทียบ

| ด้าน | Week 3 (Monolithic) | Week 4 (Layered) | Week 5 (Client-Server) | Week 6 (N-Tier) |
|------|---------------------|------------------|------------------------|-----------------|
| **Database** | SQLite | SQLite | SQLite | PostgreSQL |
| **Web Server** | ไม่มี (Node.js built-in) | ไม่มี (Node.js built-in) | ไม่มี (Node.js เป็น server) | Nginx (Reverse Proxy) |
| **Protocol** | HTTP | HTTP | HTTP | HTTPS (SSL/TLS) |
| **Separation Type** | ไม่แยก (All-in-one) | Logical Separation | Physical Separation | Physical + Network Separation |
| **Number of Processes** | 1 process | 1 process | 2+ processes | 3+ processes (Nginx, Node.js, PostgreSQL) |
| **Network Required** | ไม่ต้องการ | ไม่ต้องการ | ต้องการ (localhost) | ต้องการ (network/internet) |
| **Scalability** | ต่ำมาก (ขยายยาก) | ต่ำ (ขยายทั้งก้อน) | ปานกลาง (แยก tier ได้) | สูง (แยกแต่ละ tier ขยายได้อิสระ) |
| **Security Level** | ต่ำ (ไม่มี encryption) | ต่ำ (ไม่มี encryption) | ปานกลาง (แยก process) | สูง (HTTPS, Firewall, DB isolation) |
| **Complexity** | ต่ำมาก | ปานกลาง | ปานกลาง-สูง | สูงมาก |
| **Deploy Difficulty** | ง่ายมาก | ง่าย | ปานกลาง | ยากมาก (หลาย services) |
| **Development Speed** | เร็วมาก | เร็ว | ปานกลาง | ช้า (setup ซับซ้อน) |
| **Production Ready** | ไม่เหมาะ | พอใช้ได้ (small apps) | พอใช้ได้ (medium apps) | เหมาะมาก (enterprise) |

### อธิบายเพิ่มเติม:

**Week 3 (Monolithic):**
```
- ข้อดีหลัก: 
  • พัฒนาเร็วที่สุด ไม่ต้องคิดเรื่อง architecture ซับซ้อน
  • Deploy ง่าย แค่ run file เดียว
  • เหมาะสำหรับ prototype และ POC
  • ไม่ต้องการความรู้ระดับสูง
  
- ข้อเสียหลัก: 
  • ไม่มี separation of concerns ทำให้โค้ดยุ่ง
  • ขยายระบบยาก ต้องขยายทั้งก้อน
  • Test ยาก เพราะทุกอย่างผูกติดกัน
  • ไม่เหมาะกับ production
  
- เหมาะกับ: 
  • โปรเจกต์ทดลอง, Hackathon
  • การเรียนรู้พื้นฐาน
  • ทีมเล็ก 1-2 คน timeline สั้น
```

**Week 4 (Layered):**
```
- ข้อดีหลัก: 
  • แยก concern ชัดเจนขึ้น (UI, Business, Data)
  • โค้ดเป็นระเบียบ maintain ง่ายขึ้น
  • Test ได้ง่ายกว่า (แยก layer)
  • ยังคง deploy ง่าย (1 process)
  
- ข้อเสียหลัก: 
  • ยังไม่สามารถขยาย scale ได้ดี
  • แยกแค่ logical ไม่ใช่ physical
  • Performance อาจช้าลงเล็กน้อย (layer overhead)
  • ยังใช้ SQLite (ไม่เหมาะ production)
  
- เหมาะกับ: 
  • โปรเจกต์ขนาดเล็ก-กลาง
  • ทีม 2-4 คนที่ต้องการโค้ดเป็นระเบียบ
  • Internal tools ที่ user ไม่เยอะ
```

**Week 5 (Client-Server):**
```
- ข้อดีหลัก: 
  • แยก Frontend-Backend ได้แล้ว
  • หลาย client เชื่อมต่อ server เดียวได้
  • เริ่มมี API ที่ชัดเจน (REST)
  • สามารถพัฒนา Frontend-Backend แยกกันได้
  
- ข้อเสียหลัก: 
  • ยังใช้ SQLite (bottleneck)
  • ไม่มี encryption (HTTP)
  • Scale ได้จำกัด
  • ยังไม่มี load balancing
  
- เหมาะกับ: 
  • Web applications ทั่วไป
  • Mobile app backend (API server)
  • โปรเจกต์ที่มี multiple clients
  • ทีม 3-6 คน แยก Frontend/Backend
```

**Week 6 (N-Tier):**
```
- ข้อดีหลัก: 
  • Production-ready (HTTPS, PostgreSQL, Nginx)
  • Scale ได้ดี แยกแต่ละ tier ขึ้น server ต่างกันได้
  • Security สูง (SSL, Firewall, DB isolation)
  • รองรับ user จำนวนมาก
  • มี caching, load balancing ได้
  
- ข้อเสียหลัก: 
  • ซับซ้อนมาก setup ยาก
  • ต้นทุนสูง (server หลายเครื่อง)
  • ต้องการทีมที่มีความรู้ระดับสูง
  • Development ช้ากว่า
  
- เหมาะกับ: 
  • Enterprise applications
  • E-commerce, Banking, FinTech
  • ระบบที่ต้อง scale และ secure
  • ทีมใหญ่ 10+ คน มี DevOps
```

---

## คำถาม 2: Quality Attributes Radar Chart (10 คะแนน)

### ตารางคะแนน (1-5 คะแนน)

| Quality Attribute | Week 3 | Week 4 | Week 5 | Week 6 | หมายเหตุ |
|-------------------|--------|--------|--------|--------|----------|
| **Performance** | 4 | 4 | 3 | 4 | N-Tier มี overhead แต่ optimize ได้ |
| **Scalability** | 1 | 1 | 2 | 5 | N-Tier ขยายได้ดีที่สุด |
| **Security** | 1 | 1 | 2 | 5 | N-Tier มี HTTPS + DB isolation |
| **Maintainability** | 1 | 3 | 3 | 4 | Layered เริ่มดี N-Tier ดีสุด |
| **Testability** | 1 | 3 | 4 | 4 | แยก tier ยิ่งมาก test ยิ่งง่าย |
| **Deployability** | 5 | 5 | 3 | 2 | Monolithic deploy ง่ายสุด |
| **Availability** | 2 | 2 | 3 | 5 | N-Tier มี redundancy ได้ |
| **Modifiability** | 1 | 3 | 3 | 4 | แยก concern ดี แก้ไขง่าย |
| **รวม** | 16/40 | 22/40 | 23/40 | 33/40 | N-Tier ชนะรวม |

### คำอธิบายการให้คะแนน:

**Performance (ความเร็ว):**
```
- Week 3: 4 คะแนน เพราะ ไม่มี overhead จาก network/layer รันเร็วสุด แต่ไม่ได้ 5 เพราะโค้ดยุ่งอาจช้า
- Week 4: 4 คะแนน เพราะ มี layer overhead เล็กน้อย แต่ยังเร็วดีเพราะอยู่ process เดียว
- Week 5: 3 คะแนน เพราะ มี network latency ระหว่าง client-server แต่ยัง HTTP ไม่มี SSL overhead
- Week 6: 4 คะแนน เพราะ มี SSL overhead + reverse proxy แต่ optimize ด้วย caching/CDN ได้ ใช้ PostgreSQL ที่เร็วกว่า SQLite ในปริมาณมาก
```

**Scalability (รองรับการขยาย):**
```
- Week 3: 1 คะแนน เพราะ ขยายไม่ได้เลย ต้องขยายทั้งก้อน ไม่มี horizontal scaling
- Week 4: 1 คะแนน เพราะ แยกแค่ logical ยังขยายไม่ได้จริง ยังใช้ SQLite (file-based)
- Week 5: 2 คะแนน เพราะ แยก client-server แล้ว แต่ SQLite ยัง bottleneck ขยาย server ได้บ้าง
- Week 6: 5 คะแนน เพราะ แยกทุก tier ขึ้น server ต่างกันได้ มี load balancer ขยาย horizontal ได้เต็มที่ PostgreSQL รองรับ concurrent connections
```

**Security (ความปลอดภัย):**
```
- Week 3: 1 คะแนน เพราะ ไม่มี encryption ไม่มี authentication layer ทุกอย่างเปิดเผย
- Week 4: 1 คะแนน เพราะ ยังไม่มี security layer ไม่มี encryption แค่แยก code เป็นระเบียบ
- Week 5: 2 คะแนน เพราะ แยก client-server แต่ยัง HTTP (ไม่ encrypted) ไม่มี firewall
- Week 6: 5 คะแนน เพราะ HTTPS/SSL + Nginx reverse proxy ซ่อน backend + Database isolation + Firewall ได้ + Certificate management
```

**Maintainability (ความสะดวกในการดูแล):**
```
- Week 3: 1 คะแนน เพราะ โค้ดยุ่ง ทุกอย่างรวมกัน แก้ไขส่วนหนึ่งกระทบทุกส่วน
- Week 4: 3 คะแนน เพราะ แยก layer ชัดเจน แก้ไขง่ายขึ้น แต่ยังอยู่ codebase เดียว
- Week 5: 3 คะแนน เพราะ แยก Frontend-Backend แก้ไขอิสระได้ แต่ยัง couple กันบ้าง
- Week 6: 4 คะแนน เพราะ แยกทุก tier ชัดเจน แก้ไขได้อิสระ มี versioning ดี แต่ซับซ้อนกว่า
```

**Testability (ความสะดวกในการทดสอบ):**
```
- Week 3: 1 คะแนน เพราะ ทุกอย่างผูกติดกัน test ยาก ต้อง mock หลายอย่าง
- Week 4: 3 คะแนน เพราะ แยก layer ได้ test แต่ละ layer ง่ายขึ้น unit test ทำได้
- Week 5: 4 คะแนน เพราะ แยก Frontend-Backend test API ได้ชัดเจน integration test ง่าย
- Week 6: 4 คะแนน เพราะ แยกทุก tier test อิสระได้ มี test environment ต่างหาก แต่ integration test ซับซ้อน
```

**Deployability (ความสะดวกในการ Deploy):**
```
- Week 3: 5 คะแนน เพราะ deploy ง่ายสุด แค่ run file เดียว ไม่ต้อง setup อะไร
- Week 4: 5 คะแนน เพราะ ยัง deploy ง่ายมาก run file เดียว มี structure ดีกว่า Week 3
- Week 5: 3 คะแนน เพราะ ต้อง deploy 2 ส่วน (client + server) setup ซับซ้อนขึ้น
- Week 6: 2 คะแนน เพราะ ต้อง setup Nginx, PostgreSQL, SSL, PM2 หลาย services ซับซ้อนมาก ต้องมี DevOps knowledge
```

**Availability (ความพร้อมใช้งาน):**
```
- Week 3: 2 คะแนน เพราะ process ตาย ระบบล่ม ไม่มี redundancy ไม่มี monitoring
- Week 4: 2 คะแนน เพราะ ยังเป็น single point of failure ไม่มี redundancy
- Week 5: 3 คะแนน เพราะ แยก server ได้ มี restart mechanism แต่ยัง SQLite (file lock)
- Week 6: 5 คะแนน เพราะ มี load balancer, database replication, health check, auto-restart (PM2), backup strategies
```

**Modifiability (ความง่ายในการแก้ไข):**
```
- Week 3: 1 คะแนน เพราะ แก้อะไร กระทบทุกอย่าง ไม่มี separation
- Week 4: 3 คะแนน เพราะ แยก layer แก้แต่ละ layer ได้ แต่ต้องระวัง dependency
- Week 5: 3 คะแนน เพราะ แก้ Frontend/Backend แยกได้ แต่ API contract ต้องตรงกัน
- Week 6: 4 คะแนน เพราะ แก้แต่ละ tier อิสระมาก มี API versioning switch database/web server ได้ง่าย
```

---

## คำถาม 3: สถานการณ์การใช้งาน (10 คะแนน)

### สถานการณ์ A: Startup MVP

**Context:**
- งบประมาณ: 50,000 บาท
- ทีม: 2 คน (Junior developers)
- Timeline: 1 เดือน
- Users: 100 คน
- ความต้องการพิเศษ: ต้องการ feedback จากลูกค้าเร็ว

**Architecture ที่เลือก:** [X] Week 3 / [ ] Week 4 / [ ] Week 5 / [ ] Week 6

**เหตุผล:**
```
เลือก Week 3 (Monolithic) เพราะ:

1. Timeline สั้นมาก (1 เดือน): ต้องการความเร็วในการพัฒนาสูงสุด Monolithic setup ง่าย
   พัฒนาเร็ว ไม่ต้องเสียเวลา setup infrastructure ซับซ้อน

2. ทีม Junior 2 คน: ไม่ควรให้ซับซ้อนเกินไป Monolithic เรียนรู้ง่าย focus ที่ business logic
   ไม่ต้องกังวลเรื่อง networking, security, deployment ซับซ้อน

3. งบจำกัด (50,000): ไม่ต้อง infrastructure ซับซ้อน ไม่ต้องจ้าง DevOps deploy ฟรี (Heroku, Vercel)
   ประหยัดต้นทุน

4. Users น้อย (100 คน): SQLite รองรับได้ ไม่จำเป็นต้อง PostgreSQL scalability ไม่สำคัญในขั้นนี้

5. MVP วัตถุประสงค์: validate idea รวดเร็ว ได้ feedback เร็ว iterate เร็ว
   ถ้า idea ไม่ได้ก็ไม่เสียเวลา setup มาก

หมายเหตุ: ถ้าโต ค่อย migrate เป็น Week 4/5/6 ทีหลัง (evolutionary architecture)
```

---

### สถานการณ์ B: E-commerce Platform

**Context:**
- งบประมาณ: 2,000,000 บาท
- ทีม: 10 คน (Mixed experience)
- Timeline: 6 เดือน
- Users: 100,000 คน
- ความต้องการพิเศษ: รองรับ Flash Sale, Payment Gateway

**Architecture ที่เลือก:** [ ] Week 3 / [ ] Week 4 / [ ] Week 5 / [X] Week 6

**เหตุผล:**
```
เลือก Week 6 (N-Tier) เพราะ:

1. Users จำนวนมาก (100,000): ต้องการ scalability สูง N-Tier scale ได้ดี แยก Database tier
   รองรับ concurrent users มาก PostgreSQL handle ได้ดีกว่า SQLite หลายเท่า

2. Flash Sale requirement: traffic surge มาก load balancer + horizontal scaling จำเป็น
   caching (Nginx/Redis) ช่วยลด database load database connection pooling สำคัญมาก

3. Payment Gateway: Security สำคัญมาก! HTTPS/SSL จำเป็น PCI-DSS compliance ต้องการ
   ข้อมูลการเงินต้อง encrypted แยก database tier ปลอดภัยกว่า

4. งบเพียงพอ (2M): มี budget สำหรับ infrastructure มี budget จ้าง DevOps setup production
   มี budget สำหรับ monitoring/logging tools

5. ทีมใหญ่ (10 คน): แบ่งงานได้ชัดเจน Frontend team, Backend team, DevOps team, QA team
   N-Tier รองรับการทำงานแบบ parallel ได้ดี

6. Timeline พอสมควร (6 เดือน): มีเวลา setup ให้ถูกต้อง ไม่รีบเกินไป มีเวลา testing ให้ดี

7. Production-ready จากวันแรก: ไม่ต้อง migrate ทีหลัง น่าเชื่อถือ stable รองรับการเติบโต
```

---

### สถานการณ์ C: Internal Company Tool

**Context:**
- งบประมาณ: 200,000 บาท
- ทีม: 3 คน (Mid-level)
- Timeline: 2 เดือน
- Users: 50 คน (พนักงานบริษัท)
- ความต้องการพิเศษ: ใช้งานภายในองค์กร, VPN

**Architecture ที่เลือก:** [ ] Week 3 / [X] Week 4 / [ ] Week 5 / [ ] Week 6

**เหตุผล:**
```
เลือก Week 4 (Layered) เพราะ:

1. Internal tool: ไม่ต้องการ internet-facing ไม่จำเป็นต้อง HTTPS (VPN ป้องกันอยู่แล้ว)
   security requirement ต่ำกว่า public apps users น้อยและ trusted (พนักงาน)

2. Timeline กำลังดี (2 เดือน): มีเวลาทำให้ดีกว่า Monolithic แต่ไม่พอสำหรับ N-Tier complexity
   Layered balance ระหว่างความเร็วและคุณภาพ

3. ทีม Mid-level 3 คน: มีความรู้พอทำ Layered ได้ดี แบ่งงานได้ชัดเจน (UI, Business, Data)
   ไม่ซับซ้อนเกินไป maintain ได้เอง

4. งบพอดี (200K): ไม่ต้อง infrastructure ซับซ้อน host on-premise ได้ (company server)
   ไม่ต้องจ้าง DevOps ประหยัดต้นทุน

5. Users น้อย (50 คน): SQLite รองรับได้สบาย ไม่ต้อง PostgreSQL setup
   performance ไม่เป็นปัญหา

6. Code quality สำคัญ: เป็นระเบียบ maintain ง่าย ต่อยอดได้ในอนาคต
   documentation ชัดเจนกว่า Monolithic

7. Testing: แยก layer ทำให้ test ง่าย QA ทำงานสะดวก bug น้อยลง

หมายเหตุ: Week 3 เร็วแต่ไม่เป็นระเบียบ Week 5/6 over-engineering สำหรับ internal tool
```

---

### สถานการณ์ D: Banking Application

**Context:**
- งบประมาณ: 10,000,000 บาท
- ทีม: 20 คน (Senior + Mid)
- Timeline: 12 เดือน
- Users: 1,000,000 คน
- ความต้องการพิเศษ: Security Critical, Compliance, Audit logs

**Architecture ที่เลือก:** [ ] Week 3 / [ ] Week 4 / [ ] Week 5 / [X] Week 6

**เหตุผล:**
```
เลือก Week 6 (N-Tier) และต้องขยายเพิ่มเป็น N-Tier + Microservices เพราะ:

1. Security Critical: HTTPS/SSL บังคับ Database encryption at rest + in transit
   Multiple firewall layers Network segmentation (DMZ) WAF (Web Application Firewall)
   DDoS protection MFA (Multi-Factor Authentication)

2. Compliance requirements: Audit logs ทุก transaction Database backup + disaster recovery
   PDPA compliance (ข้อมูลส่วนบุคคล) BOT regulations (ธนาคารแห่งประเทศไทย)
   ISO 27001, PCI-DSS standards

3. Users จำนวนมหาศาล (1M): High availability (99.99% uptime) Load balancing หลายชั้น
   Database replication (Master-Slave) Auto-scaling Geo-redundancy

4. งบสูงมาก (10M): มี infrastructure ระดับ enterprise Cloud providers (AWS/Azure/GCP)
   CDN, Monitoring tools (Datadog, New Relic) Security tools (SIEM, IDS/IPS)
   Dedicated DevSecOps team

5. ทีมใหญ่และ experienced (20 คน): แบ่งเป็น squads ได้ Security team, Backend team, Frontend team
   DevOps/SRE team, QA/Testing team, Compliance team

6. Timeline ยาว (12 เดือน): มีเวลา design architecture ให้ดี Testing ครอบคลุม (Security, Load, Penetration)
   Compliance audits Documentation ครบถ้วน

7. ความน่าเชื่อถือสูงสุด: ข้อมูลการเงิน sensitive มาก Error tolerance = 0
   Transaction integrity ACID compliance Rollback mechanisms

8. Architecture เพิ่มเติม: Microservices สำหรับแยก services (Account, Transaction, Payment, Auth)
   Event-driven architecture (Kafka/RabbitMQ) CQRS pattern สำหรับ audit logs
   Service mesh (Istio) สำหรับ security

หมายเหตุ: Week 6 เป็นพื้นฐาน แต่ Banking ต้องขยายเป็น Enterprise Architecture แบบเต็มรูป
```

---

## คำถาม 4: ประสบการณ์จากการทำ Lab (5 คะแนน)

### ก. ปัญหาที่พบในการทำ Week 6:

| # | ปัญหา | สาเหตุ | วิธีแก้ไข |
|---|-------|--------|----------|
| 1 | PostgreSQL authentication failed | Default config ใช้ peer authentication | แก้ pg_hba.conf เป็น md5, restart PostgreSQL |
| 2 | Nginx reverse proxy 502 Bad Gateway | Node.js ไม่ได้รัน หรือ port ไม่ตรงกัน | ตรวจสอบ pm2 status, แก้ proxy_pass port ให้ตรง |
| 3 | Self-signed certificate warning | Browser ไม่ trust certificate | Import CA cert หรือใช้ -k flag ใน curl |
| 4 | Database migration error | ตาราง SQLite structure ไม่ตรงกับ PostgreSQL | แก้ไข schema (TEXT → VARCHAR), ปรับ data types |
| 5 | PM2 startup script ไม่ทำงาน | ไม่ได้ save pm2 config | ใช้ pm2 save และ pm2 startup |

### ข. เวลาที่ใช้ในแต่ละส่วน:

| ส่วนงาน | เวลาที่คาด | เวลาจริง | หมายเหตุ |
|---------|-----------|---------|----------|
| ติดตั้ง PostgreSQL | 30 นาที | 1 ชั่วโมง | ติดปัญหา authentication |
| ติดตั้ง Nginx | 20 นาที | 45 นาที | ศึกษา reverse proxy config |
| สร้าง SSL Certificate | 15 นาที | 30 นาที | ทำความเข้าใจ OpenSSL commands |
| Migrate Database | 1 ชั่วโมง | 2 ชั่วโมง | ปรับ schema + migrate data |
| ตั้งค่า Nginx Config | 30 นาที | 1 ชั่วโมง | Debug proxy_pass issues |
| Testing | 30 นาที | 1 ชั่วโมง | ทดสอบทุก endpoint + HTTPS |
| **รวม** | 3 ชั่วโมง | 6 ชั่วโมง 15 นาที | ใช้เวลานานกว่าที่คาดเกือบ 2 เท่า |

### ค. สิ่งที่ได้เรียนรู้ใหม่:

```
1. PostgreSQL configuration และ authentication methods (peer, md5, trust)
   - pg_hba.conf สำคัญมากในการควบคุม access
   - แตกต่างจาก SQLite ที่เป็น file-based มาก

2. Nginx reverse proxy และ load balancing concepts
   - ทำความเข้าใจ proxy_pass, upstream, location blocks
   - SSL/TLS termination ที่ Nginx layer
   - การ cache static files และ gzip compression

3. SSL/TLS certificates และ HTTPS
   - Self-signed certificate vs CA-signed certificate
   - Certificate chain, private key, public key
   - HTTPS handshake process

4. Process management ด้วย PM2
   - Cluster mode สำหรับ multi-core utilization
   - Auto-restart, monitoring, logging
   - Startup scripts สำหรับ boot time

5. System architecture thinking
   - แยก concerns ระหว่าง presentation, application, data tiers
   - Security layers (network, application, data)
   - Trade-offs ระหว่าง complexity และ scalability
```
## คำถาม 5: Evolution Path (5 คะแนน)

### เมื่อไหร่ควร Evolve จาก Architecture หนึ่งไปอีกแบบ?

**จาก Monolithic → Layered:**
```
Trigger/เงื่อนไข:
1. โค้ดเริ่มใหญ่และซับซ้อนมากขึ้น จนทำให้ maintain ยาก
2. ต้องการแบ่งหน้าที่ความรับผิดชอบให้ชัดเจน (Separation of Concerns)
3. ทีมเริ่มมีหลายคนและต้องการทำงานแยกส่วนกันได้
```

**จาก Layered → Client-Server:**
```
Trigger/เงื่อนไข:
1. ต้องการให้หลาย client เข้าถึง application เดียวกันได้
2. ต้องการแยก UI ออกจาก business logic และ data
3. ต้องการ centralized data management และ security
```

**จาก Client-Server → N-Tier:**
```
Trigger/เงื่อนไข:
1. ต้องการ scalability มากขึ้น โดยแยก scale แต่ละ tier ได้อิสระ
2. มี business logic ที่ซับซ้อนและต้องการแยกเป็น tier เฉพาะ
3. ต้องการ flexibility ในการเปลี่ยน technology stack แต่ละ tier
```

**จาก N-Tier → Microservices:**
```
Trigger/เงื่อนไข:
1. ทีมใหญ่ขึ้นและต้องการให้แต่ละทีมพัฒนา deploy อิสระกันได้
2. ต้องการ scale เฉพาะ feature ที่มี traffic สูง
3. ต้องการความยืดหยุ่นในการเลือก technology ต่างกันในแต่ละ service
```

### Decision Flowchart:

```
                              เริ่มโปรเจกต์ใหม่
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │  ทีมมีประสบการณ์น้อย?         │
                    │  งบประมาณจำกัด?                │
                    │  Timeline สั้น?                │
                    └───────────────┬───────────────┘
                                    │
                        ┌───────────┴───────────┐
                        │ Yes                   │ No
                        ▼                       ▼
                   [Monolithic]         ┌─────────────┐
                        │               │ ทีมใหญ่ >10? │
            ┌───────────┴───────────┐   │ Budget สูง?  │
            │ โค้ดใหญ่ขึ้น?         │   └──────┬──────┘
            │ ต้องการ Testability? │          │
            └───────────┬───────────┘    ┌─────┴─────┐
                        │                │Yes        │No
            ┌───────────┴───────────┐    ▼           ▼
            │ Yes                   │ No [Micro-   [N-Tier]
            ▼                       │   services]     │
       [Layered]                    │                 │
            │                       │                 │
    ┌───────┴────────┐              │         ┌───────┴────────┐
    │ Multi-client?  │              │         │ Need Physical  │
    │ Remote access? │              │         │ Separation?    │
    └───────┬────────┘              │         └───────┬────────┘
            │                       │                 │
        ┌───┴───┐                   │             ┌───┴───┐
        │ Yes   │ No                │             │ Yes   │ No
        ▼       │                   │             ▼       │
    [Client-    │                   │         [3-Tier]    │
     Server]    │                   │                     │
        │       │                   │                     │
        └───────┴───────────────────┴─────────────────────┘
                            │
                            ▼
                    Continue Evolution
                    Based on New Needs
```

---

## คำถาม 6: บทเรียนสำคัญ (5 คะแนน)

### Top 3 บทเรียนจากการทำ Lab Week 3-6:

**บทเรียนที่ 1:**
```
หัวข้อ: การแยก Layer ช่วยให้ระบบ Maintainable

รายละเอียด: 
การแบ่ง application เป็น layers (Presentation, Business Logic, Data Access) 
ทำให้แก้ไขหรือเปลี่ยนแปลงส่วนใดส่วนหนึ่งได้โดยไม่กระทบส่วนอื่น
เช่น เปลี่ยน database จาก PostgreSQL เป็น MongoDB ก็แก้แค่ Data Layer

จะนำไปใช้อย่างไร: 
ในโปรเจกต์จริงจะออกแบบให้มี clear separation ตั้งแต่เริ่มต้น
และใช้ design patterns เช่น Repository Pattern, Service Layer
```

**บทเรียนที่ 2:**
```
หัวข้อ: Infrastructure as Code และ Automation สำคัญมาก

รายละเอียด: 
การเขียน scripts สำหรับ setup services, backup, deployment 
ช่วยให้ทำงานได้เร็วขึ้นและลดความผิดพลาดจากการทำ manual
ถ้าเกิดปัญหาก็สามารถ rebuild ระบบใหม่ได้ง่าย

จะนำไปใช้อย่างไร: 
จะเขียน automation scripts สำหรับทุก repetitive tasks
และเก็บ configuration ใน version control
```

**บทเรียนที่ 3:**
```
หัวข้อ: Security ต้องคิดตั้งแต่ต้น ไม่ใช่ทีหลัง

รายละเอียด: 
การใช้ HTTPS, ตั้ง firewall, จัดการ permissions ถูกต้อง
เป็นสิ่งที่ต้องทำตั้งแต่เริ่มพัฒนา ไม่ใช่รอจนเสร็จแล้วค่อยมาทำ
เพราะจะยากและมี risk มากกว่า

จะนำไปใช้อย่างไร: 
จะทำ security checklist และ apply best practices ตั้งแต่ Day 1
เช่น ใช้ environment variables, encrypt sensitive data
```

### ถ้าเริ่มทำใหม่ตั้งแต่ Week 3 จะทำอะไรต่างไป?

```
1. วางแผน architecture และ folder structure ให้ดีตั้งแต่แรก
   แทนที่จะทำไปเรื่อยๆ แล้วค่อยมา refactor ทีหลัง

2. เขียน documentation และ comments ไปพร้อมกับ code
   ไม่ใช่รอจนเสร็จหมดแล้วค่อยมาเขียน

3. ทำ automated testing และ CI/CD pipeline เร็วขึ้น
   เพื่อให้มั่นใจว่า code ใหม่ไม่ทำลายของเดิม
```

### ทักษะที่ได้พัฒนามากที่สุด:

| ทักษะ | ระดับก่อนทำ (1-5) | ระดับหลังทำ (1-5) | หมายเหตุ |
|-------|------------------|------------------|----------|
| Linux/Ubuntu | 2 | 4 | เข้าใจ commands และ system management ดีขึ้นมาก |
| Database (SQL) | 2 | 4 | สามารถออกแบบ schema และเขียน queries ซับซ้อนได้ |
| Web Server (Nginx) | 1 | 3 | เข้าใจ configuration และ reverse proxy |
| Node.js/Express | 3 | 4 | ทำ API และ middleware ได้คล่องขึ้น |
| REST API | 2 | 4 | เข้าใจ principles และ best practices |
| Git/Version Control | 3 | 4 | ใช้ branching และ collaboration ได้ดีขึ้น |
| Networking | 2 | 3 | เข้าใจ ports, protocols, DNS มากขึ้น |
| Security (SSL/HTTPS) | 1 | 3 | รู้วิธี setup และ manage certificates |
| Architecture Thinking | 2 | 4 | คิดเป็นระบบและเลือก architecture ได้เหมาะสม |

### สิ่งที่ยังสับสนหรืออยากเรียนรู้เพิ่ม:

```
1. Load Balancing และ High Availability
   อยากรู้วิธีจัดการเมื่อมี traffic สูงและต้องการ redundancy

2. Containerization (Docker/Kubernetes)
   อยากเข้าใจลึกขึ้นเพื่อทำ deployment ที่ง่ายและ consistent

3. Monitoring และ Logging ในระบบใหญ่
   อยากรู้ tools และ practices สำหรับดูแลระบบ production
```

---

## 📸 Screenshots

### Screenshot 1: Services Status

<img width="1272" height="766" alt="image" src="https://github.com/user-attachments/assets/e3a0c0a3-5d3b-4b6f-9c49-4d411c986f3c" />


### Screenshot 2: HTTPS in Browser

<img width="1870" height="942" alt="image" src="https://github.com/user-attachments/assets/205e906a-93cb-440d-9118-d38fd214eee1" />

### Screenshot 3: API Response

<img width="1006" height="890" alt="image" src="https://github.com/user-attachments/assets/ee9436b4-0140-431a-b147-58babfce414c" />

### Screenshot 4: Task Board UI Working

<img width="1748" height="813" alt="image" src="https://github.com/user-attachments/assets/b4e66c62-f817-412f-87a1-895c3c507d3e" />

### Screenshot 5: Create/Edit Task

<img width="1742" height="795" alt="image" src="https://github.com/user-attachments/assets/1fcc5376-ddb1-4095-845e-66b45c5661f8" />
<img width="682" height="563" alt="image" src="https://github.com/user-attachments/assets/ef56c298-340d-4b57-86b6-e963ba024934" />



---

## 🔗 Links

- **GitHub Repository:** https://github.com/ernst52/week6-ntier
- **VM IP Address:** 192.168.23.10
- **API Endpoint:** https://taskboard.local/api

---


