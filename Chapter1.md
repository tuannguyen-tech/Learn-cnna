# **Chapter 1: Introduction to Networks – Kiến thức nền tảng**

## **1. Networking Fundamentals – Kiến thức nền tảng**

### **1.1. Computer Network là gì?**

Là tập hợp từ hai thiết bị trở lên được kết nối với nhau thông qua môi trường truyền dẫn (có dây hoặc không dây) để trao đổi dữ liệu và chia sẻ tài nguyên.

### **1.2. Mục đích chính của việc xây dựng mạng máy tính**

- **Chia sẻ tài nguyên phần cứng:** Máy in, máy quét, ổ cứng lưu trữ.
- **Chia sẻ dữ liệu và phần mềm:** Truy cập file dùng chung, cơ sở dữ liệu, ứng dụng tập trung.
- **Giao tiếp và cộng tác:** Gửi email, nhắn tin, gọi video, làm việc nhóm.

### **1.3. Những thiết bị thường xuất hiện trong một mạng máy tính**

Gồm 3 nhóm chính:

- **Thiết bị đầu cuối (End Devices):** PC, Laptop, Smartphone, Server, IP Phone.
- **Thiết bị trung gian (Intermediate Devices):** Switch, Router, Access Point, Firewall, Modem.
- **Môi trường truyền dẫn (Network Media):** Cáp đồng (UTP/STP), cáp quang, sóng vô tuyến (Wi-Fi).

### **1.4. Hai thiết bị có thể giao tiếp với nhau thông qua những phương tiện nào?**

\- **Có dây (Wired):**

- Cáp xoắn đôi (Twisted-pair).
- Cáp đồng trục (Coaxial).
- Cáp quang (Fiber-optic).

\- **Không dây (Wireless):**

- Sóng vô tuyến (Wi-Fi, Bluetooth, 4G/5G).
- Sóng hồng ngoại.
- Vệ tinh.

### **1.5. Phân biệt LAN và WAN**

| Tiêu chí         | LAN (Local Area Network)              | WAN (Wide Area Network)                            |
| ---------------- | ------------------------------------- | -------------------------------------------------- |
| Phạm vi địa lý   | Nhỏ (văn phòng, tòa nhà, trường học). | Rộng lớn (giữa các thành phố, quốc gia).           |
| Quyền quản lý    | Một cá nhân hoặc tổ chức tự quản lý.  | Nhiều nhà cung cấp dịch vụ (ISP) phối hợp quản lý. |
| Tốc độ và độ trễ | Thường có tốc độ cao, độ trễ thấp.    | Thường có độ trễ cao hơn LAN.                      |

### **1.6. Internet là gì? Internet có phải là một mạng LAN không?**

- **Internet:** Là hệ thống mạng toàn cầu kết nối hàng tỷ mạng máy tính (LAN, WAN) lại với nhau dựa trên bộ giao thức TCP/IP.
- Internet không phải là một mạng LAN mà là **mạng của các mạng (A Network of Networks)**.

### **1.7. Phân biệt Internet, Intranet và Extranet**

- **Internet:** Mạng công cộng toàn cầu, mọi người đều có thể truy cập.
- **Intranet:** Mạng nội bộ riêng tư của một tổ chức, chỉ những người được cấp quyền bên trong mới có thể truy cập.
- **Extranet:** Mạng nội bộ được mở rộng quyền truy cập có kiểm soát cho các đối tác, khách hàng hoặc nhà cung cấp bên ngoài.

### **1.8. Network Topology là gì?**

Là cách thức bố trí và kết nối các thiết bị trong mạng, gồm hai loại:

- **Physical Topology (Topology vật lý):** Sơ đồ đi dây và vị trí đặt thiết bị thực tế.
- **Logical Topology (Topology logic):** Cách dữ liệu thực sự di chuyển giữa các thiết bị trong mạng.

## **2. Network Devices – Các thiết bị mạng**

### **2.1. Router là gì? Router có nhiệm vụ gì?**

