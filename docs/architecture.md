# Proxmox K8s Infrastructure Lab — Architecture Guide

![Proxmox K8s Infrastructure Lab Architecture Blueprint](assets/architecture.png)

> **Public Portfolio Notice:** เอกสารนี้อธิบายสถาปัตยกรรมระดับ **Home Lab / Demo** แบบ sanitized โดยใช้ IP ช่วงเอกสาร RFC 5737 (`192.0.2.0/24`) และโดเมนจำลอง (`lab.local`) เพื่อสาธิตการออกแบบและดูแลระบบจริงโดยไม่เปิดเผยข้อมูลองค์กรหรือ credentials

---

## 🖥️ Proxmox VE (5-Node Virtualization & Backup Vault)

**คืออะไร:** แพลตฟอร์ม virtualization สำหรับรัน VM/LXC และจัดเก็บข้อมูลสำรองแบบ 3-2-1

**ทำอะไร:**
- รัน Cluster **5 โหนด** (`pve-01` ถึง `pve-05`, Corosync 5 votes, quorum threshold 3) แยกหน้าที่ชัดเจนระหว่าง Core Infra, Database Dedicated, Backup Vault, Network/Security และ Remote/Lab VMs
- ป้องกันข้อมูลด้วย **Proxmox Backup Server (PBS)** บน **ZFS Mirror (`900 GiB` RAID-1)**

**โครงสร้าง 5 โหนด (Sanitized Demo Topology):**

```mermaid
flowchart TB
    subgraph Cluster["homelab (5 votes, quorum threshold 3, quorate)"]
        direction LR
        subgraph PVE01["pve-01 (192.0.2.11) — Core Infra"]
            direction TB
            V103["VM 103: dns-server (1G)"]
            C118["CT 118: media-gateway (go2rtc + nginx)"]
            V200["VM 200: k8s-master (6G, Runtime-Only)"]
            V201["VM 201: k8s-worker-01 (4G, Runtime-Only)"]
            S1["Storage: local-lvm + hdd-backup"]
        end
        subgraph PVE02["pve-02 (192.0.2.12) — Database Dedicated"]
            direction TB
            V104["VM 104: db-srv01 (2G, 192.0.2.26)"]
            S2["Storage: local-lvm + local"]
        end
        subgraph PVE03["pve-03 (192.0.2.13) — Worker 2 & Backup Vault"]
            direction TB
            V100["VM 100: win-demo-01 (8G)"]
            V210["VM 210: k8s-worker-02 (4G, Runtime-Only)"]
            PBS["Proxmox Backup Server (:8007)"]
            ZFS["ZFS Mirror: pve03-backup (900 GiB)"]
            PBS --> ZFS
        end
        subgraph PVE04["pve-04 (192.0.2.14) — Network & Security"]
            direction TB
            CT101["CT 101: adguard-dns"]
            VM301["VM 301: app-sandbox (4G)"]
        end
        subgraph PVE05["pve-05 (192.0.2.15) — Remote & Lab VMs"]
            direction TB
            VM105["VM 105: rustdesk-relay (2G)"]
            VM502["VM 502: lab-vm-01 (2G)"]
            VM503["VM 503: lab-vm-02 (2G)"]
        end
    end
```

| Node | IP (Demo) | Host Specs | Active Storage | Workloads |
| :--- | :--- | :--- | :--- | :--- |
| **`pve-01`** | `192.0.2.11` | 4c, 16 GiB RAM | `local`, `local-lvm`, `hdd-backup`, `pbs-vault` | `VM 103` (`dns-server`), `VM 200` (`k8s-master`), `VM 201` (`k8s-worker-01`), `CT 118` (`media-gateway`), `VM 9000` (template) |
| **`pve-02`** | `192.0.2.12` | 4c, 8 GiB RAM | `local`, `local-lvm`, `pbs-vault` | `VM 104` (`db-srv01` — Dedicated DB + GFS + Restore Drill) |
| **`pve-03`** | `192.0.2.13` | 6c, 16 GiB RAM | `local`, `local-lvm`, `pve03-backup`, `pbs-vault` | `VM 100` (`win-demo-01`), `VM 210` (`k8s-worker-02`), `VM 9003` (template), **PBS (`:8007`)** |
| **`pve-04`** | `192.0.2.14` | 8c, 12 GiB RAM | `local`, `local-lvm`, `pbs-vault` | `CT 101` (`adguard-dns`), `VM 301` (`app-sandbox`) |
| **`pve-05`** | `192.0.2.15` | 4c, 8 GiB RAM | `local`, `local-lvm`, `pbs-vault` | `VM 105` (`rustdesk-relay`), `VM 502` (`lab-vm-01`), `VM 503` (`lab-vm-02`) |

