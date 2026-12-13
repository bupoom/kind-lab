# kubectl Lecture & Cheatsheet — kind lab (demo-web)

Dec 8, 2026 · @nutraphee

## 1. kind cluster และ context

ใน kind ทุก node ของ cluster คือ Docker container หนึ่งตัว ส่วน kubectl คุยกับ cluster ผ่าน API server ที่อยู่ใน control-plane container เท่านั้น

cluster `demo-lab-01` ประกอบด้วย 3 container:

- `demo-lab-01-control-plane` รัน API server, etcd, scheduler และ CoreDNS
- `demo-lab-01-worker` รัน Pod ของแอป
- `demo-lab-01-worker2` รัน Pod ของแอป

ดูได้ด้วย `docker ps` ทุก container เหล่านี้คือเครื่องจำลองของ cluster ทั้งหมด

### ผลลัพธ์ของ `kubectl cluster-info`

```text
Kubernetes control plane is running at https://127.0.0.1:45621
CoreDNS is running at https://127.0.0.1:45621/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

- API server ฟังอยู่ที่ port 6443 ภายใน control-plane container kind map port นี้ออกมาเป็น port สุ่มบนเครื่องเรา (ที่นี่คือ 45621) และผูกไว้กับ 127.0.0.1 เท่านั้น เครื่องอื่นในเครือข่ายจึงเข้าไม่ได้
- kind เขียนที่อยู่นี้ลงใน `~/.kube/config` ให้อัตโนมัติ kubectl จึงรู้ว่าต้องส่งคำสั่งไปที่ไหน
- บรรทัด CoreDNS ไม่ได้แปลว่า DNS เปิดออกมาที่ host แต่เป็น URL ที่ proxy ผ่าน API server เข้าไปยัง Service `kube-dns` ใน namespace `kube-system`
- สรุปคือ cluster ทำงานปกติ

### คำสั่ง

```bash
kind get clusters                          # รายชื่อ cluster ของ kind
docker ps                                  # node ทั้งหมดคือ container
docker port demo-lab-01-control-plane      # ดูว่า 6443 ถูก map ออกมาเป็น port ไหน

kubectl config get-contexts                # context ทั้งหมดใน kubeconfig
kubectl config current-context             # context ที่ใช้อยู่ = kind-demo-lab-01
kubectl config use-context kind-demo-lab-01

kubectl cluster-info
kubectl get nodes -o wide
```

## 2. Image กับ kind

`kind load docker-image` คัดลอก image จาก Docker บนเครื่องเราไปไว้ใน **ทุก node** ของ cluster (control-plane และ worker ทั้งสองตัว) ไม่ได้ไปอยู่ที่ control-plane ตัวเดียว

### ขั้นตอนที่เกิดขึ้นจริง

1. kind สั่ง `docker save demo-web:v1` เพื่อแพ็ก image ออกมาเป็น tar
2. kind ส่ง tar นั้นเข้าไปในแต่ละ node container
3. ใน node แต่ละตัวจะ import ด้วย `ctr -n k8s.io images import` เข้าไปใน **containerd** ซึ่งเป็น container runtime ของ node (node ของ kind ไม่ได้ใช้ Docker ข้างใน)
4. ไฟล์จริงอยู่ที่ `/var/lib/containerd` ภายในแต่ละ node container ซึ่งบนเครื่องเราคือพื้นที่ของ Docker container/volume ของ node นั้น

เหตุผลที่ต้องอยู่ทุก node คือ kubelet บน node ที่ Pod ถูก schedule ไป จะหา image จาก containerd ของ node ตัวเองเท่านั้น

```bash
kind load docker-image demo-web:v1 --name demo-lab-01
kind load docker-image demo-web:v1 --name demo-lab-01 --nodes demo-lab-01-worker   # load เฉพาะบาง node

