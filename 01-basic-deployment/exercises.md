# Module 01: แบบฝึกหัดและ Checklist

**กติกา**
1. **ทำนายก่อนรัน**: เขียนคำตอบสั้นๆ ว่าคิดว่าจะเกิดอะไร แล้วค่อยรันคำสั่ง
2. ลองทำเองให้สุดก่อน แล้วค่อยกดเปิด "เฉลย"
3. ก่อนเริ่ม: `kubectl config current-context` ต้องได้ `kind-demo-lab-01` และ `kubectl get pods` ต้องเห็น `demo-web-deployment-...` 2 ตัว

ถ้า cluster พังจนไปต่อไม่ได้ ให้เริ่มใหม่ด้วยคำสั่งนี้
```bash
kubectl apply -f deploy.yaml && kubectl rollout status deployment/demo-web-deployment
```

---

## ส่วน A: คำถามทบทวน (ตอบปากเปล่า ไม่ต้องรันคำสั่ง)

**A1.** ถ้าลบ Pod ของ `demo-web` ทิ้ง 1 ตัว component ไหนใน cluster เป็นคนสร้างตัวใหม่ และมันรู้ได้อย่างไรว่าต้องสร้าง

<details><summary>เฉลย</summary>

ReplicaSet controller ซึ่งรันอยู่ใน `kube-controller-manager` บน control-plane
มัน watch API server อยู่ตลอด เห็นว่า desired (`replicas: 2`) ไม่เท่ากับ actual (1) จึงสร้าง Pod object ใหม่
จากนั้น `kube-scheduler` เลือก node ให้ แล้ว `kubelet` บน node นั้นสั่ง container runtime (containerd) ให้รัน container
กระบวนการทั้งหมดนี้คือ reconciliation loop

</details>

**A2.** ถ้าเปลี่ยน image เป็น `demo-web:latest` และลบบรรทัด `imagePullPolicy` ออก บน kind จะเกิดอะไรขึ้น เพราะอะไร

<details><summary>เฉลย</summary>

Pod จะติด `ErrImagePull` แล้วเป็น `ImagePullBackOff`
ถ้าไม่ระบุ `imagePullPolicy` และ tag เป็น `latest` (หรือไม่ระบุ tag) ค่า default จะเป็น `Always`
kubelet จึงพยายาม pull `docker.io/library/demo-web:latest` จาก Docker Hub ซึ่งไม่มีอยู่ ทั้งที่ image ถูก `kind load` ไว้ใน node แล้ว

ถ้าใช้ tag อื่น เช่น `v1` ค่า default จะเป็น `IfNotPresent`
นี่เป็นอีกเหตุผลที่ไม่ควรใช้ `latest`: ดูไม่ออกว่ารัน version ไหน และ rollback ไม่ได้ (คำถามสัมภาษณ์ข้อ 8)

</details>

**A3.** Service `demo-web-svc` รู้ได้อย่างไรว่าต้องส่ง traffic ไป Pod ไหน

<details><summary>เฉลย</summary>

จาก `spec.selector: app: demo-web`
EndpointSlice controller จะหา Pod ที่มี label ตรงกับ selector **และพร้อมรับ traffic (Ready)** แล้วเขียน IP ของ Pod เหล่านั้นลง EndpointSlice
จากนั้น `kube-proxy` บนทุก node อ่าน EndpointSlice แล้วตั้ง rule (iptables/nftables) ให้ traffic กระจายไปที่ IP เหล่านั้น
ดูได้ด้วย `kubectl describe svc demo-web-svc` (บรรทัด `Endpoints`) หรือ `kubectl get endpointslices -l kubernetes.io/service-name=demo-web-svc`

</details>

**A4.** ทำไมการทดสอบด้วย `kubectl port-forward svc/demo-web-svc 8080:80` ถึงพิสูจน์ไม่ได้ว่า NodePort ใช้งานได้

<details><summary>เฉลย</summary>

`port-forward` วิ่งผ่าน API server ไปหา kubelet แล้วต่อตรงเข้า **Pod ตัวเดียว** (kubectl ใช้ Service แค่หาว่าจะต่อ Pod ไหน)
เส้นทางนี้ไม่ผ่าน port 30080 ไม่ผ่าน kube-proxy และไม่ load balance
ถ้า NodePort ตั้งผิด (เช่นไม่ได้ map port ใน kind) `port-forward` ก็ยังใช้ได้ตามปกติ

</details>

