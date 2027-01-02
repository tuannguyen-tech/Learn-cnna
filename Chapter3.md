# Chapter 3 – Fundamentals of WANs and IP Routing

> CCNA 200-301 Official Cert Guide, Volume 1, Second Edition – Wendell Odom. Ghi chú diễn giải theo cấu trúc Chapter 3.

![Định tuyến giữa các mạng](images/chapter3-router-routing.svg)

## 1. Wide-Area Networks
WAN kết nối các LAN ở những vị trí địa lý khác nhau, ví dụ các chi nhánh ở nhiều thành phố. WAN thường sử dụng hạ tầng hoặc dịch vụ của nhà cung cấp viễn thông.

| LAN | WAN |
|---|---|
| Phạm vi local | Kết nối khoảng cách địa lý lớn |
| Thường do tổ chức quản lý trực tiếp | Thường dùng dịch vụ nhà cung cấp |
| Ethernet/Wi-Fi phổ biến | Leased line, Ethernet WAN và dịch vụ WAN khác |

### Leased-Line WANs
Leased line là kết nối truyền dẫn riêng do nhà cung cấp dịch vụ cung cấp giữa các địa điểm.

**Physical details:** nhà cung cấp triển khai đường truyền và thiết bị truy nhập; router khách hàng kết nối vào thiết bị/đường truyền được bàn giao; tốc độ và giao diện phụ thuộc dịch vụ.

**Data-Link details:** leased line cần giao thức Data-Link để đóng gói dữ liệu trên kết nối point-to-point. HDLC và PPP là ví dụ kinh điển. Data-Link quy định cách đóng gói trên liên kết, không thay thế IP routing.

**How routers use a WAN data link**
1. Router nhận IP packet cần gửi qua WAN.
2. Router đóng gói packet vào frame theo Data-Link WAN.
3. Frame truyền tới đầu bên kia.
4. Router nhận tháo frame và tiếp tục xử lý IP packet.

### Ethernet as a WAN Technology
Ethernet cũng có thể được cung cấp như dịch vụ WAN. Nhà cung cấp tạo kết nối Ethernet logic giữa các địa điểm; router khách hàng vẫn dùng IP để định địa chỉ và routing ở Layer 3. Môi trường Data-Link thay đổi nhưng logic routing vẫn dựa trên IP destination và routing table.

## 2. IP Routing

### Routing và forwarding
- **Routing:** xác định đường đi tới mạng đích và xây dựng thông tin định tuyến.
- **Forwarding:** chuyển packet nhận được ra interface hoặc next hop đã chọn.
- **Routing table:** lưu route dùng để quyết định forwarding.

Route thường chứa prefix đích, next hop hoặc outgoing interface và thông tin chọn đường như metric/administrative distance tùy nguồn route.

### Network Layer Routing (Forwarding) Logic
**Tại host nguồn**
1. Host so sánh IP đích với subnet local.
2. Nếu đích local, gửi trực tiếp qua LAN.
3. Nếu đích remote, gửi packet tới default gateway.
4. Với IPv4 Ethernet, host cần MAC của next hop trên LAN, thường dùng ARP.

**Tại router**
1. Nhận frame và kiểm tra MAC đích.
2. Tháo Data-Link header/trailer để lấy IP packet.
3. Đọc IP destination và tra routing table.
4. Chọn route phù hợp, thường dùng longest-prefix match.
5. Giảm TTL IPv4 và cập nhật header checksum.
6. Đóng packet vào frame mới phù hợp liên kết ra và gửi next hop.

**Tại mạng đích:** router cuối gửi packet vào LAN đích; nếu dùng Ethernet, router cần MAC của host đích. MAC source/destination thay đổi theo từng liên kết Layer 2; IP source/destination thường giữ nguyên từ nguồn tới đích, ngoại trừ cơ chế như NAT.

### Ví dụ nhiều router
PC-A gửi tới Server-B qua R1, R2, R3: PC-A gửi frame tới MAC default gateway R1; R1 tháo frame, tra route và tạo frame mới gửi R2; R2 lặp lại; R3 chuyển packet vào LAN Server-B. Router không chuyển nguyên frame Ethernet ban đầu xuyên suốt tuyến.

### How Network Layer Routing Uses LANs and WANs
IP routing không phụ thuộc một loại Data-Link duy nhất:
- Ethernet LAN: IP packet nằm trong Ethernet frame.
- Leased line: packet nằm trong frame theo giao thức WAN.
- Ethernet WAN: packet có thể nằm trong Ethernet frame.
Router dùng IP để quyết định đường và Data-Link tương ứng để truyền qua từng liên kết.

### How IP Addressing Helps IP Routing
Địa chỉ IP có phần prefix mạng và phần host theo subnet mask/prefix length. Prefix giúp router nhóm địa chỉ và so khớp destination IP với routing table. Host cùng subnet có thể trao đổi trực tiếp; host ở subnet khác cần router.