# ตรวจว่า image อยู่ใน node แล้ว
docker exec -it demo-lab-01-worker crictl images | grep demo-web
docker exec -it demo-lab-01-control-plane crictl images | grep demo-web
```

### ถ้า apply โดยยังไม่ได้ load image

1. kubelet ไม่พบ `demo-web:v1` ใน containerd ของ node จึงพยายาม pull จาก registry
2. ชื่อที่ไม่มี registry นำหน้าจะถูกตีความเป็น `docker.io/library/demo-web:v1` ซึ่งไม่มีอยู่จริง
3. Pod ขึ้น `ErrImagePull` จากนั้นเปลี่ยนเป็น `ImagePullBackOff`
4. kubelet ยังลองใหม่เรื่อยๆ แบบ backoff (10s, 20s, 40s … ไม่เกิน 5 นาทีต่อรอบ)
5. เมื่อ `kind load` ภายหลัง การลองครั้งถัดไปจะเจอ image แล้ว Pod เปลี่ยนเป็น `Running` เองโดยไม่ต้องลบ Pod

Pod `demo-web-76ffd9c8c4-*` ใน lab นี้ติด `ImagePullBackOff` อยู่ 23 นาที แล้วกลายเป็น `Running` หลัง load image ตรงตามขั้นตอนข้างบน ถ้าไม่อยากรอรอบ backoff ใช้ `kubectl rollout restart deployment/<name>`

`imagePullPolicy` ที่เกี่ยวข้อง:

| ค่า | พฤติกรรม | เหมาะกับ kind? |
| --- | --- | --- |
| `IfNotPresent` | ใช้ image ใน node ถ้ามี ไม่มีค่อย pull | ใช่ |
| `Never` | ใช้เฉพาะ image ใน node ไม่ pull เลย ถ้าไม่มีจะขึ้น `ErrImageNeverPull` | ใช่ |
| `Always` | pull ทุกครั้ง (ค่า default ถ้า tag เป็น `latest`) | ไม่ เพราะ pull ไม่สำเร็จ |

## 3. Declarative: apply, diff, delete

`kubectl apply` ทำงานแบบ declarative: เราบอกสถานะที่ต้องการในไฟล์ แล้ว Kubernetes ปรับ cluster ให้ตรงกับไฟล์ ทุก object ระบุตัวตนด้วย **kind + namespace + metadata.name**

### apply ไฟล์เดิมซ้ำ

apply ซ้ำได้ปลอดภัย (idempotent) kubectl เทียบไฟล์กับของที่รันอยู่ แล้วแก้เฉพาะส่วนที่ต่าง

- ไม่มีอะไรเปลี่ยน → `unchanged` เช่น `service/demo-web-svc unchanged`
- มีบางค่าเปลี่ยน → `configured`
- ยังไม่มี object ชื่อนี้ → `created`

ต่างจาก `kubectl create -f` ที่รันรอบสองแล้ว error `AlreadyExists`

### เปลี่ยน metadata.name แล้ว apply

ชื่อใหม่ = object ใหม่ Kubernetes ไม่รู้ว่าเป็นตัวเดียวกับของเดิม จึงสร้าง `demo-web-deployment` ขึ้นมาเพิ่ม และ Deployment `demo-web` ตัวเดิมยังรันต่อพร้อม Pod 2 ตัวของมัน

ผลเพิ่มเติม: Service เลือก Pod จาก label `app=demo-web` ซึ่งทั้งสอง Deployment ใช้เหมือนกัน ตอนนี้ Service จึงกระจาย traffic ไป 4 Pod จาก 2 Deployment

วิธีแก้และนิสัยที่ควรใช้:

```bash
# ลบตัวเก่าที่ค้างอยู่
kubectl delete deployment demo-web

# ครั้งหน้า: ลบด้วยไฟล์เดิมก่อน แล้วค่อยเปลี่ยนชื่อและ apply ใหม่
kubectl delete -f deploy.yaml
# แก้ metadata.name
kubectl apply -f deploy.yaml
```

`kubectl delete -f` ลบตามชื่อที่เขียนอยู่ในไฟล์ **ตอนนั้น** ถ้าแก้ชื่อในไฟล์ไปแล้ว คำสั่งนี้จะลบไม่โดนตัวเก่า

### คำสั่ง

```bash
kubectl apply -f deploy.yaml               # สร้างหรืออัปเดตตามไฟล์
kubectl apply -f .                         # apply ทุกไฟล์ในโฟลเดอร์
kubectl diff -f deploy.yaml                # ดูว่าจะเปลี่ยนอะไรก่อน apply จริง
kubectl apply -f deploy.yaml --dry-run=server   # ให้ API server ตรวจไฟล์โดยไม่สร้างจริง

