# Chapter 1 – Introduction to TCP/IP Networking

> CCNA 200-301 Official Cert Guide, Volume 1, Second Edition – Wendell Odom. Ghi chú diễn giải theo cấu trúc sách.

![Tổng quan mạng](images/chapter1-network-overview.svg)

## 1. Perspectives on Networking
Mạng máy tính là tập hợp thiết bị được kết nối để trao đổi dữ liệu và chia sẻ tài nguyên.
- End devices/hosts: PC, laptop, server, smartphone, printer.
- Intermediary devices: switch, router, access point, firewall.
- Media: cáp đồng, cáp quang, sóng vô tuyến.
- Protocols: quy tắc định dạng, truyền, nhận và xử lý dữ liệu.

**Network edge** là nơi host kết nối vào mạng; **network core** là hạ tầng trung gian chuyển tiếp dữ liệu; **access network** đưa host kết nối tới mạng tổ chức hoặc ISP. **Client** yêu cầu dịch vụ; **server** cung cấp dịch vụ. Đây là vai trò ứng dụng, không nhất thiết là hai máy riêng biệt.

## 2. TCP/IP Networking Model
TCP/IP là bộ giao thức nền tảng của Internet. Mô hình 4 lớp:

| Lớp | Vai trò | Ví dụ |
|---|---|---|
| Application | Dịch vụ mạng cho ứng dụng | HTTP, DNS, DHCP |
| Transport | Giao tiếp giữa tiến trình | TCP, UDP |
| Internet | Địa chỉ logic và chuyển packet giữa mạng | IPv4, IPv6, ICMP |
| Network Access | Đóng gói frame và truyền qua môi trường | Ethernet, Wi-Fi |

Một số tài liệu tách Network Access thành Data-Link và Physical để tạo mô hình 5 lớp.

### TCP/IP Application Layer
Application layer định nghĩa cách ứng dụng trao đổi dữ liệu. HTTP trao đổi tài nguyên web: client gửi request, server trả response. HTTPS là HTTP được bảo vệ bằng TLS.

### TCP/IP Transport Layer
Transport layer cung cấp giao tiếp giữa các tiến trình; port number giúp phân biệt ứng dụng.
- **TCP:** hướng kết nối; dùng sequence number, acknowledgment và retransmission; hỗ trợ flow control và congestion control.
- **UDP:** không thiết lập kết nối như TCP; header gọn, ít cơ chế kiểm soát hơn.

TCP error recovery dùng sequence number và acknowledgment để nhận biết dữ liệu đã nhận, đồng thời truyền lại khi cần. Ethernet FCS chỉ kiểm tra lỗi frame trên một liên kết; TCP hỗ trợ phục hồi dữ liệu đầu-cuối.

**Same-layer interaction** là tương tác logic giữa hai thực thể cùng lớp; **adjacent-layer interaction** là khi một lớp sử dụng dịch vụ lớp bên dưới và cung cấp dịch vụ cho lớp bên trên.

### TCP/IP Network Layer
Network layer xử lý địa chỉ logic và chuyển packet qua nhiều mạng.
- IP addressing xác định địa chỉ nguồn/đích.
- Routing chọn đường đi.
- Forwarding chuyển packet ra interface/next hop đã chọn.
- IP là best-effort, tự nó không đảm bảo packet luôn tới đích.

IPv4 dài 32 bit; IPv6 dài 128 bit. Host so sánh IP đích với subnet local: đích local thì gửi trực tiếp qua LAN; đích remote thì gửi tới default gateway. Router tra routing table để chọn next hop.

### TCP/IP Data-Link and Physical Layers
**Data-Link** đóng gói packet thành frame, dùng MAC trong Ethernet và FCS để phát hiện lỗi frame. Switch Ethernet thường chuyển frame dựa trên MAC.

