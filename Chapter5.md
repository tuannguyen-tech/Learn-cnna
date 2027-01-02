# Chapter 5: Analyzing Ethernet LAN Switching

> **CCNA 1 – Introduction to Networks**
>
> Chương này tập trung phân tích cách Ethernet LAN Switching hoạt động, cách Switch học địa chỉ MAC, lưu trữ thông tin thiết bị và quyết định chuyển tiếp Ethernet Frame trong mạng LAN.

---

## 1. Ethernet LAN Switching Overview

### 1.1. Ethernet Frame

Ethernet Frame là đơn vị dữ liệu (PDU) tại tầng Data Link (Layer 2) trong mô hình OSI.

Hai trường địa chỉ quan trọng mà Switch sử dụng:

| Thành phần | Chức năng |
|---|---|
| Destination MAC Address | Xác định thiết bị nhận Frame |
| Source MAC Address | Xác định thiết bị gửi Frame |

Switch Layer 2 sử dụng hai địa chỉ MAC này để học thông tin thiết bị và quyết định chuyển tiếp Frame.

### 1.2. Vai trò của Ethernet Switch

Ethernet Switch là thiết bị hoạt động chủ yếu tại Layer 2, có nhiệm vụ kết nối các thiết bị trong mạng LAN và chuyển tiếp Ethernet Frame dựa trên địa chỉ MAC.

Các chức năng chính:

- Nhận Ethernet Frame từ các thiết bị.
- Học địa chỉ MAC nguồn.
- Lưu trữ địa chỉ MAC trong MAC Address Table.
- Tra cứu địa chỉ MAC đích.
- Chuyển tiếp hoặc Flood Frame đến các cổng phù hợp.

---

## 2. MAC Address Table

### 2.1. MAC Address Table là gì?

MAC Address Table (còn gọi là CAM Table) là bảng lưu trữ thông tin địa chỉ MAC mà Switch học được từ các Frame đi vào.

Bảng này giúp Switch xác định thiết bị đích đang kết nối với cổng nào.

Các thông tin cơ bản:

| Thành phần | Ý nghĩa |
|---|---|
| MAC Address | Địa chỉ MAC của thiết bị |
| VLAN | VLAN chứa địa chỉ MAC |
| Port | Cổng Switch kết nối đến thiết bị |
| Type | Dynamic hoặc Static |

Ví dụ:

| MAC Address | VLAN | Port | Type |
|---|---:|---|---|
| 00:11:22:33:44:55 | 1 | Fa0/1 | Dynamic |
| 00:AA:BB:CC:DD:EE | 1 | Fa0/2 | Dynamic |
| 00:12:34:56:78:90 | 10 | Fa0/3 | Dynamic |

### 2.2. MAC Address Learning

Switch học địa chỉ MAC dựa trên trường **Source MAC Address** của Ethernet Frame.

Quá trình:

1. Frame đi vào một cổng Switch.
2. Switch đọc Source MAC Address.
3. Switch kiểm tra MAC Address Table.
4. Nếu chưa tồn tại, Switch thêm địa chỉ MAC cùng VLAN và cổng nhận vào bảng.
5. Nếu đã tồn tại, Switch cập nhật thông tin và làm mới thời gian Aging.

**Nguyên tắc quan trọng:**

- Learning dựa trên Source MAC.
- Forwarding dựa trên Destination MAC.

### 2.3. MAC Address Aging

Aging là cơ chế tự động xóa các địa chỉ MAC động không còn được sử dụng trong một khoảng thời gian nhất định.

- Giá trị mặc định thường gặp trên Cisco Switch: 300 giây.
- Khi Switch nhận Frame từ MAC Address đã học, bộ đếm thời gian được làm mới.
- Nếu hết thời gian Aging mà không có hoạt động phù hợp, bản ghi Dynamic MAC sẽ bị xóa.

Mục đích: Giải phóng bộ nhớ và cập nhật thông tin kết nối trong mạng.

---

## 3. Ethernet Frame Forwarding

Sau khi học Source MAC, Switch kiểm tra Destination MAC để quyết định xử lý Frame.

Có ba hành động chính:

### 3.1. Forward – Chuyển tiếp

Xảy ra khi Destination MAC đã tồn tại trong MAC Address Table và được ánh xạ đến một cổng khác cổng nhận.

Đây là trường hợp **Known Unicast**.

Ví dụ:

- PC1 kết nối với Switch qua Fa0/1.
- PC2 kết nối với Switch qua Fa0/2.
- Switch đã biết MAC Address của PC2.
- PC1 gửi Frame đến PC2.

Switch chuyển Frame trực tiếp ra Fa0/2.

### 3.2. Flood – Phát tán

Switch Flood Frame khi:

**Unknown Unicast:**
- Destination MAC chưa tồn tại trong MAC Address Table.

**Broadcast:**
- Destination MAC là `FF:FF:FF:FF:FF:FF`.
- Ví dụ: ARP Request.

