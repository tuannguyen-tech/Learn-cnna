# **Chapter 3: Wide-Area Networks and IP Routing – Mạng diện rộng và định tuyến IP**

## **1. Wide-Area Networks (WAN) – Mạng diện rộng**

### **1.1. WAN là gì? WAN khác LAN ở điểm nào?**

**WAN (Wide-Area Network)** là mạng diện rộng kết nối các mạng cục bộ (LAN) ở cách xa nhau về mặt địa lý, chẳng hạn giữa các thành phố hoặc quốc gia.

**So sánh WAN và LAN:**

| Tiêu chí         | LAN                                                      | WAN                                              |
| ---------------- | -------------------------------------------------------- | ------------------------------------------------ |
| Phạm vi          | Nhỏ: văn phòng, tòa nhà.                                 | Rộng: thành phố, quốc gia.                       |
| Quyền sở hữu     | Thường thuộc quyền sở hữu của cá nhân hoặc doanh nghiệp. | Thường sử dụng hạ tầng của nhà cung cấp dịch vụ. |
| Hạ tầng          | Do tổ chức tự xây dựng hoặc quản lý.                     | Thường thuê hạ tầng từ ISP/Telco.                |
| Tốc độ và độ trễ | Thường tốc độ cao, độ trễ thấp.                          | Phụ thuộc vào công nghệ và gói dịch vụ thuê.     |
| Chi phí          | Thường thấp hơn.                                         | Thường cao hơn do chi phí hạ tầng và dịch vụ.    |

### **1.2. WAN được sử dụng để kết nối những mạng nào?**

WAN được sử dụng để kết nối các mạng LAN ở cách xa nhau.

Ví dụ:

- Kết nối mạng LAN tại trụ sở chính với mạng LAN tại các chi nhánh.
- Kết nối mạng LAN doanh nghiệp với Internet.
- Kết nối các văn phòng ở nhiều thành phố hoặc quốc gia.

### **1.3. WAN thường hoạt động ở những tầng nào trong mô hình OSI?**

WAN chủ yếu liên quan đến:

- **Layer 1 – Physical Layer:** Truyền tín hiệu vật lý qua cáp đồng, cáp quang hoặc các phương tiện truyền dẫn khác.
- **Layer 2 – Data Link Layer:** Đóng gói dữ liệu thành Frame để truyền qua liên kết WAN.

### **1.4. Leased Line là gì? Vì sao gọi là đường truyền thuê riêng?**

**Leased Line** là dịch vụ đường truyền chuyên biệt kết nối trực tiếp hai địa điểm của khách hàng theo mô hình điểm–điểm (Point-to-Point).

Gọi là đường truyền thuê riêng vì:

- Doanh nghiệp thuê một liên kết chuyên biệt từ nhà cung cấp dịch vụ.
- Tài nguyên kết nối được dành riêng theo thỏa thuận dịch vụ.
- Thường cung cấp kết nối liên tục 24/7.
- Không phải chia sẻ băng thông truy cập với khách hàng khác theo cách thông thường của dịch vụ Internet công cộng.

### **1.5. Telco (Telecommunication Company) có vai trò gì trong Leased Line?**

**Telco (Telecommunication Company)** là công ty cung cấp dịch vụ viễn thông.

Vai trò:

- Sở hữu hoặc vận hành hạ tầng truyền dẫn đường dài.
- Xây dựng và bảo trì hệ thống cáp truyền dẫn.
- Cung cấp dịch vụ kết nối giữa các địa điểm.
- Cho doanh nghiệp thuê dịch vụ kết nối điểm–điểm.

### **1.6. Serial Interface là gì?**

**Serial Interface** là cổng giao tiếp trên Router dùng để kết nối với các đường truyền WAN Serial truyền thống.

Đặc điểm:

- Truyền dữ liệu tuần tự từng bit một.
- Được sử dụng trong các kết nối WAN truyền thống.
- Hỗ trợ các giao thức Layer 2 như HDLC và PPP.

### **1.7. HDLC là gì và hoạt động ở tầng nào?**

**HDLC (High-Level Data Link Control)** là giao thức đóng gói dữ liệu được sử dụng trên các liên kết WAN điểm–điểm.

- Hoạt động ở **Layer 2 – Data Link Layer**.
- Đóng gói dữ liệu mạng thành HDLC Frame.
- Hỗ trợ phát hiện lỗi truyền dẫn thông qua FCS.

