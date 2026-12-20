# Lab 02 trên Ubuntu · Kết quả mục 5

Ngày triển khai 20/12/2026. Host Ubuntu 26.04.1 LTS chạy KVM, QEMU 10.2.1, libvirt 12.0.0 và virt-manager 5.1.0. Mạng NAT `lab2-net` tự bật qua bridge `virbr-lab2`, gateway và DNS `192.168.100.2`. DHCP cấp phát động từ `.100` đến `.200` và có ba địa chỉ đặt trước theo MAC.

| VM | IPv4 /24 | Tài khoản | vCPU | RAM | Ổ QCOW2 |
|---|---|---|---:|---:|---|
| lab2-truenas | 192.168.100.20 | truenas_admin | 2 | 8 GiB | 5 × 20 GiB |
| lab2-windows | 192.168.100.30 | lab | 4 | 6 GiB | 80 GiB |
| lab2-linux | 192.168.100.40 | lab | 2 | 2 GiB | 20 GiB |

Đã tăng RAM theo [yêu cầu TrueNAS 25.10](https://www.truenas.com/docs/scale/25.10/gettingstarted/install/installingscale/) và tăng dung lượng đĩa theo [yêu cầu Windows 11](https://www.microsoft.com/en-us/windows/windows-11-specifications). Windows dùng UEFI và TPM 2.0. Ba ISO đã được đối chiếu SHA-256 với nguồn phát hành [TrueNAS 25.10.9](https://www.truenas.com/download/), [Ubuntu Server 24.04.5](https://releases.ubuntu.com/24.04/) và [Windows 11 Enterprise Evaluation](https://www.microsoft.com/en-us/evalcenter/download-windows-11-enterprise) dùng thử 90 ngày.

## Minh chứng ngày 20/12/2026

- [Windows có IP tĩnh](evidence/windows-ip.png). Lệnh `ipconfig /all` cho thấy DHCP đã tắt, IP là `192.168.100.30`, gateway và DNS đều là `192.168.100.2`.
- [Windows SSH sang Ubuntu](evidence/windows-ssh-linux.png). Trong Command Prompt trên `lab2-windows`, phiên SSH trả về `lab2-linux`, người dùng `lab` và IP `192.168.100.40/24`.
- [Kết quả kiểm tra trên host](evidence/host-check.txt) ghi nhận ba VM đang chạy, hai snapshot, năm ổ TrueNAS, đăng nhập API TrueNAS thành công, Web UI trả HTTP 200 và Linux ping được TrueNAS. Chưa thử khôi phục snapshot.

## Mở lab

1. Từ desktop Ubuntu, đăng xuất rồi đăng nhập lại một lần để nhận quyền của nhóm `libvirt` và `kvm`. Chạy `virt-manager --connect qemu:///system`. Nhấp đúp tên máy để mở console.
2. Xem mật khẩu trên host tại `/var/lib/libvirt/images/lab2/private/credentials.txt` bằng tài khoản `workspace`. Mỗi dòng gồm tên máy, tài khoản và mật khẩu riêng. Tránh quay tệp này trong video.
3. Mở [TrueNAS Web UI](https://192.168.100.20/) trên host. Chứng chỉ mặc định do máy tự ký.
4. Từ Windows, mở PowerShell và chạy `ssh lab@192.168.100.40`. Sau khi đăng nhập, chạy `hostname`, `whoami` và `ip -br -4 addr`. Máy Linux có sẵn `openssh-server`, `nfs-common` và `open-iscsi`.

### Kiểm tra nhanh trên host

```bash
sudo virsh list --all
sudo virsh net-info lab2-net
sudo virsh domblklist lab2-truenas --details
sudo virsh snapshot-list lab2-truenas
sudo virsh snapshot-list lab2-linux
```

Nếu VM đang tắt, chạy `sudo virsh start <tên-VM>` cho từng máy. Chỉ mạng được cấu hình tự khởi động. Hai snapshot `before-demo` được chụp khi tắt máy sạch, trước khi cấu hình storage. Khôi phục snapshot này sẽ mất các thay đổi thực hiện sau thời điểm chụp. ISO nằm trong `/var/lib/libvirt/images/lab2/iso`, đĩa ảo nằm trong `/var/lib/libvirt/images/lab2/disks`.

## Lưu ý trước khi tạo RAID

Trong TrueNAS, tên ổ boot đã đổi từ `sda` sang `sdc` sau khi khởi động lại. Mở **Storage → Disks** và kiểm tra cột **Serial**. Chỉ chọn **LAB2-data1**, **LAB2-data2**, **LAB2-data3**, **LAB2-data4** cho data pool. Luôn loại **LAB2-boot**. Không chạy nguyên lệnh `zpool create` theo tên ổ ví dụ trong guide.

Các công việc tiếp theo ở [mục 3 của guide](guide.md) gồm giai đoạn 4 và 5 để tạo RAID, dataset, SMB, NFS và iSCSI theo số nhóm trong [đề bài](practice.md). Snapshot hiện có chưa bao gồm các cấu hình này.
