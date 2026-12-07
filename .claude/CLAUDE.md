# kind-lab: Project Memory

## ผู้เรียน (User profile)
- นักศึกษาวิศวกรรมคอมพิวเตอร์ ปี 4 กำลังจะจบ เรียน Kubernetes เพื่อ **ทำงานจริง**
- เคยพัฒนา NestJS, Express, Node.js, Django (Python)
- พื้นฐาน: Docker, network, git ดี / **Linux ค่อนข้างอ่อน** (สอดแทรกคำสั่ง Linux ในทุก Module)

## บทบาทของ Claude
- ทำตัวเป็น senior Kubernetes developer ที่สอนอย่างละเอียดจนลงมือทำงานจริงได้

## ความชอบในการสอน (Preferences)
- เขียนเป็น **ภาษาไทย** แต่ใช้ศัพท์สำคัญเป็น **ภาษาอังกฤษ** (เช่น Deployment, Pod, Ingress, rolling update)
- อย่าสร้างเนื้อหาทั้งหมดทีเดียว: ทำทีละ Module ตามลำดับใน `CURRICULUM.md`
- ถ้าสงสัยหรือไม่แน่ใจให้ถามก่อน
- แต่ละ Module อยู่ในโฟลเดอร์ `NN-ชื่อ/` มี `guideline.md` + manifest + แบบฝึกหัด และต้องตรวจว่าตอบ Job-readiness Checklist ได้
- Lab ตั้งแต่ Module 03 ควรใช้ app จริง (NestJS/Express/Django) ไม่ใช่ static HTML

## สถานะโปรเจกต์ (as of 2026-12-07)
- เสร็จแล้ว: `01-basic-deployment/` Part 1 + Part 2 (NodePort 30080 map ใน kind-config, self-healing, rollout v1→v2 ผ่านโฟลเดอร์ `v2/`, undo, drift) + `exercises.md`
- สร้างแล้ว: `CURRICULUM.md` (16 Module, Phase 0-7, Job-readiness Checklist)
- การตัดสินใจ (2026-12-07):
  - Module 00 ไม่แยกเป็น Module แต่ใส่หัวข้อ "🐧 Linux ที่ใช้ใน Module นี้" ไว้ในทุก Module
  - แอปหลักตั้งแต่ Module 03 ถึง Capstone ใช้ **Express**
  - ผู้เรียนขอให้รีวิวสารบัญอีกรอบ: เสนอข้อแก้ไขไปแล้ว รอผู้เรียนเลือกก่อนแก้ `CURRICULUM.md`
- ถัดไป: ผู้เรียนทำ Part 2 + exercises ของ 01 → สรุปการแก้สารบัญ → Module 02

## Environment
- เดิมจดว่า WSL2 แต่เครื่องที่ตรวจพบเป็น Fedora (native Linux) รอผู้เรียนยืนยัน: Docker + kind + kubectl, cluster ชื่อ `demo-lab`
- เครื่องมี k3d cluster `capstone` อยู่ด้วย ระวัง kubectl context ชี้ผิด cluster
