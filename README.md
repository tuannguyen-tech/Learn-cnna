# Ghi chú học CCNA

Kho lưu trữ cá nhân các ghi chú và kiến thức rút ra trong quá trình học CCNA. Nội dung được viết bằng tiếng Việt, giữ lại thuật ngữ mạng tiếng Anh để tiện tra cứu và ôn tập.

## Nội dung

| Chương | Chủ đề | Nội dung chính |
|---|---|---|
| [Chapter 1](Chapter1.md) | Introduction to Networks | Networking fundamentals, thiết bị mạng, LAN/WAN, OSI/TCP-IP, protocol và standards; lab nhận diện mạng. |
| [Chapter 2](Chapter2.md) | Fundamentals of Ethernet LANs | Ethernet LAN, SOHO/Enterprise, UTP, cáp quang, Ethernet Frame, MAC, Switch/Hub và CSMA/CD; lab Ethernet LAN. |
| [Chapter 3](Chapter3.md) | Wide-Area Networks and IP Routing | WAN, IP routing, Routing Table, Default Gateway, DNS, ARP, ICMP và troubleshooting; lab Router kết nối hai LAN. |
| [Chapter 4](Chapter4.md) | Network Layer and IPv4 Addressing | IPv4, subnet mask, network/host/broadcast address, private IP và subnetting cơ bản; lab chia subnet. |
| [Chapter 5](Chapter5.md) | Analyzing Ethernet LAN Switching | MAC Address Table, learning, forwarding, flooding, filtering, collision/broadcast domain, switching methods và STP; lab MAC learning. |
| [Chapter 6](Chapter6.md) | Configuring Basic Switch Management | Switch access security, local accounts, SSH, SVI, management IPv4, DHCP, Default Gateway và CLI verification. |

## Cấu trúc repository

```text
.
├── README.md
├── Chapter1.md
├── Chapter2.md
├── Chapter3.md
├── Chapter4.md
├── Chapter5.md
├── Chapter6.md
└── images/
    ├── chapter6-switch-management.svg
    ├── chapter6-ssh-authentication.svg
    └── chapter6-svi-default-gateway.svg
```

## Cách học với ghi chú

1. Đọc từng mục và tự giải thích lại bằng lời của mình.
2. Vẽ lại sơ đồ hoặc bảng quan trọng mà không nhìn tài liệu.
3. Làm lab trong Cisco Packet Tracer hoặc thiết bị thật phù hợp.
4. Trả lời checklist cuối chương bằng câu hoàn chỉnh.
5. Lưu cấu hình, sơ đồ topology và ảnh kết quả lab làm bằng chứng thực hành.

## Quy ước nội dung

- Giải thích bằng tiếng Việt, giữ thuật ngữ tiếng Anh quan trọng.
- Có bảng so sánh cho các khái niệm dễ nhầm.
- Có lệnh Cisco IOS/Windows khi phù hợp.
- Có lab và checklist ôn tập ở cuối chương.
- Ví dụ địa chỉ IP và cấu hình là dữ liệu minh họa; tên interface và cú pháp có thể khác theo model/phiên bản IOS.

> Đây là ghi chú học tập cá nhân, không thay thế tài liệu chính thức của Cisco hoặc việc thực hành trong môi trường lab.