### **1.8. HDLC có vai trò gì khi truyền IP Packet qua WAN?**

HDLC đóng vai trò đóng gói IP Packet vào trong một HDLC Frame để truyền qua liên kết WAN Serial.

Quá trình:

1. Nhận IP Packet từ Layer 3.
2. Thêm HDLC Header.
3. Thêm phần kiểm tra lỗi FCS.
4. Tạo thành HDLC Frame.
5. Truyền Frame qua đường WAN.

### **1.9. Khi Router nhận Ethernet Frame rồi gửi qua HDLC, nó xử lý Frame như thế nào?**

Router thực hiện quá trình sau:

1. **De-encapsulation:** Gỡ bỏ Ethernet Header và Trailer để lấy IP Packet bên trong.
2. **Routing:** Đọc Destination IP và tra cứu Routing Table để xác định đường đi.
3. **Encapsulation:** Đóng gói IP Packet vào một HDLC Frame mới.
4. **Transmission:** Chuyển Frame thành tín hiệu vật lý và gửi qua Serial Interface.

### **1.10. Ethernet WAN là gì? Nó khác Leased-Line WAN như thế nào?**

**Ethernet WAN** là dịch vụ mạng diện rộng do nhà cung cấp triển khai dựa trên công nghệ Ethernet.

| Tiêu chí       | Leased-Line WAN truyền thống        | Ethernet WAN                                       |
| -------------- | ----------------------------------- | -------------------------------------------------- |
| Giao diện      | Serial Interface truyền thống.      | Ethernet Interface.                                |
| Công nghệ      | HDLC, PPP.                          | Ethernet.                                          |
| Đơn vị dữ liệu | Frame theo giao thức WAN tương ứng. | Ethernet Frame.                                    |
| Băng thông     | Theo tốc độ đường truyền thuê.      | Có thể cung cấp nhiều mức tốc độ khác nhau.        |
| Hạ tầng        | Hạ tầng WAN truyền thống.           | Có thể sử dụng hạ tầng Ethernet/MPLS của nhà mạng. |

Ethernet WAN thường dễ tích hợp với mạng LAN Ethernet và hỗ trợ nâng cấp băng thông linh hoạt.

### **1.11. PoP (Point of Presence) là gì?**

**PoP (Point of Presence)** là điểm hiện diện của nhà cung cấp dịch vụ viễn thông hoặc Internet.

Đây là địa điểm kỹ thuật nơi:

- Đường truyền từ khách hàng kết nối vào mạng của nhà cung cấp.
- Thiết bị của ISP/Telco tiếp nhận lưu lượng.
- Dữ liệu được chuyển tiếp vào mạng lõi (Backbone) của nhà cung cấp.

### **1.12. E-Line và Ethernet over MPLS là gì?**

**E-Line (Ethernet Line):**

Là dịch vụ Ethernet WAN cung cấp kết nối điểm–điểm ảo giữa hai địa điểm của khách hàng.

- Sử dụng giao tiếp Ethernet.
- Hoạt động tương tự kết nối Leased Line về mặt dịch vụ.
- Cho phép kết nối hai mạng LAN ở xa nhau.

**Ethernet over MPLS (EoMPLS):**

Là công nghệ truyền Ethernet Frame xuyên qua mạng lõi MPLS của nhà cung cấp dịch vụ.

Quá trình:

1. Nhận Ethernet Frame của khách hàng.
2. Đóng gói Frame vào cấu trúc truyền tải MPLS.
3. Truyền qua mạng lõi MPLS.
4. Gỡ bỏ phần đóng gói MPLS ở đầu bên kia.
5. Chuyển Ethernet Frame đến địa điểm đích.

## **2. IP Routing – Định tuyến IP**

### **2.1. IP Routing là gì? Mục đích của IP Routing là gì?**

**IP Routing** là quá trình định hướng và chuyển tiếp các gói tin IP (IP Packet) từ mạng nguồn qua các Router trung gian để đến mạng đích.

Mục đích:

- Giúp các thiết bị thuộc những mạng (Subnet) khác nhau giao tiếp với nhau.
- Xác định đường đi cho các gói tin.
- Chuyển tiếp dữ liệu đến đúng mạng đích.

### **2.2. Host quyết định gửi Packet trực tiếp hay gửi đến Default Gateway dựa trên thông tin nào?**