kubectl delete -f deploy.yaml              # ลบทุก object ที่อยู่ในไฟล์
kubectl delete deployment demo-web         # ลบตาม type + name
kubectl delete pods -l app=demo-web        # ลบตาม label (Deployment จะสร้างใหม่ทดแทน)

kubectl get deploy,rs,pods,svc             # เช็กว่าเหลืออะไรค้างอยู่
```

## 4. Name, Label, Selector และ pod-template-hash

`metadata.name` กับ label เป็นคนละเรื่องกัน ในไฟล์นี้บังเอิญใช้คำว่า `demo-web` เหมือนกันตามธรรมเนียม แต่ตั้งเป็นคำอื่นก็ได้

| สิ่งนี้ | คืออะไร | ใครใช้ | ใช้ตอนไหน |
| --- | --- | --- | --- |
| `metadata.name` | ชื่อเฉพาะของ object (เหมือนชื่อไฟล์) ซ้ำไม่ได้ใน kind + namespace เดียวกัน | เรา ผ่าน kubectl | `kubectl get deploy demo-web`, `kubectl delete svc demo-web-svc` |
| `template.metadata.labels` | ป้าย key=value ที่ติดให้ Pod ทุกตัวที่ Deployment สร้าง | Kubernetes ตอนสร้าง Pod | Pod ทุกตัวได้ `app=demo-web` |
| `spec.selector.matchLabels` (Deployment) | เงื่อนไขว่า Deployment ดูแล Pod ตัวไหน | ReplicaSet controller | นับว่ามี Pod ครบ `replicas` หรือยัง |
| `spec.selector` (Service) | เงื่อนไขว่า Service ส่ง traffic ไป Pod ตัวไหน | EndpointSlice controller | อัปเดตรายชื่อ IP ของ Pod ให้ Service |

กฎสำคัญ: `selector.matchLabels` ของ Deployment **ต้องตรงกับ** `template.metadata.labels` ไม่อย่างนั้น API server จะปฏิเสธ ส่วน selector ของ Service ไม่ผูกกับ Deployment เลย มันหา Pod ทุกตัวที่มี label ตรง

ตัวอย่างที่เปลี่ยนชื่อให้ต่างกัน เพื่อให้เห็นว่าอะไรต้องตรงกับอะไร:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deploy            # ชื่อ object ใช้กับ kubectl get/delete
spec:
  selector:
    matchLabels:
      tier: hello            # (A) Deployment ดูแล Pod ที่มี tier=hello
  template:
    metadata:
      labels:
        tier: hello          # (B) ติดป้ายให้ Pod ต้องตรงกับ (A)
    spec:
      containers:
        - name: web          # ชื่อ container ใช้กับ set image / logs -c
          image: demo-web:v1
---
apiVersion: v1
kind: Service
metadata:
  name: my-svc               # ชื่อ Service = ชื่อ DNS ใน cluster
spec:
  selector:
    tier: hello              # (C) ส่ง traffic ไป Pod ที่มี label ตรงกับ (B)
```

### pod-template-hash (เลข `76ffd9c8c4`)

`76ffd9c8c4` ไม่ใช่เลขของ image แต่เป็น hash ของ `spec.template` ทั้งก้อน (image, port, label, env ฯลฯ) ชื่อแต่ละชั้นประกอบกันแบบนี้:

```text
Deployment   demo-web
ReplicaSet   demo-web-76ffd9c8c4          = ชื่อ Deployment + pod-template-hash
Pod          demo-web-76ffd9c8c4-l8vbn    = ชื่อ ReplicaSet + สุ่ม 5 ตัวอักษร
```

