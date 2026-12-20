# Hướng dẫn thực hiện Lab 02: Triển khai Private Cloud & Hệ thống lưu trữ TrueNAS

> Tài liệu này phân tích yêu cầu từ [practice.md](practice.md), giải thích kiến trúc hệ thống bằng sơ đồ (flow/chart), và hướng dẫn chi tiết cách triển khai bằng cả **Web UI (GUI)** lẫn **CLI**.

---

## 1. Phân tích yêu cầu bài Lab 02

### 1.1. Các hạng mục bắt buộc

| STT | Hạng mục | Yêu cầu cụ thể | Quy ước đặt tên (ví dụ Nhóm 01: `g01` hoặc `01`) |
| --- | --- | --- | --- |
| 1 | **Kiến trúc Datacenter** | Vẽ sơ đồ kiến trúc Private Cloud của nhóm | Thể hiện rõ Compute, Network, Storage |
| 2 | **Hypervisor** | Ưu tiên cài **VMware ESXi** trên **VMware Workstation Pro** (hoặc bare-metal). Nếu phần cứng yếu, chạy trực tiếp trên VMware Workstation Pro / Fusion | 1 Hypervisor |
| 3 | **Network** | 1 mạng ảo nội bộ kết nối tất cả thành phần (Hypervisor, Windows VM, Linux VM, TrueNAS) | Ví dụ: `192.168.100.0/24` |
| 4 | **Compute VMs & SSH** | Tối thiểu 1 Windows VM + 1 Linux VM cùng mạng; chứng minh **SSH từ Windows VM (Client) → Linux VM (Server)** | Cổng TCP `22` |
| 5 | **Storage VM (TrueNAS)** | Tạo 1 VM có **5 ổ cứng ảo**, cài đặt **TrueNAS** và cấu hình **RAID** (ZFS Pool) | 1 ổ Boot (OS) + 4 ổ Data (RAIDZ1/RAIDZ2) |
| 6 | **SMB Share** | Tạo SMB share và **chép 1 file từ Windows VM** vào share | `/mnt/<pool_name>/<dataset_name>/<group>_smb` |
| 7 | **NFS Share** | Tạo NFS share và **chép 1 file từ Linux VM** vào share | `/mnt/<pool_name>/<dataset_name>/<group>_nfs` |
| 8 | **iSCSI Share** | Tạo iSCSI block share, kết nối từ Windows hoặc Linux VM, **khởi tạo/format ổ đĩa**, và **chép 1 file** vào | Tên target/zvol: `<group>_block` |
| 9 | **Video thuyết trình** | Quay video demo (Google Meet/Zoom) cho nhóm xem, **mọi thành viên lộ mặt trực tiếp** và **mỗi người hỏi tối thiểu 1 câu** | Nộp video + tham dự buổi học trên lớp |

### 1.2. Hạng mục mở rộng (Không bắt buộc)
- Thêm **NFS Datastore** (từ TrueNAS) vào **ESXi** và tạo 1 VM chạy trực tiếp trên NFS Datastore đó.
- Cài đặt **vCenter** để quản lý nhiều ESXi hosts và VMs.
- Hoặc thay thế bằng vSAN/Ceph, OpenStack/CloudStack/OpenNebula/KVM tùy phần cứng.

---

## 2. Giải thích kiến trúc & Sơ đồ hệ thống

### 2.1. Kiến trúc tổng quan Private Cloud Datacenter

Hệ thống mô phỏng một **Private Cloud Datacenter** thu nhỏ gồm 3 trụ cột kinh điển: **Compute (Tính toán)**, **Network (Mạng)** và **Storage (Lưu trữ)**.

```mermaid
flowchart TB
    subgraph Host["Máy vật lý (Physical Host - Laptop/PC)"]
        subgraph VMWare["VMware Workstation Pro / Fusion"]
            subgraph Net["Virtual Network - Subnet 192.168.100.0/24"]
                SW["Virtual Switch (VMnet / vSwitch)"]
            end

            subgraph Compute["Compute Layer (Hypervisor / ESXi)"]
                WIN["Windows VM (SSH Client, SMB/iSCSI Client)"]
                LIN["Linux VM (SSH Server, NFS/iSCSI Client)"]
            end

            subgraph Storage["Storage Layer (TrueNAS VM - 5 Virtual Disks)"]
                OS["Disk 1: Boot OS (20GB)"]
                POOL["Disk 2-5: ZFS RAIDZ1 Pool"]
                SMB["SMB Share (File-level)"]
                NFS["NFS Share (File-level)"]
                ISCSI["iSCSI Zvol (Block-level)"]
                POOL --> SMB
                POOL --> NFS
                POOL --> ISCSI
            end

            WIN <--> SW
            LIN <--> SW
            Storage <--> SW
        end
    end
```

> **Lưu ý về 2 phương án Hypervisor:**
> - **Phương án A (Ưu tiên — Nested Virtualization):** Cài VMware ESXi làm VM bên trong VMware Workstation Pro (cần bật *Virtualize Intel VT-x/EPT* và RAM host từ 16GB–32GB). Sau đó tạo Windows VM và Linux VM bên trong ESXi.
> - **Phương án B (Phần cứng hạn chế):** Dùng trực tiếp VMware Workstation Pro / Fusion làm Hypervisor, tạo ngang hàng 3 VM: `Windows VM`, `Linux VM`, và `TrueNAS VM` cùng nối vào 1 Virtual Network (`VMnet`).

---

### 2.2. Sơ đồ mạng & Quy hoạch địa chỉ IP (Network Topology)

Nên dùng **Static IP** (IP tĩnh) cho toàn bộ máy ảo để các dịch vụ SMB, NFS, iSCSI và SSH không bị đứt kết nối khi khởi động lại.

```mermaid
flowchart LR
    GW["Gateway / NAT: 192.168.100.2"]

    subgraph LAN["Private Cloud Network: 192.168.100.0/24"]
        ESXI["ESXi Host (Tùy chọn): 192.168.100.10"]
        TRUENAS["TrueNAS Storage: 192.168.100.20"]
        WIN["Windows VM: 192.168.100.30"]
        LIN["Linux VM: 192.168.100.40"]
    end

    GW --- LAN
    WIN -- "SSH (TCP 22)" --> LIN
    WIN -- "SMB (TCP 445)" --> TRUENAS
    LIN -- "NFS (TCP/UDP 2049)" --> TRUENAS
    LIN -- "iSCSI (TCP 3260)" --> TRUENAS
    WIN -. "iSCSI (TCP 3260 - Tùy chọn)" .-> TRUENAS
```

