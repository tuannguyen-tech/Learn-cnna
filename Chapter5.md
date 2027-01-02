# Chapter 5 – Analyzing Ethernet LAN Switching

> CCNA 200-301 Official Cert Guide, Volume 1, Second Edition – Wendell Odom. Ghi chú diễn giải theo cấu trúc Chapter 5.

![Switch học địa chỉ MAC và chuyển tiếp frame](images/chapter5-switch-mac-learning.svg)

## 1. LAN Switching Concepts

### Overview of Switching Logic
Switch Layer 2 kết nối thiết bị trong LAN và chuyển Ethernet frame dựa trên MAC đích. Switch học vị trí MAC bằng cách quan sát source MAC của frame đi vào.

Logic cơ bản:
1. Nhận frame trên ingress port.
2. Đọc source MAC và destination MAC.
3. Học source MAC gắn với ingress port.
4. Tra destination MAC trong MAC address table.
5. Quyết định forward, flood hoặc filter.

Switch học từ **source MAC**, nhưng tra cứu để chuyển tiếp theo **destination MAC**.

### Forwarding Known Unicast Frames
Known unicast là frame có MAC đích đã có trong MAC address table.
1. Switch nhận frame ở port A.
2. Học/refresh source MAC trên port A.
3. Tra MAC đích.
4. Nếu MAC đích ở port B khác port nhận, forward ra port B.
5. Không gửi ra các port không liên quan trong VLAN.

Nếu MAC đích được học trên chính ingress port, switch thường filter frame, không gửi ngược lại port vừa nhận.

### Learning MAC Addresses
MAC address table thường gắn VLAN, MAC address, interface/port và loại entry/trạng thái aging tùy nền tảng.

| VLAN | MAC Address | Port |
|---|---|---|
| 10 | 00:11:22:33:44:AA | Gi1/0/1 |
| 10 | 00:11:22:33:44:BB | Gi1/0/2 |

Nếu thiết bị chuyển port và gửi frame, switch có thể cập nhật entry. MAC xuất hiện luân phiên trên nhiều port có thể là dấu hiệu cần kiểm tra topology hoặc loop.

### Flooding Unknown Unicast and Broadcast Frames
- **Unknown unicast:** MAC đích chưa có trong bảng của VLAN; switch flood ra các port phù hợp trong cùng VLAN, trừ ingress port.
- **Broadcast:** MAC đích FF:FF:FF:FF:FF:FF; switch flood trong cùng VLAN, trừ port nhận.

Flooding không có nghĩa gửi frame qua mọi VLAN. VLAN tạo ranh giới broadcast domain Layer 2; router/Layer 3 kiểm soát chuyển tiếp giữa subnet/VLAN.

### Avoiding Loops Using Spanning Tree Protocol
Nếu switch nối thành vòng lặp Layer 2 mà không có cơ chế ngăn loop, frame có thể quay vòng vì Ethernet frame thông thường không có TTL như IP packet.

Hậu quả: broadcast storm, MAC table instability/MAC flapping, frame bị nhân bản, mạng chậm hoặc mất khả năng hoạt động.

STP (Spanning Tree Protocol) tạo topology logic không có vòng lặp forwarding bằng cách ngăn một số port chuyển tiếp frame dữ liệu khi cần:
- Switch trao đổi BPDU.
- Bầu root bridge.
- Mỗi switch chọn root port hướng về root.
- Mỗi segment có designated port.
- Port dư thừa có thể ở trạng thái block/discard để loại bỏ loop forwarding.

STP không nhất thiết tháo cáp vật lý; nó điều khiển port forwarding.

### LAN Switching Summary
| Tình huống | Hành vi cơ bản |
|---|---|
| Known unicast tới port khác | Forward tới port tương ứng |
| Known unicast đích ở ingress port | Filter |
| Unknown unicast | Flood trong VLAN, trừ ingress |
| Broadcast | Flood trong VLAN, trừ ingress |
| Port STP không forwarding | Không chuyển tiếp frame dữ liệu người dùng |

## 2. Verifying and Analyzing Ethernet Switching

### Demonstrating MAC Learning
Trong lab: ghi nhận MAC table ban đầu; gửi traffic từ PC-A; xem MAC PC-A được học ở port nào; gửi traffic từ PC-B; kiểm tra entry tiếp theo.

~~~text
Switch# show mac address-table
Switch# show mac address-table dynamic
~~~

### Switch Interfaces
Cần phân biệt interface name; administrative state (có bị shutdown không); operational/link state; counters packet, byte và lỗi.

~~~text
Switch# show interfaces status
Switch# show interfaces gigabitEthernet 1/0/1
Switch# show ip interface brief
~~~

