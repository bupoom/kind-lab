# Kubernetes Learning Roadmap (kind-lab)

สารบัญหลักสูตรสำหรับผู้เรียนที่เป็น Backend Developer (NestJS / Express / Django) เป้าหมายคือ **ทำงานจริงกับ Kubernetes ได้**
เรียนบน **kind** (local) แล้วต่อยอดไป cluster จริง (EKS / GKE / AKS)

> สถานะ: ✅ = มีแล้วใน repo | ⬜ = ยังไม่สร้าง
> แต่ละ Module จะเป็นโฟลเดอร์ `NN-ชื่อ/` ที่มี `guideline.md` + manifest + แบบฝึกหัด

---

## ภาพรวมลำดับการเรียน

| Phase | Module | หัวข้อหลัก | สถานะ |
|---|---|---|---|
| 0 | 00 | Foundation: Linux, Network, Docker refresh | ⬜ |
| 1 | 01 | Basic Deployment + Service บน kind | ✅ |
| 1 | 02 | kubectl และ YAML ให้คล่อง | ⬜ |
| 2 | 03 | Pod, ReplicaSet, Deployment ลึก | ⬜ |
| 2 | 04 | Configuration: ConfigMap, Secret, Env | ⬜ |
| 2 | 05 | Health Probes และ Resource Management | ⬜ |
| 3 | 06 | Networking: Service, DNS, Ingress | ⬜ |
| 3 | 07 | Storage: Volume, PV, PVC, StatefulSet | ⬜ |
| 4 | 08 | Debugging & Troubleshooting | ⬜ |
| 4 | 09 | Scaling และ Scheduling | ⬜ |
| 5 | 10 | Security: Namespace, RBAC, Security Context | ⬜ |
| 5 | 11 | Helm และ Kustomize | ⬜ |
| 6 | 12 | Observability: Logs, Metrics, Monitoring | ⬜ |
| 6 | 13 | CI/CD และ GitOps | ⬜ |
| 7 | 14 | Real-world: kind vs Production cluster | ⬜ |
| 7 | 15 | Capstone Project (3-tier app) | ⬜ |

---

## Phase 0: Foundation

### Module 00: Foundation (Linux, Network, Docker refresh)
**ทำไมต้องมี:** ผู้เรียนบอกว่า Linux ยังอ่อน และ K8s debug ได้ยากมากถ้าไม่เข้าใจ Linux/Network พื้นฐาน
**หัวข้อย่อย**
- Linux: file permission, process, `ps/top/kill`, `systemctl`, `journalctl`, pipe/redirect, `grep/awk/sed`, `curl`, `jq`
- Environment variable, signal (`SIGTERM`, `SIGKILL`) ซึ่งสำคัญต่อ graceful shutdown ของ Pod
- Network: IP/CIDR, port, DNS, NAT, `localhost` vs `0.0.0.0`, reverse proxy, `ss/netstat`, `dig/nslookup`
- Docker: image layer, multi-stage build, `.dockerignore`, non-root user, `CMD` vs `ENTRYPOINT`, Docker network
- Dockerize NestJS / Express / Django ให้ถูกวิธี (production-ready image)

**หลังจบทำได้:** อ่าน log ใน container ได้, build image เล็กและปลอดภัย, อธิบายได้ว่า request วิ่งจาก browser ไป container ผ่านอะไรบ้าง

---

## Phase 1: เริ่มต้นใช้งาน

### Module 01: Basic Deployment ✅
มีแล้วใน `01-basic-deployment/`
- Part 1: kind cluster, `kind load docker-image`, Deployment, NodePort Service, scale
- Part 2: context safety, map NodePort ใน kind, self-healing, rolling update/rollback, drift
- `exercises.md`: แบบฝึกหัด (มีแบบทำพัง) + Checklist

### Module 02: kubectl และ YAML ให้คล่อง
**หัวข้อย่อย**
- สถาปัตยกรรม: API Server, etcd, Scheduler, Controller Manager, kubelet, kube-proxy, container runtime
- Declarative vs Imperative, reconciliation loop
- โครงสร้าง manifest: `apiVersion`, `kind`, `metadata`, `spec`, `status`
- คำสั่งหลัก: `get`, `describe`, `apply`, `delete`, `logs`, `exec`, `port-forward`, `explain`, `diff`
- Output: `-o wide/yaml/json/jsonpath`, `--selector`, `--watch`
- Context, Namespace, `kubectx/kubens`, alias, autocomplete
- `kubectl create --dry-run=client -o yaml` เพื่อ generate YAML