- ทั้ง `demo-web` และ `demo-web-deployment` ได้ hash เดียวกัน เพราะ template เหมือนกันทุกตัวอักษร (ต่างกันแค่ `metadata.name` ที่อยู่นอก template)
- เปลี่ยนอะไรก็ตามใน template เช่น image เป็น v2 → hash ใหม่ → ReplicaSet ใหม่ → เกิด rolling update
- เปลี่ยน `replicas` ไม่ทำให้ hash เปลี่ยน เพราะอยู่นอก template
- Kubernetes ติด label `pod-template-hash=76ffd9c8c4` ให้ Pod เพิ่มเอง เพื่อแยกว่า Pod ไหนเป็นของ ReplicaSet รุ่นไหน

### คำสั่ง

```bash
kubectl get pods --show-labels             # ดู label ทุกตัว รวม pod-template-hash
kubectl get pods -l app=demo-web           # กรองด้วย label selector
kubectl get pods -l 'app in (demo-web,api)'
kubectl get pods -L app                    # แสดง label app เป็นคอลัมน์
kubectl get rs                             # ReplicaSet และ hash ของแต่ละรุ่น
kubectl label pod <pod> env=lab            # เพิ่ม label
kubectl label pod <pod> env-               # ลบ label
kubectl get pod <pod> -o jsonpath='{.metadata.ownerReferences[0].name}'   # Pod นี้เป็นของ ReplicaSet ไหน
```

## 5. ดูสถานะ: get, describe, events, logs

ลำดับที่ใช้จริง: `get` ดูภาพรวม → `describe` ดู Events ของตัวที่มีปัญหา → `logs` ดูสิ่งที่แอปพิมพ์ออกมา ปัญหาระดับ cluster (pull image ไม่ได้, schedule ไม่ได้) อยู่ใน Events ส่วนปัญหาของแอปอยู่ใน logs

### get

```bash
kubectl get pods                           # Pod ใน namespace default
kubectl get pods -A                        # ทุก namespace (รวม kube-system)
kubectl get pods -o wide                   # IP และ node ที่ Pod อยู่
kubectl get pods -w                        # watch แบบ real-time
kubectl get deploy,rs,pods,svc             # หลาย type พร้อมกัน
kubectl get all                            # ทรัพยากรหลัก (ไม่ใช่ทุกอย่างจริง)
kubectl get pod <pod> -o yaml              # spec + status ฉบับเต็ม
kubectl get pods -o jsonpath='{.items[*].status.podIP}'
kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,IP:.status.podIP
kubectl get pods --sort-by=.metadata.creationTimestamp
```

### describe

```bash
kubectl describe pod <pod>                 # ส่วน Events ท้ายผลลัพธ์สำคัญที่สุด
kubectl describe deploy demo-web
kubectl describe svc demo-web-svc          # ดู Endpoints ว่ามี Pod IP หรือยัง
kubectl describe node demo-lab-01-worker   # ทรัพยากรและ Pod บน node
```

### events

```bash
kubectl get events --sort-by=.lastTimestamp
kubectl get events -w
kubectl get events --field-selector type=Warning
kubectl get events --field-selector involvedObject.name=<pod>
```

### logs

```bash
kubectl logs <pod>
kubectl logs -f <pod>                      # follow แบบ tail -f
kubectl logs <pod> --tail=50 --since=10m
kubectl logs <pod> -c web                  # เลือก container (กรณี Pod มีหลาย container)
kubectl logs <pod> --previous              # log ของ container รอบก่อนที่ crash
kubectl logs -l app=demo-web --prefix -f   # ทุก Pod ตาม label
kubectl logs deploy/demo-web               # เลือก Pod หนึ่งตัวของ Deployment
```

ทางลัดพิมพ์ชื่อ Pod: กด Tab หลัง `kubectl describe pod demo-web-` เพื่อ auto-complete (เปิดด้วย `source <(kubectl completion zsh)` หรือ `bash`) หรืออ้างผ่าน type เช่น `deploy/demo-web` แทนชื่อ Pod

## 6. Port ทุกชั้น และ port-forward

ใส่ 8080 ตั้งแต่แรกได้ แต่ต้องเลือกให้ถูกชั้น เพราะ request จาก localhost ต้องผ่าน port หลายชั้นกว่าจะถึง container แต่ละชั้นกำหนดคนละที่และมีกฎต่างกัน