- **Router:** Là thiết bị định tuyến hoạt động ở tầng 3 (Network Layer).
- **Nhiệm vụ:**
  - Kết nối các mạng khác nhau (ví dụ: kết nối LAN với WAN/Internet).
  - Chọn đường đi (Routing) để chuyển tiếp gói tin (Packet) dựa trên địa chỉ IP.

### **2.2. Switch là gì? Switch có nhiệm vụ gì?**

- **Switch:** Là thiết bị chuyển mạch hoạt động ở tầng 2 (Data Link Layer).
- **Nhiệm vụ:**
  - Kết nối các thiết bị trong cùng một mạng LAN.
  - Chuyển tiếp khung dữ liệu (Frame) đến thiết bị đích dựa trên bảng địa chỉ MAC.

### **2.3. Access Point (AP) là gì?**

Là thiết bị thu phát sóng không dây, cho phép các thiết bị hỗ trợ Wi-Fi kết nối vào mạng có dây (LAN).

### **2.4. Modem là gì?**

Là thiết bị điều chế và giải điều chế tín hiệu (Modulator-Demodulator), giúp chuyển đổi tín hiệu để truyền dữ liệu qua đường truyền của nhà mạng (ISP) và ngược lại.

### **2.5. Phân biệt Router và Switch**

| Tiêu chí        | Switch                                    | Router                        |
| --------------- | ----------------------------------------- | ----------------------------- |
| Tầng OSI        | Tầng 2 (Data Link)                        | Tầng 3 (Network)              |
| Địa chỉ sử dụng | Địa chỉ MAC                               | Địa chỉ IP                    |
| Đơn vị dữ liệu  | Frame                                     | Packet                        |
| Chức năng chính | Kết nối các thiết bị trong cùng một mạng. | Kết nối nhiều mạng khác nhau. |

### **2.6. Phân biệt Router và Access Point**

\- **Router:**

- Đóng vai trò định tuyến dữ liệu giữa các mạng.
- Có thể cấp phát địa chỉ IP (DHCP).
- Chia sẻ kết nối Internet.
- Có thể thực hiện NAT và Firewall.

\- **Access Point:**

- Đóng vai trò cầu nối không dây.
- Mở rộng vùng phủ sóng Wi-Fi cho mạng LAN có sẵn.
- Thông thường không thực hiện chức năng định tuyến.

### **2.7. End Device là gì? Ví dụ**

**End Device (Thiết bị đầu cuối):** Là thiết bị đóng vai trò nguồn gửi hoặc đích nhận dữ liệu cuối cùng trên mạng.

Ví dụ:

1. Máy tính để bàn (PC).
2. Laptop.
3. Điện thoại thông minh (Smartphone).
4. Máy chủ (Server).
5. Máy in mạng (Network Printer).

### **2.8. Intermediate Device là gì? Ví dụ**

**Intermediate Device (Thiết bị trung gian):** Là các thiết bị nằm giữa mạng, có nhiệm vụ kết nối các thiết bị đầu cuối và chuyển tiếp dữ liệu đi đúng hướng.

Ví dụ:

- Switch.
- Router.
- Access Point.
- Firewall.
- Modem.

## **3. Network Types & Architectures – Các loại mạng và kiến trúc mạng**

### **3.1. Phân biệt Client và Server**

- **Client (Máy khách):** Thiết bị gửi yêu cầu (Request) truy cập dịch vụ hoặc dữ liệu. Ví dụ: Trình duyệt web trên điện thoại hoặc PC.
- **Server (Máy chủ):** Máy tính chạy phần mềm chuyên dụng để lắng nghe, xử lý và phản hồi (Response) các yêu cầu từ Client.

### **3.2. Peer-to-Peer Network là gì?**

Là mô hình mạng ngang hàng, trong đó các thiết bị có vai trò bình đẳng, có thể vừa làm Client vừa làm Server để chia sẻ trực tiếp tài nguyên cho nhau mà không cần máy chủ trung tâm.