**หลังจบทำได้:** อ่านและเขียน YAML เองโดยไม่ต้อง copy, ใช้ `explain` หา field เองได้

---

## Phase 2: Workload และ Configuration

### Module 03: Pod, ReplicaSet, Deployment ลึก
**หัวข้อย่อย**
- Pod lifecycle (Pending, Running, Succeeded, Failed), restart policy
- Multi-container Pod: sidecar, init container
- ReplicaSet และความสัมพันธ์กับ Deployment
- Labels, selectors, annotations
- Rolling update, `maxSurge`, `maxUnavailable`, `rollout status/history/undo`
- Strategy: `RollingUpdate` vs `Recreate`
- Graceful shutdown: `terminationGracePeriodSeconds`, `preStop` hook (สำคัญกับ Node.js ที่ต้องจับ `SIGTERM`)
- Job, CronJob (เช่น Django migration, cron task), DaemonSet

**หลังจบทำได้:** deploy version ใหม่แบบไม่มี downtime และ rollback ได้เมื่อพัง

### Module 04: Configuration
**หัวข้อย่อย**
- ConfigMap และ Secret: สร้างได้ 3 วิธี (literal, file, YAML)
- นำไปใช้: `env`, `envFrom`, volume mount
- 12-Factor App: แยก config ออกจาก image
- ข้อควรระวัง: Secret เป็นแค่ base64 ไม่ใช่การเข้ารหัส, ไม่ commit ลง git
- ตัวอย่างจริง: `DATABASE_URL`, `JWT_SECRET`, Django `SECRET_KEY`, `.env` เทียบกับ ConfigMap
- Reload config เมื่อค่าเปลี่ยน (rollout restart)

**หลังจบทำได้:** ใช้ image เดียวกันรันได้หลาย environment (dev/staging/prod)

### Module 05: Health Probes และ Resource Management
**หัวข้อย่อย**
- `livenessProbe`, `readinessProbe`, `startupProbe` (HTTP, TCP, exec)
- เขียน `/health` และ `/ready` endpoint ใน NestJS / Express / Django
- `requests` vs `limits` (CPU, memory), QoS class (Guaranteed, Burstable, BestEffort)
- OOMKilled, CPU throttling
- Node.js memory กับ `--max-old-space-size`
- LimitRange, ResourceQuota

**หลังจบทำได้:** ตั้ง resource เหมาะสม และอธิบายได้ว่าทำไม Pod ถูก kill

---

## Phase 3: Network และ Storage

### Module 06: Networking
**หัวข้อย่อย**
- Service: ClusterIP, NodePort, LoadBalancer (MetalLB บน kind), Headless
- Endpoints / EndpointSlice, ทำไม Service หา Pod ไม่เจอ (selector ผิด)
- DNS ใน cluster: `svc.namespace.svc.cluster.local`, CoreDNS
- Service-to-service call (frontend เรียก API)
- Ingress และ Ingress Controller (`ingress-nginx` ต่อยอดจาก port 80/443 ใน kind-config)
- Path/Host-based routing, TLS (cert-manager แบบ self-signed)
- NetworkPolicy เบื้องต้น

**หลังจบทำได้:** เปิด app หลายตัวหลัง domain เดียวและเรียกกันผ่านชื่อ Service

### Module 07: Storage และ Stateful App
**หัวข้อย่อย**
- `emptyDir`, `hostPath`, PersistentVolume (PV), PersistentVolumeClaim (PVC), StorageClass
- Access mode (RWO, RWX), reclaim policy
- StatefulSet: stable identity, ordered rollout, `volumeClaimTemplates`
- รัน PostgreSQL / Redis บน K8s และข้อควรระวัง (ใน production มักใช้ managed DB)
- Backup/restore เบื้องต้น

**หลังจบทำได้:** รัน database ที่ข้อมูลไม่หายเมื่อ Pod restart และเข้าใจว่าเมื่อไหร่ไม่ควรรัน DB ใน K8s