| Thành phần | Hostname gợi ý | IP tĩnh | Subnet Mask | Gateway | Các cổng dịch vụ |
| --- | --- | --- | --- | --- | --- |
| Gateway (VMware NAT) | `gw` | `192.168.100.2` | `255.255.255.0` | — | NAT ra Internet (tải gói) |
| ESXi Host *(tùy chọn)* | `esxi01` | `192.168.100.10` | `255.255.255.0` | `192.168.100.2` | Web `443`, SSH `22` |
| TrueNAS Storage | `truenas` | `192.168.100.20` | `255.255.255.0` | `192.168.100.2` | Web `80/443`, SMB `445`, NFS `2049`, iSCSI `3260` |
| Windows VM | `win-client` | `192.168.100.30` | `255.255.255.0` | `192.168.100.2` | RDP `3389` |
| Linux VM | `linux-srv` | `192.168.100.40` | `255.255.255.0` | `192.168.100.2` | SSH `22` |

---

### 2.3. Kiến trúc lưu trữ 5 ổ cứng & RAID (ZFS) trên TrueNAS

**Tại sao đề yêu cầu 5 ổ cứng ảo?**
Trong TrueNAS, **ổ cài hệ điều hành (Boot Disk) luôn tách biệt hoàn toàn với vùng lưu trữ dữ liệu (Data Pool)** — không thể dùng phần dung lượng trống của ổ Boot để tạo Pool/Share. Do đó, bố trí chuẩn nhất cho 5 ổ cứng ảo là:
- **1 ổ Boot (`sda` - 20 GB):** Cài hệ điều hành TrueNAS.
- **4 ổ Data (`sdb`, `sdc`, `sdd`, `sde` - mỗi ổ 20 GB):** Gom vào 1 ZFS Pool cấu hình **RAIDZ1** (tương đương RAID-5, chịu lỗi 1 ổ, dung lượng khả dụng ≈ 60 GB) hoặc **RAIDZ2** (tương đương RAID-6, chịu lỗi 2 ổ, dung lượng khả dụng ≈ 40 GB).

```mermaid
flowchart TD
    subgraph Disks["5 Ổ cứng ảo gắn vào TrueNAS VM"]
        D1["Disk 1 (20GB): Boot Pool (TrueNAS OS)"]
        D2["Disk 2 (20GB)"]
        D3["Disk 3 (20GB)"]
        D4["Disk 4 (20GB)"]
        D5["Disk 5 (20GB)"]
    end

    subgraph ZFS["ZFS Storage Pool: /mnt/labpool (RAIDZ1)"]
        DS_PARENT["Dataset: /mnt/labpool/clouddata"]
        DS_SMB["Dataset: /mnt/labpool/clouddata/01_smb"]
        DS_NFS["Dataset: /mnt/labpool/clouddata/01_nfs"]
        ZVOL["Zvol (Block Device): labpool/01_block (10GB)"]
    end

    D2 --> ZFS
    D3 --> ZFS
    D4 --> ZFS
    D5 --> ZFS

    DS_PARENT --> DS_SMB
    DS_PARENT --> DS_NFS

    DS_SMB -- "SMB Service (File-level)" --> WIN_SHARE["Windows Drive Z:"]
    DS_NFS -- "NFS Service (File-level)" --> LIN_MOUNT["Linux /mnt/nfs_share"]
    ZVOL -- "iSCSI Target (Block-level)" --> RAW_DISK["Raw Disk -> Format NTFS/ext4 -> Mount"]
```

---

### 2.4. Luồng dữ liệu của 4 bài kiểm thử (Sequence Flow)

```mermaid
sequenceDiagram
    participant W as Windows VM (192.168.100.30)
    participant L as Linux VM (192.168.100.40)
    participant T as TrueNAS (192.168.100.20)

    Note over W,L: Kịch bản 1: SSH (Compute Network)
    W->>L: SSH connect (TCP 22) + Xác thực user/password
    L-->>W: Cấp phiên Shell từ xa

    Note over W,T: Kịch bản 2: SMB Share (File Storage)
    W->>T: Map Network Drive \\192.168.100.20\01_smb (TCP 445)
    T-->>W: Xác thực SMB user & cấp quyền truy cập
    W->>T: Copy file test_smb.txt vào ổ mạng

    Note over L,T: Kịch bản 3: NFS Share (File Storage)
    L->>T: mount -t nfs 192.168.100.20:/mnt/labpool/clouddata/01_nfs /mnt/nfs
    T-->>L: Cho phép mount theo Authorized Network
    L->>T: Copy file test_nfs.txt vào /mnt/nfs

    Note over L,T: Kịch bản 4: iSCSI Share (Block Storage)
    L->>T: Discovery & Login Target iqn...01_block (TCP 3260)
    T-->>L: Expose ổ đĩa thô (/dev/sdb)
    L->>L: Format ext4 & Mount vào /mnt/iscsi
    L->>T: Ghi file test_iscsi.txt (dữ liệu ghi dạng block qua mạng)
```

### 2.5. So sánh SMB, NFS và iSCSI (Dùng để giải thích khi thuyết trình)

| Tiêu chí | SMB (Server Message Block) | NFS (Network File System) | iSCSI (Internet SCSI) |
| --- | --- | --- | --- |
| **Loại lưu trữ** | File-level (NAS) | File-level (NAS) | Block-level (IP-SAN) |
| **Hệ điều hành chính** | Windows (hỗ trợ cả Linux/macOS) | Linux / Unix / VMware ESXi | Windows, Linux, ESXi |
| **Cổng mặc định** | TCP `445` | TCP/UDP `2049` | TCP `3260` |
| **File System do ai quản lý?** | Server (TrueNAS - ZFS) | Server (TrueNAS - ZFS) | Client tự format (NTFS / ext4 / VMFS) |
| **Chia sẻ đồng thời nhiều máy?** | Có (nhiều client đọc/ghi cùng lúc) | Có (nhiều client đọc/ghi cùng lúc) | Không (trừ khi dùng Clustered FS như VMFS) |

---

## 3. Hướng dẫn thực hiện chi tiết (Web UI & CLI)

> **Quy ước trong hướng dẫn này:**
> - Thay `01` bằng **số thứ tự nhóm của bạn** (ví dụ nhóm 5 thì đổi thành `05` hoặc `group05` theo quy định lớp).
> - Tên Pool: `labpool` | Tên Dataset cha: `clouddata`
> - Đường dẫn SMB: `/mnt/labpool/clouddata/01_smb`
> - Đường dẫn NFS: `/mnt/labpool/clouddata/01_nfs`
> - Tên iSCSI: `01_block`