Host dựa vào ba thông tin:

- IP Address của chính nó.
- Subnet Mask của chính nó.
- Destination IP Address (IP đích).

Host sử dụng Subnet Mask để xác định:

- Nếu IP nguồn và IP đích cùng mạng: Gửi trực tiếp đến thiết bị đích.
- Nếu IP nguồn và IP đích khác mạng: Gửi đến Default Gateway.

### **2.3. Default Gateway (Default Router) là gì?**

**Default Gateway** là địa chỉ IP của Router (hoặc thiết bị Layer 3) đóng vai trò cửa ngõ kết nối mạng LAN với các mạng khác.

Nhiệm vụ:

- Nhận dữ liệu từ các thiết bị trong LAN khi chúng muốn giao tiếp với mạng khác.
- Chuyển tiếp IP Packet đến mạng đích theo bảng định tuyến.

### **2.4. Khi máy tính gửi dữ liệu đến một thiết bị cùng Subnet, nó gửi Frame đến đâu?**

Máy tính gửi Frame trực tiếp đến **địa chỉ MAC của thiết bị đích**.

Frame được chuyển qua Switch trong cùng mạng LAN, không cần đi qua Router.

### **2.5. Khi máy tính gửi dữ liệu đến một mạng khác Subnet, nó gửi Frame đến đâu?**

Máy tính gửi Frame đến **địa chỉ MAC của Default Gateway**.

Router tiếp nhận Frame, lấy IP Packet bên trong và thực hiện định tuyến đến mạng đích.

### **2.6. Router sử dụng địa chỉ nào để quyết định chuyển tiếp IP Packet?**

Router sử dụng **Destination IP Address** nằm trong IP Header của Packet để đối chiếu với Routing Table.

### **2.7. Routing Table là gì? Nó giúp Router làm gì?**

**Routing Table (Bảng định tuyến)** là bảng dữ liệu lưu trữ thông tin về các mạng mà Router biết cách đi đến.

Routing Table thường chứa:

- Network Destination: Địa chỉ mạng đích.
- Subnet Mask/Prefix Length: Mặt nạ mạng.
- Next-Hop: Địa chỉ Router kế tiếp.
- Outgoing Interface: Cổng giao tiếp đi ra.
- Metric: Chi phí của tuyến đường.

Tác dụng:

Giúp Router xác định đường đi phù hợp để chuyển tiếp IP Packet đến mạng đích.

### **2.8. Next-Hop là gì?**

**Next-Hop** là địa chỉ IP của thiết bị Router kế tiếp mà Router hiện tại cần chuyển tiếp gói tin đến trên hành trình đi tới mạng đích.

### **2.9. Quy trình Router nhận và chuyển tiếp một IP Packet qua 4 bước**

**Bước 1: Nhận và kiểm tra Frame (Layer 2)**

- Router nhận Frame từ cổng vào.
- Kiểm tra FCS nếu giao thức liên kết hỗ trợ.
- Gỡ bỏ Header và Trailer của Frame.
- Lấy IP Packet bên trong.

**Bước 2: Tra cứu bảng định tuyến (Layer 3)**

- Đọc Destination IP trong IP Header.
- Tra cứu Routing Table.
- Sử dụng nguyên tắc Longest Prefix Match để chọn tuyến đường phù hợp nhất.
- Xác định Next-Hop và Outgoing Interface.

**Bước 3: Đóng gói Frame mới (Layer 2)**

- Tạo Frame mới phù hợp với liên kết đầu ra.
- Thêm Header và Trailer mới.
- Xác định địa chỉ nguồn và đích phù hợp với chặng truyền tiếp theo.

**Bước 4: Truyền dữ liệu (Layer 1)**

Chuyển Frame thành tín hiệu vật lý và truyền qua cổng giao tiếp đã chọn.

### **2.10. Khi Packet đi qua nhiều Router, Ethernet Frame có giữ nguyên không? Vì sao?**

**Không.**

Vì Ethernet Frame chỉ có giá trị trên một liên kết mạng cục bộ (Link).

Khi Packet đi qua Router:

1. Router gỡ bỏ Frame cũ.
2. Đọc IP Packet bên trong.
3. Tra cứu Routing Table.
4. Đóng gói IP Packet vào Frame mới phù hợp với liên kết tiếp theo.

