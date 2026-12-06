# คู่มือสรุปการใช้งาน Kubernetes บน kind (ตั้งแต่เริ่มต้นจนถึงการทำ Scaling)

เอกสารนี้รวบรวมขั้นตอนและคำสั่งสำคัญในการเริ่มต้นใช้งาน **kind (Kubernetes IN Docker)** บนเครื่องโลคัล ตั้งแต่การติดตั้ง การสร้างคลัสเตอร์ การจัดการ `kubeconfig` การนำแอปพลิเคชันขึ้นรัน การตรวจสอบระบบ ไปจนถึงการเพิ่ม/ลดจำนวน Pod (`kubectl scale`)

---

## 1. สิ่งที่ต้องมีก่อนเริ่มต้น (Prerequisites)

ก่อนใช้งาน `kind` เครื่องของคุณต้องติดตั้งและเปิดใช้งานโปรแกรมต่อไปนี้:
1. **Docker** (Docker Desktop บน Windows/macOS หรือ Docker Engine บน Linux)
2. **`kubectl`** (เครื่องมือบรรทัดคำสั่งสำหรับควบคุม Kubernetes)

---

## 2. การติดตั้ง `kind`

### macOS (ผ่าน Homebrew)
```bash
brew install kind
```

### Linux (x86_64 / amd64)
```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.27.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### Windows (ผ่าน Winget หรือ Chocolatey)
```powershell
winget install Kubernetes.kind
# หรือ
choco install kind
```

### ตรวจสอบเวอร์ชันหลังติดตั้ง
```bash
kind version
```

---

## 3. การสร้างและจัดการคลัสเตอร์ (Cluster Management)

### แบบที่ 1: สร้างคลัสเตอร์ค่าเริ่มต้น (1 Node)
```bash
kind create cluster
```

### แบบที่ 2: สร้างคลัสเตอร์แบบกำหนดเอง (หลาย Node และเปิดพอร์ต 80/443)
สร้างไฟล์ตั้งค่าชื่อ `kind-config.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
  - role: worker
  - role: worker
```

รันคำสั่งสร้างคลัสเตอร์โดยระบุชื่อและไฟล์ตั้งค่า:
```bash
kind create cluster --name demo-lab --config kind-config.yaml
```

### คำสั่งจัดการคลัสเตอร์อื่นๆ ของ `kind`
```bash
# ดูรายชื่อคลัสเตอร์ทั้งหมดที่สร้างไว้
kind get clusters

# ลบคลัสเตอร์ที่ระบุชื่อ (พร้อมล้างข้อมูลใน kubeconfig ให้อัตโนมัติ)
kind delete cluster --name demo-lab
```

---

## 4. การตรวจสอบการเชื่อมต่อและ `kubeconfig`

เมื่อสร้างคลัสเตอร์เสร็จ `kind` จะเพิ่มข้อมูลการเชื่อมต่อลงใน `~/.kube/config` และสลับให้ใช้งานคลัสเตอร์นั้นทันที

```bash
# ตรวจสอบว่าปัจจุบัน kubectl เชื่อมต่ออยู่กับ Context ไหน
kubectl config current-context

# ดู Context ทั้งหมดที่มีอยู่ในไฟล์ kubeconfig
kubectl config get-contexts

# สลับไปใช้งาน Context อื่น (กรณีมีหลายคลัสเตอร์)
kubectl config use-context kind-demo-lab

# ตรวจสอบสถานะ Node ทั้งหมดในคลัสเตอร์
kubectl get nodes -o wide
```

---

## 5. การนำ Docker Image จากเครื่องเข้าคลัสเตอร์ และ Deploy แอป

เนื่องจาก Node ของ `kind` แยกสภาพแวดล้อมออกจาก Docker Daemon ของเครื่องหลัก หากสร้าง Image เองในเครื่องต้องโหลดเข้าคลัสเตอร์ก่อน

### ขั้นตอนที่ 1: สร้าง Image และโหลดเข้า `kind`
```bash
# ตัวอย่างการ build image จาก Dockerfile ในโฟลเดอร์ปัจจุบัน
docker build -t demo-web:v1 .

