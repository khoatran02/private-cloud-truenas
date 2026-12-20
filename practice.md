Tài liệu và thông tin cho bài lab 02:

1. Các bạn xem tài liệu bên dưới (Chapter 1, 2, 3 và 9) để chuẩn bị cho bài lab 02.
https://drive.google.com/file/d/1lQbiBjrvV5Gal2q6fNy-aA4_iLeAkp0T/view?usp=share_link

2. Trong bài lab 02, các bạn sẽ vẽ kiến trúc datacenter của nhóm và triển khai một private cloud với các thành phần bên dưới:
- 1 Hypervisor,
- 1 Network,
- Tổi thiểu 1 Windows VM và 1 Linux VM kết nối đến network ở trên, thể hiện việc kết nối SSH từ Windows VM (SSH Client) đến Linux VM (SSH Server),
- Storage.

3. Các bạn ưu tiên sử dụng VMware Workstation Pro ( https://drive.google.com/drive/folders/1R286I4Wim-1boA3TeY-nUeBXCwAHMoJh?usp=sharing , hoặc https://support.broadcom.com/group/ecx/free-downloads ), sau đó cài đặt ESXi trên nền VMware Workstation Pro để thực hiện bài lab.
Các bạn có thể cài đặt trực tiếp ESXi trên một bare-metal server nếu có phần cứng phù hợp.
Trường hợp gặp khó khăn về phần cứng trong việc đáp ứng yêu cầu của ESXi, các bạn có thể làm trực tiếp trên VMware Workstation Pro hoặc VMware Fusion, không thông qua ESXi.

4. Sử dụng VMware Workstation Pro hoặc Fusion, các bạn tạo một máy ảo với 5 ổ cứng ảo, và cài đặt phần mềm TrueNAS vào máy ảo: https://www.truenas.com/docs/core/gettingstarted/install/ , hoặc https://drive.google.com/drive/folders/1R286I4Wim-1boA3TeY-nUeBXCwAHMoJh?usp=sharing

5. Sau khi cài đặt máy ảo với 5 ổ cứng ảo các bạn:
- Cấu hình RAID cho TrueNAS, 
- Tạo một SMB share dùng số thứ tự của nhóm mình (Your SMB path should be set to mnt/pool_name/dataset_name/your_group_number_smb),
- Tạo một NFS share dùng số thứ tự của nhóm mình (Your NFS path should be set to mnt/pool_name/dataset_name/your_group_number_nfs),
- Tạo một iSCSI share dùng số thứ tự của nhóm mình (Your iSCSI name should be set to your_group_number_block),
- Chép một file từ máy ảo Windows vào SMB share,
- Chép một file từ máy ảo Linux vào NFS share.
- Truy cập vào dịch vụ iSCSI, khởi tạo ổ đĩa, và chép một file vào ổ đĩa từ máy ảo Linux hoặc Windows: https://www.truenas.com/docs/scale/shares/iscsi/usingiscsishares/

6. Nếu phần cứng hỗ trợ ESXi và/hoặc vCenter, các bạn có thể (phần này không bắt buộc):
- Tạo và thêm NFS datastore vào ESXi, và 
- Tạo một máy ảo trên NFS datastore của ESXi.
- Cài đặt thêm vCenter để quản lý nhiều ESXi hosts và VMs.

7. Các bạn cũng có thể sử dụng vSAN hoặc Ceph để thực hiện bài lab, nếu phù hợp với phần cứng của mình.
Các bạn có thể chọn các phần mềm khác như OpenStack, CloudStack, OpenNebula, hay KVM, nếu phù hợp với phần cứng của mình.

8. Đại diện nhóm quay video thuyết trình và demo quá trình thực hiện bài lab cho các thành viên của nhóm xem (có thể thông qua Google Meet hoặc Zoom), kèm theo thảo luận giữa các thành viên với nhau, mỗi bạn trong nhóm cần có khuôn mặt xuất hiện trực tiếp trong video và cần đặt tối thiểu một câu hỏi cho người thuyết trình trong video, để nộp.

9. Các bạn sẽ thực hiện bài lab tại nhà, nhưng cần đến lớp tham dự buổi học liên quan đến bài lab, để lấy điểm cho môn học.

GVLT.