Do đó, Ethernet Frame có thể thay đổi qua mỗi chặng truyền.

### **2.11. Source IP và Destination IP thường thay đổi hay giữ nguyên khi qua Router?**

Trong quá trình định tuyến thông thường:

- Source IP: Giữ nguyên.
- Destination IP: Giữ nguyên.

Hai địa chỉ này được duy trì từ nguồn đến đích cuối cùng, ngoại trừ trường hợp có các cơ chế như NAT hoặc một số kỹ thuật chuyển đổi địa chỉ khác.

### **2.12. MAC Address nguồn và đích thay đổi như thế nào qua mỗi chặng?**

Qua mỗi chặng (Hop):

- **Source MAC:** Thường là MAC của cổng gửi Frame trên thiết bị đang truyền.
- **Destination MAC:** Là MAC của thiết bị nhận Frame ở chặng kế tiếp.

Khi đi qua Router, Frame Layer 2 được tạo lại với địa chỉ MAC phù hợp với liên kết đầu ra.

### **2.13. LAN và WAN phối hợp với nhau như thế nào trong quá trình IP Routing?**

LAN và WAN phối hợp để truyền dữ liệu từ thiết bị nguồn đến thiết bị đích ở xa.

**Vai trò của LAN:**

- Chuyển Frame từ máy tính nguồn đến Router.
- Chuyển Frame từ Router đích đến máy tính nhận.

**Vai trò của WAN:**

- Kết nối các Router ở những vị trí địa lý khác nhau.
- Truyền IP Packet qua các mạng diện rộng.

**Nguyên tắc quan trọng:**

IP Packet được chuyển tiếp qua nhiều liên kết, trong khi Frame Layer 2 được tháo bỏ và đóng gói lại phù hợp với từng liên kết.

## **3. IP Addressing và Routing Protocol – Địa chỉ IP và giao thức định tuyến**

### **3.1. IP Address là gì? IPv4 Address có bao nhiêu bit?**

**IP Address** là địa chỉ logic hoạt động ở tầng Network (Layer 3), dùng để định danh giao diện mạng và hỗ trợ định tuyến gói tin.

IPv4 Address có độ dài **32 bit**, được chia thành 4 Octet.

Ví dụ:

`192.168.1.10`

Mỗi Octet có 8 bit.

### **3.2. IP Network và IP Subnet là gì?**

- **IP Network:** Là mạng IP được xác định bằng địa chỉ mạng và Prefix Length. Ví dụ: `192.168.1.0/24`.
- **IP Subnet:** Là một mạng con được chia từ một mạng IP lớn hơn bằng cách sử dụng thêm các bit làm phần Network.

Ví dụ:

Mạng `192.168.1.0/24` có thể chia thành hai Subnet:

- `192.168.1.0/25`
- `192.168.1.128/25`

### **3.3. Vì sao các địa chỉ IP cần được chia thành các nhóm Network hoặc Subnet?**

Việc chia mạng thành các Network/Subnet mang lại nhiều lợi ích:

- **Giảm kích thước bảng định tuyến:** Router có thể quản lý thông tin tuyến đường theo nhóm mạng.
- **Hạn chế Broadcast:** Giảm lưu lượng Broadcast trong từng mạng.
- **Dễ quản lý:** Phân chia mạng theo phòng ban hoặc khu vực.
- **Tăng bảo mật:** Dễ triển khai ACL và Firewall để kiểm soát lưu lượng.
- **Dễ xử lý sự cố:** Có thể khoanh vùng lỗi theo từng Subnet.
- **Sử dụng IP hiệu quả:** Phân bổ địa chỉ phù hợp với số lượng thiết bị.

### **3.4. Subnet Mask có vai trò gì trong việc xác định một địa chỉ IP thuộc mạng nào?**

**Subnet Mask** dùng để phân biệt phần Network ID và Host ID trong địa chỉ IPv4.

Subnet Mask gồm:

- Các bit `1`: Đại diện cho phần Network.
- Các bit `0`: Đại diện cho phần Host.

Thiết bị sử dụng phép toán AND nhị phân giữa IP Address và Subnet Mask để xác định Network Address.

Ví dụ:

```plaintext
IP Address:  192.168.1.10
Subnet Mask: 255.255.255.0
Network:     192.168.1.0
```

### **3.5. Routing Protocol là gì?**