**Multicast:**
- Frame được gửi đến một nhóm thiết bị.
- Việc Flood hay lọc Multicast phụ thuộc vào cơ chế quản lý Multicast của Switch.

Khi Flood, Switch gửi Frame ra các cổng phù hợp trong cùng VLAN, ngoại trừ cổng nhận Frame ban đầu.

### 3.3. Filter – Lọc bỏ

Switch không chuyển tiếp Frame trong các trường hợp như:

- Destination MAC được ánh xạ đến chính cổng nhận Frame.
- Frame bị lỗi kiểm tra FCS/CRC.
- Frame không đáp ứng điều kiện chuyển tiếp.

### 3.4. Bảng tổng hợp Forwarding

| Loại Frame | Điều kiện | Hành động |
|---|---|---|
| Known Unicast | MAC đích đã biết, nằm ở cổng khác | Forward |
| Unknown Unicast | MAC đích chưa biết | Flood |
| Broadcast | MAC đích là FF:FF:FF:FF:FF:FF | Flood |
| Multicast | MAC đích thuộc nhóm Multicast | Theo cơ chế Multicast |
| Same-Port Destination | MAC đích nằm ở chính cổng nhận | Filter |
| Invalid Frame | Frame bị lỗi FCS/CRC | Drop |

---

## 4. Collision Domain và Broadcast Domain

### 4.1. Collision Domain

Collision Domain là phạm vi mạng mà trong đó có thể xảy ra va chạm dữ liệu khi nhiều thiết bị cùng truyền trên môi trường dùng chung.

Đặc điểm:

- Mỗi cổng Switch tạo ra một Collision Domain riêng.
- Switch giúp chia nhỏ Collision Domain.
- Full-Duplex cho phép gửi và nhận đồng thời, loại bỏ collision theo cơ chế Ethernet half-duplex.

### 4.2. Broadcast Domain

Broadcast Domain là phạm vi mạng mà một Broadcast Frame có thể truyền đến.

Đặc điểm:

- Các cổng thuộc cùng VLAN nằm trong cùng Broadcast Domain.
- Switch Layer 2 chuyển tiếp Broadcast Frame đến các cổng phù hợp trong cùng VLAN.
- Router hoặc thiết bị Layer 3 ngăn Broadcast Layer 2 truyền trực tiếp sang mạng/VLAN khác.

### 4.3. So sánh

| Tiêu chí | Collision Domain | Broadcast Domain |
|---|---|---|
| Khái niệm | Phạm vi xảy ra collision | Phạm vi nhận Broadcast |
| Switch | Mỗi cổng là một miền riêng | Các cổng cùng VLAN thuộc cùng miền |
| Router | Phân tách | Phân tách |
| Full-Duplex | Loại bỏ collision | Không ảnh hưởng đến phạm vi Broadcast |
| VLAN | Không phải cơ chế phân tách Collision Domain | Phân tách Broadcast Domain |

---

## 5. Switching Methods

Switch có thể sử dụng các phương thức khác nhau để chuyển tiếp Ethernet Frame.

### 5.1. Store-and-Forward Switching

Switch nhận toàn bộ Frame trước khi chuyển tiếp.

Quy trình:

1. Nhận toàn bộ Ethernet Frame.
2. Kiểm tra FCS (Frame Check Sequence).
3. Nếu Frame hợp lệ, tiến hành chuyển tiếp.
4. Nếu Frame bị lỗi, loại bỏ.

**Ưu điểm:**
- Kiểm tra lỗi Frame.
- Đảm bảo độ tin cậy trong quá trình chuyển tiếp.

**Nhược điểm:**
- Độ trễ cao hơn Cut-Through.

### 5.2. Cut-Through Switching

Switch bắt đầu chuyển tiếp Frame ngay khi đọc đủ Destination MAC Address.

Quy trình:

1. Nhận Frame.
2. Đọc Destination MAC.
3. Tra cứu MAC Address Table.
4. Bắt đầu chuyển tiếp mà không cần chờ toàn bộ Frame.

**Ưu điểm:**
- Độ trễ thấp.
- Chuyển tiếp nhanh.

**Nhược điểm:**
- Không kiểm tra FCS của toàn bộ Frame trước khi chuyển tiếp.
- Có thể chuyển tiếp Frame bị lỗi.

### 5.3. So sánh

| Tiêu chí | Store-and-Forward | Cut-Through |
|---|---|---|
| Nhận toàn bộ Frame | Có | Không |
| Kiểm tra FCS | Có | Không |
| Độ trễ | Cao hơn | Thấp hơn |
| Loại bỏ Frame lỗi | Có | Không đảm bảo |
| Ưu tiên | Độ tin cậy | Tốc độ |

---

## 6. Cisco Switch Verification Commands

Các lệnh CLI giúp kiểm tra hoạt động và trạng thái của Switch.

