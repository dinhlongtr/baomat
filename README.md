Các phần mềm cần chuẩn bị:
VMware Workstation Pro 26h2
WinRAR x64
Crypto Tool
2 Phần mềm Diệt Virus
Suggestions:
360 Security
Avast Security
AVG Security

Bộ cài cần chuẩn bị:
Windows 10 Pro hoặc Windows 11 Pro
Windows Server 2022 21H2

THỰC HÀNH
Nhận biết mô hình:
Mô hình NAT Server
Trước và sau Server đều có IP, nhưng chiều In không có Default Gateway.
Mô hình NAT thường sẽ là:
In-NAT Server - Out
In: máy trong mạng nội bộ
NAT Server: Máy chủ mạng
Out: Luồng ra Internet.

Tạo 2 máy ảo một máy windows server 2022 và một máy Windows 10 Pro.
Máy Server, thêm một Card mạng nữa. Ethernet0 để VMnet1, cái còn lại để NAT
Bật server
ấn Windows + R → ncpa.cpl
Chuột phải vào card mạng đầu tiên, ấn rename đổi thành IN
Còn lại đặt là OUT

Cách đặt IP:
Tại server, card IN đặt IP là xx.xx.xx.1; Default Gateway: để trống;
card out để Obtain an IP Address Automatically
Mở Server Manager; add roles & features → Cài Routing & Remote Access vào

Sau khi cài xong, vào Manage tools trong Server Manager Bật Routing & Remote Access

Chuột phải vào tên server → Chọn Configure and enable Routing...
Cửa sổ configuration hiện ra Next → Chọn NAT - Network Address Translation

Tại đây, chọn vào card out và ấn Next
Chuyển qua Client Đặt IP cho máy Windows 10 Pro, gồm phần NetID của máy server đặt cho card in host ID đặt khác với Server. IP Cho client tôi đặt ở đây là 192.168.10.10

Kiểm tra kết nối mạng bằng cách ping cho google.com Default Gateway

Mở 2 cửa sổ wireshark→ Chọn một bên in một bên out sau đó ở máy win10 ping đến google.com rồi qua wireshark chụp kết quả.

Thiết lập firewall cho mạng.
Trên server truy cập control Panel theo đường dẫn sau: Control Panel → Windows Defender Firewalls Advanced Settings Phần Inbound Rules chọn new Rule

Chọn vào Custom → Next

Protocol Type chọn TCP → Next

Allow Connection → Next 2 lần Đặt tên Finish
Làm lại với Protocol Type là UDP.

Cài đặt hẹn thời gian với Task Scheduler. 
Bật Task Scheduler trên Server lên Create Task 
Đặt tên là {Start Time}

Qua tab Triggers Ấn New
Phần Program Scripts → Gõ lệnh sau: 

Qua tab Action và chọn New
Tại program scripts: gõ lệnh này vào
Set-NetFirewallRule -Name 'Block_Employee_Net' -Enabled True 

Làm thêm 1 cái tương tự nữa để mở mạng vào 11:00 AM với lệnh: 
Set-NetFirewallRule -Name 'Block_Employee_Net' -Enabled True