**ระบบ Backup 3-2-1 & PBS:**
- **Daily Incremental PBS (`04:00`):** สำรอง VM/CT เข้า `pbs-vault` (`192.0.2.13:8007`) โดยใช้ API Token สิทธิ์ `DatastoreBackup` เท่านั้น (เขียนเพิ่มได้อย่างเดียว ลบ datastore จากฝั่ง client ไม่ได้ — Anti-Ransomware) พร้อม Prune/GC/Verify Checksum ทุกวันอาทิตย์
- **Weekly VZDump (`Sun 02:00`):** สำรองลง `pve-01:hdd-backup` พร้อม `bwlimit` และ `ionice` กัน I/O latency spike
- **Off-Node Rsync (`05:30`):** ซิงก์สำเนาและ host configs (`/etc/pve`) ข้ามโหนดไปยัง ZFS Mirror บน `pve-03`
- **Firewall:** เปิด DROP policy อนุญาตเฉพาะวง LAN และ port ที่จำเป็น (เช่น `8007/TCP` สำหรับ PBS)

---

## ☸️ k3s (Kubernetes)

**คืออะไร:** Lightweight Kubernetes distribution สำหรับ edge/lab

**ทำอะไร:**
- รัน container workloads ทั้งหมด (monitoring, apps, DNS)
- จัดการ scheduling, networking, storage ให้ containers

**ทำงานยังไง:**
- 1 master (control plane) + 2 workers (กระจายข้าม `pve-01` และ `pve-03`)
- ใช้ **Runtime-Only Nodes**: โค้ด, manifest และ Git operations ทั้งหมดทำจากเครื่อง workstation ผ่าน GitHub + Argo CD โดยไม่เก็บ repo หรือ deploy keys บน node
- ใช้ flannel เป็น CNI (pod network `<POD_CIDR>`)
- ใช้ local-path-provisioner สำหรับ persistent storage
- Backup `k3s state.db` ลง `/var/backups/k3s/` และ replicate ข้ามโหนดไปยัง `pve-01`

**ติดตั้งยังไง:**
```bash
cd ansible/
ansible-playbook playbook-k3s.yaml
```

---

## 📊 Prometheus + Grafana + Alertmanager (Monitoring Stack)

**คืออะไร:**
- **Prometheus** — เก็บ metrics (CPU, RAM, disk, network) จากทุก node/pod
- **Grafana** — แสดง dashboard สวย ๆ จาก metrics
- **Alertmanager** — จัดการ alert rules แล้วส่งไป Lark

**ทำอะไร:**
- Monitor ทุก k8s node + pod แบบ real-time
- Alert เมื่อ resource ผิดปกติ (disk full, pod crash, node down)
- แสดง Cluster Overview dashboard

**ทำงานยังไง:**
```
Node/Pod → Prometheus scrape metrics ทุก 30s
         → ตรวจ alert rules
         → ถ้า trigger → ส่งไป Alertmanager
         → Alertmanager route ไป Lark Alert Adapter
         → ส่ง webhook ไป Lark group
```

**Access:**
- Grafana: http://192.0.2.10:31000 (admin/<see-secret>)
- Prometheus: http://192.0.2.10:31090
- Alertmanager: http://192.0.2.10:31093

---

## 🔔 Lark Alert Adapter

**คืออะไร:** Python app ที่แปลง Alertmanager webhook เป็น Lark message format

**ทำอะไร:** รับ alert จาก Alertmanager → format ข้อความ → ส่งไป Lark group

**ทำงานยังไง:**
- รันเป็น pod ใน namespace monitoring
- ClusterIP service port 5001
- ArgoCD auto-sync จาก `k8s/monitoring/lark-alert-adapter/`

