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
name: demo-lab-01
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
      - containerPort: 30080   # NodePort ของ demo-web-svc (อธิบายใน Part 2 หัวข้อ 9)
        hostPort: 30080
        protocol: TCP
  - role: worker
  - role: worker
```

รันคำสั่งสร้างคลัสเตอร์โดยระบุชื่อและไฟล์ตั้งค่า:
```bash
kind create cluster --name demo-lab-01 --config kind/kind-config.yaml
```

### คำสั่งจัดการคลัสเตอร์อื่นๆ ของ `kind`
```bash
# ดูรายชื่อคลัสเตอร์ทั้งหมดที่สร้างไว้
kind get clusters

# ลบคลัสเตอร์ที่ระบุชื่อ (พร้อมล้างข้อมูลใน kubeconfig ให้อัตโนมัติ)
kind delete cluster --name demo-lab-01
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
kubectl config use-context kind-demo-lab-01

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

# โหลด image เข้าคลัสเตอร์ชื่อ demo-lab-01
kind load docker-image demo-web:v1 --name demo-lab-01
```

### ขั้นตอนที่ 2: สร้างไฟล์ `deploy.yaml` (Deployment + Service)
*(หมายเหตุ: ตั้งค่า `imagePullPolicy: IfNotPresent` เพื่อให้ใช้ Image ที่โหลดเข้าไปใน Node)*

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-web-deployment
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
kubectl scale deployment demo-web-deployment --replicas=4

# 2. เฝ้าดูการสร้าง Pod ใหม่แบบเรียลไทม์ (กด Ctrl + C เพื่อออก)
kubectl get pods -w

# 3. ตรวจสอบสถานะ Deployment และ ReplicaSet
kubectl get deployment,rs

# 4. ลดจำนวน Pod กลับลงมาเหลือ 2 ตัวเมื่อทดสอบเสร็จ
kubectl scale deployment demo-web-deployment --replicas=2
```

> **แบบที่ 2 (HPA)** ต้องติดตั้ง `metrics-server` ก่อน จะเรียนเต็มๆ ใน Module 09

---

# Part 2: ทำให้เห็นของจริง (NodePort, Self-healing, Rollout)

Part 1 ทำให้ app รันขึ้นมาได้ Part 2 จะพิสูจน์ 3 เรื่องที่ Part 1 ยังไม่ได้ทดสอบจริง

1. NodePort ใช้งานได้จริง (Part 1 ใช้ `port-forward` ซึ่งไม่ได้ผ่าน NodePort)
2. Kubernetes ซ่อม Pod ให้เองได้ (self-healing)
3. อัปเดต version และย้อนกลับได้ (rolling update และ rollback)

> ทุกคำสั่งรันจากโฟลเดอร์ `01-basic-deployment/`
> `cd ~/Documents/Projects/kind-lab/01-basic-deployment` แล้วเช็คด้วย `pwd`

---

## 8. Safety check: เรากำลังคุยกับ cluster ไหน

`kubectl` ส่งคำสั่งไปที่ cluster ตาม **current context** ใน `~/.kube/config`
ถ้าเครื่องมีหลาย cluster (เช่น k3d กับ kind) แล้วลืมเช็ค อาจ `apply` หรือ `delete` ผิด cluster ได้
ในงานจริงเรื่องนี้คือ incident ที่เกิดบ่อยมาก เช่นตั้งใจลบของใน dev แต่ไปลบใน prod

```bash
# ดูว่าตอนนี้ชี้ไปที่ cluster ไหน
kubectl config current-context

# ดูทั้งหมด (แถวที่มี * คือ context ปัจจุบัน)
kubectl config get-contexts
```

**นิสัยที่ควรมี:** รัน `kubectl config current-context` ก่อนทุกคำสั่งที่เปลี่ยนแปลง cluster (`apply`, `delete`, `scale`)
เรื่อง context และ namespace จะเรียนละเอียดใน Module 02

---

## 9. สร้าง cluster ใหม่พร้อม map NodePort

### ทำไม Part 1 เปิด `localhost:30080` ไม่ได้

kind node แต่ละตัวคือ **Docker container** ตัวหนึ่ง

```
เครื่องเรา (host)
 └── Docker
      ├── demo-lab-01-control-plane   (container = node)
      ├── demo-lab-01-worker          (container = node)
      └── demo-lab-01-worker2         (container = node)
           └── Pod demo-web ...
```

NodePort จะเปิด port 30080 **บน node ทุกตัว** แต่ node อยู่ใน container
เราจึงต้องบอก Docker ให้ map port ออกมาที่เครื่อง host
ซึ่งก็คือ `docker run -p 30080:30080` นั่นเอง ใน kind เขียนเป็น `extraPortMappings`

### แก้ `kind/kind-config.yaml` (แก้ให้แล้วใน repo)

