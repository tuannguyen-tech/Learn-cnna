# Chapter 6: Configuring Basic Switch Management

> **CCNA 1 – Introduction to Networks**
>
> Chương này hướng dẫn cấu hình quản lý Switch bằng Cisco IOS CLI: bảo vệ quyền truy cập, tạo tài khoản cục bộ, bật SSH và cấu hình địa chỉ IP quản lý cho Switch Layer 2.

---

## Mục tiêu chương

Sau chương này, bạn có thể:

- Phân biệt cách bảo vệ User EXEC, Privileged EXEC, Console và VTY.
- Tạo tài khoản cục bộ và cấu hình xác thực SSH.
- Cấu hình địa chỉ IPv4 quản lý trên SVI, bằng IP tĩnh hoặc DHCP.
- Giải thích vai trò của Default Gateway trên Switch Layer 2.
- Kiểm tra cấu hình và trạng thái hoạt động bằng các lệnh `show`.

## 1. Vì sao cần cấu hình quản lý Switch?

Switch Layer 2 chuyển tiếp Ethernet Frame dựa trên địa chỉ MAC. Tuy nhiên, quản trị viên vẫn cần một cách truy cập CLI để cấu hình, kiểm tra và khắc phục sự cố thiết bị.

Truy cập quản lý có thể thực hiện trực tiếp qua Console hoặc từ xa qua mạng. Nếu không đặt biện pháp bảo vệ, người có quyền truy cập vật lý hoặc mạng có thể vào CLI và tìm cách thay đổi cấu hình.

Các phạm vi cần bảo vệ:

| Phạm vi | Mục đích |
|---|---|
| User EXEC (`Switch>`) | Hạn chế quyền truy cập CLI ban đầu |
| Privileged EXEC (`Switch#`) | Bảo vệ quyền xem và thay đổi cấu hình |
| Console line | Bảo vệ truy cập trực tiếp qua cổng Console |
| VTY lines | Bảo vệ phiên quản lý từ xa như SSH |

## 2. Bảo vệ bằng mật khẩu cho các line

`enable secret` bảo vệ việc chuyển từ User EXEC sang Privileged EXEC. Mật khẩu cấu hình trong Console hoặc VTY line bảo vệ việc truy cập qua line tương ứng; đây là các lớp bảo vệ khác nhau.

```text
Switch> enable
Switch# configure terminal

Switch(config)# enable secret MyEnablePass

Switch(config)# line console 0
Switch(config-line)# password MyConsolePass
Switch(config-line)# login
Switch(config-line)# exit

Switch(config)# line vty 0 15
Switch(config-line)# password MyRemotePass
Switch(config-line)# login
Switch(config-line)# end
```

- `enable secret`: đặt mật khẩu cho Privileged EXEC; ưu tiên dùng lệnh này thay vì `enable password`.
- `line console 0`: vào cấu hình Console line.
- `line vty 0 15`: vào cấu hình các VTY line. Số lượng line phụ thuộc model và IOS; nếu thiết bị không hỗ trợ khoảng này, kiểm tra các line khả dụng bằng trợ giúp CLI.
- `password` đặt mật khẩu cho line; `login` yêu cầu người dùng nhập mật khẩu đó.

Đây là cách cấu hình cơ bản để học CLI. Trong cấu hình thực tế, nên dùng tài khoản riêng và SSH thay vì chia sẻ mật khẩu line hoặc cho phép Telnet.

## 3. Tài khoản cục bộ

Mật khẩu line được dùng chung cho mọi người truy cập line đó. Có thể tạo tài khoản riêng trên Switch và dùng `login local` để xác thực bằng danh sách username/password cục bộ.

```text
Switch(config)# username admin secret AdminPass123
Switch(config)# username user1 secret UserPass123

Switch(config)# line console 0
Switch(config-line)# login local
Switch(config-line)# exit

Switch(config)# line vty 0 15
Switch(config-line)# login local
Switch(config-line)# end
```

| Lệnh | Cách xác thực |
|---|---|
| `login` | Dùng mật khẩu được đặt trực tiếp trên line bằng `password` |
| `login local` | Dùng username và password được tạo bằng lệnh `username` |

