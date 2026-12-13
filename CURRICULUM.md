# Kubernetes Learning Roadmap (kind-lab)

สารบัญหลักสูตรสำหรับผู้เรียนที่เป็น Backend Developer (NestJS / Express / Django) เป้าหมายคือ **ทำงานจริงกับ Kubernetes ได้**
เรียนบน **kind** (local) แล้วต่อยอดไป cluster จริง (EKS / GKE / AKS)

> สถานะ: ✅ = มีแล้วใน repo | ⬜ = ยังไม่สร้าง
> แต่ละ Module จะเป็นโฟลเดอร์ `NN-ชื่อ/` ที่มี `guideline.md` + manifest + แบบฝึกหัด

---

## ภาพรวมลำดับการเรียน

| Phase | Module | หัวข้อหลัก | สถานะ |
|---|---|---|---|
| 1 | 01 | Basic Deployment + Service บน kind | ✅ |
| 1 | 02 | kubectl และ YAML ให้คล่อง | ⬜ |
| 2 | 03 | Dockerize Express + Pod, Deployment ลึก | ⬜ |
| 2 | 04 | Configuration: ConfigMap, Secret, Env | ⬜ |
| 2 | 05 | Health Probes และ Resource Management | ⬜ |
| 3 | 06 | Networking: Service, DNS, Gateway API | ⬜ |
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

## แอปหลักของคอร์ส: Express API

ตั้งแต่ Module 03 ใช้ **Express API ตัวเดียว** แล้วต่อยอดไปเรื่อยๆ จนเป็น Capstone (Module 01-02 ยังใช้ nginx static)

| Module | สิ่งที่เพิ่มให้ Express API |
|---|---|
| 03 | Dockerfile แบบ production (multi-stage, non-root), จับ `SIGTERM` เพื่อ graceful shutdown |
| 04 | อ่าน config จาก `process.env` และ validate ตอน start (fail fast) |
| 05 | endpoint `/health` (liveness) และ `/ready` (readiness) |
| 06 | Frontend เรียก API ผ่านชื่อ Service และเปิดสู่ภายนอกด้วย Gateway API |
| 07 | ต่อ PostgreSQL + Redis, migration ด้วย Job (เช่น Prisma/Knex) |
| 12 | `/metrics` ด้วย `prom-client`, structured log (JSON), OpenTelemetry tracing |
| 13 | pipeline build/test/push และ deploy แบบ GitOps |
| 15 | รวมทุกอย่างเป็น Capstone |

## Linux / Network / Docker สอดแทรกใน Module ไหน

ไม่มี Module 00 แยก แต่ทุก Module มีหัวข้อ **"🐧 Linux ที่ใช้ใน Module นี้"** โดยกระจายหัวข้อพื้นฐานไว้ดังนี้

| Module | Linux / Network / Docker ที่สอน |
|---|---|
| 01 ✅ | pipe, `grep`, `sed -i`, `for`/`while`, `$(...)`, `curl`, `ss`, `docker exec/inspect` |
| 02 | `~/.bashrc`, `alias`, `export`/env var, `source`, redirect (`>`, `>>`, `2>&1`), `jq`, `yq`, `awk`, file permission (`chmod 600` kubeconfig) |
| 03 | Docker: image layer, multi-stage, `.dockerignore`, non-root, `CMD` vs `ENTRYPOINT`; process, PID 1, `ps`, `kill`, signal (`SIGTERM`/`SIGKILL`); `localhost` vs `0.0.0.0` |
| 04 | env var ใน process, `printenv`, `base64` |
| 05 | `top`, `free`, cgroup (`/sys/fs/cgroup`), OOM killer |
| 06 | IP/CIDR, port, NAT, DNS (`dig`, `nslookup`, `/etc/resolv.conf`), reverse proxy, `curl -H Host:`, `openssl s_client`, Docker network ของ kind |
| 07 | `mount`, `df -h`, `du`, ownership ของไฟล์ |
| 08 | `systemctl`, `journalctl -u kubelet` (ใน kind node), `ps`/`ss`/`tcpdump` ใน netshoot |
| 10 | user/group, UID/GID, `id`, `chmod`/`chown`, Linux capabilities |
| 13 | shell script ใน CI (`set -euo pipefail`) |
| 14 | `ssh`, `systemctl` บน VM (k3s) |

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