```yaml
  - role: control-plane
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
      - containerPort: 30080   # NodePort ของ demo-web-svc
        hostPort: 30080
        protocol: TCP
```

> **คำถาม:** map แค่ control-plane แต่ Pod อยู่บน worker จะใช้ได้ไหม
> **ตอบ:** ใช้ได้ เพราะ `kube-proxy` บนทุก node ตั้ง rule ให้ traffic ที่เข้า NodePort ถูกส่งต่อไปยัง Pod ตัวไหนก็ได้ใน cluster ไม่ว่า Pod จะอยู่ node ไหน

`extraPortMappings` แก้ทีหลังไม่ได้ (เหมือน `docker run -p` ที่เพิ่ม port ให้ container ที่รันอยู่ไม่ได้) จึงต้องสร้าง cluster ใหม่

```bash
# ลบของเดิม (ถ้ายังมีอยู่) แล้วสร้างใหม่
kind delete cluster --name demo-lab-01
kind create cluster --name demo-lab-01 --config kind/kind-config.yaml

# เช็ค context อีกครั้ง ต้องได้ kind-demo-lab-01
kubectl config current-context

# build และ load image v1 แล้ว deploy (cluster ใหม่ยังไม่มี image)
docker build -t demo-web:v1 .
kind load docker-image demo-web:v1 --name demo-lab-01
kubectl apply -f deploy.yaml
kubectl get pods -o wide
```

### ทดสอบ NodePort

```bash
# 1. ผ่าน port ที่ map ไว้
curl localhost:30080

# 2. ดูว่า Docker map port ไว้จริง (คอลัมน์ PORTS)
docker ps --filter name=demo-lab-01-control-plane

# 3. ดูว่าเครื่อง host กำลัง listen port 30080
ss -tln | grep 30080

# 4. (Linux native เท่านั้น) ยิงเข้า IP ของ worker node ตรงๆ ไม่ต้องผ่าน port mapping
WORKER_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' demo-lab-01-worker)
echo $WORKER_IP
curl $WORKER_IP:30080
```

ข้อ 4 พิสูจน์ว่า NodePort เปิดอยู่ **บนทุก node** จริง (บน Docker Desktop ของ Mac/Windows ข้อนี้ใช้ไม่ได้ เพราะ Docker รันอยู่ใน VM)

### `port-forward` กับ NodePort ต่างกันอย่างไร

| | `kubectl port-forward` | NodePort |
|---|---|---|
| เส้นทาง | kubectl → API server → kubelet → **Pod ตัวเดียว** | client → node:30080 → kube-proxy → **Pod ตัวไหนก็ได้** |
| Load balance | ไม่มี (ถึงจะสั่งที่ `svc/` ก็เลือก Pod ตัวเดียว) | มี |
| ต้องเปิด terminal ค้าง | ใช่ | ไม่ต้อง |
| ใช้เมื่อ | debug ชั่วคราว, เข้า DB ใน cluster | lab, on-premise, หรือเป็นทางผ่านของ LoadBalancer |

---

## 10. Self-healing: ลบ Pod แล้วดู K8s สร้างใหม่

Deployment เก็บ **desired state** ไว้ว่า "ต้องมี Pod 2 ตัว"
ReplicaSet controller (อยู่ใน `kube-controller-manager`) คอยเทียบกับ **actual state** ตลอดเวลา
ถ้าไม่ตรงกันจะแก้ให้ตรง กระบวนการนี้เรียกว่า **reconciliation loop**

เปิด 2 terminal

**Terminal 2** (เฝ้าดู):
```bash
kubectl get pods -l app=demo-web -w
```

**Terminal 1** (ทำลาย):
```bash
# $(...) คือ command substitution: เอา output ของคำสั่งข้างในมาใช้เป็นค่า
# -o name ให้ผลเป็น pod/ชื่อ  |  head -n 1 เอาเฉพาะบรรทัดแรก
POD=$(kubectl get pods -l app=demo-web -o name | head -n 1)
echo $POD
kubectl delete $POD
```

สิ่งที่จะเห็นใน Terminal 2: Pod เดิมเข้าสถานะ `Terminating` และ Pod ใหม่ (ชื่อใหม่) ขึ้นเป็น `ContainerCreating` แล้วเป็น `Running` ภายในไม่กี่วินาที

```bash
# ดู event ว่าใครสร้าง Pod ใหม่
# จะเห็นบรรทัด OBJECT = replicaset/demo-web-xxxx  MESSAGE = Created pod: demo-web-...
kubectl get events --sort-by=.lastTimestamp | tail -n 10
```

> **บทเรียน:** อย่าสร้าง Pod เปล่าๆ (`kind: Pod`) ใน production เพราะถ้าตายจะไม่มีใครสร้างใหม่ให้
> ให้สร้างผ่าน Deployment เสมอ