Khi dùng `login local`, người dùng cần nhập cả username và password. Lệnh `secret` lưu thông tin xác thực dưới dạng bảo vệ tốt hơn so với cấu hình mật khẩu dạng rõ; vẫn cần dùng mật khẩu mạnh và không dùng lại mật khẩu thật trong ví dụ hoặc lab chia sẻ.

## 4. Xác thực tập trung bằng AAA

Trong mạng có nhiều Router và Switch, tạo và cập nhật tài khoản riêng trên từng thiết bị sẽ khó quản lý. AAA Server cho phép quản trị tập trung tài khoản và chính sách truy cập.

**AAA** gồm ba chức năng:

- **Authentication** – xác thực người dùng là ai.
- **Authorization** – xác định người dùng được phép làm gì.
- **Accounting** – ghi nhận hoạt động của người dùng.

Quy trình khái quát:

1. Quản trị viên nhập thông tin đăng nhập.
2. Thiết bị mạng gửi yêu cầu xác thực đến AAA Server.
3. Server kiểm tra thông tin và chính sách.
4. Server trả kết quả cho phép hoặc từ chối; có thể kèm thông tin phân quyền.
5. Thiết bị cho phép truy cập theo kết quả nhận được.

**RADIUS** và **TACACS+** là hai giao thức AAA thường gặp. Cấu hình máy chủ và chính sách AAA phụ thuộc hạ tầng, nằm ngoài ví dụ cấu hình local cơ bản của chương này.

## 5. Quản lý từ xa an toàn bằng SSH

**Telnet** truyền dữ liệu phiên dưới dạng không mã hóa. **SSH (Secure Shell)** mã hóa phiên quản lý, vì vậy nên dùng SSH và chỉ cho phép SSH trên VTY khi không cần Telnet.

### 5.1. Điều kiện cấu hình SSH

Trên nhiều thiết bị Cisco IOS, cần có hostname, domain name và RSA key trước khi SSH Server hoạt động. Thiết bị cũng cần tài khoản để xác thực và cấu hình VTY phù hợp.

```text
Switch> enable
Switch# configure terminal

Switch(config)# hostname SW1
SW1(config)# ip domain-name lab.local
SW1(config)# username admin secret AdminPass123
SW1(config)# enable secret MyEnablePass

SW1(config)# crypto key generate rsa modulus 2048
SW1(config)# ip ssh version 2

SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# transport input ssh
SW1(config-line)# end
```

Thay các mật khẩu ví dụ bằng mật khẩu mạnh của riêng bạn. Cú pháp tạo RSA key và kích thước key được hỗ trợ có thể khác theo model/phiên bản IOS; nếu lệnh có cú pháp khác, dùng `crypto key generate rsa ?` để xem trợ giúp trên thiết bị.

| Lệnh | Vai trò |
|---|---|
| `hostname` | Đặt tên thiết bị |
| `ip domain-name` | Cấu hình domain name, thường cần để tạo RSA key |
| `username ... secret ...` | Tạo tài khoản local dùng cho SSH |
| `crypto key generate rsa` | Tạo cặp khóa RSA cho SSH |
| `ip ssh version 2` | Chọn SSH version 2 |
| `login local` | Xác thực VTY bằng tài khoản local |
| `transport input ssh` | Chỉ cho phép SSH trên VTY |

Kiểm tra SSH:

```text
SW1# show ip ssh
SW1# show ssh
```

`show ip ssh` hiển thị thông tin SSH Server; `show ssh` hiển thị các phiên SSH hiện tại. Từ máy quản trị, có thể kiểm tra kết nối bằng SSH client tới địa chỉ IP quản lý của Switch.

## 6. Địa chỉ IP quản lý và SVI

### 6.1. Switch Layer 2 cần IP để làm gì?

Địa chỉ IP quản lý dùng để các thiết bị khác truy cập Switch bằng SSH, SNMP hoặc các giao thức quản lý khác. Địa chỉ này **không** thay thế MAC Address Table và không quyết định cách Switch Layer 2 chuyển tiếp Ethernet Frame.