### Finding Entries in the MAC Address Table
Có thể xem bảng hoặc lọc theo VLAN/interface tùy IOS:
~~~text
Switch# show mac address-table
Switch# show mac address-table vlan 10
Switch# show mac address-table interface gi1/0/1
~~~

Khi đọc entry, xác định VLAN, MAC, port, loại entry và khả năng entry đã aging out.

### Managing the MAC Address Table (Aging, Clearing)
Dynamic MAC entry không tồn tại vĩnh viễn. Switch dùng aging timer để xóa entry không được refresh. Khi nhận frame mới từ source MAC, entry có thể được refresh.

Khi entry hết hạn, frame gửi tới MAC đó có thể bị xử lý như unknown unicast và flood trong VLAN cho tới khi switch học lại vị trí MAC.

Trong lab có thể xóa dynamic entries bằng cú pháp IOS hỗ trợ:
~~~text
Switch# clear mac address-table dynamic
~~~
Có thể có bộ lọc theo VLAN/interface. Dùng trợ giúp CLI để xác nhận cú pháp trên model cụ thể.

### MAC Address Tables with Multiple Switches
Mỗi switch duy trì MAC address table riêng:
- Switch học source MAC trên port frame đi vào.
- Switch kế tiếp cũng học source MAC trên port nhận.
- Bảng MAC mô tả nơi có thể reach MAC từ switch hiện tại; các switch không tự chia sẻ một bảng MAC toàn mạng.

Ví dụ PC-A nối SW1, SW1 nối SW2, PC-B nối SW2. SW1 có thể học MAC PC-B qua port hướng SW2; SW2 có thể học MAC PC-A qua port hướng SW1.

## 3. Phân tích một phiên truyền frame
Giả sử PC-A và PC-B cùng VLAN 10, nối vào hai port SW1.

**Lần đầu PC-A gửi tới PC-B khi SW1 chưa biết MAC PC-B:**
1. SW1 nhận frame trên port PC-A.
2. SW1 học source MAC PC-A.
3. Destination MAC chưa có trong bảng.
4. SW1 flood trong VLAN 10, trừ ingress port.
5. PC-B nhận frame nếu MAC đích khớp; host khác bỏ qua frame không dành cho mình.

**Sau khi PC-B trả lời:**
1. SW1 nhận frame từ port PC-B.
2. SW1 học source MAC PC-B.
3. SW1 tra destination MAC PC-A và tìm thấy port PC-A.
4. SW1 forward unicast tới PC-A.

Khi entry còn hợp lệ, frame tiếp theo có thể được chuyển tiếp dạng known unicast.

## 4. Lab – Quan sát MAC address table
Topology: hai PC và một switch, cùng VLAN.
1. Ghi lại MAC address hai PC.
2. Chạy show mac address-table trước khi tạo traffic.
3. Ping PC-B từ PC-A.
4. Chạy lại lệnh và tìm MAC hai PC.
5. Ngắt PC-B hoặc xóa dynamic entry trong lab.
6. Tạo traffic lại và quan sát quá trình học.
7. Giải thích vì sao switch học từ source MAC chứ không phải destination MAC.

## 5. Chapter Review – Checklist câu hỏi
- Switch Layer 2 dùng thông tin nào để chuyển Ethernet frame?
- Switching logic gồm những bước nào?
- Switch học MAC từ source hay destination?
- MAC address table lưu thông tin gì?
- Known unicast là gì?
- Switch xử lý known unicast như thế nào?
- Khi nào switch filter frame?
- Unknown unicast là gì và được xử lý ra sao?
- Broadcast frame được flood trong phạm vi nào?
- Vì sao flooding không có nghĩa gửi qua mọi VLAN?
- VLAN liên quan thế nào tới broadcast domain?
- Layer 2 loop gây ra vấn đề gì?
- STP ngăn loop bằng cách nào?
- Root bridge, root port và designated port có vai trò gì?
- Lệnh nào xem MAC address table?
- Làm sao lọc MAC theo VLAN hoặc interface?
- Dynamic MAC entry bị xóa trong trường hợp nào?
- Aging timer có tác dụng gì?
- Mỗi switch trong topology nhiều switch có bảng MAC riêng không?
- Switch học MAC của host nằm sau switch khác bằng cách nào?
- Sau khi PC-B phản hồi, switch chuyển frame tiếp theo thế nào?

## 6. Tóm tắt
Switch học vị trí MAC từ source MAC của frame đi vào. Với destination đã biết, switch forward unicast tới đúng port; với unknown unicast và broadcast, switch flood trong VLAN. STP ngăn loop; dynamic MAC entry có aging. Biết dùng show commands để xác minh bảng MAC là kỹ năng quan trọng khi troubleshooting LAN.