---

## 11. Rolling update จาก v1 ไป v2 และ Rollback

### 11.1 เตรียม image v2

โฟลเดอร์ `v2/` มี 3 ไฟล์

- `index.html`: ข้อความเปลี่ยนเป็น "version 2"
- `default.conf`: config nginx ที่เพิ่ม header `X-Pod-Name` เพื่อบอกว่า response มาจาก Pod ไหน
- `Dockerfile`: copy 2 ไฟล์ข้างบนเข้า image

```bash
cat v2/default.conf

# build context คือโฟลเดอร์ v2/ (อาร์กิวเมนต์สุดท้าย)
docker build -t demo-web:v2 v2/
kind load docker-image demo-web:v2 --name demo-lab-01

# เช็คว่า image เข้าไปอยู่ใน node แล้ว (crictl คือ docker CLI ของ containerd)
docker exec demo-lab-01-worker crictl images | grep demo-web
```

### 11.2 เฝ้าดู traffic ระหว่าง rollout

**Terminal 2:** ยิง request ทุก 0.5 วินาที
```bash
# -s ไม่โชว์ progress, -m 1 timeout 1 วินาที
# || echo ... จะทำงานเมื่อ curl fail (exit code ไม่ใช่ 0)
while true; do curl -s -m 1 localhost:30080 || echo "FAILED"; sleep 0.5; done
```

**Terminal 3 (ถ้ามี):** `kubectl get pods -l app=demo-web -w`

### 11.3 อัปเดตแบบ declarative (แก้ YAML แล้ว apply)

```bash
# sed -i แก้ไฟล์ในที่ (in-place): s/เดิม/ใหม่/
sed -i 's/demo-web:v1/demo-web:v2/' deploy.yaml

# ดูว่าแก้อะไรไป
git diff deploy.yaml

# ดูว่าถ้า apply แล้ว cluster จะเปลี่ยนอะไร (ยังไม่เปลี่ยนจริง)
kubectl diff -f deploy.yaml

kubectl apply -f deploy.yaml

# บันทึกเหตุผลของการเปลี่ยนครั้งนี้ไว้ใน history
kubectl annotate deployment/demo-web-deployment kubernetes.io/change-cause="upgrade to v2: add X-Pod-Name header"

# รอจน rollout เสร็จ (คำสั่งนี้ block จนเสร็จ เหมาะใช้ใน CI/CD)
kubectl rollout status deployment/demo-web-deployment
```

ใน Terminal 2 ข้อความจะค่อยๆ เปลี่ยนจาก v1 เป็น "version 2" โดยมีช่วงหนึ่งที่ v1 กับ v2 สลับกัน

### 11.4 เกิดอะไรขึ้นข้างใน

```bash
kubectl get rs -l app=demo-web
```

```
NAME                  DESIRED   CURRENT   READY
demo-web-deployment-5d8f...      0         0         0      ← ReplicaSet ของ v1 (เก็บไว้เผื่อ rollback)
demo-web-deployment-7c9b...      2         2         2      ← ReplicaSet ของ v2
```

- เมื่อ Pod template เปลี่ยน Deployment จะสร้าง **ReplicaSet ใหม่** (ชื่อท้ายคือ `pod-template-hash`)
- แล้วค่อยๆ scale RS ใหม่ขึ้นและ RS เก่าลง ตาม strategy `RollingUpdate`
- ค่า default: `maxSurge: 25%` (ปัดขึ้น = 1 Pod) และ `maxUnavailable: 25%` (ปัดลง = 0 Pod)
- เมื่อ replicas เป็น 2 แปลว่า "สร้างใหม่เพิ่มได้ทีละ 1 และห้ามมี Pod ที่ไม่พร้อมแม้แต่ตัวเดียว"

> ถ้าใน Terminal 2 เห็น `FAILED` แวบหนึ่ง แปลว่ามี request ไปตกที่ Pod ที่กำลังปิดตัว
> zero-downtime ที่แท้จริงต้องใช้ `readinessProbe` + graceful shutdown ซึ่งจะเรียนใน Module 03 และ 05

### 11.5 ดู load balancing ด้วย header `X-Pod-Name`

```bash
# -I ขอแค่ header  |  grep -i ค้นหาแบบไม่สนตัวพิมพ์เล็ก/ใหญ่
curl -sI localhost:30080 | grep -i x-pod-name

# ยิง 20 ครั้งแล้วนับว่าแต่ละ Pod ได้กี่ครั้ง
# sort เรียงบรรทัดที่เหมือนกันให้อยู่ติดกัน แล้ว uniq -c นับจำนวน
for i in $(seq 20); do curl -sI localhost:30080 | grep -i x-pod-name; done | sort | uniq -c
```

ผลควรกระจายไปทั้ง 2 Pod (ไม่จำเป็นต้องเท่ากัน เพราะ kube-proxy สุ่มเลือก)