### **3.3. Client/Server Network là gì?**

Là mô hình mạng tập trung, trong đó có một hoặc nhiều máy chủ (Server) chuyên biệt chịu trách nhiệm quản lý tài nguyên, bảo mật và cung cấp dịch vụ cho các máy trạm (Client).

### **3.4. Ưu điểm và nhược điểm của mô hình Peer-to-Peer**

**Ưu điểm:**

- Chi phí thấp.
- Dễ thiết lập.
- Không cần máy chủ chuyên dụng hoặc quản trị viên mạng.

**Nhược điểm:**

- Quản lý phân tán.
- Bảo mật kém hơn.
- Khó sao lưu dữ liệu tập trung.
- Hiệu năng có thể giảm khi mạng mở rộng.

### **3.5. Vì sao doanh nghiệp thường sử dụng mô hình Client/Server?**

Vì mô hình này giúp:

- Quản lý tập trung người dùng và dữ liệu.
- Tăng cường bảo mật.
- Dễ dàng sao lưu (Backup) định kỳ.
- Mở rộng quy mô linh hoạt khi doanh nghiệp phát triển.

## **4. Network Models – Các mô hình mạng**

### **4.1. OSI Model là gì?**

Là mô hình tham chiếu kết nối các hệ thống mở (Open Systems Interconnection) do tổ chức ISO phát triển, chuẩn hóa quá trình truyền thông mạng thành 7 tầng độc lập.

### **4.2. OSI Model có bao nhiêu tầng? Kể tên theo đúng thứ tự**

OSI Model có 7 tầng, theo thứ tự từ trên xuống dưới (Layer 7 → Layer 1):

| Tầng    | Tên tiếng Anh | Tên tiếng Việt   |
| ------- | ------------- | ---------------- |
| Layer 7 | Application   | Ứng dụng         |
| Layer 6 | Presentation  | Trình diễn       |
| Layer 5 | Session       | Phiên            |
| Layer 4 | Transport     | Giao vận         |
| Layer 3 | Network       | Mạng             |
| Layer 2 | Data Link     | Liên kết dữ liệu |
| Layer 1 | Physical      | Vật lý           |

### **4.3. TCP/IP Model là gì?**

Là mô hình giao thức mạng thực tế (Protocol Suite), được sử dụng làm nền tảng cho mạng Internet hiện nay.

### **4.4. TCP/IP Model có bao nhiêu tầng?**

Mô hình TCP/IP hiện đại thường được trình bày với 4 tầng, theo thứ tự từ trên xuống dưới:

| Tầng    | Tên tiếng Anh  | Tên tiếng Việt |
| ------- | -------------- | -------------- |
| Layer 4 | Application    | Ứng dụng       |
| Layer 3 | Transport      | Giao vận       |
| Layer 2 | Internet       | Internet       |
| Layer 1 | Network Access | Truy cập mạng  |

*Lưu ý:* Một số tài liệu trình bày TCP/IP thành 5 tầng bằng cách tách Network Access thành Data Link và Physical.

### **4.5. Tại sao cần chia hoạt động mạng thành nhiều tầng?**

- **Giảm độ phức tạp:** Chia nhỏ vấn đề lớn thành các phần nhỏ dễ xử lý.
- **Chuẩn hóa giao diện:** Giúp thiết bị của nhiều hãng khác nhau có thể tương tác với nhau.
- **Độc lập công nghệ:** Thay đổi công nghệ ở một tầng không nhất thiết làm ảnh hưởng đến các tầng khác.
- **Dễ bảo trì và xử lý sự cố (Troubleshooting):** Dễ khoanh vùng lỗi theo từng tầng.

### **4.6. Encapsulation là gì?**

Là quá trình đóng gói dữ liệu tại thiết bị gửi.

Khi dữ liệu đi từ tầng trên xuống tầng dưới, mỗi tầng sẽ gắn thêm thông tin điều khiển của riêng nó (Header và/hoặc Trailer) vào dữ liệu.