**Routing Protocol (Giao thức định tuyến)** là tập hợp các quy tắc và bản tin cho phép Router tự động trao đổi thông tin về các tuyến đường mạng với nhau.

Nhiệm vụ:

- Tìm hiểu các mạng ở xa.
- Trao đổi thông tin định tuyến.
- Tính toán đường đi phù hợp.
- Cập nhật Routing Table khi có thay đổi.

### **3.6. Routing Protocol khác IP Routing ở điểm nào?**

| Tiêu chí  | Routing Protocol                    | IP Routing                                   |
| --------- | ----------------------------------- | -------------------------------------------- |
| Bản chất  | Cơ chế học và trao đổi tuyến đường. | Quá trình chuyển tiếp IP Packet.             |
| Mục đích  | Xây dựng và cập nhật Routing Table. | Sử dụng Routing Table để chuyển tiếp Packet. |
| Hoạt động | Control Plane.                      | Data Plane.                                  |
| Ví dụ     | OSPF, EIGRP, RIP, BGP.              | Router chuyển Packet đến mạng đích.          |

### **3.7. Router biết các mạng kết nối trực tiếp với nó bằng cách nào?**

Router dựa vào địa chỉ IP và Subnet Mask được cấu hình trên các Interface.

Khi Interface hoạt động (up/up):

1. Router đọc IP Address và Subnet Mask.
2. Tính toán Network Address.
3. Tự động đưa mạng đó vào Routing Table dưới dạng Connected Route.

### **3.8. Routing Protocol giúp Router học các mạng ở xa như thế nào?**

Các Router chạy cùng Routing Protocol có thể:

1. Thiết lập quan hệ láng giềng (Neighbor Relationship).
2. Trao đổi thông tin về các mạng đã biết.
3. Sử dụng thuật toán định tuyến để tính toán đường đi.
4. Chọn tuyến đường phù hợp dựa trên Metric.
5. Cập nhật Routing Table.

### **3.9. Routing Protocol quảng bá thông tin về các mạng đã biết cho Router lân cận ra sao?**

Router sử dụng các bản tin cập nhật định tuyến để trao đổi thông tin với Router lân cận.

Thông tin có thể bao gồm:

- Địa chỉ mạng.
- Prefix Length hoặc Subnet Mask.
- Metric.
- Các thuộc tính định tuyến khác tùy giao thức.

Việc trao đổi có thể diễn ra định kỳ hoặc khi có thay đổi về mạng, tùy từng Routing Protocol.

### **3.10. Ví dụ về các Routing Protocol phổ biến**

| Routing Protocol | Đặc điểm                                                       |
| ---------------- | -------------------------------------------------------------- |
| RIP              | Giao thức định tuyến sử dụng Hop Count làm Metric.             |
| OSPF             | Giao thức định tuyến trạng thái liên kết (Link-State).         |
| EIGRP            | Giao thức định tuyến nâng cao sử dụng thuật toán DUAL.         |
| IS-IS            | Giao thức định tuyến trạng thái liên kết.                      |
| BGP              | Giao thức định tuyến giữa các Autonomous System trên Internet. |

Phân loại:

- **IGP (Interior Gateway Protocol):** RIP, OSPF, EIGRP, IS-IS.
- **EGP (Exterior Gateway Protocol):** BGP.

## **4. Other Network Layer Features – Các chức năng khác của tầng Network**

### **4.1. DNS (Domain Name System) là gì?**

**DNS (Domain Name System)** là hệ thống phân giải tên miền phân cấp trên Internet.

Chức năng chính:

Chuyển đổi tên miền dạng chữ dễ nhớ thành địa chỉ IP và ngược lại.

Ví dụ:

```plaintext
google.com → 142.250.190.46
```

### **4.2. Tại sao chúng ta cần DNS thay vì phải nhớ địa chỉ IP của mọi website?**

Vì:

- Tên miền dễ nhớ hơn địa chỉ IP.
- Người dùng không cần ghi nhớ các chuỗi số IP phức tạp.
- Website có thể thay đổi IP máy chủ mà người dùng vẫn truy cập bằng tên miền.
- DNS hỗ trợ phân phối lưu lượng và cân bằng tải thông qua các cơ chế phân giải khác nhau.

### **4.3. DNS Query và DNS Reply là gì?**