### 6.2. SVI (Switched Virtual Interface)

Trên Switch Layer 2, IP quản lý thường được cấu hình trên SVI — giao diện logic gắn với một VLAN — thay vì trên cổng Ethernet vật lý.

```text
Switch(config)# interface vlan 1
Switch(config-if)# ip address 192.168.1.8 255.255.255.0
Switch(config-if)# no shutdown
```

`interface vlan 1` chọn SVI của VLAN 1; `ip address` gán địa chỉ IPv4 và subnet mask; `no shutdown` bật SVI về mặt cấu hình.

VLAN 1 là VLAN mặc định trên nhiều Catalyst Switch, nhưng không bắt buộc dùng VLAN 1 làm VLAN quản lý. Trong mạng thực tế, thường thiết kế VLAN quản lý riêng và áp dụng chính sách bảo mật phù hợp.

SVI đã bật vẫn có thể ở trạng thái `down`. Trên nhiều Catalyst, SVI cần VLAN tồn tại và hoạt động, đồng thời có ít nhất một cổng Layer 2 thuộc VLAN đó ở trạng thái hoạt động và chuyển tiếp (điều kiện cụ thể tùy nền tảng).

## 7. Cấu hình IPv4 tĩnh và Default Gateway

Ví dụ mạng quản lý:

| Thiết bị | Địa chỉ |
|---|---|
| PC quản trị | `192.168.1.10/24` |
| SVI của SW1 | `192.168.1.8/24` |
| Router/Default Gateway | `192.168.1.1` |

Cấu hình địa chỉ quản lý và gateway trên Switch Layer 2:

```text
Switch> enable
Switch# configure terminal

Switch(config)# hostname SW1
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.8 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1
SW1(config)# end
```

PC và Switch cùng subnet có thể liên lạc trực tiếp. Khi Switch cần gửi lưu lượng quản lý đến một mạng khác, Switch Layer 2 dùng Default Gateway để chuyển lưu lượng đó đến router.

`ip default-gateway` dành cho Switch Layer 2 khi IP routing không được bật. Nếu thiết bị bật IP routing, cấu hình định tuyến phù hợp (chẳng hạn default route) thay vì dựa vào `ip default-gateway`.

## 8. Nhận địa chỉ quản lý bằng DHCP

Switch có thể lấy địa chỉ IP động trên SVI từ DHCP Server:

```text
SW1# configure terminal
SW1(config)# interface vlan 1
SW1(config-if)# ip address dhcp
SW1(config-if)# no shutdown
SW1(config-if)# end
```

DHCP Server cấp địa chỉ IP và subnet mask; gateway có thể được cung cấp theo cấu hình DHCP và khả năng của nền tảng. Với Switch Layer 2, hãy xác minh Default Gateway thực tế thay vì giả định rằng lệnh `ip address dhcp` luôn cấu hình gateway theo cùng một cách trên mọi model/IOS.

| IP tĩnh | DHCP |
|---|---|
| Quản trị viên cấu hình địa chỉ và subnet mask | DHCP Server cấp thông tin IP |
| Dễ giữ địa chỉ quản lý ổn định | Thuận tiện cho lab hoặc môi trường cấp phát tự động |
| Cần tránh trùng địa chỉ và quản lý thủ công | Cần DHCP hoạt động và có thể cần reservation để giữ địa chỉ ổn định |

## 9. Kiểm tra và xác minh cấu hình

| Lệnh | Mục đích |
|---|---|
| `show running-config` | Xem cấu hình đang chạy |
| `show running-config interface vlan 1` | Xem riêng cấu hình SVI (nếu IOS hỗ trợ cú pháp này) |
| `show ip interface brief` | Xem địa chỉ IP và trạng thái các interface |
| `show interfaces vlan 1` | Kiểm tra trạng thái và thông tin SVI |
| `show ip ssh` | Kiểm tra cấu hình/trạng thái SSH Server |
| `show ssh` | Xem phiên SSH hiện tại |
| `show ip route` | Kiểm tra bảng định tuyến nếu nền tảng hỗ trợ |