**IPv4 header – trường quan trọng**
| Trường | Ý nghĩa |
|---|---|
| Source Address | IPv4 nguồn |
| Destination Address | IPv4 đích |
| TTL | Giới hạn vòng đời packet |
| Protocol | Giao thức lớp trên, ví dụ TCP/UDP/ICMP |
| Header Checksum | Kiểm tra header IPv4 |
| Total Length | Tổng độ dài packet |

TTL giảm qua mỗi router để ngăn packet lặp vô hạn. Khi TTL về 0, router loại bỏ packet và thường gửi ICMP Time Exceeded.

### How IP Routing Protocols Help IP Routing
Router học route qua connected routes (interface Layer 3 có IP/prefix và hoạt động), static routes (quản trị viên cấu hình), và dynamic routing protocols (router trao đổi thông tin để học/cập nhật route). Routing protocol giúp router học thông tin; forwarding dùng routing table để chuyển từng packet.

## 3. Other Network Layer Features

### Using Names and the Domain Name System
DNS ánh xạ tên miền sang địa chỉ IP và các record khác. Thiết bị kiểm tra cache; nếu cần, resolver truy vấn DNS; DNS trả kết quả; ứng dụng dùng IP để kết nối server. DNS có cấu trúc phân cấp, phân tán. Truy vấn thông thường thường dùng UDP port 53; một số trường hợp dùng TCP.

### The Address Resolution Protocol
ARP tìm MAC address tương ứng IPv4 address trên cùng broadcast domain.
1. Host kiểm tra ARP cache.
2. Nếu chưa có, gửi ARP Request dạng broadcast.
3. Thiết bị có IP tương ứng trả ARP Reply.
4. Host lưu ánh xạ IP–MAC vào cache.

Nếu IP đích ở mạng khác, host không ARP tìm MAC của host ở mạng xa; host ARP tìm MAC default gateway trên LAN local. Windows dùng lệnh arp -a; Cisco IOS dùng show ip arp. ARP dùng cho IPv4; IPv6 dùng Neighbor Discovery.

### ICMP Echo and the ping Command
ICMP hỗ trợ thông báo lỗi và chẩn đoán cho IP. Ping dùng ICMP Echo Request và Echo Reply để kiểm tra khả năng phản hồi IP.

~~~text
ping 192.168.1.1
~~~

Echo Reply nghĩa là đích phản hồi tại thời điểm kiểm tra. Request timed out nghĩa là không nhận phản hồi; có thể do mất kết nối, firewall, route hoặc host không phản hồi. Destination unreachable nghĩa là một thiết bị báo không thể chuyển tới đích.

Ping thành công không chứng minh DNS, TCP port hay ứng dụng hoạt động tốt. Ping thất bại cũng không luôn chứng minh host đã tắt.

## 4. Quy trình phân tích kết nối remote
1. Kiểm tra IP, subnet mask và default gateway.
2. Xác định đích local hay remote.
3. Kiểm tra ARP cache và MAC gateway.
4. Ping gateway.
5. Kiểm tra route trên router.
6. Kiểm tra DNS nếu truy cập bằng hostname.
7. Kiểm tra dịch vụ/port nếu IP reach được nhưng ứng dụng lỗi.

~~~text
ipconfig /all
ping <default-gateway>
ping <destination-ip>
tracert <destination-ip>
arp -a
show ip route
show ip interface brief
~~~

## 5. Chapter Review – Checklist câu hỏi
- WAN là gì và khác LAN thế nào?
- Leased line là gì?
- Leased line có những khía cạnh Physical và Data-Link nào?
- Router dùng Data-Link WAN để truyền IP packet ra sao?
- Ethernet có thể dùng làm công nghệ WAN không?
- Ethernet WAN Layer 2 service có ý nghĩa gì?
- Routing và forwarding khác nhau thế nào?
- Host quyết định gửi trực tiếp hay tới default gateway bằng cách nào?
- Router xử lý frame và IP packet theo các bước nào?
- Vì sao MAC thay đổi qua router còn IP thường giữ nguyên?
- IP addressing giúp router phân biệt mạng ra sao?
- TTL có tác dụng gì?
- Connected, static và dynamic route khác nhau thế nào?
- Routing protocol hỗ trợ router ra sao?
- DNS giải quyết vấn đề gì?
- ARP ánh xạ thông tin nào?
- ARP Request và Reply khác nhau thế nào?
- Khi đích remote, host ARP tìm MAC của thiết bị nào?
- Ping sử dụng ICMP Echo thế nào?
- Ping thành công/thất bại chứng minh được và không chứng minh được điều gì?

## 6. Tóm tắt
WAN kết nối các LAN ở xa; Data-Link WAN có thể khác Ethernet LAN nhưng IP routing vẫn dựa trên IP đích và routing table. Host dùng default gateway cho traffic remote; router tháo frame, tra route rồi đóng packet vào frame mới. DNS phân giải tên, ARP tìm MAC cho IPv4 trên LAN, ICMP/ping hỗ trợ chẩn đoán.
