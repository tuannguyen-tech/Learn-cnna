

# Chapter 2: Fundamentals of Ethernet LANs

## 1. Tổng quan về Ethernet LAN

### 1.1. LAN là gì?

**LAN (Local Area Network)** là mạng máy tính cục bộ, kết nối các thiết bị trong một phạm vi địa lý tương đối nhỏ, chẳng hạn như:

- Nhà ở.
- Văn phòng.
- Trường học.
- Tòa nhà.
- Phòng máy tính.

LAN cho phép các thiết bị kết nối và trao đổi dữ liệu với nhau, đồng thời chia sẻ tài nguyên như máy in, máy chủ và kết nối Internet.

### 1.2. Ethernet là gì?

**Ethernet** là công nghệ mạng LAN có dây, được định nghĩa bởi bộ tiêu chuẩn **IEEE 802.3**.

Ethernet quy định cách các thiết bị truyền và nhận dữ liệu trên mạng, bao gồm những nội dung chính:

- Cách dữ liệu được đóng gói thành Ethernet Frame.
- Cách sử dụng địa chỉ MAC để xác định thiết bị.
- Cách truyền dữ liệu qua môi trường mạng.
- Các tiêu chuẩn tốc độ và loại cáp Ethernet.

Ethernet hoạt động ở hai tầng:

- **Physical Layer (Layer 1):** Quy định môi trường truyền dẫn và tín hiệu.
- **Data Link Layer (Layer 2):** Quy định Ethernet Frame và địa chỉ MAC.

**Phân biệt LAN và Ethernet:**

| LAN | Ethernet |
|---|---|
| Là mạng cục bộ theo phạm vi địa lý. | Là công nghệ mạng LAN có dây. |
| Mô tả phạm vi và mô hình mạng. | Quy định cách truyền dữ liệu. |
| Có thể sử dụng Ethernet hoặc Wi-Fi. | Được định nghĩa bởi IEEE 802.3. |

Wi-Fi là công nghệ mạng LAN không dây được định nghĩa bởi IEEE 802.11.

### 1.3. Mạng SOHO và Enterprise LAN

Mạng LAN có thể được triển khai theo nhiều quy mô khác nhau.

#### SOHO LAN

**SOHO (Small Office/Home Office)** là mạng dành cho gia đình hoặc văn phòng nhỏ.

Đặc điểm:

- Quy mô nhỏ.
- Số lượng thiết bị ít.
- Cấu hình và quản lý đơn giản.
- Thường sử dụng thiết bị tích hợp nhiều chức năng.

Một mạng SOHO thường có:

- Router.
- Switch.
- Access Point.
- Modem.
- Máy tính, laptop, điện thoại và máy in.

Trong thực tế, các chức năng Router, Switch, Access Point và Modem có thể được tích hợp trong một thiết bị All-in-One Router.

#### Enterprise LAN

**Enterprise LAN** là mạng LAN dành cho doanh nghiệp hoặc tổ chức có quy mô lớn.

Đặc điểm:

- Có nhiều thiết bị và người dùng.
- Cấu trúc mạng phức tạp hơn.
- Sử dụng các thiết bị mạng chuyên dụng.
- Cần khả năng mở rộng, quản lý và bảo mật tốt.

Các thiết bị thường gặp:

- Router.
- Layer 2 Switch.
- Layer 3 Switch.
- Access Point.
- Firewall.
- Server.

### 1.4. Các thiết bị mạng cơ bản

| Thiết bị | Chức năng |
|---|---|
| Router | Kết nối các mạng khác nhau và chuyển tiếp gói tin dựa trên địa chỉ IP. |
| Switch | Kết nối các thiết bị trong LAN và chuyển tiếp Ethernet Frame dựa trên địa chỉ MAC. |
| Access Point (AP) | Cho phép thiết bị không dây kết nối vào mạng LAN. |
| Modem | Chuyển đổi tín hiệu để kết nối với dịch vụ Internet của nhà cung cấp. |
| NIC | Card mạng giúp thiết bị kết nối với mạng. |

### 1.5. NIC là gì?