---

### Giai đoạn 1: Cấu hình mạng ảo (Virtual Network) & Hypervisor

#### 1.1. Tạo mạng ảo trên VMware Workstation Pro
- **GUI:**
  1. Mở VMware Workstation Pro → **Edit → Virtual Network Editor → Change Settings**.
  2. Chọn `VMnet8` (NAT) hoặc tạo mới `VMnet2` (NAT/Host-Only).
  3. Đặt Subnet IP: `192.168.100.0`, Subnet mask: `255.255.255.0`.
  4. Nhấn **NAT Settings** xác nhận Gateway là `192.168.100.2`.
  5. Khi tạo mọi VM (ESXi, TrueNAS, Windows, Linux), chọn Network Adapter là `Custom -> VMnet8` (hoặc `VMnet2`).

#### 1.2. (Nếu dùng Phương án A) Cài đặt ESXi trên VMware Workstation Pro
- Tạo VM mới → Guest OS: **VMware ESX → VMware ESXi 7.x/8.x**.
- Cấu hình tối thiểu: **4 vCPU** (bật *Virtualize Intel VT-x/EPT*), **8–12 GB RAM**, **40 GB Disk**, Network gắn vào `VMnet8`.
- Boot từ file ISO ESXi, cài đặt và đặt mật khẩu `root`.
- Cấu hình Static IP `192.168.100.10` tại màn hình DCUI (phím `F2` → *Configure Management Network*).
- Truy cập Web UI quản trị ESXi tại: `https://192.168.100.10`.

---

### Giai đoạn 2: Cài đặt Windows VM, Linux VM & Kiểm thử SSH

#### 2.1. Cấu hình Linux VM (Ubuntu Server/Desktop) — IP `192.168.100.40`
Mở Terminal trên Linux VM và chạy CLI:

```bash
# 1. Đặt IP tĩnh (Ubuntu sử dụng Netplan)
sudo tee /etc/netplan/01-lab-net.yaml <<'EOF'
network:
  version: 2
  ethernets:
    ens33:
      addresses:
        - 192.168.100.40/24
      routes:
        - to: default
          via: 192.168.100.2
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
EOF
# Lưu ý: kiểm tra tên card mạng thực tế bằng lệnh `ip a` (có thể là ens33, ens160, eth0...)
sudo netplan apply

# 2. Cài đặt và kích hoạt SSH Server + các gói client cho NFS và iSCSI
sudo apt update
sudo apt install -y openssh-server nfs-common open-iscsi

# 3. Kiểm tra SSH Server đang chạy và mở firewall (nếu ufw bật)
sudo systemctl enable --now ssh
sudo systemctl status ssh
sudo ufw allow 22/tcp 2>/dev/null || true
```

#### 2.2. Cấu hình Windows VM — IP `192.168.100.30`
- **GUI:** `Settings → Network & Internet → Ethernet → Edit IP assignment → Manual (IPv4)` → IP `192.168.100.30`, Prefix `24`, Gateway `192.168.100.2`, DNS `8.8.8.8`.
- **CLI (PowerShell chạy với quyền Administrator):**

```powershell
# Xem tên card mạng
Get-NetAdapter

# Đặt IP tĩnh (thay "Ethernet0" theo tên card mạng thực tế)
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.100.30 -PrefixLength 24 -DefaultGateway 192.168.100.2
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses ("8.8.8.8","1.1.1.1")
```

#### 2.3. Kiểm thử kết nối SSH từ Windows VM → Linux VM
- **CLI (PowerShell / CMD trên Windows VM):**
  ```powershell
  # Kiểm tra ping và cổng 22
  ping 192.168.100.40
  Test-NetConnection -ComputerName 192.168.100.40 -Port 22

  # Kết nối SSH (thay <linux_user> bằng tên user trên Linux VM)
  ssh <linux_user>@192.168.100.40

  # Sau khi đăng nhập thành công, chạy lệnh chứng minh đang ở trên Linux VM:
  hostname && ip a && whoami
  ```
- **GUI:** Mở **PuTTY** hoặc **MobaXterm** → Host Name: `192.168.100.40`, Port: `22`, Connection type: `SSH` → **Open** và đăng nhập.

---

### Giai đoạn 3: Tạo máy ảo TrueNAS (5 ổ cứng ảo) & Cài đặt

1. Trên VMware Workstation Pro (hoặc ESXi), tạo VM mới:
   - **OS:** Linux (nếu cài TrueNAS SCALE — khuyến nghị vì giao diện hiện đại, hỗ trợ chuẩn theo link hướng dẫn iSCSI trong đề) hoặc FreeBSD 64-bit (nếu cài TrueNAS CORE).
   - **RAM:** Tối thiểu **4 GB** (khuyến nghị **8 GB** cho ZFS).
   - **CPU:** 2 vCPU.
   - **Network:** Gắn vào cùng mạng `VMnet8` (`192.168.100.0/24`).
   - **Ổ cứng ảo (Tổng cộng 5 ổ):**
     - **Hard Disk 1:** `20 GB` (dùng cài OS TrueNAS).
     - **Hard Disk 2:** `20 GB` (Data Disk 1).
     - **Hard Disk 3:** `20 GB` (Data Disk 2).
     - **Hard Disk 4:** `20 GB` (Data Disk 3).
     - **Hard Disk 5:** `20 GB` (Data Disk 4).
     *(Nên chọn "Store virtual disk as a single file" và KHÔNG chọn "Allocate all disk space now" để tiết kiệm dung lượng ổ cứng thật).*
2. Gắn file ISO TrueNAS và khởi động VM:
   - Chọn **1. Install/Upgrade**.
   - **Quan trọng:** Chỉ tick chọn **1 ổ duy nhất** (ví dụ `sda` - ổ 20GB đầu tiên) để cài OS. Không tick 4 ổ còn lại.
   - Đặt mật khẩu cho tài khoản quản trị (`truenas_admin` ở SCALE hoặc `root` ở CORE).
   - Hoàn tất cài đặt, tháo file ISO và **Reboot**.
3. Đặt IP tĩnh trên màn hình **Console Setup (CLI)** của TrueNAS:
   - Chọn `1) Configure network interfaces` → chọn card mạng (vd: `ens33` / `em0`).
   - Tắt DHCP (`ipv4_dhcp = no`), thêm alias `192.168.100.20/24` → Lưu (`a` / Apply).
   - Chọn `4) Configure default route` (hoặc mục Default Gateway) → nhập `192.168.100.2`.