### Module 03: Dockerize Express + Pod, Deployment ลึก
Module นี้เนื้อหาเยอะ จึงแบ่งเป็น 3 Part

**Part 1: Dockerize Express ให้พร้อม production** (รับหัวข้อ Docker มาจาก Module 00 เดิม)
- Image layer และ cache: copy `package*.json` ก่อน แล้วค่อย `npm ci --omit=dev`
- Multi-stage build, `.dockerignore`, non-root user (`USER node`), pin base image tag
- `CMD` vs `ENTRYPOINT`, exec form vs shell form
- **PID 1 และ signal:** `npm start` ไม่ส่งต่อ `SIGTERM` ให้ node จึงต้องใช้ `CMD ["node", "server.js"]` แล้วจับ `process.on('SIGTERM')` เพื่อ `server.close()` และรู้ว่าเมื่อไหร่ต้องใช้ `tini`
- App ต้อง listen `0.0.0.0` ไม่ใช่ `localhost` ไม่อย่างนั้น traffic จาก Service เข้าไม่ถึง

**Part 2: Pod และ Deployment ลึก**
- Pod lifecycle (Pending, Running, Succeeded, Failed), container state, restart policy
- Multi-container Pod: init container, **native sidecar** (`initContainers` + `restartPolicy: Always`, stable ตั้งแต่ v1.33) เทียบกับ sidecar แบบเดิม
- ReplicaSet และความสัมพันธ์กับ Deployment, `ownerReferences`
- Labels, selectors, annotations
- Rolling update, `maxSurge`, `maxUnavailable`, `rollout status/history/undo`
- Strategy: `RollingUpdate` vs `Recreate`
- Graceful shutdown: ลำดับเหตุการณ์ตอน Pod ถูกลบ (endpoint ถูกถอดพร้อมกับส่ง `SIGTERM`), `terminationGracePeriodSeconds`, `preStop` hook

**Part 3: Workload อื่น**
- Job, CronJob (เช่น script สรุปรายงานรายวัน), DaemonSet
- (DB migration ด้วย Job ย้ายไปทำใน Module 07 ตอนมี PostgreSQL แล้ว)

**หลังจบทำได้:** build image Express ที่เล็ก ปลอดภัย และปิดตัวได้อย่างถูกต้อง แล้ว deploy version ใหม่แบบไม่มี downtime และ rollback ได้เมื่อพัง

### Module 04: Configuration
**หัวข้อย่อย**
- ConfigMap และ Secret: สร้างได้ 3 วิธี (literal, file, YAML)
- นำไปใช้: `env`, `envFrom`, volume mount
- 12-Factor App: แยก config ออกจาก image
- ข้อควรระวัง: Secret เป็นแค่ base64 ไม่ใช่การเข้ารหัส, ไม่ commit ลง git
- ตัวอย่างจริงใน Express: `DATABASE_URL`, `JWT_SECRET`, `NODE_ENV`, `PORT` และ `.env`/`dotenv` เทียบกับ ConfigMap
- Validate config ตอน app start (เช่น `zod`/`envalid`) เพื่อให้ Pod fail fast แทนที่จะพังตอนรับ request
- Reload config เมื่อค่าเปลี่ยน (rollout restart)

**หลังจบทำได้:** ใช้ image เดียวกันรันได้หลาย environment (dev/staging/prod)

### Module 05: Health Probes และ Resource Management
**หัวข้อย่อย**
- `livenessProbe`, `readinessProbe`, `startupProbe` (HTTP, TCP, exec)
- เขียน `/health` และ `/ready` ใน Express: liveness ห้ามเช็ค DB, readiness เช็ค DB/Redis ได้ (ถ้าออกแบบผิดจะ restart วนทั้ง cluster)
- `requests` vs `limits` (CPU, memory), QoS class (Guaranteed, Burstable, BestEffort)
- OOMKilled, CPU throttling
- Node.js: heap กับ memory limit (`--max-old-space-size`), Node เป็น single-thread จึง scale ด้วยจำนวน replicas แทนการขอ CPU เยอะ
- LimitRange, ResourceQuota