### 6.1. Kiểm tra MAC Address Table

Hiển thị toàn bộ bảng MAC:

```bash
show mac address-table
```

Hiển thị địa chỉ MAC học động:

```bash
show mac address-table dynamic
```

Kiểm tra Aging Time:

```bash
show mac address-table aging-time
```

### 6.2. Kiểm tra trạng thái cổng

```bash
show ip interface brief
```

```bash
show interfaces status
```

Các thông tin cần quan sát:

- Port: Tên cổng.
- Status: Trạng thái hoạt động.
- VLAN: VLAN của cổng.
- Speed: Tốc độ.
- Duplex: Chế độ truyền dữ liệu.

---

## 7. Layer 2 Loop và STP

### 7.1. Layer 2 Loop

Layer 2 Loop xảy ra khi có nhiều đường kết nối tạo thành vòng lặp giữa các Switch.

Hậu quả:

- Broadcast Storm.
- MAC Address Table Instability.
- Duplicate Frames.
- Mạng bị quá tải.

### 7.2. STP – Spanning Tree Protocol

STP là giao thức giúp ngăn chặn vòng lặp Layer 2 trong mạng Ethernet.

Nguyên lý hoạt động:

- Xây dựng cấu trúc mạng logic không có vòng lặp.
- Đưa một số cổng dự phòng vào trạng thái không chuyển tiếp dữ liệu.
- Cho phép đường dự phòng hoạt động khi cần thiết.

**Mục tiêu:** Ngăn chặn Layer 2 Loop nhưng vẫn duy trì khả năng dự phòng của hệ thống mạng.

---

## 8. Tổng kết kiến thức Chapter 5

| STT | Chủ đề | Kiến thức cần nắm |
|---:|---|---|
| 1 | Ethernet Frame | Source MAC và Destination MAC |
| 2 | Ethernet Switch | Vai trò và nguyên lý hoạt động |
| 3 | MAC Address Table | Cấu trúc và chức năng |
| 4 | MAC Learning | Học địa chỉ dựa trên Source MAC |
| 5 | MAC Aging | Cơ chế xóa địa chỉ MAC động |
| 6 | Forwarding | Chuyển tiếp Known Unicast |
| 7 | Flooding | Unknown Unicast và Broadcast |
| 8 | Filtering | Khi nào Switch lọc Frame |
| 9 | Collision Domain | Mỗi cổng Switch là một miền riêng |
| 10 | Broadcast Domain | Phạm vi Broadcast theo VLAN |
| 11 | Switching Methods | Store-and-Forward và Cut-Through |
| 12 | Cisco CLI | Kiểm tra MAC Table và trạng thái Port |
| 13 | Layer 2 Loop | Nguyên nhân và hậu quả |
| 14 | STP | Ngăn chặn vòng lặp Layer 2 |

---

---

## 9. Lab: Quan sát MAC Learning và Forwarding

**Topology:** PC-A — SW1 — PC-B, hai PC thuộc cùng VLAN.

1. Ghi lại địa chỉ MAC của hai PC.
2. Xóa hoặc để trống MAC table động (nếu lab hỗ trợ), sau đó ping từ PC-A đến PC-B.
3. Chạy `show mac address-table dynamic`.
4. Xác định Switch đã học MAC nguồn ở port nào.
5. Lặp lại ping và giải thích vì sao Frame tiếp theo có thể được chuyển tiếp dưới dạng Known Unicast.
6. Thử ping đến một địa chỉ chưa được học và quan sát hành vi Unknown Unicast Flooding trong Simulation Mode.

**Kết quả cần nộp:** MAC Address Table trước/sau, sơ đồ port và giải thích Learning, Forwarding, Flooding, Filtering.

## 10. Checklist ôn tập Chapter 5

- [ ] Switch học MAC dựa trên trường nào của Ethernet Frame?
- [ ] Switch dùng trường nào để quyết định chuyển tiếp?
- [ ] MAC Address Table lưu những thông tin gì?
- [ ] Dynamic MAC Aging là gì?
- [ ] Known Unicast, Unknown Unicast và Broadcast được xử lý thế nào?
- [ ] Khi nào Switch Filter một Frame?
- [ ] Collision Domain khác Broadcast Domain như thế nào?
- [ ] VLAN ảnh hưởng đến Broadcast Domain ra sao?
- [ ] Store-and-Forward khác Cut-Through như thế nào?
- [ ] Layer 2 Loop gây ra những hậu quả gì?
- [ ] STP giải quyết vấn đề Layer 2 Loop bằng cách nào?
- [ ] Dùng lệnh nào để xem MAC Address Table và trạng thái port?

---

## Sơ đồ trực quan: MAC Learning và Forwarding

![Sơ đồ minh họa Switch học Source MAC, tra Destination MAC và dùng MAC Address Table.](images/chapter5-switch-mac-learning.svg)