- **DNS Query:** Bản tin yêu cầu do DNS Client gửi đến DNS Server để hỏi thông tin về một tên miền.
- **DNS Reply:** Bản tin phản hồi từ DNS Server, chứa kết quả phân giải hoặc thông báo lỗi.

### **4.4. DNS Server có vai trò gì trong quá trình phân giải tên miền?**

DNS Server tiếp nhận DNS Query và tìm kiếm thông tin tương ứng.

Quá trình phân giải có thể sử dụng:

1. **DNS Cache:** Kiểm tra dữ liệu đã lưu trong bộ nhớ đệm.
2. **Root DNS Server:** Chỉ dẫn đến DNS Server quản lý tên miền cấp cao.
3. **TLD DNS Server:** Chỉ dẫn đến Authoritative DNS Server.
4. **Authoritative DNS Server:** Cung cấp bản ghi DNS chính thức của tên miền.

Sau khi tìm được kết quả, DNS Server trả địa chỉ IP về cho thiết bị yêu cầu.

### **4.5. ARP (Address Resolution Protocol) là gì?**

**ARP (Address Resolution Protocol)** là giao thức được sử dụng trong mạng IPv4 để phân giải địa chỉ IP thành địa chỉ MAC tương ứng trong mạng cục bộ.

ARP hoạt động giữa Layer 2 và Layer 3.

### **4.6. ARP dùng để tìm địa chỉ nào từ địa chỉ nào?**

ARP sử dụng địa chỉ IPv4 đã biết để tìm địa chỉ MAC tương ứng.

```plaintext
IPv4 Address → MAC Address
```

### **4.7. ARP Request và ARP Reply khác nhau như thế nào?**

| Tiêu chí    | ARP Request                     | ARP Reply                         |
| ----------- | ------------------------------- | --------------------------------- |
| Chức năng   | Hỏi địa chỉ MAC của IP cần tìm. | Trả lời địa chỉ MAC tương ứng.    |
| Kiểu truyền | Broadcast.                      | Thông thường là Unicast.          |
| MAC đích    | FF:FF:FF:FF:FF:FF.              | MAC của thiết bị gửi ARP Request. |
| Nội dung    | Ai đang sở hữu IP này?          | Đây là địa chỉ MAC của tôi.       |

### **4.8. Vì sao ARP Request thường được gửi dưới dạng Broadcast?**

Vì thiết bị nguồn đã biết IP Address của thiết bị đích nhưng chưa biết MAC Address tương ứng.

Do đó, thiết bị gửi ARP Request dưới dạng Broadcast đến tất cả thiết bị trong cùng Broadcast Domain để tìm thiết bị sở hữu IP đó.

### **4.9. ARP Cache là gì? Có thể xem ARP Cache trên Windows bằng lệnh nào?**

**ARP Cache** là vùng bộ nhớ đệm lưu trữ tạm thời các cặp ánh xạ IP Address và MAC Address đã được thiết bị học.

Tác dụng:

- Giảm số lượng ARP Request.
- Hạn chế lưu lượng Broadcast.
- Tăng tốc độ truyền dữ liệu trong mạng LAN.

Lệnh xem ARP Cache trên Windows:

```cmd
arp -a
```

### **4.10. Nếu đích nằm ở mạng khác Subnet, máy tính cần ARP để tìm MAC Address của thiết bị nào?**

Máy tính cần sử dụng ARP để tìm địa chỉ MAC của **Default Gateway**.

Lý do:

- Thiết bị đích nằm ngoài mạng cục bộ.
- Máy tính không gửi Frame trực tiếp đến MAC của thiết bị đích.
- Máy tính gửi Frame đến MAC của Router cục bộ để Router định tuyến tiếp.

### **4.11. ICMP là gì?**

**ICMP (Internet Control Message Protocol)** là giao thức điều khiển và báo lỗi hoạt động ở tầng Network (Layer 3).

Chức năng:

- Gửi thông báo lỗi trong quá trình truyền dữ liệu IP.
- Cung cấp thông tin về trạng thái kết nối.
- Hỗ trợ chẩn đoán và xử lý sự cố mạng.

### **4.12. Ping sử dụng giao thức nào?**

Lệnh `ping` sử dụng giao thức **ICMP**.

Cụ thể gồm hai loại bản tin:

- ICMP Echo Request.
- ICMP Echo Reply.

### **4.13. ICMP Echo Request và Echo Reply có ý nghĩa gì?**