# โหลด image เข้าคลัสเตอร์ชื่อ demo-lab
kind load docker-image demo-web:v1 --name demo-lab
```

### ขั้นตอนที่ 2: สร้างไฟล์ `deploy.yaml` (Deployment + Service)
*(หมายเหตุ: ตั้งค่า `imagePullPolicy: IfNotPresent` เพื่อให้ใช้ Image ที่โหลดเข้าไปใน Node)*

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-web
  template:
    metadata:
      labels:
        app: demo-web
    spec:
      containers:
        - name: web
          image: demo-web:v1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: demo-web-svc
spec:
  type: NodePort
  selector:
    app: demo-web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

### ขั้นตอนที่ 3: สั่ง Deploy และทดสอบเข้าใช้งาน
```bash
# สร้างหรืออัปเดตทรัพยากรตามไฟล์ YAML
kubectl apply -f deploy.yaml

# ตรวจสอบสถานะ Deployment, ReplicaSet, Pod และ Service
kubectl get deployment
kubectl get rs
kubectl get pods -o wide
kubectl get svc

# เชื่อมต่อพอร์ตเครื่องโลคัล (8080) เข้ากับ Service (80) เพื่อทดสอบผ่านเบราว์เซอร์หรือ curl
kubectl port-forward svc/demo-web-svc 8080:80
```

---

## 6. การตรวจสอบ Log และดีบักด้วย BusyBox

```bash
# ดู Log ของ Pod ที่มี Label app=demo-web
kubectl logs -l app=demo-web --tail=20

# รัน Pod ชั่วคราวด้วย busybox เพื่อทดสอบ DNS และยิงเรียก Service ภายในคลัสเตอร์
kubectl run busybox-debug --rm -it --image=busybox:1.36 --restart=Never -- \
  sh -c "nslookup demo-web-svc && wget -qO- http://demo-web-svc"
```

---

## 7. วิธีลอง Scale คร่าวๆ บน kind

การ Scale บน Kubernetes มี **2 แบบหลักๆ** ที่นิยมลองเล่นกันครับ:
1. **Manual Scaling (`kubectl scale`):** กำหนดจำนวน Pod ที่ต้องการด้วยตนเอง
2. **Autoscaling (`HPA`):** ให้ระบบเพิ่ม/ลด Pod อัตโนมัติตามการใช้ CPU/Memory

### แบบที่ 1: Scale แบบกำหนดจำนวน Pod เอง (`kubectl scale`)

วิธีนี้ทำได้ทันทีโดยไม่ต้องติดตั้งส่วนเสริมเพิ่ม เหมาะสำหรับทดสอบการกระจายโหลดและดูการทำงานของ `ReplicaSet`

```bash
# 1. เพิ่มจำนวน Pod ของ deployment ชื่อ demo-web จาก 2 เป็น 4 ตัว
kubectl scale deployment demo-web --replicas=4

# 2. เฝ้าดูการสร้าง Pod ใหม่แบบเรียลไทม์ (กด Ctrl + C เพื่อออก)
kubectl get pods -w

# 3. ตรวจสอบสถานะ Deployment และ ReplicaSet
kubectl get deployment,rs

# 4. ลดจำนวน Pod กลับลงมาเหลือ 2 ตัวเมื่อทดสอบเสร็จ
kubectl scale deployment demo-web --replicas=2
```

---

## 8. การลบทรัพยากรเมื่อเลิกใช้งาน

```bash
# ลบเฉพาะแอปพลิเคชันที่สร้างจากไฟล์ deploy.yaml
kubectl delete -f deploy.yaml

# ลบคลัสเตอร์ kind ทั้งหมดเพื่อคืน RAM และ CPU ให้เครื่อง
kind delete cluster --name demo-lab
```