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
- เสร็จแล้ว: `01-basic-deployment/` (kind cluster 1 control-plane + 2 worker, Deployment `demo-web`, NodePort Service 30080, scale)
- สร้างแล้ว: `CURRICULUM.md` (16 Module, Phase 0-7, Job-readiness Checklist)
- ถัดไป: Module 02 (kubectl และ YAML) หลังผู้เรียนยืนยันสารบัญ
- คำถามที่รอคำตอบ: (1) แก้สารบัญหรือไม่ (2) Module 00 ทำเป็นเอกสารเต็มหรือสรุปสั้น (3) เลือก NestJS/Express/Django เป็นแอปหลัก

## Environment
- WSL2 (Linux), Docker + kind + kubectl, cluster ชื่อ `demo-lab`
