# Chapter 4 – Using the Command-Line Interface

> CCNA 200-301 Official Cert Guide, Volume 1, Second Edition – Wendell Odom. **Chapter 4 của sách là Using the Command-Line Interface**, không phải IPv4 subnetting. IPv4 subnetting nằm ở Part IV, bắt đầu từ Chapter 11.

## 1. Accessing the Cisco Catalyst Switch CLI
Cisco Catalyst là dòng switch của Cisco. CLI (Command-Line Interface) cho phép quản trị viên kiểm tra trạng thái, xem/thay đổi cấu hình và troubleshooting. IOS XE là hệ điều hành mạng được dùng trên nhiều dòng thiết bị Cisco.

### Các cách truy cập CLI
- **Console:** kết nối trực tiếp; hữu ích khi cấu hình ban đầu hoặc chưa có IP.
- **SSH:** quản trị từ xa qua kết nối mã hóa.
- **Telnet:** quản trị từ xa nhưng dữ liệu không mã hóa; không nên dùng trong mạng thực tế.
- **WebUI:** giao diện web nếu model và cấu hình hỗ trợ.

Console là kết nối out-of-band: không cần IP connectivity của switch. SSH/Telnet cần truy cập qua mạng IP.

### Cabling the Console Connection
Console cần cáp phù hợp với cổng console của thiết bị và máy tính. Có thể là RJ-45 console hoặc USB console tùy model. Terminal emulator gửi/nhận ký tự qua serial/USB.

Thông số phổ biến trong lab:
| Tham số | Giá trị |
|---|---|
| Speed | 9600 baud |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Flow control | None |

Luôn theo tài liệu thiết bị nếu thông số khác.

### User and Enable (Privileged) Modes
| Mode | Prompt mẫu | Mục đích |
|---|---|---|
| User EXEC | Switch> | Kiểm tra cơ bản |
| Privileged EXEC | Switch# | Kiểm tra nâng cao và quản trị |
| Global Configuration | Switch(config)# | Cấu hình toàn thiết bị |
| Interface Configuration | Switch(config-if)# | Cấu hình interface |
| Line Configuration | Switch(config-line)# | Cấu hình console/VTY |

Chuyển mode:
~~~text
Switch> enable
Switch#
Switch# configure terminal
Switch(config)#
Switch(config)# interface gigabitEthernet 1/0/1
Switch(config-if)#
~~~

- exit: lùi một cấp context.
- end hoặc Ctrl+Z: về Privileged EXEC từ configuration mode.
- disable: từ Privileged EXEC về User EXEC.

### Password Security for CLI Access from the Console
Ví dụ:
~~~text
Switch(config)# line console 0
Switch(config-line)# password <CONSOLE_PASSWORD>
Switch(config-line)# login
Switch(config-line)# exit
Switch(config)# enable secret <ENABLE_PASSWORD>
~~~

line console 0 chọn console line; password đặt mật khẩu line; login yêu cầu xác thực; enable secret bảo vệ Privileged EXEC. Thực tế cần mật khẩu mạnh và chính sách quản trị phù hợp.

### Accessing the CLI with the WebUI
Một số Catalyst hỗ trợ WebUI để cấu hình/giám sát qua trình duyệt. CCNA vẫn yêu cầu hiểu CLI vì CLI hỗ trợ cấu hình và troubleshooting chi tiết.

## 2. CLI Help Features

### Context-sensitive help
Dấu ? hiển thị lệnh hoặc tham số hợp lệ trong context hiện tại:
~~~text
Switch> ?
Switch# ?
Switch(config)# ?
Switch(config)# interface ?
~~~

### Tab completion
Nhấn Tab để hoàn thành keyword khi phần đã nhập đủ rõ:
~~~text
Switch# show run<Tab>
~~~

### Rút gọn lệnh
IOS cho phép viết tắt khi phần viết tắt là duy nhất trong context. Ví dụ sh ip int br có thể được hiểu là show ip interface brief. Khi học nên gõ đầy đủ để hiểu cấu trúc lệnh.

### Phân tích lỗi cú pháp
Dấu ^ trong thông báo lỗi chỉ vị trí IOS phát hiện vấn đề. Kiểm tra mode, keyword, thứ tự tham số và khả năng hỗ trợ của thiết bị/phiên bản IOS.

## 3. The debug and show Commands

### show commands
show dùng để đọc trạng thái/cấu hình, không trực tiếp thay đổi cấu hình.

| Lệnh | Mục đích |
|---|---|
| show version | Model, IOS version, uptime, thông tin hệ thống |
| show running-config | Cấu hình đang chạy |
| show startup-config | Cấu hình lưu khi khởi động |
| show interfaces | Trạng thái và counters interface |
| show ip interface brief | Tóm tắt interface và IP |
| show vlan brief | VLAN và port thành viên |
| show mac address-table | MAC đã học |
| show ip route | Routing table IPv4 trên thiết bị hỗ trợ routing |