- **ICMP Echo Request:** Bản tin được gửi từ thiết bị nguồn đến thiết bị đích để kiểm tra khả năng phản hồi.
- **ICMP Echo Reply:** Bản tin phản hồi từ thiết bị đích về thiết bị nguồn.

Nếu thiết bị nguồn nhận được Echo Reply, điều đó cho thấy thiết bị đích đã phản hồi yêu cầu ICMP.

### **4.14. Ping dùng để kiểm tra điều gì? Ping có đảm bảo ứng dụng trên máy đích hoạt động bình thường không?**

**Ping** được sử dụng để:

- Kiểm tra khả năng kết nối IP giữa hai thiết bị.
- Đo độ trễ phản hồi (Round-Trip Time – RTT).
- Kiểm tra tỷ lệ mất gói (Packet Loss).

**Ping không đảm bảo ứng dụng trên máy đích hoạt động bình thường.**

Ví dụ:

- Máy chủ Web vẫn phản hồi Ping.
- Nhưng dịch vụ Web Server có thể đã bị tắt.
- Người dùng vẫn không thể truy cập website.

Nguyên nhân là Ping kiểm tra khả năng phản hồi ICMP, không kiểm tra trực tiếp trạng thái của ứng dụng.

### **4.15. Sự khác biệt giữa Ping bằng Hostname và Ping bằng địa chỉ IP là gì?**

| Tiêu chí      | Ping bằng Hostname               | Ping bằng IP               |
| ------------- | -------------------------------- | -------------------------- |
| Phân giải DNS | Cần phân giải tên miền thành IP. | Không cần phân giải DNS.   |
| Quá trình     | Phân giải tên → gửi ICMP.        | Gửi ICMP trực tiếp đến IP. |
| Phụ thuộc DNS | Có.                              | Không.                     |

Ví dụ:

```cmd
ping google.com
```

```cmd
ping 8.8.8.8
```

### **4.16. Nếu Ping bằng IP thành công nhưng Ping bằng Hostname thất bại, vấn đề có thể nằm ở đâu?**

Vấn đề có thể nằm ở quá trình phân giải tên miền DNS.

Một số nguyên nhân:

- Cấu hình sai địa chỉ DNS Server.
- DNS Server gặp sự cố.
- DNS Query bị chặn.
- Tên miền bị nhập sai.
- Không tồn tại bản ghi DNS phù hợp.
- Lỗi trong file `hosts` cục bộ.

### **4.17. Traceroute dùng để kiểm tra điều gì trên đường đi đến đích?**

**Traceroute** là công cụ kiểm tra đường đi của gói tin từ thiết bị nguồn đến thiết bị đích.

Trên Windows, sử dụng lệnh:

```cmd
tracert google.com
```

Chức năng:

- Hiển thị danh sách các Router trung gian (Hop).
- Xác định đường đi của gói tin.
- Đo thời gian phản hồi tại từng chặng.
- Hỗ trợ khoanh vùng sự cố trên đường truyền.

## **5. Tổng kết Chapter 3**

Chapter 3 tập trung vào 4 nhóm kiến thức chính:

| Nhóm kiến thức                    | Nội dung cần nắm                                                                                  |
| --------------------------------- | ------------------------------------------------------------------------------------------------- |
| Wide-Area Networks (WAN)          | WAN, Leased Line, Telco, Serial Interface, HDLC, Ethernet WAN, PoP, E-Line, EoMPLS.               |
| IP Routing                        | Default Gateway, Routing Table, Next-Hop, quá trình Router chuyển tiếp Packet, MAC và IP Address. |
| IP Addressing và Routing Protocol | IPv4, Network, Subnet, Subnet Mask, Routing Protocol, Connected Route, OSPF, EIGRP, RIP, BGP.     |
| Other Network Layer Features      | DNS, ARP, ARP Cache, ICMP, Ping, Traceroute.                                                      |

### **Nguyên tắc quan trọng cần ghi nhớ**

**1. IP Address và MAC Address có vai trò khác nhau:**

- IP Address giúp xác định mạng đích và định tuyến.
- MAC Address giúp truyền Frame trên liên kết mạng cục bộ.

**2. IP Packet và Ethernet Frame không giống nhau:**

- IP Packet được sử dụng ở Layer 3.
- Ethernet Frame được sử dụng ở Layer 2.
- Khi qua Router, Packet được đóng gói vào Frame mới.