**NIC (Network Interface Card)** là card hoặc bộ điều hợp mạng cho phép thiết bị kết nối với mạng máy tính.

NIC có thể là:

- Ethernet NIC: Kết nối mạng có dây.
- Wireless NIC: Kết nối mạng không dây.

Mỗi Ethernet NIC có địa chỉ MAC được sử dụng để nhận diện giao diện mạng ở Layer 2.

---

## 2. UTP Cable và truyền dữ liệu Ethernet

### 2.1. UTP Cable là gì?

**UTP (Unshielded Twisted Pair)** là loại cáp mạng gồm các dây đồng được xoắn thành từng cặp và không có lớp chống nhiễu bằng kim loại bao quanh.

Một sợi cáp UTP thông thường có:

- 8 dây đồng.
- 4 cặp dây xoắn.
- Đầu kết nối RJ-45 (8P8C).

<text></text>

### 2.2. Tại sao các dây đồng phải được xoắn thành từng cặp?

Các dây được xoắn với nhau nhằm giảm ảnh hưởng của nhiễu điện từ và nhiễu xuyên âm.

Hai hiện tượng quan trọng:

- **EMI (Electromagnetic Interference):** Nhiễu điện từ từ các nguồn bên ngoài tác động đến tín hiệu truyền trên dây.
- **Crosstalk:** Hiện tượng tín hiệu từ một cặp dây ảnh hưởng đến cặp dây khác.

Việc xoắn dây giúp giảm những ảnh hưởng này và cải thiện chất lượng truyền dữ liệu.

### 2.3. Đầu RJ-45

Đầu RJ-45 thường được sử dụng để kết nối cáp Ethernet với thiết bị mạng.

Đầu nối có 8 vị trí tiếp xúc, tương ứng với 8 dây dẫn trong cáp UTP.

### 2.4. Các chuẩn Ethernet sử dụng cáp UTP

Tên chuẩn Ethernet thường thể hiện tốc độ truyền dữ liệu và phương thức truyền tín hiệu.

| Chuẩn | Tốc độ | Môi trường truyền dẫn |
|---|---:|---|
| 10BASE-T | 10 Mbps | Cáp xoắn đôi |
| 100BASE-T | 100 Mbps | Cáp xoắn đôi |
| 1000BASE-T | 1 Gbps | Cáp xoắn đôi |
| 10GBASE-T | 10 Gbps | Cáp xoắn đôi |

Ý nghĩa tên gọi:

- **10 / 100 / 1000 / 10G:** Tốc độ truyền dữ liệu.
- **BASE:** Baseband, phương thức truyền tín hiệu trên đường truyền.
- **T:** Twisted Pair, cáp xoắn đôi.

### 2.5. Cách sử dụng các cặp dây

Đối với Ethernet 10BASE-T và 100BASE-T:

- Sử dụng 2 cặp dây.
- Một cặp dùng để truyền (Transmit – Tx).
- Một cặp dùng để nhận (Receive – Rx).
- Các chân thường được sử dụng là 1, 2, 3 và 6.

Đối với 1000BASE-T:

- Sử dụng cả 4 cặp dây.
- Các cặp dây đều tham gia truyền và nhận dữ liệu.
- Hỗ trợ truyền dữ liệu hai chiều đồng thời trên các cặp dây.

### 2.6. Straight-Through Cable và Crossover Cable

Hai loại cáp Ethernet thường gặp là:

**Straight-Through Cable**

Hai đầu cáp sử dụng cùng một chuẩn bấm dây.

Ứng dụng truyền thống:

- PC kết nối với Switch.
- Router kết nối với Switch.
- Switch kết nối với Router.

**Crossover Cable**

Hai đầu cáp sử dụng hai chuẩn bấm dây khác nhau.

Ứng dụng truyền thống:

- Switch kết nối với Switch.
- PC kết nối trực tiếp với PC.
- Router kết nối trực tiếp với Router.

**Auto-MDIX** là tính năng cho phép thiết bị tự động nhận biết và điều chỉnh cách sử dụng cặp dây truyền/nhận, giúp giảm nhu cầu phải lựa chọn đúng loại cáp Straight-Through hoặc Crossover theo cách kết nối truyền thống.