| ชั้น | ค่าใน lab นี้ | กำหนดที่ | กฎ |
| --- | --- | --- | --- |
| hostPort (เครื่องเรา) | 30080 | `kind-config.yaml` → `extraPortMappings.hostPort` | เลขอะไรก็ได้ที่ว่าง แต่ตั้งได้ตอนสร้าง cluster เท่านั้น |
| nodePort | 30080 | Service → `nodePort` | ต้องอยู่ในช่วง 30000–32767 เปิดบนทุก node |
| port (Service) | 80 | Service → `port` | port ของ ClusterIP ใช้ใน cluster เช่น `http://demo-web-svc:80` |
| targetPort | 80 | Service → `targetPort` | ต้องตรงกับ port ที่แอปฟังจริง |
| containerPort | 80 | Deployment → `containerPort` | เป็นเอกสารประกอบ แอปต้องฟัง port นี้เอง |

&#91;embedded content: เส้นทาง port · NodePort (บน) และ port-forward (ล่าง)\]

แถวบนคือทางเข้าถาวรผ่าน NodePort ซึ่งต้องเตรียม port ไว้ตอนสร้าง cluster แถวล่างคือ port-forward ที่ข้าม hostPort และ NodePort ไปถึง Pod โดยตรง

### ถ้าอยากเข้าเว็บที่ localhost:8080 ตั้งแต่แรก

แก้ที่ `kind-config.yaml` เพราะ hostPort คือชั้นเดียวที่อยู่บนเครื่องเรา แล้วต้องสร้าง cluster ใหม่ (kind เพิ่ม port mapping ให้ cluster ที่รันอยู่ไม่ได้):

```yaml
      - containerPort: 30080   # nodePort ของ Service
        hostPort: 8080         # เปิดที่ localhost:8080
        protocol: TCP
```

ตั้ง `nodePort: 8080` ไม่ได้ เพราะอยู่นอกช่วง 30000–32767 ส่วน `port: 8080` ใน Service ตั้งได้ แต่มีผลแค่ใน cluster (`http://demo-web-svc:8080`) ไม่ได้เปิดออก localhost

### port-forward คืออะไร

`kubectl port-forward` เปิดอุโมงค์ชั่วคราวจากเครื่องเรา → API server → kubelet → Pod โดยไม่ผ่าน NodePort และ hostPort เลย จึงเลือก port ฝั่งเครื่องเราเป็นเลขอะไรก็ได้ตอนรันคำสั่ง ไม่ต้องวางแผนไว้ก่อนสร้าง cluster

- รูปแบบคือ `<port บนเครื่องเรา>:<port ฝั่ง cluster>` เช่น `8080:80` = localhost:8080 → port 80 ของ Service
- ทำงานเฉพาะตอนคำสั่งยังรัน (Ctrl+C แล้วหาย)
- แม้สั่ง `svc/...` ก็จะเลือก Pod เดียวแล้วค้างไว้ ไม่กระจาย load เหมาะกับ debug ไม่เหมาะกับให้คนอื่นใช้
- ใช้ได้แม้ Service เป็น ClusterIP ส่วน NodePort + extraPortMappings คือทางเข้าแบบถาวรของ kind

```bash
kubectl port-forward svc/demo-web-svc 8080:80          # ผ่าน Service
kubectl port-forward deploy/demo-web 8081:80           # ผ่าน Deployment
kubectl port-forward pod/<pod> 8082:80                 # เจาะ Pod ตัวเดียว
kubectl port-forward svc/demo-web-svc 8080:80 --address 0.0.0.0   # ให้เครื่องอื่นใน LAN เข้าได้ด้วย

kubectl get svc demo-web-svc               # ดู ClusterIP และ PORT(S) 80:30080/TCP
kubectl get endpointslices -l kubernetes.io/service-name=demo-web-svc   # Pod IP ที่ Service จะส่งไป
docker port demo-lab-01-control-plane      # port ที่ kind map ออกมาที่ host
```

## 7. DNS ใน cluster และ Pod ชั่วคราวสำหรับ debug

ใน cluster เรียก Service ด้วยชื่อได้ เพราะ CoreDNS แปลงชื่อ Service เป็น ClusterIP ให้ ชื่อ Service จึงเป็นที่อยู่คงที่ แม้ Pod IP จะเปลี่ยนทุกครั้งที่ Pod ถูกสร้างใหม่