### **4.7. Decapsulation là gì?**

Là quá trình mở gói dữ liệu tại thiết bị nhận.

Khi dữ liệu đi từ tầng dưới lên tầng trên, mỗi tầng sẽ đọc và gỡ bỏ phần Header/Trailer tương ứng để khôi phục lại dữ liệu ban đầu.

### **4.8. Data đi từ máy tính nguồn đến máy tính đích như thế nào qua các tầng mạng?**

**1. Tại máy nguồn:**

Dữ liệu đi từ tầng Application xuống Physical và được đóng gói theo thứ tự:

\\[ Data \rightarrow Segment \rightarrow Packet \rightarrow Frame \rightarrow Bits \\]

**2. Trên đường truyền:**

- Các Bits di chuyển qua cáp mạng hoặc sóng vô tuyến.
- Switch xử lý Frame để chuyển tiếp dữ liệu trong mạng LAN.
- Router xử lý Packet để định tuyến dữ liệu giữa các mạng.

**3. Tại máy đích:**

Dữ liệu đi ngược từ tầng Physical lên Application và được mở gói:

\\[ Bits \rightarrow Frame \rightarrow Packet \rightarrow Segment \rightarrow Data \\]

Cuối cùng, dữ liệu được chuyển đến ứng dụng để hiển thị hoặc xử lý.

## **5. Network Protocols & Standards – Giao thức và tiêu chuẩn mạng**

### **5.1. Network Protocol là gì?**

Là tập hợp các quy tắc và quy ước chuẩn hóa, quy định cách thức các thiết bị mạng định dạng, gửi, nhận và xử lý dữ liệu.

### **5.2. Tại sao các thiết bị mạng cần sử dụng chung Protocol?**

Để đảm bảo các thiết bị, dù khác phần cứng hoặc hệ điều hành, vẫn có thể hiểu và giao tiếp chính xác với nhau.

Có thể hình dung Protocol giống như ngôn ngữ giao tiếp giữa con người: Hai người cần sử dụng ngôn ngữ chung để hiểu nhau.

### **5.3. TCP và UDP là gì? Chúng khác nhau như thế nào?**

Cả TCP và UDP đều là giao thức hoạt động ở tầng Transport (Layer 4), nhưng có cách hoạt động khác nhau.

| Tiêu chí   | TCP (Transmission Control Protocol)                                              | UDP (User Datagram Protocol)                                       |
| ---------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Kết nối    | Hướng kết nối (Connection-oriented), thiết lập kết nối trước khi truyền dữ liệu. | Không kết nối (Connectionless), không cần thiết lập kết nối trước. |
| Độ tin cậy | Cao, hỗ trợ kiểm soát lỗi và truyền lại dữ liệu bị mất.                          | Không đảm bảo dữ liệu đến đích hoặc đúng thứ tự.                   |
| Tốc độ     | Có thêm chi phí xử lý do các cơ chế kiểm soát.                                   | Thường có độ trễ và chi phí xử lý thấp hơn.                        |
| Ứng dụng   | HTTP/HTTPS, Email, FTP.                                                          | Livestream, gọi video, game online, DNS.                           |

### **5.4. IP có nhiệm vụ gì?**

IP (Internet Protocol) hoạt động ở tầng Network (Layer 3), có nhiệm vụ:

- Đánh địa chỉ logic (IP Address) cho các thiết bị.
- Định tuyến (Routing) để đưa gói tin từ mạng nguồn đến mạng đích.

### **5.5. Ethernet là gì?**

Là tập hợp các công nghệ và tiêu chuẩn mạng có dây phổ biến nhất được sử dụng trong mạng LAN (chuẩn IEEE 802.3).

Ethernet quy định cách thức:

- Đóng gói Frame.
- Truyền dữ liệu qua cáp mạng.
- Giao tiếp giữa các thiết bị trong mạng Ethernet.