4. Mở trình duyệt từ máy Host hoặc Windows VM, truy cập **TrueNAS Web UI**: `http://192.168.100.20`.

---

### Giai đoạn 4: Cấu hình RAID (ZFS Pool), Datasets & User trên TrueNAS

#### 4.1. Tạo ZFS Pool (RAIDZ1) từ 4 ổ Data
- **Trên Web UI:**
  1. Vào **Storage → Create Pool** (TrueNAS SCALE) hoặc **Storage → Pools → Add** (TrueNAS CORE).
  2. **Name:** `labpool`.
  3. **Data VDevs:** Layout chọn **RAIDZ1** (hoặc **RAIDZ2**). Chọn cả 4 ổ cứng data (`sdb`, `sdc`, `sdd`, `sde`) → **Save And Go To Review → Create Pool**.
- **Trên CLI (TrueNAS Shell / SSH):**
  ```bash
  # Kiểm tra danh sách ổ đĩa
  lsblk -o NAME,SIZE,TYPE,MOUNTPOINT

  # Tạo ZFS pool RAIDZ1 từ 4 ổ data (thay tên thiết bị đúng thực tế)
  sudo zpool create labpool raidz1 /dev/sdb /dev/sdc /dev/sdd /dev/sde

  # Kiểm tra trạng thái RAIDZ1
  sudo zpool status labpool
  ```
  > *Lưu ý:* Nếu tạo Pool bằng `zpool create` qua CLI, nhớ vào Web UI kiểm tra hoặc export/import lại để middleware của TrueNAS đồng bộ đầy đủ với giao diện Web.

#### 4.2. Tạo Datasets và Zvol theo đúng quy ước đường dẫn đề bài

Đề bài yêu cầu:
- SMB path: `mnt/pool_name/dataset_name/your_group_number_smb` → `/mnt/labpool/clouddata/01_smb`
- NFS path: `mnt/pool_name/dataset_name/your_group_number_nfs` → `/mnt/labpool/clouddata/01_nfs`
- iSCSI name: `your_group_number_block` → `01_block`

- **Trên Web UI:**
  1. Vào **Datasets** → chọn `labpool` → **Add Dataset**:
     - Name: `clouddata` → Save.
  2. Chọn `clouddata` → **Add Dataset**:
     - Name: `01_smb` | Share Type: **SMB** → Save.
  3. Chọn `clouddata` → **Add Dataset**:
     - Name: `01_nfs` | Share Type: **Generic** → Save.
  4. Chọn `labpool` (hoặc `clouddata`) → **Add Zvol**:
     - Zvol name: `01_block` | Size: `10 GiB` → Save.

- **Trên CLI (TrueNAS Shell):**
  ```bash
  # Tạo dataset cha
  sudo zfs create labpool/clouddata

  # Tạo dataset con cho SMB và NFS
  sudo zfs create labpool/clouddata/01_smb
  sudo zfs create labpool/clouddata/01_nfs

  # Tạo Zvol (block device 10GB) cho iSCSI
  sudo zfs create -V 10G labpool/01_block

  # Kiểm tra lại đường dẫn mount
  zfs list
  ls -ld /mnt/labpool/clouddata/01_smb /mnt/labpool/clouddata/01_nfs
  ```

#### 4.3. Tạo User truy cập SMB & Phân quyền (Permissions)
- **Trên Web UI:**
  1. Vào **Credentials → Local Users → Add**:
     - Full Name: `Lab User`, Username: `labuser`, Password: `Password123!`
     - Tick **Samba Authentication** (TrueNAS SCALE) → Save.
  2. Vào **Datasets** → chọn `01_smb` → **Permissions → Edit**:
     - Set Owner User: `labuser`, Owner Group: `labuser`, tick Apply User & Apply Group → Save.
  3. Vào **Datasets** → chọn `01_nfs` → **Permissions → Edit**:
     - Cấp quyền Read/Write/Execute cho User/Group/Other (hoặc đặt `Mapall User: root` trong cấu hình NFS Share ở bước sau để Linux VM ghi file không bị `Permission denied`).
- **Trên CLI (TrueNAS Shell):**
  ```bash
  # Cấp quyền ghi nhanh cho thư mục NFS trong môi trường lab
  sudo chmod 777 /mnt/labpool/clouddata/01_nfs
  ```

---

### Giai đoạn 5: Cấu hình & Kiểm thử 3 dịch vụ lưu trữ (SMB, NFS, iSCSI)

---

#### 5.1. SMB Share (Windows VM → TrueNAS)

##### Bước A: Tạo SMB Share trên TrueNAS
- **Web UI:**
  1. Vào **Shares → Windows (SMB) Shares → Add**.
  2. **Path:** `/mnt/labpool/clouddata/01_smb`.
  3. **Name:** `01_smb`.
  4. Nhấn **Save** → Khi hỏi bật dịch vụ SMB, chọn **Enable Service**.
- **CLI (TrueNAS SCALE dùng `midclt`):**
  ```bash
  sudo midclt call sharing.smb.create '{"path": "/mnt/labpool/clouddata/01_smb", "name": "01_smb", "enabled": true}'
  sudo midclt call service.start cifs
  sudo midclt call service.update cifs '{"enable": true}'
  ```

##### Bước B: Kết nối & chép file từ Windows VM
- **GUI:**
  1. Mở **File Explorer** → gõ lên thanh địa chỉ: `\\192.168.100.20\01_smb` (hoặc chọn **This PC → Map network drive**).
  2. Đăng nhập bằng `labuser` / `Password123!`.
  3. Tạo và chép file `hello_smb_group01.txt` vào thư mục vừa mở.
- **CLI (PowerShell trên Windows VM):**
  ```powershell
  # Mount SMB share thành ổ Z:
  net use Z: \\192.168.100.20\01_smb /user:labuser Password123!

  # Tạo file test và chép vào SMB share
  "Test SMB from Windows VM - Group 01" | Out-File -FilePath C:\test_smb.txt -Encoding utf8
  Copy-Item C:\test_smb.txt Z:\

  # Kiểm tra file đã có trên share
  dir Z:\
  ```
- **Xác minh trên TrueNAS CLI:**
  ```bash
  ls -la /mnt/labpool/clouddata/01_smb
  ```

---

#### 5.2. NFS Share (Linux VM → TrueNAS)

