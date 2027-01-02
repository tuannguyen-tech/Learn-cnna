# Chapter 4: Network Layer and IPv4 Addressing

> **Mục tiêu:** Hiểu cách Layer 3 định danh host, xác định mạng đích và hỗ trợ Router chuyển tiếp Packet giữa các mạng.

## 1. Network Layer là gì?

Network Layer (Layer 3) chịu trách nhiệm chuyển Packet từ mạng nguồn đến mạng đích. Những chức năng quan trọng:

- Logical Addressing: sử dụng địa chỉ IP để định danh interface.
- Routing: xác định đường đi giữa các mạng.
- Packet Forwarding: chuyển Packet ra interface phù hợp.
- Fragmentation: xử lý kích thước gói IPv4 theo giới hạn đường truyền; IPv6 xử lý khác và Router IPv6 không phân mảnh Packet đang chuyển tiếp.

PDU tại Layer 3 là **Packet**.

## 2. IPv4 Address

IPv4 là địa chỉ logic dài 32 bit, thường được viết thành bốn octet thập phân, ngăn cách bằng dấu chấm.

Ví dụ: `192.168.10.25`

Mỗi octet có 8 bit và có giá trị từ 0 đến 255.

### 2.1. Binary và Decimal

Mỗi octet có trọng số:

| Bit | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|

Ví dụ: `192` = 128 + 64 = `11000000`.

IPv4 `192.168.10.25` ở dạng nhị phân:

`11000000.10101000.00001010.00011001`

## 3. Network Portion và Host Portion

Một IPv4 address gồm phần Network và phần Host. Subnet Mask hoặc Prefix Length cho biết ranh giới giữa hai phần.

Ví dụ:

- IP: `192.168.10.25`
- Mask: `255.255.255.0`
- Prefix: `/24`
- Network Address: `192.168.10.0`
- Host portion: 8 bit cuối.

Hai thiết bị muốn giao tiếp trực tiếp ở Layer 2 thông thường phải nằm trong cùng subnet/VLAN. Nếu đích nằm ngoài subnet, host gửi Packet đến Default Gateway.

## 4. Subnet Mask và Prefix Length

Subnet Mask có 32 bit: các bit 1 biểu thị Network Portion, các bit 0 biểu thị Host Portion.

| Prefix | Subnet Mask | Số bit host |
|---:|---|---:|
| /8 | 255.0.0.0 | 24 |
| /16 | 255.255.0.0 | 16 |
| /24 | 255.255.255.0 | 8 |
| /25 | 255.255.255.128 | 7 |
| /26 | 255.255.255.192 | 6 |
| /27 | 255.255.255.224 | 5 |
| /28 | 255.255.255.240 | 4 |
| /30 | 255.255.255.252 | 2 |

Với subnet IPv4 thông thường, số host usable thường là (2^h - 2), trong đó h là số bit host. Công thức này có ngoại lệ trong một số trường hợp đặc biệt như /31 point-to-point và /32 host route.

## 5. Network, Host và Broadcast Address

Ví dụ subnet `192.168.10.0/24`:

| Thành phần | Địa chỉ |
|---|---|
| Network Address | 192.168.10.0 |
| First Usable Host | 192.168.10.1 |
| Last Usable Host | 192.168.10.254 |
| Broadcast Address | 192.168.10.255 |

- Network Address định danh subnet, không gán cho host thông thường.
- Usable Host Address gán cho interface thiết bị.
- Broadcast Address gửi đến tất cả host trong subnet IPv4.

## 6. Public và Private IPv4 Address

Ba dải IPv4 private theo RFC 1918:

| Dải private | Prefix |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Private IP thường được sử dụng trong mạng nội bộ và không được định tuyến trực tiếp trên Internet công cộng. Public IP được định tuyến trên Internet theo chính sách của các nhà cung cấp.

**Lưu ý:** Không phải mọi địa chỉ không thuộc ba dải private đều chắc chắn là Public IP có thể sử dụng; còn có các dải reserved, loopback, link-local và special-purpose.

## 7. Các địa chỉ IPv4 đặc biệt

| Dải/địa chỉ | Ý nghĩa |
|---|---|
| 127.0.0.0/8 | Loopback |
| 169.254.0.0/16 | IPv4 Link-Local (APIPA trên Windows) |
| 0.0.0.0 | Địa chỉ unspecified; cũng xuất hiện trong default route |
| 255.255.255.255 | Limited Broadcast |
| 224.0.0.0/4 | IPv4 Multicast |

## 8. Subnetting cơ bản

Subnetting là chia một mạng IP lớn thành nhiều subnet nhỏ hơn bằng cách mượn bit từ Host Portion sang Network Portion.