**หลังจบทำได้:** ตั้ง resource เหมาะสม และอธิบายได้ว่าทำไม Pod ถูก kill

---

## Phase 3: Network และ Storage

### Module 06: Networking
**หัวข้อย่อย**
- Service: ClusterIP, NodePort, LoadBalancer (บน kind ใช้ `cloud-provider-kind`), Headless
- EndpointSlice (Endpoints API deprecated ตั้งแต่ v1.33), ทำไม Service หา Pod ไม่เจอ (selector ผิด)
- DNS ใน cluster: `svc.namespace.svc.cluster.local`, CoreDNS, `/etc/resolv.conf` และ search domain ใน Pod
- Service-to-service call (frontend เรียก Express API)
- **Gateway API (หลัก):** GatewayClass, Gateway, HTTPRoute, การแบ่งหน้าที่ระหว่างทีม infra กับทีม app
  - บน kind ใช้ `cloud-provider-kind` ที่มี Gateway controller ในตัว
  - controller ที่เจอใน production: Envoy Gateway, NGINX Gateway Fabric, Cilium, Istio, AWS/GKE Gateway
- Path/Host/Header routing, traffic split ตาม weight (พื้นฐานของ canary), TLS บน Gateway (cert-manager แบบ self-signed)
- **Ingress (ระบบเดิมที่ยังเจอในงานจริง):** อ่าน Ingress YAML และ annotation ให้เข้าใจ, รู้ว่า `ingress-nginx` ถูก retire ไปเมื่อ March 2026, migrate ด้วย `ingress2gateway`
- NetworkPolicy เบื้องต้น

**หลังจบทำได้:** เปิด app หลายตัวหลัง domain เดียวด้วย Gateway API เรียกกันผ่านชื่อ Service ได้ และย้าย Ingress เดิมไป Gateway API ได้

### Module 07: Storage และ Stateful App
**หัวข้อย่อย**
- `emptyDir`, `hostPath`, PersistentVolume (PV), PersistentVolumeClaim (PVC), StorageClass
- Access mode (RWO, RWX), reclaim policy
- StatefulSet: stable identity, ordered rollout, `volumeClaimTemplates`
- รัน PostgreSQL / Redis บน K8s และข้อควรระวัง (ใน production มักใช้ managed DB)
- ต่อ Express API เข้า PostgreSQL + Redis, DB migration ด้วย Job (เช่น Prisma `migrate deploy` หรือ Knex) เทียบกับ initContainer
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
- Debug ระดับ node: `docker exec` เข้า kind node แล้วใช้ `systemctl status kubelet`, `journalctl -u kubelet`, `crictl`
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
- Helm: chart, values, release, `install/upgrade/rollback`, ใช้ chart สำเร็จรูป (เช่น cert-manager, kube-prometheus-stack)
- เขียน chart ของตัวเอง: template, helper, `values.yaml`
- Kustomize: base/overlay, patch, `kubectl apply -k`
- เลือกใช้ Helm หรือ Kustomize เมื่อไหร่

**หลังจบทำได้:** deploy app เดียวกันไปหลาย environment โดยไม่ copy YAML

---

## Phase 6: Operation

### Module 12: Observability
**หัวข้อย่อย**
- Logging: `kubectl logs`, `stern`, structured log แบบ JSON จาก Express (เช่น `pino`), แนวคิด log aggregation (Loki)
- Metrics: metrics-server, `kubectl top`
- Prometheus + Grafana (ติดตั้งด้วย Helm), expose `/metrics` จาก Express ด้วย `prom-client`
- **Tracing ด้วย OpenTelemetry (แนวคิด + lab เสริม):** trace/span, auto-instrumentation ของ Node, OTel Collector, ดู trace ใน Jaeger หรือ Grafana Tempo, ผูก log กับ trace ID
- Alert เบื้องต้น
- Tooling: `k9s`, Lens

**หลังจบทำได้:** ดูสุขภาพของ app และตั้ง dashboard พื้นฐานได้

