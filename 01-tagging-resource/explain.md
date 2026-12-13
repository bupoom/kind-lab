# Lab 01: Basic Deployment: Command Cheat Sheet
 
เรียงตามลำดับที่เรียน แต่ละคำสั่งอธิบายครั้งเดียว ส่วน flag ที่เพิ่มเข้าไปจะอธิบายต่อท้ายกัน
 
---
 
## 1. สร้าง cluster และสำรวจ
 
| Command | ทำอะไร |
|---|---|
| `kind create cluster --config kind/kind-config.yaml` | สร้าง cluster ตามไฟล์ config (ชื่อ cluster มาจาก `name:` ในไฟล์) |
| `kind get clusters` | ดูรายชื่อ cluster ที่ kind สร้างไว้ |
| `kubectl cluster-info --context kind-demo-lab-01` | ดูที่อยู่ API server และ CoreDNS ของ cluster นั้น |
| `kubectl get nodes` | ดู node ทั้งหมด (control-plane / worker) และสถานะ |
| `kubectl get pods -n kube-system` | ดู Pod ของระบบ (`-n` = เลือก namespace) |
| `kubectl get pods -n kube-system -o wide` | เหมือนข้างบน แต่เพิ่มคอลัมน์ IP และ NODE ว่า Pod รันบน node ไหน (`-o wide` = แสดงข้อมูลเพิ่ม) |
 
---
 
## 2. Pod
 
| Command | ทำอะไร |
|---|---|
| `docker build -t demo-web:v1 .` | build image จาก Dockerfile (`-t` = ตั้งชื่อ:tag) |
| `kind load docker-image demo-web:v1 --name demo-lab-01` | ส่ง image จากเครื่องเราเข้าไปใน node ของ kind (ไม่งั้น cluster หา image ไม่เจอ) |
| `kubectl apply -f pod.yaml` | สร้าง/อัปเดต resource ตามไฟล์ YAML (`-f` = ระบุไฟล์) |
| `kubectl get pods` | ดู Pod ใน namespace ปัจจุบัน |
| `kubectl get pods -o wide` | เพิ่ม IP และ node |
| `kubectl describe pod demo-web` | ดูรายละเอียดทั้งหมด โดยเฉพาะส่วน `Events` ท้ายสุด ใช้ไล่ error |
| `kubectl logs demo-web` | ดู log ของ container |
| `kubectl port-forward pod/demo-web 8080:80` | เปิดทางจากเครื่องเรา (พอร์ต 8080) เข้า Pod (พอร์ต 80) ใช้ทดสอบ |
| `curl localhost:8080` | ยิงทดสอบผ่านทางที่ port-forward เปิดไว้ |
| `kubectl delete pod demo-web` | ลบ Pod (Pod เดี่ยวๆ ไม่กลับมาเอง) |
 
---
 
## 3. Labels และ Selectors
 
| Command | ทำอะไร |
|---|---|
| `kubectl run demo-web-prod --image=demo-web:v1 --image-pull-policy=IfNotPresent --labels="app=demo-web,env=prod,version=v1"` | สร้าง Pod ด้วยคำสั่งเดียว (`--labels` = ใส่ label ตอนสร้าง, `--image-pull-policy=IfNotPresent` = ใช้ image ในเครื่องก่อน) |
| `kubectl get pods --show-labels` | แสดงคอลัมน์ LABELS |
| `kubectl get pods -L version` | แสดง label เฉพาะ key `version` เป็นคอลัมน์แยก (`-L` = label column) |
| `kubectl get pods -l app=demo-web` | กรอง Pod ที่ label ตรง (`-l` = selector) |
| `kubectl get pods -l 'env in (dev,prod),version=v1'` | selector แบบหลายเงื่อนไข (`in`, `,` = AND) |
| `kubectl get pods -l 'env!=prod'` | กรองแบบไม่เท่ากับ |
| `kubectl label pod demo-web version=v2 --overwrite` | เพิ่ม/แก้ label ขณะรันอยู่ (`--overwrite` = ยอมทับค่าเดิม) |
| `kubectl label pod demo-web env-` | ลบ label (เครื่องหมาย `-` ท้ายชื่อ key) |
 
---
 
## 4. Namespaces
 