##### Bước A: Tạo NFS Share trên TrueNAS
- **Web UI:**
  1. Vào **Shares → UNIX (NFS) Shares → Add**.
  2. **Path:** `/mnt/labpool/clouddata/01_nfs`.
  3. **Networks:** `192.168.100.0/24` (hoặc để trống để cho phép tất cả trong lab).
  4. (Khuyến nghị) Mở **Advanced Options**: đặt **Mapall User** = `root`, **Mapall Group** = `wheel` (hoặc `root`) để client ghi file mượt mà.
  5. Nhấn **Save** → Bật dịch vụ **NFS** (**Enable Service**).
- **CLI (TrueNAS SCALE dùng `midclt`):**
  ```bash
  sudo midclt call sharing.nfs.create '{"path": "/mnt/labpool/clouddata/01_nfs", "networks": ["192.168.100.0/24"], "mapall_user": "root", "mapall_group": "root", "enabled": true}'
  sudo midclt call service.start nfs
  sudo midclt call service.update nfs '{"enable": true}'
  ```

##### Bước B: Mount & chép file từ Linux VM (CLI)
```bash
# 1. Kiểm tra danh sách NFS share đang mở từ TrueNAS
showmount -e 192.168.100.20

# 2. Tạo thư mục mount và mount NFS share
sudo mkdir -p /mnt/nfs_01
sudo mount -t nfs 192.168.100.20:/mnt/labpool/clouddata/01_nfs /mnt/nfs_01

# 3. Kiểm tra đã mount thành công
df -h | grep nfs_01

# 4. Tạo file và chép vào NFS share
echo "Test NFS from Linux VM - Group 01" > ~/test_nfs.txt
sudo cp ~/test_nfs.txt /mnt/nfs_01/
ls -la /mnt/nfs_01/
```
- **Xác minh trên TrueNAS CLI:**
  ```bash
  ls -la /mnt/labpool/clouddata/01_nfs
  ```

---

#### 5.3. iSCSI Share (`01_block`)

##### Bước A: Cấu hình iSCSI Target trên TrueNAS
- **Web UI (Dùng Wizard cho nhanh và chuẩn):**
  1. Vào **Shares → Block (iSCSI) Shares Targets → Wizard**.
  2. **Bước 1 - Create or Choose Block Device:**
     - **Name:** `01_block`
     - **Extent Type:** `Device`
     - **Device:** chọn `labpool/01_block` (Zvol 10GB đã tạo ở Giai đoạn 4).
     - **Sharing Platform:** chọn `Modern OS` (hoặc `VMware`).
  3. **Bước 2 - Portal:**
     - Chọn `Create New` → IP Address: `0.0.0.0` (hoặc `192.168.100.20`), Port: `3260`.
  4. **Bước 3 - Initiator:**
     - Để trống **Initiators** (cho phép mọi initiator trong mạng lab kết nối) hoặc điền subnet `192.168.100.0/24`.
  5. **Bước 4 - Confirm Options:** Nhấn **Save**.
  6. Vào **System Settings → Services** → Bật dịch vụ **iSCSI** (Start + tick Start Automatically).

- **CLI (TrueNAS SCALE dùng `midclt`):**
  ```bash
  # 1. Tạo Portal lắng nghe cổng 3260
  sudo midclt call iscsi.portal.create '{"listen": [{"ip": "0.0.0.0", "port": 3260}]}'

  # 2. Tạo Initiator Group (cho phép tất cả trong lab)
  sudo midclt call iscsi.initiator.create '{"initiators": [], "comment": "Lab Initiators"}'

  # 3. Tạo Target tên 01_block (giả sử portal id=1, initiator id=1)
  sudo midclt call iscsi.target.create '{"name": "01_block", "groups": [{"portal": 1, "initiator": 1}]}'

  # 4. Tạo Extent trỏ tới Zvol labpool/01_block
  sudo midclt call iscsi.extent.create '{"name": "01_block_extent", "type": "DISK", "disk": "zvol/labpool/01_block"}'

  # 5. Gắn Target (id=1) với Extent (id=1)
  sudo midclt call iscsi.targetextent.create '{"target": 1, "extent": 1, "lunid": 0}'

  # 6. Khởi động dịch vụ iSCSI
  sudo midclt call service.start iscsitarget
  sudo midclt call service.update iscsitarget '{"enable": true}'
  ```

##### Bước B (Cách 1): Kết nối, khởi tạo ổ đĩa & chép file từ **Linux VM (CLI)**
```bash
# 1. Khởi động dịch vụ open-iscsi
sudo systemctl enable --now iscsid open-iscsi

# 2. Dò tìm (Discovery) các iSCSI Target trên TrueNAS
sudo iscsiadm -m discovery -t sendtargets -p 192.168.100.20:3260
# Kết quả sẽ trả về IQN, ví dụ: iqn.2005-10.org.freenas.ctl:01_block

# 3. Đăng nhập (Login) vào Target (thay đúng chuỗi IQN ở bước trên)
sudo iscsiadm -m node -T iqn.2005-10.org.freenas.ctl:01_block -p 192.168.100.20:3260 --login

# 4. Kiểm tra ổ đĩa thô mới xuất hiện (ví dụ /dev/sdb dung lượng 10G)
lsblk

# 5. Khởi tạo phân vùng & format ext4 (CẨN THẬN chọn đúng tên đĩa mới, vd /dev/sdb)
sudo mkfs.ext4 /dev/sdb

# 6. Mount ổ đĩa và chép file kiểm thử
sudo mkdir -p /mnt/iscsi_01
sudo mount /dev/sdb /mnt/iscsi_01
df -h | grep iscsi_01

echo "Test iSCSI Block Storage - Group 01" > ~/test_iscsi.txt
sudo cp ~/test_iscsi.txt /mnt/iscsi_01/
ls -la /mnt/iscsi_01/
```

##### Bước B (Cách 2): Kết nối, khởi tạo ổ đĩa & chép file từ **Windows VM (GUI & CLI)**
- **GUI:**
  1. Mở **iSCSI Initiator** (gõ trong Start Menu → đồng ý bật service nếu hỏi).
  2. Tab **Targets** → ô *Target* nhập `192.168.100.20` → nhấn **Quick Connect** → thấy `iqn...01_block` trạng thái **Connected** → **Done**.
  3. Mở **Disk Management** (`diskmgmt.msc`) → cửa sổ **Initialize Disk** hiện lên → chọn **GPT** → **OK**.
  4. Chuột phải vào vùng *Unallocated* (10 GB) → **New Simple Volume** → Format **NTFS**, gán ký tự ổ đĩa (vd `E:`).
  5. Mở ổ `E:` trong File Explorer và chép file `test_iscsi_win.txt` vào.