---

## 3. Fiber-Optic Cable

### 3.1. Fiber-Optic Cable là gì?

**Fiber-Optic Cable** là cáp quang sử dụng ánh sáng để truyền dữ liệu thay vì tín hiệu điện trên dây đồng.

Cáp quang thường được sử dụng trong các kết nối cần:

- Tốc độ truyền dữ liệu cao.
- Khoảng cách truyền xa.
- Khả năng chống nhiễu điện từ tốt.

### 3.2. Cấu tạo của cáp quang

Cáp quang gồm 5 thành phần chính:

| Thành phần | Chức năng |
|---|---|
| Core | Lõi thủy tinh hoặc vật liệu truyền ánh sáng. |
| Cladding | Lớp bao quanh Core, giúp ánh sáng phản xạ bên trong lõi. |
| Buffer Coating | Lớp bảo vệ sợi quang. |
| Strengthening Fibers | Lớp gia cường, thường sử dụng vật liệu như Kevlar. |
| Outer Jacket | Lớp vỏ ngoài bảo vệ cáp. |

### 3.3. Multimode Fiber (MMF)

**Multimode Fiber** là cáp quang đa mode, cho phép ánh sáng truyền theo nhiều đường khác nhau trong lõi cáp.

Đặc điểm:

- Đường kính lõi thường là 50 hoặc 62.5 micromet.
- Thường sử dụng LED làm nguồn phát sáng theo nội dung tài liệu.
- Phù hợp với khoảng cách truyền ngắn hơn Single-Mode Fiber.
- Khoảng cách truyền phụ thuộc vào chuẩn Ethernet, có thể khoảng 300–550 mét.

### 3.4. Single-Mode Fiber (SMF)

**Single-Mode Fiber** là cáp quang đơn mode, cho phép ánh sáng truyền theo một mode chính trong lõi cáp.

Đặc điểm:

- Đường kính lõi khoảng 8–10 micromet.
- Sử dụng Laser làm nguồn phát sáng.
- Có khả năng truyền dữ liệu ở khoảng cách xa.
- Khoảng cách có thể từ vài kilomet đến 40–100 kilomet hoặc xa hơn tùy chuẩn và thiết bị.
- Bộ thu phát thường có chi phí cao hơn.

### 3.5. So sánh MMF và SMF

| Tiêu chí | MMF | SMF |
|---|---|---|
| Tên đầy đủ | Multimode Fiber | Single-Mode Fiber |
| Đường kính lõi | 50 hoặc 62.5 µm | 8–10 µm |
| Nguồn sáng | LED | Laser |
| Đường truyền ánh sáng | Nhiều mode | Một mode chính |
| Khoảng cách | Ngắn hơn | Xa hơn |
| Chi phí bộ thu phát | Thường thấp hơn | Thường cao hơn |

### 3.6. Duplex Fiber

Trong kết nối Ethernet quang Duplex thông thường, người ta sử dụng hai sợi quang:

- Một sợi dùng để truyền dữ liệu (Tx).
- Một sợi dùng để nhận dữ liệu (Rx).

Nhờ vậy, hai thiết bị có thể truyền và nhận dữ liệu đồng thời.

### 3.7. SFP và SFP+

**SFP (Small Form-Factor Pluggable)** và **SFP+** là các module thu phát có thể tháo lắp, thường được sử dụng trên Switch và Router.

| Module | Tốc độ |
|---|---:|
| SFP | 1 Gbps |
| SFP+ | 10 Gbps |

Chức năng:

- Chuyển đổi tín hiệu điện thành tín hiệu quang và ngược lại.
- Cho phép thiết bị mạng sử dụng các loại kết nối quang phù hợp.
- Có thể tháo lắp và thay thế khi thiết bị hỗ trợ tính năng hot-swappable.

---

## 4. Ethernet Frame và MAC Address

### 4.1. Ethernet Frame là gì?

**Ethernet Frame** là đơn vị dữ liệu (PDU) tại Data Link Layer (Layer 2).

Khi truyền dữ liệu trong mạng Ethernet, dữ liệu được đóng gói thành Ethernet Frame.

