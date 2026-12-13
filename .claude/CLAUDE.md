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
- Lab ตั้งแต่ Module 03 ใช้ Express API ตัวเดียวต่อยอดจนถึง Capstone (ดูตาราง "แอปหลัก" ใน `CURRICULUM.md`)

## สถานะโปรเจกต์ (as of 2026-12-08)
- เสร็จแล้ว: `01-basic-deployment/` Part 1 + Part 2 (NodePort 30080 map ใน kind-config, self-healing, rollout v1→v2 ผ่านโฟลเดอร์ `v2/`, undo, drift) + `exercises.md`
- สร้างแล้ว: `CURRICULUM.md` (15 Module 01-15, Phase 1-7, Job-readiness Checklist)
- การตัดสินใจ (2026-12-07):
  - Module 00 ไม่แยกเป็น Module แต่ใส่หัวข้อ "🐧 Linux ที่ใช้ใน Module นี้" ไว้ในทุก Module
  - แอปหลักตั้งแต่ Module 03 ถึง Capstone ใช้ **Express**
- 2026-12-08: แก้ `CURRICULUM.md` ตามข้อเสนอ 1-7 แล้ว (Gateway API แทน ingress-nginx, ตัด Module 00, Express ทั้งคอร์ส, native sidecar, local registry ใน 13, OpenTelemetry ใน 12, upgrade/deprecated API ใน 14) ไม่เอา: เวลาประมาณต่อ Module, เพิ่ม Checklist, CKAD (ยังไม่สอบ)
- ผู้เรียนจะลบ cluster `demo-lab-01` เอง
- ถัดไป: เสนอรายการเนื้อหา Module 02 แล้ว **รอผู้เรียนอนุมัติ ห้ามเริ่มสร้างไฟล์ Module 02 ก่อน**
- ยังค้าง: คำตอบ A1-A5 ของ Module 01, ส่วน rollout v2 ไม่มีร่องรอยใน cluster (ยังไม่ได้ถามยืนยัน)

## Environment
- Fedora (native Linux, ยืนยันจาก kernel fc45 ใน kind node) ไม่ใช่ WSL2: Docker + kind + kubectl
- ผู้เรียนเปลี่ยนชื่อเอง (2026-12-08): cluster `demo-lab-01` (context `kind-demo-lab-01`), Deployment `demo-web-deployment` เอกสาร 01 แก้ตามแล้ว
- เครื่องมี k3d cluster `capstone` อยู่ด้วย ระวัง kubectl context ชี้ผิด cluster