---

## 📡 Zabbix v7.0 (Infrastructure Monitoring)

**คืออะไร:** Enterprise monitoring platform สำหรับ monitor ทุกอย่าง (servers, network, camera)

**ทำอะไร:**
- Monitor 14 hosts: k8s nodes, Proxmox, Windows servers, camera (SNMP)
- ส่ง alert ไป Lark เมื่อมีปัญหา (3 media types: Linux/Windows/camera)

**ทำงานยังไง:**
- Zabbix Server รันบน k8s (namespace: zabbix)
- Zabbix Agent ติดตั้งบนทุก node (port 10050)
- PostgreSQL เป็น database
- Alert → Lark webhook โดยตรง (ไม่ผ่าน Alertmanager)

**Access:** http://192.0.2.10:30080

---

## 🚀 ArgoCD (GitOps CD)

**คืออะไร:** GitOps continuous delivery tool — deploy apps จาก Git อัตโนมัติ

**ทำอะไร:**
- Watch Git repo → ถ้ามีการเปลี่ยนแปลง → sync ไป k8s cluster อัตโนมัติ
- Self-heal: ถ้าใครแก้ k8s ด้วยมือ ArgoCD จะ revert กลับตาม Git

**ทำงานยังไง:**
```
Push code/config ไป GitHub
    ↓
ArgoCD detect change (poll ทุก 3 นาที)
    ↓
Compare desired state (Git) vs actual state (cluster)
    ↓
ถ้าต่าง → auto-sync → apply changes
```

**Apps ที่ manage:**
- lark-alert-adapter (k8s manifests)
- fastapi (Helm chart)

**Access:** `kubectl port-forward svc/argocd-server -n argocd 8888:443 --address 0.0.0.0`

---

## 🔄 ArgoCD Image Updater

**คืออะไร:** Add-on ของ ArgoCD ที่ตรวจ container registry อัตโนมัติ

**ทำอะไร:** ถ้ามี image tag ใหม่บน GHCR → update deployment อัตโนมัติ

**ทำงานยังไง:**
```
Push image ใหม่ขึ้น ghcr.io/derbswag/devops-api
    ↓
Image Updater ตรวจเจอ (ทุก 2 นาที)
    ↓
Update image tag ใน ArgoCD app
    ↓
ArgoCD sync → deploy version ใหม่
```

ไม่ต้องมี CI workflow แก้ไฟล์ใน Git — Image Updater จัดการเอง

---

## 🌐 BIND9 DNS

**คืออะไร:** DNS server สำหรับ resolve ชื่อภายใน (lab.local)

**ทำอะไร:** แปลงชื่อ เช่น `k8s-master.lab.local` → `192.0.2.10`

**ทำงานยังไง:**
- รันเป็น pod ใน namespace infra
- Zone files อยู่ใน ConfigMap (`k8s/dns/bind9/configmap.yaml`)
- NodePort 30053 (UDP) / 30054 (TCP)

**ทดสอบ:**
```bash
nslookup k8s-master.lab.local 192.0.2.10 -port=30053
```

---

## 🏗️ Terraform (Infrastructure as Code)

**คืออะไร:** เครื่องมือสร้าง infrastructure จาก code

**ทำอะไร:** สร้าง VMs บน Proxmox อัตโนมัติ (clone จาก template 9000)

**ทำงานยังไง:**
```bash
cd terraform/
terraform init      # ดาวน์โหลด provider
terraform plan      # preview สิ่งที่จะสร้าง
terraform apply     # สร้าง VMs จริง
terraform destroy   # ลบทั้งหมด
```

**Config:**
- `main.tf` — resource definitions (VMs)
- `variables.tf` — specs ของแต่ละ VM (CPU, RAM, IP)
- `terraform.tfvars` — credentials (gitignored)

---

## 🔧 Ansible (Configuration Management)

**คืออะไร:** เครื่องมือ automate การติดตั้ง/ตั้งค่า server

**ทำอะไร:**
- `playbook-k3s.yaml` — ติดตั้ง k3s cluster ทั้งหมด
- `playbook-zabbix-agent.yaml` — ติดตั้ง Zabbix agent บนทุก node