- **CLI (PowerShell chạy với quyền Administrator):**
  ```powershell
  # 1. Bật dịch vụ MSiSCSI
  Set-Service -Name MSiSCSI -StartupType Automatic
  Start-Service MSiSCSI

  # 2. Kết nối tới TrueNAS iSCSI Portal & Target
  New-IscsiTargetPortal -TargetPortalAddress 192.168.100.20
  Get-IscsiTarget | Connect-IscsiTarget -IsPersistent $true

  # 3. Xem ổ đĩa thô mới nhận (PartitionStyle = RAW)
  Get-Disk

  # 4. Khởi tạo GPT, tạo phân vùng, format NTFS và gán ổ E: (thay Number 1 bằng số đĩa RAW thực tế)
  Initialize-Disk -Number 1 -PartitionStyle GPT
  New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E | Format-Volume -FileSystem NTFS -NewFileSystemLabel "iSCSI_01" -Confirm:$false

  # 5. Chép file kiểm thử vào ổ iSCSI
  "Test iSCSI from Windows VM - Group 01" | Out-File -FilePath E:\test_iscsi.txt -Encoding utf8
  dir E:\
  ```

---

### Giai đoạn 6 (Mở rộng — Không bắt buộc): Gắn NFS Datastore vào ESXi

- **Trên ESXi Web UI (`https://192.168.100.10`):**
  1. Vào **Storage → Datastores → New datastore**.
  2. Chọn **Mount NFS datastore** → Next.
  3. Nhập:
     - **Name:** `TrueNAS_NFS_01`
     - **NFS server:** `192.168.100.20`
     - **NFS share:** `/mnt/labpool/clouddata/01_nfs`
     - **NFS version:** `NFS 3` (hoặc `NFS 4.1`).
  4. Finish → Tạo một VM mới trên ESXi và ở bước chọn Storage, chọn `TrueNAS_NFS_01`.

- **Trên ESXi CLI (SSH vào ESXi):**
  ```bash
  esxcli storage nfs add -H 192.168.100.20 -s /mnt/labpool/clouddata/01_nfs -v TrueNAS_NFS_01
  esxcli storage nfs list
  ```

---

## 4. Checklist nghiệm thu & Gợi ý kịch bản Video thuyết trình

### 4.1. Checklist trước khi quay video
- [ ] Đã vẽ xong sơ đồ kiến trúc Datacenter của nhóm (có thể xuất các sơ đồ Mermaid ở mục 2 thành ảnh/slide).
- [ ] Windows VM (`192.168.100.30`) SSH thành công vào Linux VM (`192.168.100.40`).
- [ ] TrueNAS VM có đủ **5 ổ cứng ảo** (show trong Settings của VMware & `zpool status` có RAIDZ1/RAIDZ2).
- [ ] Đường dẫn SMB đúng chuẩn: `/mnt/<pool>/<dataset>/<group>_smb` và chép được file từ Windows VM.
- [ ] Đường dẫn NFS đúng chuẩn: `/mnt/<pool>/<dataset>/<group>_nfs` và chép được file từ Linux VM.
- [ ] Tên iSCSI đúng chuẩn: `<group>_block`, đã khởi tạo/format ổ đĩa và chép được file từ Linux/Windows VM.
- [ ] Video có **mặt của tất cả thành viên** và **mỗi thành viên đặt tối thiểu 1 câu hỏi** thảo luận cho người thuyết trình.

### 4.2. Gợi ý câu hỏi thảo luận cho các thành viên trong video
1. *Tại sao máy ảo TrueNAS cần tới 5 ổ cứng ảo mà không dùng chung 1 ổ cho cả hệ điều hành và dữ liệu?*
   - Trả lời: TrueNAS tách biệt hoàn toàn **Boot Pool** (1 ổ cài OS) và **Data Pool** (4 ổ cấu hình ZFS RAIDZ1/RAIDZ2) để đảm bảo an toàn dữ liệu khi OS gặp sự cố và tận dụng cơ chế dự phòng lỗi ổ cứng của RAID.
2. *Sự khác biệt cốt lõi giữa SMB/NFS và iSCSI là gì? Tại sao iSCSI phải qua bước khởi tạo (Initialize) và format ổ đĩa trên máy khách?*
   - Trả lời: SMB và NFS là **File-level storage** (TrueNAS quản lý hệ thống tập tin ZFS, client chỉ truy cập thư mục). Còn iSCSI là **Block-level storage**, TrueNAS cấp một ổ đĩa thô (raw block device) qua mạng IP nên hệ điều hành client thấy nó như ổ cứng gắn trong và phải tự phân vùng/format (NTFS hoặc ext4).
3. *Nếu 1 trong 4 ổ cứng data của ZFS RAIDZ1 bị hỏng thì dữ liệu trên các share SMB/NFS/iSCSI có bị mất không?*
   - Trả lời: Không mất dữ liệu vì RAIDZ1 lưu thông tin chẵn lẻ (parity) phân tán tương tự RAID-5, chịu được lỗi đồng thời 1 ổ đĩa; tuy nhiên hiệu năng sẽ giảm và cần thay ổ mới để rebuild (resilver).
4. *Vì sao trong bài lab này nên cấu hình Static IP thay vì dùng DHCP cho TrueNAS và Linux VM?*
   - Trả lời: Nếu IP thay đổi sau khi khởi động lại, các điểm mount NFS, ổ mạng SMB, iSCSI portal và kết nối SSH sẽ bị gián đoạn và phải cấu hình lại.

---

## 5. Hướng dẫn thực hiện trực tiếp trên máy Local Ubuntu hiện tại (KVM / QEMU + libvirt + virt-manager)

Máy local hiện tại (**Ubuntu Linux, AMD Ryzen 5 4600H — 12 luồng, 30 GiB RAM, 276 GB NVMe trống, đã bật AMD-V + `/dev/kvm` + `nested=1`**) phù hợp hoàn toàn để chạy Lab 02 bằng **KVM/QEMU + `libvirt` + `virt-manager`** (được cho phép ở mục 7 của [practice.md](practice.md)).

> **Lưu ý về cấu trúc lưu trữ:** Toàn bộ file ISO và ổ cứng ảo của Lab 02 sẽ được gom gọn vào 1 thư mục duy nhất `/var/lib/libvirt/images/lab2` để sau khi quay xong video report có thể xóa sạch 100% không để lại rác.

