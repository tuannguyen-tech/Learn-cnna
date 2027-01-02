# Chapter 6: Configuring Basic Switch Management

> **CCNA 1 – Introduction to Networks**
>
> Chương này tập trung vào cấu hình quản trị cơ bản cho Cisco Switch: bảo vệ quyền truy cập CLI, tạo tài khoản local, bật SSH, cấu hình địa chỉ IPv4 quản lý trên SVI, thiết lập Default Gateway và kiểm tra cấu hình.

---

## 1. Switch Management Overview

![Sơ đồ tổng quan quản trị Switch](images/chapter6-switch-management.svg)

### 1.1. Quản trị Switch là gì?

Switch Management là quá trình cấu hình, giám sát và bảo trì Switch để quản trị viên có thể truy cập thiết bị, kiểm tra trạng thái và thay đổi cấu hình.

Có hai khái niệm cần phân biệt:

- **Data Plane:** Chức năng chuyển tiếp Ethernet Frame giữa các cổng Switch.
- **Management Plane:** Chức năng cho phép quản trị viên truy cập và quản lý thiết bị, ví dụ qua Console hoặc SSH.

Địa chỉ IP quản lý không phải điều kiện bắt buộc để Switch Layer 2 chuyển tiếp Frame trong LAN. Tuy nhiên, cần có IP quản lý nếu muốn truy cập Switch từ xa thông qua mạng IP.

### 1.2. Các phương thức truy cập Switch

| Phương thức | Đặc điểm | Mục đích |
|---|---|---|
| Console | Kết nối trực tiếp bằng cáp Console | Cấu hình ban đầu hoặc khôi phục truy cập |
| Telnet | Truy cập CLI từ xa, dữ liệu không được mã hóa | Không nên dùng trong mạng thực tế |
| SSH | Truy cập CLI từ xa, dữ liệu được mã hóa | Phương thức quản trị từ xa nên dùng |
| AUX | Cổng truy cập quản trị trên một số thiết bị | Truy cập ngoài băng (out-of-band), tùy model |

**Lưu ý:** Console là kết nối quản trị trực tiếp, không cần địa chỉ IP trên Switch. SSH và Telnet cần kết nối IP hoạt động.

---

## 2. Securing Switch Access

### 2.1. Các chế độ truy cập CLI

Cisco IOS có nhiều chế độ CLI:

| Chế độ | Prompt thường gặp | Chức năng |
|---|---|---|
| User EXEC | `Switch>` | Các lệnh kiểm tra cơ bản |
| Privileged EXEC | `Switch#` | Kiểm tra đầy đủ và truy cập cấu hình |
| Global Configuration | `Switch(config)#` | Cấu hình toàn cục |
| Line Configuration | `Switch(config-line)#` | Cấu hình Console/VTY line |

Chuyển sang Privileged EXEC:

```bash
Switch> enable
Switch#
```

Vào Global Configuration:

```bash
Switch# configure terminal
Switch(config)#
```

### 2.2. Đặt mật khẩu Privileged EXEC

Dùng `enable secret` để đặt mật khẩu bảo vệ chế độ Privileged EXEC:

```bash
Switch(config)# enable secret <PASSWORD>
```

- `enable secret` lưu mật khẩu dưới dạng hash trong cấu hình.
- Nên ưu tiên `enable secret` thay vì lệnh cũ `enable password`.
- Mật khẩu này được yêu cầu khi người dùng chuyển từ User EXEC sang Privileged EXEC.

### 2.3. Bảo vệ Console Line

Console line cho phép truy cập trực tiếp vào CLI thông qua cổng Console.

```bash
Switch(config)# line console 0
Switch(config-line)# password <PASSWORD>
Switch(config-line)# login
Switch(config-line)# exec-timeout 5 0
Switch(config-line)# logging synchronous
Switch(config-line)# exit
```

Ý nghĩa:

| Lệnh | Chức năng |
|---|---|
| `line console 0` | Vào cấu hình Console line |
| `password` | Đặt mật khẩu cho line |
| `login` | Yêu cầu nhập mật khẩu khi truy cập line |
| `exec-timeout 5 0` | Ngắt phiên CLI sau 5 phút không hoạt động |
| `logging synchronous` | Hạn chế thông báo hệ thống làm gián đoạn dòng lệnh đang nhập |

