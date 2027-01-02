# Chapter 2 – Fundamentals of Ethernet LANs

> CCNA 200-301 Official Cert Guide, Volume 1, Second Edition – Wendell Odom. Ghi chú diễn giải theo cấu trúc sách.

![Ethernet LAN](images/chapter2-ethernet-lan.svg)

## 1. An Overview of LANs
**LAN (Local Area Network)** kết nối thiết bị trong phạm vi địa lý tương đối giới hạn như nhà ở, văn phòng, phòng máy hoặc tòa nhà. LAN mô tả phạm vi mạng; Ethernet là công nghệ LAN phổ biến, hai khái niệm không đồng nghĩa tuyệt đối.

### Typical SOHO LANs
SOHO (Small Office/Home Office) là mạng gia đình hoặc văn phòng nhỏ. Mô hình thường có modem/ONT kết nối ISP; router SOHO định tuyến LAN–WAN và thường tích hợp NAT, DHCP, firewall; switch kết nối thiết bị Ethernet; wireless AP cung cấp Wi-Fi; end devices gồm PC, laptop, điện thoại, máy in, TV, camera. Một thiết bị SOHO có thể tích hợp router, switch và AP.

### Typical Enterprise LANs
- **Access layer:** kết nối PC, IP phone, AP, printer và endpoint.
- **Distribution layer:** tổng hợp kết nối, áp dụng chính sách và có thể định tuyến giữa VLAN/subnet.
- **Core layer:** kết nối tốc độ cao giữa các khối mạng.
Mạng doanh nghiệp có thể triển khai VLAN, dự phòng, firewall, xác thực, giám sát và quản trị tập trung. Không phải tổ chức nào cũng có ba tầng vật lý riêng.

## 2. The Variety of Ethernet Physical Layer Standards
Ethernet là họ công nghệ LAN chuẩn hóa, gồm quy tắc Data-Link và các chuẩn Physical tương ứng. Ethernet định nghĩa frame, địa chỉ MAC và cách truyền trên môi trường hỗ trợ.

### Cách đọc tên chuẩn Ethernet
Ví dụ **1000BASE-T**:
- **1000:** tốc độ danh định 1000 Mb/s = 1 Gb/s.
- **BASE:** baseband signaling.
- **T:** cáp xoắn đôi đồng.

| Chuẩn | Tốc độ | Môi trường phổ biến |
|---|---:|---|
| 10BASE-T | 10 Mb/s | Cáp xoắn đôi đồng |
| 100BASE-TX | 100 Mb/s | Cáp xoắn đôi đồng |
| 1000BASE-T | 1 Gb/s | Cáp xoắn đôi đồng |
| 10GBASE-T | 10 Gb/s | Cáp xoắn đôi đồng phù hợp chuẩn |

Hậu tố của Ethernet quang có thể biểu thị loại sợi quang, bước sóng hoặc đặc tính khoảng cách.

### Consistent Behavior over All Links Using Ethernet Data-Link
Ethernet Data-Link cung cấp hành vi frame nhất quán trên nhiều Physical Layer. Frame có MAC nguồn/đích, Type/Length, payload và FCS; Physical Layer khác nhau về tốc độ, đầu nối, tín hiệu và môi trường.

## 3. Building Physical Ethernet LANs with UTP

### Transmitting Data Using Twisted Pairs
UTP (Unshielded Twisted Pair) là cáp đồng gồm các cặp dây xoắn. Việc xoắn giúp giảm nhiễu và xuyên âm. Cáp thường phân loại theo Category như Cat5e, Cat6, Cat6A.

### Breaking Down a UTP Ethernet Link
Một link đồng điển hình gồm NIC ở host, cổng switch và cáp UTP. Hai đầu cần tương thích về chuẩn vật lý, tốc độ và duplex. Link LED thường biểu thị link/activity tùy model.

### UTP Cabling Pinouts for 10BASE-T and 100BASE-T
10BASE-T và 100BASE-TX dùng hai cặp dây cho truyền/nhận trong cách triển khai phổ biến.
- **Straight-through:** hai đầu đấu cùng chuẩn T568A-A hoặc T568B-B.
- **Crossover:** hai đầu đấu khác chuẩn T568A-B, đảo cặp theo cách đấu cổ điển.
- Thiết bị hiện đại thường có Auto-MDIX, giảm nhu cầu dùng crossover thủ công.

### Choosing the Right Cable Pinouts
Quy tắc cổ điển: thiết bị khác loại như PC–switch thường dùng straight-through; thiết bị cùng loại như switch–switch có thể cần crossover. Khi cả hai đầu hỗ trợ Auto-MDIX, thiết bị có thể tự điều chỉnh.

### Automatic Rewiring with Auto-MDIX
Auto-MDIX tự phát hiện và điều chỉnh cặp truyền/nhận. Khi được hỗ trợ và bật ở hai đầu, có thể dùng cáp thẳng hoặc chéo mà không cần chọn thủ công.

### UTP Cabling Pinouts for 1000BASE-T
1000BASE-T sử dụng cả bốn cặp dây (tám dây dẫn) và truyền hai chiều đồng thời. Cáp và chất lượng kết nối phải đáp ứng chuẩn Gigabit Ethernet.