### 8.1. Ví dụ chia /24 thành /26

Mạng gốc: `192.168.10.0/24`

Chuyển thành /26 nghĩa là mượn 2 bit host. Số subnet tạo ra: (2^2 = 4). Mỗi subnet có 6 bit host, tổng 64 địa chỉ, thường có 62 host usable.

| Subnet | Network | Usable Host Range | Broadcast |
|---:|---|---|---|
| 1 | 192.168.10.0/26 | .1 – .62 | .63 |
| 2 | 192.168.10.64/26 | .65 – .126 | .127 |
| 3 | 192.168.10.128/26 | .129 – .190 | .191 |
| 4 | 192.168.10.192/26 | .193 – .254 | .255 |

**Block size** ở octet thay đổi = 256 − 192 = 64. Vì vậy các Network Address tăng theo bước 64.

### 8.2. Quy trình giải bài subnetting

1. Xác định prefix hoặc subnet mask đã cho.
2. Xác định octet có mask khác 255 hoặc 0.
3. Tính block size: 256 trừ giá trị mask tại octet đó.
4. Liệt kê các Network Address theo block size.
5. Xác định Broadcast Address là địa chỉ ngay trước Network Address kế tiếp.
6. First Host = Network + 1; Last Host = Broadcast − 1.

## 9. Default Gateway và cùng/khác subnet

Host dùng subnet mask để xác định đích có nằm cùng subnet hay không:

- **Cùng subnet:** host ARP tìm MAC của host đích rồi gửi Frame trực tiếp.
- **Khác subnet:** host ARP tìm MAC của Default Gateway rồi gửi Frame đến Router.
- Router tiếp tục tra Routing Table để chuyển Packet đến mạng đích.

Default Gateway phải là địa chỉ interface Router hoặc thiết bị Layer 3 có thể tiếp cận trong subnet của host.

## 10. Kiểm tra cấu hình IPv4

Trên Windows:

```cmd
ipconfig
ipconfig /all
ping 192.168.10.1
tracert 8.8.8.8
```

Trên Cisco IOS:

```text
show ip interface brief
show running-config
show ip route
```

Khi troubleshooting, kiểm tra lần lượt IP address, subnet mask, VLAN/physical link, Default Gateway và routing.

## 11. Lab: Thiết kế subnet cho văn phòng nhỏ

**Yêu cầu:** Chia mạng `192.168.50.0/24` thành bốn subnet bằng nhau để dùng cho bốn phòng ban.

- Chọn prefix phù hợp.
- Tính Network Address, usable range và Broadcast Address cho từng subnet.
- Gán một IP gateway trong mỗi subnet.
- Vẽ sơ đồ có Router/Layer 3 Switch và bốn LAN.
- Ghi bảng địa chỉ và giải thích vì sao các phòng ban thuộc subnet khác nhau.

**Kết quả cần nộp:** Bảng subnet, sơ đồ topology và cấu hình địa chỉ cho các interface/host trong Packet Tracer.

## 12. Checklist ôn tập Chapter 4

- [ ] Network Layer đảm nhiệm những chức năng gì?
- [ ] IPv4 address có bao nhiêu bit và được biểu diễn thế nào?
- [ ] Network Portion và Host Portion được xác định bằng gì?
- [ ] Subnet Mask khác Prefix Length như thế nào?
- [ ] Làm thế nào đổi một octet từ decimal sang binary?
- [ ] Network Address, Host Address và Broadcast Address khác nhau ra sao?
- [ ] Ba dải IPv4 private theo RFC 1918 là gì?
- [ ] Loopback và Link-Local IPv4 được dùng trong trường hợp nào?
- [ ] Subnetting là gì và vì sao cần chia subnet?
- [ ] Làm thế nào tính block size và số host usable?
- [ ] Khi đích cùng subnet, host ARP tìm MAC của ai?
- [ ] Khi đích khác subnet, host ARP tìm MAC của ai?
- [ ] Những lệnh nào giúp kiểm tra IPv4 trên Windows và Cisco IOS?

---

## 13. Tổng kết Chapter 4

Sau chương này, người học cần hiểu IPv4 addressing, subnet mask, network/host/broadcast address, private address và subnetting cơ bản. Đây là nền tảng để cấu hình interface, thiết kế mạng LAN và hiểu hoạt động định tuyến ở các chương tiếp theo.

---

## Sơ đồ trực quan: Chia subnet IPv4

![Ví dụ trực quan chia mạng /24 thành bốn subnet /26, bao gồm host range và broadcast.](images/chapter4-ipv4-subnetting.svg)