### debug commands
debug hiển thị thông tin hoạt động theo thời gian thực. Debug có thể tạo nhiều output và tiêu thụ tài nguyên. Chỉ bật khi biết mục đích; dùng bộ lọc nếu hỗ trợ; tắt sau khi kiểm tra bằng undebug all hoặc no debug all tùy IOS; tránh bật tùy tiện trên thiết bị production.

## 4. Configuring Cisco IOS Software

### Quy trình cấu hình cơ bản
1. Kết nối console.
2. Xác định prompt/mode.
3. Vào Privileged EXEC.
4. Vào Global Configuration.
5. Cấu hình trong đúng context.
6. Dùng show để xác minh.
7. Lưu cấu hình nếu muốn giữ sau reload.

~~~text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# end
SW1# show running-config
~~~

### Configuration Submodes and Contexts
IOS tổ chức cấu hình theo context:
- Global configuration: toàn thiết bị.
- Interface configuration: interface được chọn.
- Line configuration: console/VTY line.
- Các tính năng khác có thể có submode riêng.

Prompt cho biết context hiện tại. Nếu lệnh bị từ chối, kiểm tra prompt trước khi kết luận cú pháp sai.

### Lệnh no
Nhiều cấu hình có thể được gỡ hoặc đưa về mặc định bằng cách thêm no trước lệnh tương ứng. Tác động phụ thuộc từng lệnh; cần hiểu rõ trước khi thực hiện.

### Storing Switch Configuration Files
- **Running-config:** cấu hình đang hoạt động, thường nằm trong RAM; thay đổi có hiệu lực ngay.
- **Startup-config:** cấu hình được nạp khi thiết bị khởi động, lưu trong NVRAM hoặc cơ chế lưu trữ tương ứng.

Nếu thay đổi running-config nhưng không lưu, thay đổi có thể mất sau reload/mất điện.

### Copying and Erasing Configuration Files
Lưu running-config thành startup-config:
~~~text
Switch# copy running-config startup-config
~~~

Kiểm tra:
~~~text
Switch# show running-config
Switch# show startup-config
~~~

Xóa startup-config (chỉ trong lab hoặc khi có kế hoạch rõ ràng):
~~~text
Switch# erase startup-config
~~~

Xóa startup-config không tự xóa running-config đang hoạt động ngay lập tức. Cần phân biệt hai bản cấu hình trước khi reload.

## 5. Troubleshooting CLI
Khi không chạy được lệnh: đọc prompt; dùng ? xem lệnh hợp lệ; kiểm tra cú pháp và thứ tự tham số; dùng Tab; đọc dấu ^ nếu có lỗi; dùng show để xác minh; chỉ dùng debug khi cần và phải tắt sau đó.

## 6. Lab – Truy cập và cấu hình cơ bản
~~~text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW-LAB
SW-LAB(config)# end
SW-LAB# show version
SW-LAB# show running-config
SW-LAB# copy running-config startup-config
SW-LAB# show startup-config
~~~

Thực hành thêm: dùng ? ở nhiều mode; thử Tab completion; nhập sai keyword để quan sát dấu ^; vào interface mode rồi quay lại bằng exit và end; so sánh running-config với startup-config.

## 7. Chapter Review – Checklist câu hỏi
- CLI trên Catalyst switch dùng để làm gì?
- IOS XE là gì?
- Console, SSH, Telnet và WebUI khác nhau thế nào?
- Vì sao console là out-of-band?
- Terminal emulator là gì?
- Thông số serial phổ biến cho console lab là gì?
- User EXEC và Privileged EXEC khác nhau thế nào?
- Prompt cho biết mode hiện tại ra sao?
- Làm thế nào vào Global Configuration mode?
- exit, end, Ctrl+Z và disable khác nhau thế nào?
- Dấu ? và Tab completion giúp gì?
- Khi nào IOS cho phép viết tắt lệnh?
- Dấu ^ trong thông báo lỗi có ý nghĩa gì?
- show dùng để làm gì?
- Những lệnh show nào cần biết ở mức cơ bản?
- debug khác show thế nào và vì sao cần thận trọng?
- Global và Interface configuration khác nhau ra sao?
- Running-config và startup-config khác nhau thế nào?
- Vì sao phải lưu running-config sang startup-config?
- Lệnh nào dùng để lưu cấu hình?
- Điều gì có thể xảy ra nếu cấu hình chưa lưu mà thiết bị reload?

## 8. Tóm tắt
Chapter 4 xây dựng kỹ năng sử dụng CLI: truy cập switch, nhận biết mode, dùng trợ giúp, kiểm tra bằng show/debug, cấu hình theo context và lưu cấu hình. Đây là nền tảng cho các bài lab Cisco IOS tiếp theo.