### **5.6. IEEE là tổ chức gì? Vai trò của IEEE trong mạng máy tính?**

**IEEE (Institute of Electrical and Electronics Engineers)** là Viện Kỹ sư Điện và Điện tử quốc tế.

**Vai trò:**

Xây dựng và ban hành các tiêu chuẩn kỹ thuật quan trọng cho mạng máy tính, nổi bật nhất là bộ tiêu chuẩn IEEE 802:

- **IEEE 802.3:** Ethernet.
- **IEEE 802.11:** Wi-Fi.

### **5.7. Tại sao cần có Network Standards?**

Để:

- Đảm bảo tính tương thích (Interoperability) giữa các thiết bị từ nhiều nhà sản xuất khác nhau.
- Tránh phụ thuộc vào công nghệ độc quyền.
- Giúp các thiết bị và hệ thống mạng có thể giao tiếp với nhau.
- Thúc đẩy sự phát triển đồng bộ của ngành mạng toàn cầu.

## **6. Tổng kết Chapter 1**

Chapter 1 tập trung vào 5 nhóm kiến thức nền tảng:

| Nhóm kiến thức                | Nội dung cần nắm                                                      |
| ----------------------------- | --------------------------------------------------------------------- |
| Networking Fundamentals       | Computer Network, LAN, WAN, Internet, Topology.                       |
| Network Devices               | Router, Switch, Access Point, Modem, End Device, Intermediate Device. |
| Network Types & Architectures | Client/Server, Peer-to-Peer.                                          |
| Network Models                | OSI, TCP/IP, Encapsulation, Decapsulation.                            |
| Network Protocols & Standards | Protocol, TCP, UDP, IP, Ethernet, IEEE.                               |

**Mục tiêu sau khi hoàn thành Chapter 1:** Có thể giải thích mạng máy tính là gì, nhận biết vai trò của các thiết bị mạng, phân biệt các mô hình mạng và hiểu cách dữ liệu được truyền từ thiết bị nguồn đến thiết bị đích thông qua các tầng mạng.

---

## 7. Lab nền tảng

**Mục tiêu:** Nhận diện thiết bị và mô tả đường đi dữ liệu trong mạng gia đình.

1. Vẽ sơ đồ gồm modem/ONT, router, switch hoặc AP, laptop và điện thoại.
2. Phân loại từng thiết bị thành End Device hoặc Intermediate Device.
3. Ghi rõ kết nối nào dùng cáp Ethernet, kết nối nào dùng Wi-Fi.
4. Trên Windows chạy `ipconfig /all` để quan sát IPv4, subnet mask, default gateway và DNS.
5. Chạy `ping <default-gateway>` để kiểm tra kết nối đến gateway.

**Kết quả cần nộp:** Sơ đồ mạng có nhãn thiết bị và mô tả ngắn luồng dữ liệu khi laptop truy cập Internet.

## 8. Checklist ôn tập Chapter 1

- [ ] Mạng máy tính là gì và được xây dựng nhằm mục đích gì?
- [ ] End Device khác Intermediate Device như thế nào?
- [ ] LAN, WAN, Internet, Intranet và Extranet khác nhau ra sao?
- [ ] Physical Topology khác Logical Topology như thế nào?
- [ ] Switch, Router, AP và Modem đảm nhiệm chức năng gì?
- [ ] Client/Server khác Peer-to-Peer như thế nào?
- [ ] OSI có bao nhiêu tầng và mỗi tầng đảm nhiệm việc gì?
- [ ] TCP/IP gồm những tầng nào?
- [ ] Encapsulation và Decapsulation diễn ra như thế nào?
- [ ] TCP khác UDP ở điểm nào?
- [ ] IP, Ethernet và IEEE 802.3 có vai trò gì?

---

## Sơ đồ trực quan: Tổng quan mạng máy tính

![Sơ đồ minh họa vai trò End Device, Switch/Access Point, Router và Internet/WAN.](images/chapter1-network-overview.svg)