Frame chứa thông tin cần thiết để các thiết bị trong cùng mạng LAN nhận diện và xử lý dữ liệu.

### 4.2. Cấu trúc Ethernet Frame

Một Ethernet Frame gồm các trường chính sau:

| Trường | Kích thước | Chức năng |
|---|---:|---|
| Preamble | 7 bytes | Giúp thiết bị nhận đồng bộ tín hiệu. |
| SFD | 1 byte | Đánh dấu điểm bắt đầu của Frame. |
| Destination MAC | 6 bytes | Địa chỉ MAC của thiết bị nhận. |
| Source MAC | 6 bytes | Địa chỉ MAC của thiết bị gửi. |
| Type/Length | 2 bytes | Xác định loại giao thức hoặc độ dài dữ liệu. |
| Data/Payload | Thay đổi | Chứa dữ liệu được truyền. |
| FCS | 4 bytes | Kiểm tra lỗi trong Frame. |

### 4.3. MAC Address là gì?

**MAC Address (Media Access Control Address)** là địa chỉ được sử dụng tại Layer 2 để nhận diện giao diện mạng.

Đặc điểm:

- Có độ dài 48 bits.
- Tương đương 6 bytes.
- Thường được biểu diễn bằng 12 chữ số hexadecimal.
- Được sử dụng trong Ethernet Frame.

Ví dụ:

`00:1A:2B:3C:4D:5E`

### 4.4. Cấu trúc MAC Address

MAC Address gồm hai phần chính:

| Thành phần | Kích thước | Ý nghĩa |
|---|---:|---|
| OUI | 24 bits đầu | Nhận diện nhà sản xuất. |
| Device Identifier | 24 bits cuối | Nhận diện giao diện mạng trong phạm vi OUI. |

**OUI (Organizationally Unique Identifier)** là phần địa chỉ được cấp cho nhà sản xuất thiết bị mạng.

### 4.5. Ba loại MAC Address

Có ba loại địa chỉ MAC quan trọng:

**Unicast MAC Address**

- Xác định một giao diện mạng cụ thể.
- Frame được gửi đến một thiết bị đích.

**Multicast MAC Address**

- Dùng để gửi Frame đến một nhóm thiết bị.
- Các thiết bị thuộc nhóm multicast có thể nhận dữ liệu.

**Broadcast MAC Address**

- Dùng để gửi Frame đến tất cả thiết bị trong cùng Broadcast Domain.
- Địa chỉ Broadcast là:

`FF:FF:FF:FF:FF:FF`

### 4.6. EtherType

Trường Type trong Ethernet Frame có thể xác định giao thức Layer 3 được đóng gói bên trong Frame.

Một số giá trị phổ biến:

| EtherType | Giao thức |
|---|---|
| 0x0800 | IPv4 |
| 0x86DD | IPv6 |

### 4.7. FCS và kiểm tra lỗi

**FCS (Frame Check Sequence)** là trường nằm ở cuối Ethernet Frame, được sử dụng để phát hiện lỗi truyền dữ liệu.

FCS sử dụng phương pháp CRC (Cyclic Redundancy Check).

Quy trình cơ bản:

1. Thiết bị gửi tính toán giá trị CRC từ nội dung Frame.
2. Giá trị được đưa vào trường FCS.
3. Thiết bị nhận tính toán lại CRC.
4. Nếu kết quả không khớp, Frame được xem là bị lỗi và bị loại bỏ.

Ethernet không yêu cầu gửi lại Frame bị lỗi. Nếu cần cơ chế truyền lại dữ liệu, các giao thức ở tầng trên như TCP có thể đảm nhiệm việc đó.

### 4.8. MTU

**MTU (Maximum Transmission Unit)** là kích thước dữ liệu tối đa có thể được truyền trong một đơn vị dữ liệu ở tầng mạng mà không cần phân mảnh trên đường truyền tương ứng.

Đối với Ethernet thông thường, MTU phổ biến là:

`1500 bytes`

---

## 5. Switch, Hub và cơ chế truyền dữ liệu Ethernet

### 5.1. Ethernet Switch là gì?