---

## Phase 4: Debug และ Scale

### Module 08: Debugging & Troubleshooting (สำคัญที่สุดในงานจริง)
**หัวข้อย่อย**
- Flow การ debug: `get` → `describe` → `events` → `logs` → `exec`
- สถานะที่เจอบ่อย: `Pending`, `ImagePullBackOff`, `ErrImagePull`, `CrashLoopBackOff`, `OOMKilled`, `CreateContainerConfigError`, `Evicted`
- `logs --previous`, `kubectl debug`, ephemeral container, `netshoot`
- Debug network: Service ไม่เชื่อม, DNS ไม่ทำงาน
- Lab "ทำให้พัง": แจก manifest ที่มี bug 10 แบบให้แก้เอง

**หลังจบทำได้:** วิเคราะห์ปัญหาเป็นระบบแทนการเดา

### Module 09: Scaling และ Scheduling
**หัวข้อย่อย**
- `kubectl scale`, HPA (ต้องมี metrics-server), load test ด้วย `hey/k6`
- Node: `cordon`, `drain`, `uncordon`
- `nodeSelector`, affinity/anti-affinity, taints/tolerations, topologySpreadConstraints
- PodDisruptionBudget
- VPA และ Cluster Autoscaler (เชิงแนวคิด)

**หลังจบทำได้:** ออกแบบให้ app ทน node ล่มและ scale ตาม load ได้

---

## Phase 5: Security และ Packaging

### Module 10: Security และการแบ่ง Environment
**หัวข้อย่อย**
- Namespace: แยก dev/staging/prod
- ServiceAccount, Role, ClusterRole, RoleBinding, `kubectl auth can-i`
- Security Context: `runAsNonRoot`, `readOnlyRootFilesystem`, drop capabilities
- Pod Security Standards
- Image security: pin version tag, ไม่ใช้ `latest`, scan ด้วย Trivy, `imagePullSecrets`
- Secret management เชิงแนวคิด (Sealed Secrets, External Secrets)

**หลังจบทำได้:** ให้สิทธิ์แบบ least privilege และรัน container แบบไม่ใช่ root

### Module 11: Helm และ Kustomize
**หัวข้อย่อย**
- Helm: chart, values, release, `install/upgrade/rollback`, ใช้ chart สำเร็จรูป (ingress-nginx, postgres)
- เขียน chart ของตัวเอง: template, helper, `values.yaml`
- Kustomize: base/overlay, patch, `kubectl apply -k`
- เลือกใช้ Helm หรือ Kustomize เมื่อไหร่

**หลังจบทำได้:** deploy app เดียวกันไปหลาย environment โดยไม่ copy YAML

---

## Phase 6: Operation

### Module 12: Observability
**หัวข้อย่อย**
- Logging: `kubectl logs`, `stern`, แนวคิด log aggregation (Loki)
- Metrics: metrics-server, `kubectl top`
- Prometheus + Grafana (ติดตั้งด้วย Helm), expose `/metrics` จาก Node/Django
- Alert เบื้องต้น
- Tooling: `k9s`, Lens

**หลังจบทำได้:** ดูสุขภาพของ app และตั้ง dashboard พื้นฐานได้

### Module 13: CI/CD และ GitOps
**หัวข้อย่อย**
- Pipeline: build image → push registry → update manifest → deploy (GitHub Actions)
- Container registry (GHCR / Docker Hub), image tagging strategy (git SHA)
- GitOps: Argo CD หรือ Flux, sync, drift detection
- Deployment strategy: blue/green, canary (เชิงแนวคิด)

**หลังจบทำได้:** push code แล้ว deploy ขึ้น cluster อัตโนมัติ

---

## Phase 7: สู่การใช้งานจริง

### Module 14: Real-world: kind vs Production
**หัวข้อย่อย**
- ความต่างของ kind กับ EKS / GKE / AKS (LoadBalancer, storage, IAM, autoscaling)
- Managed vs self-managed, ค่าใช้จ่ายเบื้องต้น
- Production checklist: replicas ≥ 2, probes, resources, PDB, non-root, pin tag, backup
- ไฟล์ `kubeconfig` และการเชื่อม cluster จริง
- ไป cloud: ลองใช้ free tier หรือ k3s/minikube บน VM