Kết quả mong đợi khi SVI hoạt động:

```text
Vlan1 is up, line protocol is up
Internet address is 192.168.1.8/24
```

- `up, line protocol is up`: SVI đang hoạt động.
- `administratively down`: SVI đang bị tắt bằng cấu hình; kiểm tra `no shutdown`.
- `down` hoặc `down, line protocol is down`: kiểm tra VLAN có tồn tại/đang hoạt động không và các cổng thuộc VLAN đó có đang hoạt động, chuyển tiếp hay không.
- Nếu dùng DHCP mà chưa có IP, kiểm tra VLAN/SVI, kết nối đến DHCP Server và trạng thái lease. Một số IOS hỗ trợ `show dhcp lease`; lệnh có thể khác giữa các nền tảng.

Để xác minh Default Gateway trên Switch Layer 2, xem cấu hình bằng `show running-config` và tìm dòng `ip default-gateway`. Không phải nền tảng IOS nào cũng có lệnh `show ip default-gateway`.

## 10. Một số tiện ích Cisco IOS CLI

### 10.1. Command history

Phím mũi tên lên/xuống giúp duyệt các lệnh đã nhập trong phiên CLI. Có thể xem lịch sử bằng:

```text
SW1# show history
```

Tăng kích thước history cho Console line:

```text
SW1(config)# line console 0
SW1(config-line)# history size 20
```

### 10.2. `logging synchronous`

Thông báo hệ thống có thể chen ngang dòng lệnh đang nhập. `logging synchronous` giúp hiển thị lại dòng nhập sau khi thông báo xuất hiện:

```text
SW1(config)# line console 0
SW1(config-line)# logging synchronous
```

### 10.3. `exec-timeout`

Tự động kết thúc phiên CLI sau một khoảng thời gian không hoạt động:

```text
SW1(config)# line console 0
SW1(config-line)# exec-timeout 5 0
```

Lệnh trên đặt timeout 5 phút, 0 giây. `exec-timeout 0 0` vô hiệu hóa timeout; không nên dùng tùy tiện vì làm tăng rủi ro khi một phiên quản trị bị bỏ quên.

### 10.4. `no ip domain-lookup`

Khi nhập sai một từ ở chế độ EXEC, IOS có thể xem từ đó như hostname và thử phân giải DNS. Tắt hành vi này để tránh chờ phân giải tên ngoài ý muốn:

```text
SW1(config)# no ip domain-lookup
```

Lệnh này chỉ tắt DNS lookup cho các hostname nhập nhầm; không phải lệnh cấu hình SSH domain name.

## 11. Lưu cấu hình

Các lệnh cấu hình thay đổi `running-config` trong RAM. Để giữ cấu hình sau khi khởi động lại:

```text
SW1# copy running-config startup-config
```

## 12. Tổng kết

| Chủ đề | Điều cần nhớ |
|---|---|
| Privileged EXEC | Dùng `enable secret` |
| Console/VTY line | `login` dùng password của line; `login local` dùng tài khoản cục bộ |
| AAA | Authentication, Authorization, Accounting; RADIUS và TACACS+ là các giao thức phổ biến |
| SSH | Hostname, domain name, RSA key, SSHv2, tài khoản xác thực và VTY chỉ nhận SSH |
| SVI | Giao diện VLAN logic dùng để cấu hình IP quản lý trên Switch Layer 2 |
| Default Gateway | `ip default-gateway` giúp Switch Layer 2 gửi lưu lượng quản lý ra ngoài subnet khi IP routing tắt |
| DHCP | `ip address dhcp` cấu hình SVI làm DHCP client; xác minh IP/gateway nhận được |
| Kiểm tra | `show ip interface brief`, `show interfaces vlan 1`, `show ip ssh` |
| Lưu cấu hình | `copy running-config startup-config` |

> IP quản lý phục vụ truy cập và quản trị Switch; chức năng chuyển tiếp Layer 2 vẫn dựa trên địa chỉ MAC.