**ทำงานยังไง:**
```bash
cd ansible/
ansible-playbook playbook-k3s.yaml           # สร้าง cluster
ansible-playbook playbook-zabbix-agent.yaml   # ติดตั้ง monitoring
```

**Flow:**
```
Ansible อ่าน inventory.ini (รายชื่อ nodes)
    ↓
SSH เข้าทุก node
    ↓
รัน tasks ตามลำดับ (install packages, configure, start services)
    ↓
เสร็จ — ทุก node พร้อมใช้งาน
```

---

## 🔒 Sealed Secrets

**คืออะไร:** เครื่องมือเข้ารหัส Kubernetes Secrets ให้เก็บใน Git ได้

**ทำอะไร:** encrypt secret → commit ขึ้น Git ได้ปลอดภัย → controller decrypt ใน cluster

**ทำงานยังไง:**
```bash
# สร้าง secret ปกติ (dry-run)
kubectl create secret generic my-secret --from-literal=password=xxx --dry-run=client -o yaml > secret.yaml

# Seal (encrypt)
kubeseal --kubeconfig /etc/rancher/k3s/k3s.yaml --format yaml < secret.yaml > sealed-secret.yaml

# Apply — controller จะ decrypt ให้
kubectl apply -f sealed-secret.yaml
```

---

## 🛡️ Network Policies

**คืออะไร:** Kubernetes firewall rules ระดับ pod/namespace

**ทำอะไร:** ป้องกันไม่ให้ pods ข้าม namespace คุยกันโดยไม่จำเป็น

**ทำงานยังไง:**
- Default deny ingress ทุก namespace (monitoring, zabbix, infra)
- Allow เฉพาะ traffic ภายใน namespace เดียวกัน
- Allow NodePort access จากภายนอก (เฉพาะ port ที่กำหนด)

---

## 🔥 Proxmox Firewall

**คืออะไร:** Host-level firewall บน Proxmox nodes

**ทำอะไร:** Block traffic จากภายนอก LAN, อนุญาตเฉพาะ port ที่จำเป็น

**Policy:** DROP (ปฏิเสธทุกอย่างที่ไม่ match rules)

**Allowed:**
| Port | Service | Source |
|------|---------|--------|
| 22 | SSH | LAN (4 subnets) |
| 8006 | Proxmox WebUI | LAN |
| 30000-32767 | k8s NodePort | LAN |
| 10050 | Zabbix Agent | 192.0.2.x/24, 203.0.113.x/24 |
| 5405-5412 | Corosync (cluster) | 192.0.2.x/24 |

---

## 📦 FastAPI (Demo App)

**คืออะไร:** Python web API framework — ใช้เป็น demo app สำหรับ CI/CD pipeline

**ทำอะไร:** แสดงว่า pipeline ทำงานได้ end-to-end (build → push → deploy)

**ทำงานยังไง:**
- Helm chart อยู่ที่ `helm/fastapi/`
- ArgoCD manage + Image Updater auto-deploy
- NodePort 30627

**Access:** http://192.0.2.10:30627

---

## 🔄 CI/CD Flow (ภาพรวม)

```
Developer push image ขึ้น GHCR
         │
         ▼
ArgoCD Image Updater ตรวจเจอ tag ใหม่ (ทุก 2 นาที)
         │
         ▼
ArgoCD sync Helm chart ด้วย tag ใหม่
         │
         ▼
k3s deploy pod ใหม่ (rolling update)
         │
         ▼
Prometheus monitor → ถ้ามีปัญหา → Alert ไป Lark
```

---

## 🏗️ IaC Flow (สร้าง cluster ใหม่ทั้งหมด)

```
terraform apply          → สร้าง VMs บน Proxmox (~5 นาที)
         │
         ▼
ansible-playbook k3s     → ติดตั้ง k3s cluster (~5 นาที)
         │
         ▼
ansible-playbook zabbix  → ติดตั้ง monitoring agent (~2 นาที)
         │
         ▼
helm install / ArgoCD    → deploy stack ทั้งหมด (~5 นาที)
         │
         ▼
Cluster พร้อมใช้งาน      → รวม ~15-20 นาที
```