| Command | ทำอะไร |
|---|---|
| `kubectl get namespaces` | ดู namespace ทั้งหมด (ย่อได้เป็น `kubectl get ns`) |
| `kubectl apply -f namespaces.yaml` | สร้าง namespace `dev`, `staging` จากไฟล์ |
| `kubectl apply -f pod.yaml -n dev` | สร้าง resource ลงใน namespace ที่ระบุ |
| `kubectl get pods -n dev` | ดู Pod ใน `dev` |
| `kubectl get pods -A` | ดูทุก namespace (`-A` = `--all-namespaces`) |
| `kubectl get pods -A -l app=demo-web` | ทุก namespace แต่กรองด้วย label |
| `kubectl config set-context --current --namespace=dev` | ตั้ง namespace เริ่มต้นของ kubectl จะได้ไม่ต้องพิมพ์ `-n` |
| `kubectl delete namespace staging` | ลบ namespace พร้อมของข้างในทั้งหมด |
| `kubectl api-resources --namespaced=false` | ดูชนิด resource ที่ไม่อยู่ใน namespace (เช่น Node) |
 
---
 
## 5. Deployment
 
| Command | ทำอะไร |
|---|---|
| `kubectl apply -f deployment.yaml` | สร้าง/อัปเดต Deployment |
| `kubectl get deploy,rs,pods -n dev -o wide` | ดูหลายชนิดพร้อมกัน (คั่นด้วย `,`) เห็นลำดับ Deployment → ReplicaSet → Pod |
| `kubectl get pods -n dev -w` | ดูแบบ real-time (`-w` = watch, Ctrl+C เพื่อออก) |
| `kubectl delete pod -n dev <ชื่อ-pod>` | ลบ Pod สักตัว แล้วดูว่า Deployment สร้างตัวใหม่ทดแทน |
| `kubectl set image deployment/demo-web web=demo-web:v2 -n dev` | เปลี่ยน image ของ container ชื่อ `web` เพื่อเริ่ม rolling update |
| `kubectl rollout status deployment/demo-web -n dev` | ดูความคืบหน้าของการ update |
| `kubectl rollout history deployment/demo-web -n dev` | ดูประวัติ revision |
| `kubectl rollout undo deployment/demo-web -n dev` | ย้อนกลับไป revision ก่อนหน้า |
| `kubectl get rs -n dev` | ดู ReplicaSet (ตัวเก่าจะค้างอยู่ที่ 0 ตัวไว้ใช้ rollback) |
 
---
 
## 6. เข้าไปดู Pod ทีละตัว และ Service เบื้องต้น
 
| Command | ทำอะไร |
|---|---|
| `kubectl get pods -n dev -l app=demo-web -o name` | แสดงเฉพาะชื่อ (รูปแบบ `pod/ชื่อ`) เหมาะใช้ใน loop |
| `kubectl exec -n dev <pod> -- wget -qO- localhost` | รันคำสั่งใน container แล้วคืนผล (`--` คั่นคำสั่งของ kubectl กับคำสั่งที่จะรันข้างใน) |
| `kubectl exec -it -n dev <pod> -- sh` | เข้า shell ใน container (`-i` = รับ input, `-t` = จัด terminal) |
| `kubectl port-forward -n dev deployment/demo-web 8080:80` | forward ผ่าน Deployment แต่เลือก Pod แค่ตัวเดียว ไม่ได้ load balance |
| `kubectl expose deployment demo-web -n dev --port=80` | สร้าง Service ให้ Deployment (ชนิดเริ่มต้น = ClusterIP) |
| `kubectl get svc,endpoints -n dev` | ดู Service และ IP ของ Pod ที่อยู่หลังมัน |
| `kubectl run tmp -n dev --rm -it --restart=Never --image=busybox:1.36 -- sh -c '...'` | สร้าง Pod ชั่วคราวไว้ยิงทดสอบจากข้างใน cluster (`--rm` = ลบเมื่อจบ, `--restart=Never` = ไม่ restart) |
 
---
 
## 7. เก็บกวาด
 
| Command | ทำอะไร |
|---|---|
| `kubectl delete -f deployment.yaml` | ลบ resource ตามที่ไฟล์ระบุ |
| `kubectl delete svc demo-web -n dev` | ลบ Service |
| `kind delete cluster --name demo-lab-01` | ลบ cluster ทั้งก้อน |
 
---
 
## แนวทางอ่าน error
 
`kubectl get pods` → ดู STATUS → `kubectl describe pod <ชื่อ>` → อ่าน `Events` → `kubectl logs <ชื่อ>`
 
| STATUS | มักหมายถึง |
|---|---|
| `ErrImagePull` / `ImagePullBackOff` | หา image ไม่เจอ (พิมพ์ชื่อผิด หรือยังไม่ `kind load`) |
| `Pending` | scheduler ยังหา node ให้ไม่ได้ |
| `CrashLoopBackOff` | container เริ่มแล้วล้มซ้ำๆ ดู `kubectl logs` |
 