### 2.4. Bảo vệ VTY Lines

VTY (Virtual Terminal) là các line logic được dùng cho truy cập CLI từ xa, chẳng hạn Telnet hoặc SSH.

Ví dụ cấu hình mật khẩu VTY kiểu line:

```bash
Switch(config)# line vty 0 15
Switch(config-line)# password <PASSWORD>
Switch(config-line)# login
Switch(config-line)# transport input ssh
Switch(config-line)# exit
```

- `line vty 0 15`: chọn các VTY line từ 0 đến 15 trên thiết bị có dải line này.
- `transport input ssh`: chỉ cho phép SSH đi vào các VTY line được chọn.
- Cấu hình số lượng VTY line có thể khác nhau tùy model và phiên bản IOS.

Trong thực tế, nên sử dụng tài khoản local kết hợp SSH thay vì chỉ dựa vào mật khẩu chung của VTY line.

### 2.5. Mã hóa mật khẩu dạng plaintext trong cấu hình

```bash
Switch(config)# service password-encryption
```

Lệnh này mã hóa một số mật khẩu dạng plaintext trong file cấu hình, ví dụ mật khẩu Console và VTY.

**Phân biệt:**

- `enable secret` sử dụng cơ chế hash an toàn hơn.
- `service password-encryption` chủ yếu che/mã hóa các mật khẩu line trong cấu hình; cơ chế mặc định kiểu này không mạnh và không thay thế giải pháp bảo mật mật khẩu tốt.

### 2.6. Cấu hình thông báo đăng nhập (Banner)

```bash
Switch(config)# banner motd #Authorized access only!#
```

- MOTD là viết tắt của Message of the Day.
- Banner hiển thị thông báo khi người dùng truy cập thiết bị.
- Ký tự `#` là ký tự phân cách nội dung; có thể dùng ký tự khác miễn là ký tự đó không xuất hiện trong thông báo.

---

## 3. Local User Accounts

### 3.1. Tạo tài khoản local

Tạo tài khoản người dùng ngay trên Switch:

```bash
Switch(config)# username admin secret <PASSWORD>
```

- `username admin`: tạo tài khoản có username là `admin`.
- `secret`: đặt mật khẩu theo dạng hash.
- Local user database lưu thông tin tài khoản trên chính thiết bị.

Có thể gán privilege level cho tài khoản:

```bash
Switch(config)# username admin privilege 15 secret <PASSWORD>
```

Privilege level 15 tương ứng quyền đặc quyền cao nhất trong mô hình privilege level của IOS. Việc gán quyền cần tuân theo chính sách quản trị của hệ thống.

### 3.2. Sử dụng tài khoản local cho Console hoặc VTY

Cấu hình line sử dụng cơ sở dữ liệu username local:

```bash
Switch(config)# line console 0
Switch(config-line)# login local
Switch(config-line)# exit

Switch(config)# line vty 0 15
Switch(config-line)# login local
Switch(config-line)# transport input ssh
Switch(config-line)# exit
```

So sánh:

| Lệnh | Cách xác thực |
|---|---|
| `login` | Dùng mật khẩu được cấu hình trực tiếp trên line |
| `login local` | Dùng username/password trong local user database |

### 3.3. AAA và xác thực local

AAA là viết tắt của:

- **Authentication:** Xác minh người dùng là ai.
- **Authorization:** Xác định người dùng được phép làm gì.
- **Accounting:** Ghi nhận hoạt động của người dùng.

Có thể bật AAA và cấu hình xác thực login bằng local database:

```bash
Switch(config)# aaa new-model
Switch(config)# aaa authentication login default local
```

Lệnh trên tạo phương thức xác thực login mặc định sử dụng local database. Cú pháp và khả năng hỗ trợ có thể khác nhau tùy nền tảng IOS. Khi triển khai AAA trên thiết bị đang hoạt động, cần kiểm tra phương thức dự phòng và tránh tự khóa quyền truy cập quản trị.

---

## 4. Configuring SSH