**A5.** หลังรัน `kubectl rollout undo` แล้ว ทำไมต้องกลับไปแก้ `deploy.yaml` ใน git ด้วย

<details><summary>เฉลย</summary>

`undo` แก้ที่ cluster อย่างเดียว ไฟล์ใน git ยังเป็น version ที่พัง ทำให้เกิด **drift** (cluster ไม่ตรงกับ source of truth)
ใครก็ตามที่ `kubectl apply -f deploy.yaml` ครั้งถัดไป หรือ CI/CD ที่ deploy รอบหน้า จะนำ version ที่พังกลับมาอีก

</details>

---

## ส่วน B: ลงมือทำ

### B1. ลบ Pod ทั้งหมดพร้อมกัน

```bash
kubectl delete pods -l app=demo-web
```

**ทำนายก่อนรัน:** app จะล่มไหม ถ้าล่มจะนานแค่ไหน
**วิธีสังเกต:** เปิดลูป `while true; do curl -s -m 1 localhost:30080 || echo "FAILED"; sleep 0.5; done` ใน terminal อื่นไว้ก่อน

<details><summary>เฉลย</summary>

ReplicaSet สร้าง Pod ใหม่ 2 ตัวทันที แต่ **มี downtime สั้นๆ** (เห็น `FAILED` อยู่ช่วงหนึ่ง) เพราะ Pod เก่าหายไปพร้อมกันทั้งหมดก่อนที่ Pod ใหม่จะพร้อม

ต่างจาก rolling update ที่เคารพ `maxUnavailable` การลบ Pod ด้วยมือไม่มีอะไรป้องกันให้
ในงานจริงถ้าจะ restart ทุก Pod ให้ใช้ `kubectl rollout restart deployment/demo-web-deployment` ซึ่งทำทีละตัวตาม strategy

</details>

---

### B2. ลบ ReplicaSet (ไม่ใช่ Deployment)

```bash
kubectl get rs -l app=demo-web     # จดชื่อ RS ที่ DESIRED = 2 และชื่อ Pod ไว้
kubectl delete rs <ชื่อ RS ที่ DESIRED=2>
kubectl get rs,pods -l app=demo-web
```

**ทำนาย:** RS จะกลับมาไหม ชื่อเดิมหรือชื่อใหม่ แล้ว Pod ล่ะ

<details><summary>เฉลย</summary>

- Deployment controller สร้าง RS กลับมาใหม่ **ชื่อเดิม** เพราะชื่อ RS มาจาก `pod-template-hash` ซึ่งคำนวณจาก Pod template ที่ไม่ได้เปลี่ยน
- Pod ได้ **ชื่อใหม่** เพราะ Pod เก่าถูกลบตาม RS ไปด้วย (cascading delete)
  K8s รู้ว่า Pod เป็นของ RS ไหนจาก `metadata.ownerReferences` ลองดูได้ด้วย `kubectl get pod <ชื่อ> -o yaml | grep -A5 ownerReferences`

ลำดับความเป็นเจ้าของคือ Deployment → ReplicaSet → Pod ใครอยู่ข้างบนจะคอยสร้างของข้างล่างกลับมาเสมอ

</details>

---

### B3. Imperative กับ Declarative ชนกัน

```bash
kubectl scale deployment demo-web-deployment --replicas=5
kubectl get pods -l app=demo-web
kubectl apply -f deploy.yaml
kubectl get pods -l app=demo-web
```

**ทำนาย:** หลัง `apply` จะเหลือ Pod กี่ตัว

<details><summary>เฉลย</summary>

เหลือ **2 ตัว** เพราะ `deploy.yaml` เขียนว่า `replicas: 2` การ apply จึงเขียนทับค่าที่ `scale` ไว้

**บทเรียน:** สิ่งที่แก้ด้วยคำสั่ง imperative จะหายไปเมื่อมีคน apply YAML
ในงานจริงถ้าใช้ HPA คุมจำนวน Pod มักลบ field `replicas` ออกจาก YAML ไม่ให้ชนกัน (Module 09)

</details>

---

### B4. 💥 ทำพัง: Rollout ไป image ที่ไม่มีอยู่

```bash
kubectl set image deployment/demo-web-deployment web=demo-web:v3   # v3 ไม่เคย build และไม่เคย load
kubectl rollout status deployment/demo-web-deployment              # จะค้าง กด Ctrl+C ได้
```