**Physical** truyền bit dưới dạng tín hiệu điện, ánh sáng hoặc sóng vô tuyến; quy định môi trường, đầu nối, tín hiệu và tốc độ vật lý.

## 3. Data Encapsulation Terminology
Khi gửi, mỗi lớp thêm thông tin điều khiển:
1. Application tạo data/message.
2. Transport tạo TCP segment hoặc UDP datagram.
3. Internet tạo IP packet.
4. Data-Link tạo frame.
5. Physical truyền bits.

Ở máy nhận, quá trình tháo gói theo chiều ngược lại gọi là decapsulation.

| Lớp | Tên PDU thường dùng |
|---|---|
| Application | Data / Message |
| Transport | Segment (TCP) / Datagram (UDP) |
| Internet | Packet |
| Data-Link | Frame |
| Physical | Bits |

Ví dụ mở website: trình duyệt tạo HTTP request; Transport thêm thông tin port; IP thêm địa chỉ IP nguồn/đích; Ethernet thêm MAC nguồn và MAC next-hop trên liên kết hiện tại.

## 4. OSI Networking Model and Terminology

| Số | Lớp OSI | Chức năng |
|---:|---|---|
| 7 | Application | Dịch vụ mạng cho ứng dụng |
| 6 | Presentation | Biểu diễn, mã hóa, nén dữ liệu |
| 5 | Session | Quản lý phiên |
| 4 | Transport | Giao tiếp đầu-cuối giữa tiến trình |
| 3 | Network | Địa chỉ logic và routing |
| 2 | Data Link | Frame, MAC, truy cập liên kết |
| 1 | Physical | Truyền bit |

Ánh xạ khái quát: OSI Application + Presentation + Session tương ứng TCP/IP Application; OSI Transport tương ứng Transport; OSI Network tương ứng Internet; OSI Data Link + Physical tương ứng Network Access.

OSI là mô hình tham chiếu hữu ích khi phân tích sự cố; TCP/IP mô tả bộ giao thức thực tế của Internet.

## 5. Các khái niệm dễ nhầm
- MAC phục vụ phân phối frame trên liên kết; IP phục vụ định tuyến packet giữa mạng.
- Segment thuộc Transport; packet thuộc Internet.
- Switch LAN thường chuyển frame theo MAC; router chuyển packet theo IP.
- Routing xác định đường; forwarding thực hiện chuyển tiếp.
- Encapsulation là đóng gói khi gửi; decapsulation là tháo gói khi nhận.

## 6. Bài tập tư duy
Giả sử PC truy cập website ở mạng ngoài: xác định giao thức Application; Transport protocol và port; IP nguồn/đích; lý do cần default gateway; MAC đích của frame đầu tiên; và cách router xử lý packet.

## 7. Chapter Review – Checklist câu hỏi
- Mạng máy tính gồm những thành phần nào?
- Network edge, network core và access network khác nhau thế nào?
- Client và server khác nhau ở vai trò nào?
- Bốn lớp TCP/IP có chức năng gì?
- HTTP request và response khác nhau thế nào?
- TCP và UDP khác nhau ra sao?
- TCP dùng cơ chế nào để phục hồi dữ liệu bị thiếu?
- Network layer đảm nhiệm công việc gì?
- Routing khác forwarding như thế nào?
- Data-Link và Physical layer khác nhau ra sao?
- Encapsulation và decapsulation diễn ra theo chiều nào?
- Segment, packet, frame và bits thuộc lớp nào?
- Bảy lớp OSI là gì?
- OSI ánh xạ sang TCP/IP như thế nào?
- Khi gửi dữ liệu tới mạng khác, default gateway có vai trò gì?

## 8. Tóm tắt
Application tạo dữ liệu; Transport quản lý giao tiếp tiến trình; IP xử lý địa chỉ và chuyển packet; Data-Link tạo frame; Physical truyền bit. Hiểu đóng gói và vai trò từng lớp là nền tảng cho Ethernet và routing.