### 5.1. Bước 1: Cài đặt KVM / QEMU, libvirt và virt-manager

Chạy các lệnh sau trên Terminal của máy host Ubuntu:

```bash
# 1. Cập nhật và cài đặt bộ công cụ KVM + libvirt + virt-manager + UEFI/TPM (cho Windows 11)
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients \
  bridge-utils virt-manager virtinst ovmf swtpm swtpm-tools

# 2. Kích hoạt dịch vụ libvirtd
sudo systemctl enable --now libvirtd
sudo systemctl status libvirtd --no-pager

# 3. Thêm user hiện tại vào nhóm kvm và libvirt để không cần gõ sudo khi mở virt-manager
sudo usermod -aG kvm,libvirt "$USER"

# Áp dụng nhóm mới ngay trong phiên terminal hiện tại (hoặc đăng xuất/đăng nhập lại cho GUI)
newgrp libvirt

# 4. Tạo thư mục riêng chứa ISO và ổ đĩa ảo cho Lab 02
sudo mkdir -p /var/lib/libvirt/images/lab2/iso
sudo mkdir -p /var/lib/libvirt/images/lab2/disks
sudo chown -R libvirt-qemu:kvm /var/lib/libvirt/images/lab2
sudo chmod -R 775 /var/lib/libvirt/images/lab2
```

### 5.2. Bước 2: Chuẩn bị 3 file ISO

Tải 3 file ISO sau và đặt vào `/var/lib/libvirt/images/lab2/iso/`:
1. **TrueNAS SCALE** (khuyến nghị) hoặc **TrueNAS CORE**: `truenas.iso`
   - Tải tại: `https://www.truenas.com/download-truenas-community-edition/` (hoặc link Google Drive của giảng viên trong `practice.md`).
2. **Ubuntu Server 24.04 LTS** (nhẹ, ~2.6 GB): `ubuntu-server.iso`
   - Tải nhanh bằng CLI:
     ```bash
     sudo wget -O /var/lib/libvirt/images/lab2/iso/ubuntu-server.iso \
       https://releases.ubuntu.com/24.04.2/ubuntu-24.04.2-live-server-amd64.iso
     ```
3. **Windows 10 hoặc Windows 11**: `windows.iso`
   - Tải từ trang chủ Microsoft hoặc copy vào `/var/lib/libvirt/images/lab2/iso/windows.iso`.

Kiểm tra quyền đọc cho `libvirt-qemu`:
```bash
sudo chmod 644 /var/lib/libvirt/images/lab2/iso/*.iso
ls -lh /var/lib/libvirt/images/lab2/iso/
```

### 5.3. Bước 3: Tạo mạng ảo `lab2-net` (`192.168.100.0/24`, Gateway `192.168.100.2`)

Đặt Gateway đúng là `192.168.100.2` để khớp 100% với quy hoạch IP tĩnh ở Mục 2 và Mục 3.

- **Cách 1 — Qua CLI (`virsh`):**
  ```bash
  cat <<'EOF' > /tmp/lab2-net.xml
  <network>
    <name>lab2-net</name>
    <forward mode='nat'/>
    <bridge name='virbr-lab2' stp='on' delay='0'/>
    <ip address='192.168.100.2' netmask='255.255.255.0'>
      <dhcp>
        <range start='192.168.100.100' end='192.168.100.200'/>
      </dhcp>
    </ip>
  </network>
  EOF

  sudo virsh net-define /tmp/lab2-net.xml
  sudo virsh net-start lab2-net
  sudo virsh net-autostart lab2-net
  sudo virsh net-list --all
  rm -f /tmp/lab2-net.xml
  ```

- **Cách 2 — Qua GUI (`virt-manager`):**
  1. Mở ứng dụng **Virtual Machine Manager** (`virt-manager`).
  2. Vào **Edit → Connection Details → tab Virtual Networks → dấu `+`**.
  3. Đặt Name: `lab2-net`, Mode: `NAT`, Network: `192.168.100.0/24` → **Finish**.

### 5.4. Bước 4: Tạo 3 máy ảo (TrueNAS 5 ổ cứng, Linux VM, Windows VM)

Bạn có thể tạo cực nhanh bằng lệnh **`virt-install` (CLI)** bên dưới, sau đó mở **`virt-manager` (GUI)** để xem màn hình console cài OS (hoặc tạo hoàn toàn bằng nút *New Virtual Machine* trên GUI `virt-manager`).

#### A. Tạo TrueNAS VM (`lab2-truenas`) — 2 vCPU, 6 GB RAM, 5 ổ cứng ảo thin-provisioned
```bash
# Tạo 5 ổ đĩa ảo QCOW2 (1 ổ Boot 20GB + 4 ổ Data 20GB mỗi ổ — thin-provisioned nên chỉ chiếm vài MB ban đầu)
for d in boot data1 data2 data3 data4; do
  sudo qemu-img create -f qcow2 "/var/lib/libvirt/images/lab2/disks/truenas-${d}.qcow2" 20G
done

# Khởi tạo VM TrueNAS gắn đủ 5 ổ cứng và nối vào mạng lab2-net
sudo virt-install \
  --name lab2-truenas \
  --ram 6144 \
  --vcpus 2 \
  --cpu host-passthrough \
  --os-variant debian12 \
  --disk path=/var/lib/libvirt/images/lab2/disks/truenas-boot.qcow2,bus=scsi,format=qcow2 \
  --disk path=/var/lib/libvirt/images/lab2/disks/truenas-data1.qcow2,bus=scsi,format=qcow2 \
  --disk path=/var/lib/libvirt/images/lab2/disks/truenas-data2.qcow2,bus=scsi,format=qcow2 \
  --disk path=/var/lib/libvirt/images/lab2/disks/truenas-data3.qcow2,bus=scsi,format=qcow2 \
  --disk path=/var/lib/libvirt/images/lab2/disks/truenas-data4.qcow2,bus=scsi,format=qcow2 \
  --controller type=scsi,model=virtio-scsi \
  --cdrom /var/lib/libvirt/images/lab2/iso/truenas.iso \
  --network network=lab2-net,model=virtio \
  --graphics spice \
  --noautoconsole
```
> Sau khi chạy xong, mở `virt-manager` → double-click `lab2-truenas` để cài đặt OS TrueNAS vào **duy nhất ổ đầu tiên (`sda`)**, rồi đặt IP tĩnh `192.168.100.20/24`, Gateway `192.168.100.2`. Từ trình duyệt trên chính máy Ubuntu host, bạn có thể vào thẳng Web UI tại `http://192.168.100.20`!