### Module 15: Capstone Project
สร้างระบบ 3-tier: **Frontend** (static/React) + **API** (NestJS หรือ Django) + **PostgreSQL** + **Redis**
ใช้ครบ: Ingress, ConfigMap/Secret, probes, resources, HPA, PVC, Helm/Kustomize, CI/CD, monitoring
ผลลัพธ์ที่เอาไปใส่ portfolio / resume ได้

---

## Job-Readiness Checklist (เช็คว่าพร้อมทำงานจริงหรือยัง)

หลังจบแต่ละ Module ให้ตอบข้อเหล่านี้ได้ **โดยไม่ต้องเปิดเอกสาร**

### ระดับ Junior (พร้อมเข้าทีมและทำงานตาม ticket)
- [ ] อธิบายได้ว่าเมื่อรัน `kubectl apply` แล้วเกิดอะไรขึ้นบ้างภายใน cluster
- [ ] เขียน Deployment + Service + ConfigMap + Secret ได้เองจาก scratch
- [ ] Dockerize app (NestJS/Django) แล้ว deploy พร้อม probes และ resources ได้
- [ ] Rolling update และ rollback ได้
- [ ] Debug Pod ที่เป็น `CrashLoopBackOff` / `ImagePullBackOff` / `Pending` ได้ภายใน 10 นาที
- [ ] ใช้ `port-forward`, `exec`, `logs` ได้คล่อง
- [ ] เปิด app ผ่าน Ingress ได้
- [ ] ใช้ namespace แยก environment ได้

### ระดับ Mid (ทำงานเองได้โดยไม่ต้องมีคนช่วย)
- [ ] ใช้ Helm หรือ Kustomize จัดการหลาย environment
- [ ] ตั้ง HPA และอธิบายได้ว่าทำไม scale ไม่ตามที่คาด
- [ ] รัน StatefulSet พร้อม PVC และรู้ข้อจำกัด
- [ ] ตั้ง RBAC แบบ least privilege
- [ ] ตั้ง CI/CD pipeline ที่ deploy ลง cluster ได้
- [ ] ดู metrics/log และตั้ง alert เบื้องต้น
- [ ] อธิบายความต่างระหว่าง kind กับ cluster จริงได้

### คำถามสัมภาษณ์ที่ควรตอบได้
1. Pod, ReplicaSet, Deployment ต่างกันอย่างไร
2. Service แต่ละ type ใช้เมื่อไหร่
3. liveness กับ readiness ต่างกันอย่างไร และถ้าตั้งผิดจะเกิดอะไรขึ้น
4. requests กับ limits ต่างกันอย่างไร
5. ถ้า Pod ค้างที่ `Pending` จะไล่หาสาเหตุอย่างไร
6. Rolling update ทำงานอย่างไร และจะทำ zero-downtime ต้องตั้งอะไรบ้าง
7. Secret ปลอดภัยแค่ไหน
8. ทำไมไม่ควรใช้ tag `latest`

---

## ช่องว่างที่ตรวจพบและการปรับหลักสูตร

| ช่องว่าง | วิธีแก้ |
|---|---|
| Linux/Network ยังอ่อน | เพิ่ม Module 00 และสอดแทรกคำสั่ง Linux ในทุก Module |
| มีแต่ static HTML ใน lab แรก | Module 03+ ใช้ app NestJS/Express/Django จริง พร้อม DB |
| ยังไม่มี lab ที่ "ทำพัง" | Module 08 เป็น lab debug โดยเฉพาะ และทุก Module มีแบบฝึกหัดแบบพัง |
| ยังไม่มีการเชื่อมกับ cloud | Module 14 ให้แผนไป cluster จริง |
| ไม่มี CI/CD | Module 13 |

## วิธีเรียนในแต่ละ Module
1. อ่าน `guideline.md` (แนวคิด + คำสั่ง)
2. ทำ Lab ตามขั้นตอน
3. ทำแบบฝึกหัดที่ไม่มีเฉลยก่อน แล้วค่อยดูเฉลย
4. ตอบ Checklist ท้าย Module