### 11.6 Rollout history และ Rollback

```bash
kubectl rollout history deployment/demo-web-deployment
kubectl rollout history deployment/demo-web-deployment --revision=2

# ย้อนกลับไป revision ก่อนหน้า
kubectl rollout undo deployment/demo-web-deployment
kubectl rollout status deployment/demo-web-deployment

# เช็คว่ากลับเป็น v1 จริง: ไม่มี header X-Pod-Name แล้ว
curl -sI localhost:30080 | grep -i x-pod-name || echo "no header -> v1"

# history: revision 1 หายไปและกลายเป็น revision 3 (undo = เอา template เก่ามาเป็น revision ใหม่)
kubectl rollout history deployment/demo-web-deployment
```

### 11.7 ⚠️ กับดักของ `rollout undo` ในงานจริง: drift

ตอนนี้ **cluster รัน v1** แต่ **`deploy.yaml` ยังเขียนว่า v2**

```bash
kubectl diff -f deploy.yaml   # จะเห็นว่าไม่ตรงกัน
```

ถ้าเพื่อนในทีม `kubectl apply -f deploy.yaml` อีกครั้ง v2 ที่พังจะกลับมา
**ในงานจริง:** `rollout undo` ใช้หยุดเลือดตอนเกิดเหตุ แล้วต้องตามไป revert ใน git ให้ตรงกันเสมอ (GitOps ใน Module 13 แก้ปัญหานี้)

```bash
# คืน deploy.yaml ให้ตรงกับ cluster (กลับเป็น v1 ตามที่ commit ไว้)
git checkout deploy.yaml
kubectl diff -f deploy.yaml   # ไม่มี output = ตรงกันแล้ว
```

### 11.8 อีกวิธี: imperative `set image`

```bash
# <container-name>=<image>  ชื่อ container คือ "web" ตามใน deploy.yaml
kubectl set image deployment/demo-web-deployment web=demo-web:v2
```

เร็วดี แต่ทำให้ YAML ใน git ไม่ตรงกับ cluster ทันที ให้ใช้เฉพาะตอนทดลองหรือเหตุฉุกเฉิน
**ในทีมจริงให้แก้ YAML แล้ว apply (declarative)**

---

## 12. 🐧 Linux ที่ใช้ใน Module นี้

| คำสั่ง | ความหมาย |
|---|---|
| `pwd` | ดูว่าอยู่โฟลเดอร์ไหน |
| `cat file` | แสดงเนื้อหาไฟล์ |
| `$(command)` | command substitution: เอา output มาใช้เป็นค่า |
| `VAR=value` / `echo $VAR` | ตั้งและอ่านตัวแปรใน shell (ไม่มีช่องว่างรอบ `=`) |
| `a \| b` | pipe: ส่ง output ของ a เป็น input ของ b |
| `head -n 1`, `tail -n 10` | เอาบรรทัดแรก / 10 บรรทัดสุดท้าย |
| `grep -i word` | กรองบรรทัดที่มีคำนั้น (`-i` ไม่สนตัวพิมพ์เล็ก/ใหญ่) |
| `sort \| uniq -c` | เรียงแล้วนับบรรทัดซ้ำ |
| `sed -i 's/a/b/' file` | แทนที่ข้อความในไฟล์ |
| `cmd1 \|\| cmd2` | ถ้า cmd1 fail ให้รัน cmd2 |
| `for i in $(seq 20); do ...; done` | วนลูป 20 รอบ |
| `while true; do ...; sleep 0.5; done` | วนไม่รู้จบ (ออกด้วย `Ctrl+C`) |
| `curl -s -I -m 1` | silent, ขอแค่ header, timeout 1 วินาที |
| `ss -tln` | ดู TCP port ที่เครื่องกำลัง listen |
| `docker exec <container> <cmd>` | รันคำสั่งใน container (ในที่นี้คือใน kind node) |

---

## 13. แบบฝึกหัดและ Checklist

ไปที่ [`exercises.md`](./exercises.md) ให้ลองทำเองก่อน แล้วค่อยเปิดเฉลย

---

## 14. การลบทรัพยากรเมื่อเลิกใช้งาน

```bash
# ลบเฉพาะแอปพลิเคชันที่สร้างจากไฟล์ deploy.yaml
kubectl delete -f deploy.yaml

# ลบคลัสเตอร์ kind ทั้งหมดเพื่อคืน RAM และ CPU ให้เครื่อง
kind delete cluster --name demo-lab-01
```

> ลบ cluster แล้ว context `kind-demo-lab-01` จะหายไป current-context อาจว่างหรือถูกสลับไปชี้ cluster อื่น (เช่น k3d)
> ให้เช็ค `kubectl config current-context` ทุกครั้งก่อนใช้งาน