### การแปลงชื่อทีละขั้น

1. ตอนสร้าง Pod kubelet เขียน `/etc/resolv.conf` ให้ ชี้ `nameserver` ไปที่ ClusterIP ของ Service `kube-dns` (ปกติ `10.96.0.10`) ซึ่งมี CoreDNS อยู่ข้างหลัง
2. ไฟล์เดียวกันมี `search default.svc.cluster.local svc.cluster.local cluster.local`
3. เมื่อเรียก `demo-web-svc` สั้นๆ resolver จะต่อ search domain ให้เป็น `demo-web-svc.default.svc.cluster.local`
4. CoreDNS ตอบ ClusterIP ของ `demo-web-svc`
5. เมื่อส่ง request ไป ClusterIP kube-proxy (กฎ iptables บน node) จะเปลี่ยนปลายทางเป็น Pod IP ตัวใดตัวหนึ่งใน EndpointSlice

รูปแบบชื่อเต็มคือ `<service>.<namespace>.svc.cluster.local` ถ้าเรียกข้าม namespace ต้องใส่อย่างน้อย `<service>.<namespace>` ชื่อนี้ใช้ได้เฉพาะใน cluster เท่านั้น เครื่องเราแปลงชื่อนี้ไม่ได้

### แยกส่วนคำสั่ง Pod ชั่วคราว

```bash
kubectl run tmp --rm -it --restart=Never --image=busybox -- wget -qO- http://demo-web-svc
```

| ส่วน | ความหมาย |
| --- | --- |
| `kubectl run tmp` | สร้าง Pod เดี่ยวชื่อ `tmp` (ไม่มี Deployment) |
| `--image=busybox` | image เล็กๆ ที่มี `wget`, `nslookup`, `sh` |
| `-it` | ต่อ terminal แบบ interactive เห็นผลลัพธ์ทันที |
| `--rm` | ลบ Pod ทิ้งเมื่อคำสั่งจบ |
| `--restart=Never` | ไม่ต้อง restart เมื่อคำสั่งจบ |
| `-- wget -qO- http://demo-web-svc` | คำสั่งที่รันใน Pod: ดึงหน้าเว็บจาก Service ด้วยชื่อ แล้วพิมพ์ออกหน้าจอ |

คำสั่งนี้ทดสอบทั้ง DNS และเครือข่ายภายใน cluster ในครั้งเดียว ถ้าได้ HTML กลับมาแปลว่าชื่อแปลงได้และ Service ส่งต่อถึง Pod ได้

### ลองสำรวจ DNS เอง

```bash
kubectl get svc -n kube-system kube-dns    # ClusterIP ของ DNS
kubectl get pods -n kube-system -l k8s-app=kube-dns   # Pod ของ CoreDNS

kubectl run tmp --rm -it --restart=Never --image=busybox -- sh
# ภายใน shell ของ Pod:
cat /etc/resolv.conf
nslookup demo-web-svc
nslookup demo-web-svc.default.svc.cluster.local
wget -qO- http://demo-web-svc
exit
```

### คำสั่ง debug อื่นๆ

```bash
kubectl exec -it <pod> -- sh               # เข้า shell ใน container ที่รันอยู่
kubectl exec <pod> -- cat /etc/resolv.conf # รันคำสั่งเดียวแล้วออก
kubectl cp <pod>:/etc/nginx/nginx.conf ./nginx.conf   # คัดลอกไฟล์ออกจาก Pod
kubectl debug -it <pod> --image=busybox --target=web  # แนบ container debug เข้า Pod ที่ไม่มี shell
```

## 8. Rollout: update และ rollback

เมื่อ template เปลี่ยน Deployment สร้าง ReplicaSet ใหม่ (hash ใหม่) แล้วค่อยๆ เพิ่ม Pod ใหม่พร้อมลด Pod เก่า เรียกว่า rolling update ReplicaSet เก่ายังเก็บไว้ที่ 0 replica เพื่อใช้ rollback