![Luồng truy cập quản trị Switch qua SSH](images/chapter6-ssh-authentication.svg)

### 4.1. SSH là gì?

SSH (Secure Shell) là giao thức cho phép quản trị viên truy cập CLI từ xa thông qua kết nối được mã hóa.

SSH bảo vệ thông tin đăng nhập và dữ liệu quản trị trong quá trình truyền. Khác với Telnet, Telnet truyền dữ liệu dưới dạng plaintext.

| Tiêu chí | Telnet | SSH |
|---|---|---|
| Mã hóa dữ liệu | Không | Có |
| Bảo vệ mật khẩu khi truyền | Không | Có |
| Truy cập CLI từ xa | Có | Có |
| Khuyến nghị | Không nên dùng | Nên dùng |

### 4.2. Điều kiện để cấu hình SSH

Thông thường cần:

1. Đặt hostname cho Switch.
2. Cấu hình IP quản lý và bảo đảm có kết nối IP.
3. Cấu hình domain name.
4. Tạo local user.
5. Tạo RSA key pair.
6. Bật SSH version 2.
7. Cấu hình VTY sử dụng local login và chỉ nhận SSH.

### 4.3. Cấu hình SSH cơ bản

Ví dụ:

```bash
Switch(config)# hostname SW1
SW1(config)# ip domain-name lab.local
SW1(config)# username admin secret <PASSWORD>
SW1(config)# crypto key generate rsa
SW1(config)# ip ssh version 2
SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# transport input ssh
SW1(config-line)# exit
```

Khi chạy `crypto key generate rsa`, IOS có thể yêu cầu nhập modulus size. Chọn kích thước khóa theo khả năng hỗ trợ của thiết bị và chính sách bảo mật; trong lab CCNA, làm theo yêu cầu của phiên bản IOS đang sử dụng.

**Vai trò của từng lệnh:**

| Lệnh | Chức năng |
|---|---|
| `hostname SW1` | Đặt hostname |
| `ip domain-name lab.local` | Đặt domain name |
| `username admin secret ...` | Tạo tài khoản local |
| `crypto key generate rsa` | Tạo RSA key pair cho SSH |
| `ip ssh version 2` | Chỉ định SSH version 2 |
| `login local` | Xác thực bằng tài khoản local |
| `transport input ssh` | Chỉ cho phép SSH trên VTY |

### 4.4. Kiểm tra SSH

```bash
show ip ssh
show running-config
```

Từ máy tính quản trị, có thể kết nối bằng:

```bash
ssh -l admin 192.168.1.8
```

Trong ví dụ này, `192.168.1.8` là địa chỉ IP quản lý của Switch. Máy tính quản trị phải có đường kết nối IP đến địa chỉ đó.

---

## 5. Switch Virtual Interface (SVI)

![Sơ đồ SVI và Default Gateway](images/chapter6-svi-default-gateway.svg)

### 5.1. SVI là gì?

SVI (Switch Virtual Interface) là giao diện Layer 3 logic đại diện cho một VLAN trên Switch.

Với Switch Layer 2, SVI thường được cấu hình để cung cấp địa chỉ IP phục vụ quản trị thiết bị.

Ví dụ:

- VLAN 1 có thể được dùng làm Management VLAN trong lab đơn giản.
- Switch có SVI `interface vlan 1`.
- SVI được gán địa chỉ IP để quản trị viên truy cập Switch qua SSH.

**Lưu ý:** SVI không phải cổng Ethernet vật lý. Nó là giao diện logic gắn với VLAN.

### 5.2. Cấu hình IP tĩnh cho SVI

Ví dụ cấu hình IP quản lý:

- IP Address: `192.168.1.8`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.1.1`

Cấu hình:

```bash
Switch(config)# interface vlan 1
Switch(config-if)# ip address 192.168.1.8 255.255.255.0
Switch(config-if)# no shutdown
Switch(config-if)# exit
```

Giải thích:

| Lệnh | Chức năng |
|---|---|
| `interface vlan 1` | Vào cấu hình SVI của VLAN 1 |
| `ip address ...` | Gán địa chỉ IPv4 và subnet mask |
| `no shutdown` | Bật SVI về mặt quản trị |

### 5.3. Điều kiện để SVI ở trạng thái up/up

Chỉ nhập `no shutdown` không có nghĩa SVI chắc chắn hoạt động. Trên nhiều Catalyst Layer 2 Switch, SVI thường cần:

- VLAN tương ứng tồn tại và đang active.
- VLAN có ít nhất một cổng Layer 2 đang up và thuộc VLAN đó (access port hoặc trunk cho phép VLAN).
- SVI không bị shutdown.

Do đó, nếu SVI vẫn down, cần kiểm tra cả VLAN và các cổng thành viên, không chỉ kiểm tra địa chỉ IP.

### 5.4. Kiểm tra SVI

```bash
show ip interface brief
show interfaces vlan 1
show vlan brief
```

Cần quan sát:

- Interface: `Vlan1`.
- IP-Address: địa chỉ đã cấu hình.
- Status: trạng thái interface ở mức quản trị.
- Protocol: trạng thái line protocol.

Mục tiêu thường là SVI có trạng thái `up/up`.

---

## 6. Default Gateway và DHCP

### 6.1. Default Gateway của Switch Layer 2

Default Gateway là địa chỉ IP của Router hoặc thiết bị Layer 3 mà Switch gửi lưu lượng IP quản trị đến khi đích nằm ngoài subnet quản lý.

Ví dụ:

- Switch Management IP: `192.168.1.8/24`.
- Default Gateway: `192.168.1.1`.
- Máy quản trị ở mạng khác muốn SSH đến Switch.
- Switch cần gửi gói phản hồi về mạng khác thông qua Default Gateway.

Cấu hình:

```bash
Switch(config)# ip default-gateway 192.168.1.1
```

**Phân biệt quan trọng:**

- `ip default-gateway`: thường dùng trên Layer 2 Switch khi IP routing không được bật.
- `ip route 0.0.0.0 0.0.0.0 ...`: cấu hình default route trên thiết bị thực hiện IP routing.
- Default Gateway không quyết định việc Switch Layer 2 chuyển tiếp Ethernet Frame giữa các thiết bị cùng VLAN.

### 6.2. Cấu hình IP quản lý bằng DHCP

Thay vì gán IP tĩnh, có thể yêu cầu DHCP Server cấp địa chỉ cho SVI:

```bash
Switch(config)# interface vlan 1
Switch(config-if)# ip address dhcp
Switch(config-if)# no shutdown
```

DHCP có thể cấp các thông tin như:

- IP Address.
- Subnet Mask.
- Default Gateway (tùy cách thiết bị và IOS nhận/xử lý thông tin).

Khi dùng DHCP, cần bảo đảm VLAN quản lý có đường kết nối đến DHCP Server và DHCP Server có scope phù hợp.

### 6.3. IP tĩnh và DHCP

| Tiêu chí | Static IP | DHCP |
|---|---|---|
| Cách cấp IP | Quản trị viên nhập thủ công | DHCP Server cấp tự động |
| Tính ổn định địa chỉ | Dễ giữ cố định nếu quản trị đúng | Có thể thay đổi theo lease |
| Quản lý nhiều thiết bị | Tốn công hơn | Thuận tiện hơn |
| Phù hợp | Thiết bị hạ tầng cần địa chỉ quản lý cố định | Lab hoặc môi trường cấp phát tập trung |

---

## 7. Verification and Troubleshooting

### 7.1. Các lệnh kiểm tra quan trọng

| Lệnh | Mục đích |
|---|---|
| `show running-config` | Xem cấu hình hiện tại trong RAM |
| `show startup-config` | Xem cấu hình lưu trong NVRAM |
| `show ip interface brief` | Kiểm tra IP và trạng thái interface |
| `show interfaces vlan 1` | Kiểm tra chi tiết SVI VLAN 1 |
| `show vlan brief` | Kiểm tra VLAN và các port thành viên |
| `show ip default-gateway` | Kiểm tra Default Gateway trên nền tảng hỗ trợ lệnh |
| `show ip ssh` | Kiểm tra trạng thái và phiên bản SSH |
| `show users` | Xem các phiên người dùng đang kết nối |
| `show line` | Kiểm tra line và trạng thái line |
| `show dhcp lease` | Kiểm tra DHCP lease trên nền tảng hỗ trợ lệnh |

### 7.2. Lưu cấu hình

Cấu hình đang chạy trong RAM sẽ mất khi thiết bị khởi động lại nếu chưa được lưu.

Lưu running-config vào startup-config:

```bash
Switch# copy running-config startup-config
```

Có thể dùng lệnh viết tắt trên nhiều thiết bị IOS:

```bash
Switch# write memory
```

### 7.3. Quy trình troubleshooting khi không SSH được vào Switch

Kiểm tra theo thứ tự:

1. **Kiểm tra kết nối vật lý:** cáp, port, link status.
2. **Kiểm tra VLAN quản lý:** VLAN có tồn tại và active không?
3. **Kiểm tra SVI:** IP, subnet mask, trạng thái up/up.
4. **Kiểm tra máy quản trị:** IP, subnet mask và khả năng ping đến Switch.
5. **Kiểm tra Default Gateway:** cần thiết khi máy quản trị ở subnet khác.
6. **Kiểm tra SSH:** RSA key, SSH version, VTY transport và local login.
7. **Kiểm tra tài khoản:** username/password có đúng không?
8. **Kiểm tra cấu hình:** dùng `show running-config` để tìm cấu hình thiếu hoặc sai.

Một số lỗi thường gặp:

| Hiện tượng | Nguyên nhân có thể |
|---|---|
| SVI down/down | VLAN chưa active hoặc chưa có port up thuộc VLAN |
| Ping cùng subnet thất bại | Sai IP/mask, VLAN, cáp hoặc port |
| Ping khác subnet thất bại | Thiếu/sai Default Gateway hoặc routing ở mạng trung gian |
| SSH bị từ chối | Chưa tạo RSA key, VTY chưa cho phép SSH hoặc SSH chưa được cấu hình đúng |
| SSH hỏi mật khẩu nhưng không đăng nhập được | Sai username/password hoặc cấu hình xác thực local |
| Cấu hình mất sau reboot | Chưa copy running-config sang startup-config |

---

## 8. Useful CLI Features

### 8.1. Command History

Cisco IOS lưu lịch sử các lệnh đã nhập trong phiên CLI.

Các phím thường dùng:

| Phím | Chức năng |
|---|---|
| Mũi tên lên | Gọi lại lệnh trước đó |
| Mũi tên xuống | Chuyển đến lệnh tiếp theo trong history |
| Ctrl + P | Lệnh trước |
| Ctrl + N | Lệnh tiếp theo |
| Ctrl + A | Di chuyển con trỏ về đầu dòng |
| Ctrl + E | Di chuyển con trỏ về cuối dòng |

Kiểm tra history:

```bash
show history
```

Cấu hình số lượng lệnh lưu trong history buffer của line:

```bash
Switch(config-line)# history size 20
```

### 8.2. Logging Synchronous

Khi IOS hiển thị thông báo hệ thống trong lúc quản trị viên đang nhập lệnh, dòng lệnh có thể bị ngắt quãng.

Dùng:

```bash
Switch(config-line)# logging synchronous
```

Lệnh này giúp hiển thị lại prompt và dòng lệnh đang nhập sau thông báo hệ thống.

### 8.3. Exec Timeout

Cấu hình tự động ngắt phiên CLI nếu không có hoạt động trong một khoảng thời gian:

```bash
Switch(config-line)# exec-timeout 5 0
```

Cú pháp:

```bash
exec-timeout <minutes> <seconds>
```

Ví dụ `exec-timeout 5 0` nghĩa là ngắt phiên sau 5 phút không hoạt động.

Có thể tắt timeout bằng `exec-timeout 0 0`, nhưng không nên làm vậy trên thiết bị thật vì có thể để phiên quản trị mở vô thời hạn.

### 8.4. DNS Lookup và Lệnh bị nhập sai

Khi nhập một từ không phải lệnh, IOS có thể thử phân giải từ đó thành hostname bằng DNS. Điều này có thể khiến CLI chờ lâu.

Tắt DNS lookup:

```bash
Switch(config)# no ip domain-lookup
```

Lệnh này đặc biệt hữu ích trong lab khi vô tình gõ sai lệnh.

---

## 9. Example: Complete Basic Management Configuration

### 9.1. Yêu cầu lab

Cấu hình Switch với các thông tin:

| Thành phần | Giá trị |
|---|---|
| Hostname | SW1 |
| Management VLAN | VLAN 1 |
| Management IP | 192.168.1.8 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| Local Username | admin |
| Remote Management | SSH version 2 |

### 9.2. Cấu hình mẫu

```bash
enable
configure terminal