ตอบคำถามต่อไปนี้
1. Pod ใหม่อยู่ในสถานะอะไร หาสาเหตุจากคำสั่งไหน
2. `curl localhost:30080` ยังใช้ได้ไหม เพราะอะไร
3. ถ้าปล่อยไว้ 10 นาที K8s จะ rollback ให้เองไหม
4. แก้กลับอย่างไร

<details><summary>เฉลย</summary>

1. `ErrImagePull` แล้วเปลี่ยนเป็น `ImagePullBackOff` หาสาเหตุด้วย `kubectl describe pod <ชื่อ pod ใหม่>` แล้วดูส่วน **Events** ท้ายสุด
   จะเห็น `Failed to pull image "demo-web:v3"` ... `docker.io/library/demo-web:v3` ... not found / pull access denied
2. **ยังใช้ได้** เพราะ `maxUnavailable` = 0 (25% ของ 2 ปัดลง) K8s จึงไม่ลบ Pod เก่าจนกว่า Pod ใหม่จะ Ready ซึ่งไม่มีวัน Ready
   นี่คือเหตุผลที่ rolling update ปลอดภัยกว่าการลบแล้วสร้างใหม่
3. **ไม่** หลัง `progressDeadlineSeconds` (default 600 วินาที) Deployment แค่ขึ้น condition `ProgressDeadlineExceeded`
   (ดูได้ด้วย `kubectl describe deployment demo-web-deployment`) แต่ไม่ rollback ให้ ต้องให้คนหรือ CI/CD มาจัดการ
4. `kubectl rollout undo deployment/demo-web-deployment` (หรือ set image กลับเป็น v1/v2 ที่มีอยู่)

</details>

---

### B5. 💥 ทำพัง: Service หา Pod ไม่เจอ

```bash
# patch เปลี่ยน selector ให้พิมพ์ผิด
# ใช้ single quote ' ครอบ JSON เพื่อไม่ให้ shell ไปตีความ " ข้างใน
kubectl patch svc demo-web-svc -p '{"spec":{"selector":{"app":"demo-webb"}}}'
curl -m 2 localhost:30080
```

ภารกิจ: หาสาเหตุให้เจอ **โดยแกล้งทำเป็นไม่รู้ว่าแก้อะไรไป** แล้วแก้ให้กลับมาใช้ได้

<details><summary>คำใบ้</summary>

Pod ยัง Running อยู่ไหม แล้ว Service มี Endpoints หรือเปล่า

</details>

<details><summary>เฉลย</summary>

```bash
kubectl get pods -l app=demo-web          # Pod ยัง Running ปกติ แปลว่าปัญหาไม่ได้อยู่ที่ Pod
kubectl describe svc demo-web-svc         # Endpoints: <none>  ← ต้นเหตุ
kubectl get endpointslices -l kubernetes.io/service-name=demo-web-svc   # ENDPOINTS <unset>

# เทียบ selector ของ Service กับ label ของ Pod
kubectl get svc demo-web-svc -o jsonpath='{.spec.selector}'; echo
kubectl get pods --show-labels
```

selector `app=demo-webb` ไม่ตรงกับ label ของ Pod `app=demo-web` จึงไม่มี endpoint
`curl` จะได้ `Connection refused` เพราะ kube-proxy ตั้ง rule ให้ reject traffic ของ Service ที่ไม่มี endpoint

แก้: `kubectl apply -f deploy.yaml` เพราะ YAML ใน git ถูกต้องอยู่แล้ว apply จึงคืนค่าให้

**Service ไม่ทำงาน ให้ดู Endpoints ก่อนเสมอ** เป็นปัญหาอันดับต้นๆ ในงานจริง (Module 06 และ 08)

</details>

---

### B6. 🐧 Linux: Pod บน worker ไหนก็ได้รับ traffic

```bash
kubectl scale deployment demo-web-deployment --replicas=4
kubectl get pods -l app=demo-web -o wide     # ดูคอลัมน์ NODE
```

ตอนนี้ cluster ต้องรัน v2 อยู่ (ถ้าไม่ใช่ให้ `kubectl set image deployment/demo-web-deployment web=demo-web:v2`)
ให้เขียน one-liner ที่ยิง 40 request ไปที่ `localhost:30080` แล้วนับว่าแต่ละ Pod ได้กี่ครั้ง จากนั้นตอบคำถาม: Pod ที่อยู่บน `demo-lab-01-worker2` ได้รับ traffic ไหม ทั้งที่เรา map port 30080 ไว้แค่บน control-plane

<details><summary>เฉลย</summary>