## 4. Building Physical Ethernet LANs with Fiber

### Fiber Cabling Transmission Concepts
Cáp quang truyền dữ liệu bằng ánh sáng:
- **Core:** lõi dẫn ánh sáng.
- **Cladding:** lớp bao quanh lõi, hỗ trợ giữ ánh sáng trong core.
- **Single-mode fiber (SMF):** lõi nhỏ, thường dùng khoảng cách xa.
- **Multimode fiber (MMF):** lõi lớn hơn, thường dùng khoảng cách ngắn hơn.

Ưu điểm: hỗ trợ khoảng cách/băng thông cao tùy chuẩn, miễn nhiễm nhiễu điện từ và cách ly điện.

### Using Fiber with Ethernet
Ethernet quang dùng transceiver phù hợp (ví dụ SFP/SFP+ tùy thiết bị/tốc độ). Cần kiểm tra chuẩn Ethernet, tốc độ, SMF/MMF, module, đầu nối, bước sóng, khoảng cách và đấu đúng chiều Tx tới Rx.

## 5. Sending Data in Ethernet Networks

### Ethernet Data-Link Protocols
Cấu trúc Ethernet II cơ bản:

| Trường | Chức năng |
|---|---|
| Destination MAC | MAC đích |
| Source MAC | MAC nguồn |
| EtherType | Xác định giao thức lớp trên |
| Payload | Dữ liệu |
| FCS | Phát hiện lỗi frame bằng CRC |

Preamble và Start Frame Delimiter hỗ trợ đồng bộ ở tầng vật lý và thường được mô tả riêng.

### Ethernet Addressing
MAC Ethernet dài 48 bit (6 byte), thường viết hexadecimal. Source MAC xác định interface gửi; destination MAC xác định interface nhận frame trên LAN. Broadcast MAC là FF:FF:FF:FF:FF:FF; multicast MAC gửi tới một nhóm interface. MAC phục vụ phân phối frame; IP phục vụ chuyển packet qua nhiều mạng.

### Identifying Network Layer Protocols with the Ethernet Type Field
EtherType chỉ ra payload mang giao thức nào. Giá trị phổ biến: IPv4 0x0800; ARP 0x0806; IPv6 0x86DD.

### Error Detection with FCS
FCS chứa giá trị CRC để phát hiện frame lỗi. Thiết bị nhận tính lại và so sánh; FCS phát hiện lỗi chứ không sửa lỗi. Frame lỗi thường bị loại bỏ. TCP có cơ chế riêng để phục hồi dữ liệu đầu-cuối.

### Sending Ethernet Frames with Switches and Hubs
**Hub:** hoạt động ở Physical Layer, lặp tín hiệu nhận được ra các cổng còn lại; các thiết bị chia sẻ collision domain, thường half-duplex.

**Switch:** chủ yếu chuyển tiếp ở Data-Link Layer; dùng MAC address table để chọn cổng ra; mỗi port switch tạo collision domain riêng. Link point-to-point full-duplex hiện đại không có collision trong hoạt động bình thường.

### Full Duplex và Half Duplex
Full duplex gửi và nhận đồng thời; half duplex tại một thời điểm chỉ truyền theo một chiều. Duplex mismatch có thể gây lỗi và hiệu năng kém.

## 6. Lab – Ethernet LAN nhỏ
Topology: hai PC nối vào hai port của một switch, cùng VLAN và cùng subnet.
1. Kiểm tra cáp và link LED.
2. Gán IP cùng subnet.
3. Ping giữa hai PC.
4. Xem MAC address table.
5. Ngắt cáp và quan sát trạng thái port.
6. Giải thích vì sao hai PC cùng LAN có thể trao đổi mà không cần router.

## 7. Chapter Review – Checklist câu hỏi
- LAN là gì? LAN khác WAN ở điểm nào?
- Ethernet là gì? Ethernet có đồng nghĩa với LAN không?
- SOHO LAN thường có thiết bị nào?
- Router SOHO thường tích hợp chức năng gì?
- Enterprise LAN khác SOHO LAN ra sao?
- Access, Distribution và Core layer đảm nhiệm gì?
- Tên 1000BASE-T biểu thị những thông tin nào?
- 10BASE-T, 100BASE-TX, 1000BASE-T và 10GBASE-T khác tốc độ ra sao?
- Ethernet Data-Link giữ hành vi nhất quán thế nào giữa các Physical Layer?
- UTP là gì và vì sao dây được xoắn?
- Straight-through và crossover khác nhau thế nào?
- Auto-MDIX giải quyết vấn đề gì?
- 1000BASE-T dùng bao nhiêu cặp dây?
- SMF và MMF khác nhau thế nào?
- Ethernet frame có trường nào?
- MAC nguồn, MAC đích và EtherType có tác dụng gì?
- FCS dùng để làm gì? Có sửa lỗi không?
- Hub và switch khác nhau ra sao?
- Full duplex khác half duplex thế nào?

## 8. Tóm tắt
Ethernet là công nghệ LAN phổ biến với Data-Link frame nhất quán trên nhiều Physical Layer. Cần nắm topology SOHO/Enterprise, chuẩn đồng/quang, cách đấu cáp, MAC, cấu trúc frame, FCS và cách switch/hub xử lý dữ liệu.