hostname SW1
no ip domain-lookup
enable secret <ENABLE_PASSWORD>
service password-encryption
banner motd #Authorized access only!#

username admin privilege 15 secret <ADMIN_PASSWORD>
ip domain-name lab.local
crypto key generate rsa
ip ssh version 2

line console 0
login local
logging synchronous
exec-timeout 5 0
exit

interface vlan 1
ip address 192.168.1.8 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.1.1

line vty 0 15
login local
transport input ssh
exec-timeout 5 0
exit

end
copy running-config startup-config
```

> Thay các giá trị trong dấu `<...>` bằng mật khẩu mạnh của riêng bạn. Khi tạo RSA key, nhập modulus size theo yêu cầu của IOS và khả năng hỗ trợ của thiết bị. Dải VTY có thể cần điều chỉnh theo model.

### 9.3. Kiểm tra sau cấu hình

```bash
show running-config
show ip interface brief
show interfaces vlan 1
show vlan brief
show ip ssh
show ip default-gateway
```

Từ máy quản trị:

```bash
ping 192.168.1.8
ssh -l admin 192.168.1.8
```

Nếu SSH thành công, đăng nhập bằng tài khoản `admin` và kiểm tra quyền truy cập CLI.

---

## 10. Tổng kết kiến thức Chapter 6

| STT | Chủ đề | Kiến thức cần nắm |
|---:|---|---|
| 1 | Switch Management | Phân biệt Data Plane và Management Plane |
| 2 | Access Methods | Console, Telnet, SSH và AUX |
| 3 | CLI Modes | User EXEC, Privileged EXEC và Configuration Mode |
| 4 | Enable Secret | Bảo vệ Privileged EXEC |
| 5 | Console/VTY Security | Password, login, login local và exec-timeout |
| 6 | Password Encryption | Vai trò và giới hạn của service password-encryption |
| 7 | Local User | Tạo tài khoản bằng username và secret |
| 8 | AAA | Authentication, Authorization và Accounting |
| 9 | SSH | Điều kiện, RSA key, SSH version 2 và VTY |
| 10 | SVI | Giao diện VLAN logic dùng để quản lý Switch |
| 11 | Management IP | Cấu hình IP tĩnh hoặc DHCP trên SVI |
| 12 | SVI Status | Điều kiện để SVI hoạt động up/up |
| 13 | Default Gateway | Vai trò của ip default-gateway trên Layer 2 Switch |
| 14 | Verification | Các lệnh show để kiểm tra cấu hình |
| 15 | Save Configuration | Lưu running-config vào startup-config |
| 16 | CLI Utilities | History, logging synchronous và DNS lookup |

## 11. Checklist thực hành

- [ ] Chuyển đổi được giữa User EXEC, Privileged EXEC và Global Configuration.
- [ ] Cấu hình được enable secret.
- [ ] Bảo vệ Console và VTY line.
- [ ] Phân biệt được login và login local.
- [ ] Tạo được local user.
- [ ] Giải thích được AAA.
- [ ] Cấu hình được SSH version 2.
- [ ] Giải thích được vai trò của hostname, domain name và RSA key.
- [ ] Cấu hình được Management IP trên SVI.
- [ ] Giải thích được vì sao SVI có thể down dù đã dùng no shutdown.
- [ ] Cấu hình được Default Gateway cho Layer 2 Switch.
- [ ] Cấu hình được IP quản lý qua DHCP.
- [ ] Sử dụng được các lệnh show để kiểm tra.
- [ ] Lưu được running-config vào startup-config.
- [ ] Thực hiện được một lab quản trị Switch qua SSH.

---