```bash
for i in $(seq 40); do curl -sI localhost:30080 | grep -i x-pod-name; done | sort | uniq -c
```

ได้รับ traffic ทุก Pod เพราะ kube-proxy บน control-plane ส่งต่อ traffic ไปยัง Pod บน node อื่นได้
(ค่า default `externalTrafficPolicy: Cluster`)

เสร็จแล้วคืนค่า: `kubectl apply -f deploy.yaml`

</details>

---

### B7. ⭐ Bonus: Node ล่ม

```bash
kubectl get pods -l app=demo-web -o wide          # ดูว่า Pod อยู่ node ไหน
docker stop demo-lab-01-worker2                       # จำลอง node ดับ
kubectl get nodes -w                               # รอดูสถานะ node (Ctrl+C ออก)
kubectl get pods -l app=demo-web -o wide -w        # รอดู Pod ประมาณ 5-6 นาที
```

**ทำนาย:** Pod บน worker2 จะถูกสร้างใหม่บน node อื่นทันทีไหม

<details><summary>เฉลย</summary>

**ไม่ทันที** โดยมีลำดับเหตุการณ์ดังนี้
1. ประมาณ 40-50 วินาที node เปลี่ยนเป็น `NotReady` (ตาม `node-monitor-grace-period`)
2. Pod บนนั้นยังแสดงสถานะเดิม เพราะไม่มี kubelet รายงานผลแล้ว
3. หลังจากนั้นราว **5 นาที** Pod ถูก evict แล้ว ReplicaSet สร้างตัวใหม่บน node ที่เหลือ
   ที่ใช้เวลา 5 นาทีเพราะทุก Pod ได้ toleration `node.kubernetes.io/unreachable` พร้อม `tolerationSeconds: 300` เป็นค่า default
   (ดูได้ด้วย `kubectl get pod <ชื่อ> -o yaml | grep -A4 tolerations`)
4. Pod เก่าค้างในสถานะ `Terminating` จนกว่า node จะกลับมา

**บทเรียน:** ช่วง 5 นาทีนั้นถ้า replicas = 1 แล้ว Pod อยู่บน node ที่ล่ม app จะล่มทั้งหมด
production จึงต้องมี replicas ≥ 2 และกระจาย Pod ไว้หลาย node (Module 09)

คืนค่า: `docker start demo-lab-01-worker2` แล้วรอ `kubectl get nodes` จนเป็น Ready

</details>

---

## ส่วน C: Checklist ท้าย Module 01

ติ๊กได้เมื่อ **ทำ/อธิบายได้โดยไม่เปิดเอกสาร**

- [ ] สร้าง kind cluster จาก config file และอธิบายได้ว่า kind node คือ Docker container
- [ ] อธิบายได้ว่าทำไมต้อง `kind load docker-image` และ `imagePullPolicy` มีผลอย่างไร
- [ ] เช็คและสลับ context ได้ และมีนิสัยเช็คก่อน `apply`/`delete`
- [ ] เขียน Deployment + Service (NodePort) แบบง่ายได้เอง
- [ ] อธิบายความต่างของ `port-forward` กับ NodePort ได้
- [ ] อธิบายความสัมพันธ์ Deployment → ReplicaSet → Pod และ reconciliation loop ได้
- [ ] ทำ rolling update ด้วยการแก้ YAML ดู `rollout status/history` และ `undo` ได้
- [ ] อธิบายได้ว่า `undo` แล้วทำไมต้องแก้ git ตาม (drift)
- [ ] เห็น Service ไม่ทำงานแล้วรู้ว่าต้องดู Endpoints ก่อน

### เชื่อมกับ Job-Readiness Checklist (ใน `CURRICULUM.md`)

| ข้อใน Checklist | Module 01 ครอบคลุม |
|---|---|
| Rolling update และ rollback ได้ | ✅ พื้นฐาน (ส่วนลึกเรื่อง strategy, probes และ zero-downtime อยู่ใน Module 03) |
| ใช้ `port-forward`, `exec`, `logs` ได้คล่อง | 🟡 `port-forward`, `logs` แล้ว (`exec` ใน Module 02) |
| Debug `ImagePullBackOff` ได้ | 🟡 เจอแล้วใน B4 (ฝึกเต็มใน Module 08) |
| คำถามสัมภาษณ์ข้อ 1, 2, 8 | 🟡 ตอบได้บางส่วน: Deployment/RS/Pod, NodePort, `latest` |