#### B. Tạo Linux VM (`lab2-linux`) — 2 vCPU, 2 GB RAM, 20 GB Disk
```bash
sudo virt-install \
  --name lab2-linux \
  --ram 2048 \
  --vcpus 2 \
  --cpu host-passthrough \
  --os-variant ubuntu24.04 \
  --disk path=/var/lib/libvirt/images/lab2/disks/linux.qcow2,size=20,bus=virtio,format=qcow2 \
  --cdrom /var/lib/libvirt/images/lab2/iso/ubuntu-server.iso \
  --network network=lab2-net,model=virtio \
  --graphics spice \
  --noautoconsole
```
> Mở `virt-manager` → double-click `lab2-linux` để cài Ubuntu Server (tick chọn cài **OpenSSH Server** ngay trong trình cài đặt), rồi cấu hình IP tĩnh `192.168.100.40/24` theo Giai đoạn 2.1.

#### C. Tạo Windows VM (`lab2-windows`) — 4 vCPU, 6 GB RAM, 40 GB Disk
> Dùng `bus=sata` và card mạng `model=e1000e` giúp Windows nhận sẵn ổ cứng và mạng ngay lập tức mà **không cần tải thêm VirtIO driver ISO**.

```bash
sudo virt-install \
  --name lab2-windows \
  --ram 6144 \
  --vcpus 4 \
  --cpu host-passthrough \
  --os-variant win10 \
  --disk path=/var/lib/libvirt/images/lab2/disks/windows.qcow2,size=40,bus=sata,format=qcow2 \
  --cdrom /var/lib/libvirt/images/lab2/iso/windows.iso \
  --network network=lab2-net,model=e1000e \
  --boot uefi \
  --tpm backend.type=emulator,backend.version=2.0,model=tpm-tis \
  --graphics spice \
  --noautoconsole
```
*(Nếu cài Windows 11, đổi `--os-variant win10` thành `--os-variant win11`; nếu cài Windows 10 cũ không cần TPM/UEFI có thể bỏ dòng `--boot uefi` và `--tpm ...`).*

### 5.5. Các lệnh quản lý nhanh & Snapshot trước khi quay Video Report

```bash
# Xem trạng thái tất cả VM
sudo virsh list --all

# Bật / tắt mềm / tắt nóng VM
sudo virsh start lab2-truenas
sudo virsh shutdown lab2-linux
sudo virsh destroy lab2-windows

# Xem IP các VM đang nhận trên mạng lab2-net
sudo virsh net-dhcp-leases lab2-net

# (Rất nên làm) Chụp Snapshot trước khi demo để nếu lỡ thao tác sai có thể khôi phục trong 5 giây
sudo virsh snapshot-create-as --domain lab2-truenas --name before-demo
sudo virsh snapshot-create-as --domain lab2-linux --name before-demo

# Khôi phục snapshot nếu cần:
# sudo virsh snapshot-revert --domain lab2-truenas --snapshotname before-demo
```

Sau khi 3 VM đã chạy trên mạng `lab2-net` với các IP `192.168.100.20` (TrueNAS), `192.168.100.30` (Windows), `192.168.100.40` (Linux), thực hiện tiếp **Giai đoạn 4 và Giai đoạn 5** ở Mục 3 để cấu hình RAID, SMB, NFS, iSCSI và demo quay video.

---

## 6. Hướng dẫn Dọn dẹp & Xóa sạch sau khi quay xong Video Report

Sau khi đã quay xong video và nộp bài, bạn có 2 mức dọn dẹp tùy nhu cầu:

### Mức 1 (Khuyến nghị): Xóa sạch toàn bộ VM, ổ cứng ảo, Snapshot, ISO và mạng ảo Lab 02
*Giải phóng toàn bộ dung lượng NVMe (~30–60 GB), nhưng vẫn giữ lại KVM/libvirt nếu sau này cần dùng cho môn khác.*

```bash
# 1. Tắt cưỡng bức (nếu đang chạy) và xóa định nghĩa 3 VM cùng toàn bộ snapshot & NVRAM
for vm in lab2-truenas lab2-linux lab2-windows; do
  sudo virsh destroy "$vm" 2>/dev/null || true
  for snap in $(sudo virsh snapshot-list --domain "$vm" --name 2>/dev/null); do
    sudo virsh snapshot-delete --domain "$vm" --snapshotname "$snap"
  done
  sudo virsh undefine "$vm" --nvram --remove-all-storage 2>/dev/null || \
    sudo virsh undefine "$vm" --remove-all-storage 2>/dev/null || true
done

# 2. Tắt và xóa mạng ảo lab2-net
sudo virsh net-destroy lab2-net 2>/dev/null || true
sudo virsh net-undefine lab2-net 2>/dev/null || true

# 3. Xóa toàn bộ thư mục chứa ổ đĩa ảo và file ISO của Lab 02
sudo rm -rf /var/lib/libvirt/images/lab2

# 4. Kiểm tra đã sạch VM, mạng ảo và dung lượng trống đã được giải phóng
sudo virsh list --all
sudo virsh net-list --all
df -h /
```

### Mức 2 (Gỡ bỏ hoàn toàn): Trả máy về trạng thái sạch như trước khi cài KVM
*Chạy **Mức 1** trước, sau đó chạy tiếp các lệnh dưới đây:*

```bash
# 1. Dừng và vô hiệu hóa dịch vụ libvirtd
sudo systemctl disable --now libvirtd libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket 2>/dev/null || true

# 2. Gỡ sạch toàn bộ gói KVM, QEMU, libvirt, virt-manager và các gói phụ thuộc không còn dùng
sudo apt purge -y qemu-kvm qemu-system-x86 libvirt-daemon-system libvirt-clients \
  bridge-utils virt-manager virtinst ovmf swtpm swtpm-tools
sudo apt autoremove --purge -y
sudo apt autoclean

# 3. Xóa cấu hình và dữ liệu còn sót của libvirt
sudo rm -rf /etc/libvirt /var/lib/libvirt /var/log/libvirt

# 4. Gỡ user khỏi nhóm libvirt và kvm (tùy chọn)
sudo gpasswd -d "$USER" libvirt 2>/dev/null || true
sudo gpasswd -d "$USER" kvm 2>/dev/null || true

# 5. Xác nhận không còn interface ảo virbr-lab2 và kiểm tra lại dung lượng ổ đĩa
ip link show | grep virbr || echo "Không còn bridge ảo nào"
df -h /
```