### Module 13: CI/CD และ GitOps
**หัวข้อย่อย**
- **เตรียม: local registry ให้ kind** (container `registry` + ตั้ง containerd ให้ pull จาก `localhost:5001`) ใช้แทน `kind load`
- Pipeline: build image → test → push registry → update manifest → deploy (GitHub Actions)
- ข้อจำกัดของ lab: GitHub Actions (บน cloud) ต่อเข้า kind บนเครื่องเราไม่ได้ จึงใช้ GitOps แบบ pull (Argo CD ใน cluster ดึงจาก git) และใช้ kind ใน CI เพื่อทดสอบ manifest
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
- **Cluster upgrade:** release ราว 3 ครั้งต่อปี, version skew policy, ลำดับการ upgrade (control plane ก่อน node), บน managed cluster ทำอย่างไร, บน kind ทดลองโดยสร้าง cluster ใหม่ด้วย node image ใหม่
- **Deprecated API:** หา manifest ที่ใช้ API เก่าก่อน upgrade (`pluto`, `kubent`), ตัวอย่างจริง: Endpoints ถูกแทนด้วย EndpointSlice
- ไป cloud: ลองใช้ free tier หรือ k3s/minikube บน VM

### Module 15: Capstone Project
สร้างระบบ 3-tier: **Frontend** (static/React) + **API** (Express) + **PostgreSQL** + **Redis**
ใช้ครบ: Gateway API, ConfigMap/Secret, probes, resources, HPA, PVC, Helm/Kustomize, CI/CD, monitoring
ผลลัพธ์ที่เอาไปใส่ portfolio / resume ได้

---

## Job-Readiness Checklist (เช็คว่าพร้อมทำงานจริงหรือยัง)

หลังจบแต่ละ Module ให้ตอบข้อเหล่านี้ได้ **โดยไม่ต้องเปิดเอกสาร**

### ระดับ Junior (พร้อมเข้าทีมและทำงานตาม ticket)
- [ ] อธิบายได้ว่าเมื่อรัน `kubectl apply` แล้วเกิดอะไรขึ้นบ้างภายใน cluster
- [ ] เขียน Deployment + Service + ConfigMap + Secret ได้เองจาก scratch
- [ ] Dockerize app (Express) แล้ว deploy พร้อม probes และ resources ได้
- [ ] Rolling update และ rollback ได้
- [ ] Debug Pod ที่เป็น `CrashLoopBackOff` / `ImagePullBackOff` / `Pending` ได้ภายใน 10 นาที
- [ ] ใช้ `port-forward`, `exec`, `logs` ได้คล่อง
- [ ] เปิด app ผ่าน Gateway API ได้ (และอ่าน Ingress เดิมออก)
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
| Linux/Network ยังอ่อน | สอดแทรกในทุก Module ตามตาราง "Linux / Network / Docker สอดแทรกใน Module ไหน" (ไม่มี Module 00 แยก) |
| มีแต่ static HTML ใน lab แรก | Module 03+ ใช้ Express API ตัวเดียวต่อยอดจนถึง Capstone |
| ยังไม่มี lab ที่ "ทำพัง" | Module 08 เป็น lab debug โดยเฉพาะ และทุก Module มีแบบฝึกหัดแบบพัง |
| ยังไม่มีการเชื่อมกับ cloud | Module 14 ให้แผนไป cluster จริง |
| ไม่มี CI/CD | Module 13 (+ local registry ให้ kind) |
| `ingress-nginx` ถูก retire (March 2026) | Module 06 สอน Gateway API เป็นหลัก, Ingress เป็นระบบเดิม |
| ยังไม่มี tracing และการ upgrade cluster | Module 12 (OpenTelemetry), Module 14 (upgrade + deprecated API) |

## วิธีเรียนในแต่ละ Module
1. อ่าน `guideline.md` (แนวคิด + คำสั่ง)
2. ทำ Lab ตามขั้นตอน
3. ทำแบบฝึกหัดที่ไม่มีเฉลยก่อน แล้วค่อยดูเฉลย
4. ตอบ Checklist ท้าย Module