**3. Default Gateway là cửa ngõ ra khỏi mạng LAN:**

- Cùng Subnet → Tìm MAC thiết bị đích.
- Khác Subnet → Tìm MAC Default Gateway.

**4. Phân biệt Routing Protocol và IP Routing:**

- Routing Protocol giúp Router học đường đi.
- IP Routing sử dụng bảng định tuyến để chuyển tiếp Packet.

**5. Phân biệt DNS, ARP và ICMP:**

- DNS: Phân giải tên miền thành IP.
- ARP: Phân giải IPv4 thành MAC.
- ICMP: Thông báo lỗi và hỗ trợ chẩn đoán mạng.

**Mục tiêu sau khi hoàn thành Chapter 3:** Có thể giải thích cách các mạng LAN ở xa kết nối với nhau thông qua WAN, hiểu cách Router định tuyến IP Packet, biết cách Router học đường đi và nắm được vai trò của DNS, ARP, ICMP trong quá trình giao tiếp mạng.

---

## 6. Quy trình Router chuyển tiếp Packet

1. Nhận Frame trên interface vào và kiểm tra Frame hợp lệ.
2. Loại bỏ header/trailer Layer 2 để lấy IP Packet.
3. Đọc địa chỉ IP đích.
4. Tra cứu Routing Table theo nguyên tắc Longest Prefix Match.
5. Xác định exit interface và/hoặc next-hop.
6. Giảm TTL và cập nhật IPv4 header checksum.
7. Đóng gói Packet vào Frame phù hợp với liên kết đầu ra.
8. Chuyển Frame ra interface được chọn.

**Điểm cốt lõi:** Trong định tuyến thông thường (không NAT), địa chỉ IP nguồn/đích được giữ nguyên qua các router; địa chỉ MAC của Frame được thay đổi theo từng liên kết Layer 2.

## 7. Phân biệt các loại Route

| Loại route | Ý nghĩa |
|---|---|
| Connected | Mạng kết nối trực tiếp với interface đang hoạt động |
| Local | Địa chỉ IP của chính interface Router |
| Static | Do quản trị viên cấu hình thủ công |
| Dynamic | Được học thông qua routing protocol |
| Default | Dùng khi không có route cụ thể phù hợp |

Lệnh kiểm tra: `show ip route`, `show ip interface brief`, `show running-config`.

## 8. Lab: Hai LAN kết nối qua Router

Topology: PC-A — SW1 — R1 — SW2 — PC-B.

| Thiết bị/interface | IPv4 | Subnet |
|---|---|---|
| PC-A | 192.168.10.10/24 | 192.168.10.0/24 |
| R1 G0/0 | 192.168.10.1/24 | 192.168.10.0/24 |
| R1 G0/1 | 192.168.20.1/24 | 192.168.20.0/24 |
| PC-B | 192.168.20.10/24 | 192.168.20.0/24 |

Cấu hình mẫu trên Router (tên interface tùy model):

```text
enable
configure terminal
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface g0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
end
show ip interface brief
show ip route
```

Default Gateway của PC-A là 192.168.10.1; của PC-B là 192.168.20.1. Ping giữa hai PC và dùng tracert/traceroute để quan sát đường đi.

## 9. Checklist ôn tập Chapter 3

- [ ] WAN khác LAN ở phạm vi và cách kết nối nào?
- [ ] Default Gateway được dùng trong tình huống nào?
- [ ] Router tra cứu Routing Table dựa trên thông tin nào?
- [ ] Next-Hop và Exit Interface khác nhau thế nào?
- [ ] Longest Prefix Match có ý nghĩa gì?
- [ ] Connected, Local, Static, Dynamic và Default Route khác nhau ra sao?
- [ ] Routing Protocol khác IP Routing như thế nào?
- [ ] DNS, ARP và ICMP giải quyết những nhiệm vụ nào?
- [ ] Khi đích ở subnet khác, máy tính ARP tìm MAC của thiết bị nào?
- [ ] Ping kiểm tra được gì và không chứng minh được điều gì?
- [ ] Traceroute giúp khoanh vùng sự cố như thế nào?

---

## Sơ đồ trực quan: Router định tuyến giữa hai LAN

![Sơ đồ minh họa hai subnet kết nối qua Router, Default Gateway và các interface.](images/chapter3-router-routing.svg)