**Switch** là thiết bị mạng hoạt động chủ yếu tại Layer 2.

Switch sử dụng địa chỉ MAC để chuyển tiếp Ethernet Frame đến đúng cổng kết nối với thiết bị đích.

Chức năng chính:

- Kết nối các thiết bị trong LAN.
- Học địa chỉ MAC.
- Lưu trữ địa chỉ MAC trong MAC Address Table.
- Chuyển tiếp Frame dựa trên địa chỉ MAC đích.
- Giúp giảm va chạm dữ liệu bằng cách tạo Collision Domain riêng cho từng cổng.

### 5.2. Hub là gì?

**Hub** là thiết bị mạng hoạt động tại Layer 1 (Physical Layer).

Hub không đọc hoặc xử lý địa chỉ MAC.

Khi nhận được tín hiệu từ một cổng, Hub sẽ lặp lại tín hiệu ra các cổng còn lại.

Đặc điểm:

- Không có MAC Address Table.
- Không lựa chọn cổng dựa trên MAC Address.
- Các thiết bị dùng chung băng thông.
- Hoạt động ở Half-Duplex.
- Tất cả thiết bị kết nối vào Hub thuộc cùng Collision Domain.

### 5.3. So sánh Switch và Hub

| Tiêu chí | Switch | Hub |
|---|---|---|
| OSI Layer | Layer 2 | Layer 1 |
| Xử lý MAC Address | Có | Không |
| MAC Address Table | Có | Không |
| Chuyển tiếp dữ liệu | Dựa trên MAC Address | Lặp tín hiệu ra các cổng |
| Collision Domain | Mỗi cổng là một Collision Domain riêng | Tất cả cổng dùng chung Collision Domain |
| Duplex | Full-Duplex hoặc Half-Duplex tùy kết nối | Half-Duplex |
| Băng thông | Mỗi cổng có băng thông riêng | Các thiết bị chia sẻ băng thông |

### 5.4. Duplex là gì?

**Duplex** mô tả khả năng truyền và nhận dữ liệu của một kết nối mạng.

Có hai chế độ chính:

#### Half-Duplex

Thiết bị có thể truyền hoặc nhận dữ liệu, nhưng không thể thực hiện đồng thời.

Ví dụ:

- Walkie-talkie.
- Ethernet sử dụng Hub.

#### Full-Duplex

Thiết bị có thể truyền và nhận dữ liệu đồng thời.

Ví dụ:

- Kết nối Ethernet giữa hai Switch hiện đại.
- Kết nối Ethernet giữa máy tính và Switch hỗ trợ Full-Duplex.

### 5.5. Collision là gì?

**Collision** là hiện tượng hai thiết bị cùng truyền dữ liệu trên một môi trường truyền dẫn dùng chung tại cùng thời điểm, khiến tín hiệu va chạm và dữ liệu bị hỏng.

Collision thường xuất hiện trong môi trường Ethernet Half-Duplex.

### 5.6. CSMA/CD

**CSMA/CD (Carrier Sense Multiple Access with Collision Detection)** là cơ chế được sử dụng trong Ethernet Half-Duplex để xử lý va chạm dữ liệu.

Quy trình hoạt động:

1. **Carrier Sense:** Thiết bị kiểm tra xem đường truyền có đang bận hay không.
2. **Multiple Access:** Nhiều thiết bị cùng chia sẻ môi trường truyền dẫn.
3. Nếu đường truyền rảnh, thiết bị bắt đầu truyền dữ liệu.
4. Nếu phát hiện Collision, thiết bị dừng truyền.
5. Thiết bị gửi Jam Signal để thông báo va chạm.
6. Thiết bị chờ một khoảng thời gian ngẫu nhiên theo cơ chế Backoff.
7. Sau thời gian chờ, thiết bị thử truyền lại.

### 5.7. Tại sao Ethernet Full-Duplex không sử dụng CSMA/CD?

Trong kết nối Ethernet Full-Duplex:

- Có đường truyền riêng cho chiều gửi và chiều nhận.
- Hai thiết bị có thể truyền và nhận đồng thời.
- Không xảy ra Collision theo cơ chế Ethernet chia sẻ môi trường Half-Duplex.