```bash
# 1) build และ load image ใหม่
docker build -t demo-web:v2 .
kind load docker-image demo-web:v2 --name demo-lab-01

# 2) แก้ image ใน deploy.yaml เป็น demo-web:v2 แล้ว apply (วิธีที่แนะนำ)
kubectl apply -f deploy.yaml
#    หรือสั่งตรงเพื่อทดลอง ("web" คือชื่อ container)
kubectl set image deployment/demo-web web=demo-web:v2

# 3) ติดตามผล
kubectl rollout status deployment/demo-web
kubectl get rs -l app=demo-web             # เห็น ReplicaSet เก่า (0) และใหม่ (2)

# 4) ประวัติและ rollback
kubectl annotate deployment/demo-web kubernetes.io/change-cause="upgrade to v2"   # ใส่เหตุผลให้ history
kubectl rollout history deployment/demo-web
kubectl rollout history deployment/demo-web --revision=2
kubectl rollout undo deployment/demo-web                  # กลับ revision ก่อนหน้า
kubectl rollout undo deployment/demo-web --to-revision=1

# อื่นๆ
kubectl rollout restart deployment/demo-web   # สร้าง Pod ใหม่ทั้งชุดโดยไม่เปลี่ยน spec
kubectl rollout pause deployment/demo-web
kubectl rollout resume deployment/demo-web
```

หลังใช้ `set image` หรือ `rollout undo` ไฟล์ `deploy.yaml` จะไม่ตรงกับ cluster แล้ว ใช้ `kubectl diff -f deploy.yaml` ตรวจและแก้ไฟล์ให้ตรงกัน

ลองดู self-healing: `kubectl delete pod <pod>` แล้ว `kubectl get pods -w` จะเห็น ReplicaSet สร้าง Pod ใหม่ทดแทนทันที

## 9. Troubleshooting, cleanup และแหล่งอ่านต่อ

| อาการ | สาเหตุที่พบบ่อย | คำสั่งตรวจ |
| --- | --- | --- |
| `ErrImagePull` / `ImagePullBackOff` | ยังไม่ได้ `kind load` หรือ tag ไม่ตรง | `kubectl describe pod`, `crictl images` ใน node |
| `CrashLoopBackOff` | แอปพังตอนเริ่ม | `kubectl logs <pod> --previous` |
| `Pending` | ทรัพยากรไม่พอหรือ schedule ไม่ได้ | `kubectl describe pod` ดู Events |
| Pod เกินจำนวน replicas | เปลี่ยน `metadata.name` แล้วมี Deployment เก่าค้าง | `kubectl get deploy` |
| curl ไม่ติด | selector หรือ port ไม่ตรง | `kubectl get endpointslices`, `kubectl describe svc` |
| เรียกชื่อ Service ไม่ได้ | เรียกจากนอก cluster หรือข้าม namespace | `nslookup` จาก Pod busybox |
| localhost:30080 ไม่ตอบ | ไม่มี `extraPortMappings` หรือ nodePort ไม่ตรง | `docker port demo-lab-01-control-plane`, `kubectl get svc` |

### Cleanup

```bash
kubectl delete -f deploy.yaml                  # ลบ object ในไฟล์
kubectl delete deployment demo-web-deployment  # ลบตัวที่ไม่ได้อยู่ในไฟล์แล้ว
kind delete cluster --name demo-lab-01         # ลบ cluster และ image ที่ load ไว้ทั้งหมด
```

### ทางลัด

```bash
alias k=kubectl
source <(kubectl completion zsh)       # หรือ bash
complete -F __start_kubectl k          # ให้ alias k ใช้ completion ด้วย (bash)
kubectl explain deployment.spec.selector   # ดูคำอธิบาย field ใน YAML
kubectl api-resources                  # ชื่อย่อของทุก type (deploy, svc, rs, …)
```

### อ่านต่อ

- [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [Deployments (รวม pod-template-hash และ rollout)](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Service และชนิด port](https://kubernetes.io/docs/concepts/services-networking/service/)
- [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Use Port Forwarding](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)
- [Debug Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [kind: Loading an image](https://kind.sigs.k8s.io/docs/user/quick-start/#loading-an-image-into-your-cluster)
- [kind: Extra port mappings](https://kind.sigs.k8s.io/docs/user/configuration/#extra-port-mappings)