Do đó, Ethernet Full-Duplex không cần sử dụng CSMA/CD.

---

## 6. Tổng kết kiến thức Chapter 2

### 6.1. Bảng tổng hợp các khái niệm quan trọng

| Khái niệm | Nội dung cần nhớ |
|---|---|
| LAN | Mạng máy tính trong phạm vi địa lý nhỏ. |
| Ethernet | Công nghệ mạng LAN có dây theo IEEE 802.3. |
| SOHO | Mạng gia đình hoặc văn phòng nhỏ. |
| Enterprise LAN | Mạng doanh nghiệp quy mô lớn. |
| NIC | Giao diện giúp thiết bị kết nối mạng. |
| UTP | Cáp đồng xoắn đôi không chống nhiễu bằng lớp kim loại. |
| EMI | Nhiễu điện từ. |
| Crosstalk | Nhiễu xuyên âm giữa các cặp dây. |
| MMF | Cáp quang đa mode. |
| SMF | Cáp quang đơn mode. |
| SFP | Module thu phát quang 1 Gbps. |
| SFP+ | Module thu phát quang 10 Gbps. |
| Ethernet Frame | PDU tại Layer 2. |
| MAC Address | Địa chỉ nhận diện giao diện mạng tại Layer 2. |
| OUI | 24 bits đầu của MAC Address. |
| FCS | Trường kiểm tra lỗi trong Ethernet Frame. |
| MTU | Kích thước dữ liệu tối đa của một đơn vị truyền tại tầng tương ứng. |
| Switch | Chuyển tiếp Frame dựa trên MAC Address. |
| Hub | Lặp tín hiệu tại Layer 1. |
| Collision | Hiện tượng va chạm dữ liệu. |
| Half-Duplex | Chỉ truyền hoặc nhận tại một thời điểm. |
| Full-Duplex | Truyền và nhận đồng thời. |
| CSMA/CD | Cơ chế phát hiện và xử lý Collision. |

---

## 7. Lab: Quan sát Ethernet LAN trong Packet Tracer

**Topology:** Hai PC kết nối vào một Switch bằng cáp Ethernet.

1. Đặt PC-A và PC-B vào cùng subnet: 192.168.10.10/24 và 192.168.10.20/24.
2. Kết nối mỗi PC vào một port của Switch.
3. Ping từ PC-A đến PC-B.
4. Trên Switch chạy `show mac address-table`.
5. Xác định MAC của từng PC và port tương ứng.
6. Ngắt một cáp và quan sát trạng thái link.

**Kết quả cần nộp:** Sơ đồ topology, bảng IP/MAC/port và ảnh chụp ping cùng MAC Address Table.

## 8. Checklist ôn tập Chapter 2

- [ ] LAN là gì và Ethernet khác LAN ở điểm nào?
- [ ] SOHO LAN khác Enterprise LAN như thế nào?
- [ ] Router, Switch, AP, Modem và NIC có chức năng gì?
- [ ] Vì sao các cặp dây UTP được xoắn?
- [ ] 10BASE-T, 100BASE-TX, 1000BASE-T và 10GBASE-T biểu thị điều gì?
- [ ] Cáp Straight-Through và Crossover khác nhau thế nào?
- [ ] MMF khác SMF ở cấu tạo và ứng dụng nào?
- [ ] SFP và SFP+ là gì?
- [ ] Ethernet Frame gồm những trường chính nào?
- [ ] MAC Address có bao nhiêu bit và OUI là gì?
- [ ] Unicast, Multicast và Broadcast MAC khác nhau thế nào?
- [ ] Switch khác Hub ra sao?
- [ ] Half-Duplex và Full-Duplex khác nhau thế nào?
- [ ] CSMA/CD giải quyết vấn đề gì và vì sao full-duplex không cần nó?

---

## Sơ đồ trực quan: Ethernet LAN

![Sơ đồ minh họa Ethernet Frame đi từ PC-A qua Switch đến PC-B và vai trò MAC Address.](images/chapter2-ethernet-lan.svg)
