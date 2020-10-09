## 1. Các khái niệm cơ bản trong FirewallD
Trước khi thực sự dùng đến FirewallD để quản lý tường lửa, hãy cùng làm quen với các khái niệm cơ bản: Zone và thời gian hiệu lực của quy tắc.
### 1.1 Zone
Trong FirewallD, zone là một nhóm các quy tắc nhằm chỉ ra những luồng dữ liệu được cho phép, dựa trên mức độ tin tưởng của điểm xuất phát luồng dữ liệu đó trong hệ thống mạng. Để sử dụng, bạn có thể lựa chọn zone mặc đinh, thiết lập các quy tắc trong zone hay chỉ định giao diện mạng(Network Interface) để quy định hành vi được cho phép

Các zone được xác định trước theo mức độ tin cậy, theo thứ tự từ “ít-tin-cậy-nhất” đến “đáng-tin-cậy-nhất”:
* **drop**: ít tin cậy nhất – toàn bộ các kết nối đến sẽ bị từ chối mà không phản hồi, chỉ cho phép duy nhất kết nối đi ra.
* **block**: tương tự như drop nhưng các kết nối đến bị từ chối và phản hồi bằng tin nhắn từ icmp-host-prohibited (hoặc icmp6-adm-prohibited).
* **public**: đại diện cho mạng công cộng, không đáng tin cậy. Các máy tính/services khác không được tin tưởng trong hệ thống nhưng vẫn cho phép các kết nối đến trên cơ sở chọn từng trường hợp cụ thể.
* **external**: hệ thống mạng bên ngoài trong trường hợp bạn sử dụng tường lửa làm gateway, được cấu hình giả lập NAT để giữ bảo mật mạng nội bộ mà vẫn có thể truy cập
* **internal**: đối lập với external zone, sử dụng cho phần nội bộ của gateway. Các máy tính/services thuộc zone này thì khá đáng tin cậy.
* **dmz**: sử dụng cho các máy tính/service trong khu vực DMZ(Demilitarized) – cách ly không cho phép truy cập vào phần còn lại của hệ thống mạng, chỉ cho phép một số kết nối đến nhất định.
* **work**: sử dụng trong công việc, tin tưởng hầu hết các máy tính và một vài services được cho phép hoạt động.
* **home**: môi trường gia đình – tin tưởng hầu hết các máy tính khác và thêm một vài services được cho phép hoạt động.
* **trusted**: đáng tin cậy nhất – tin tưởng toàn bộ thiết bị trong hệ thống.

### 1.2 Hiệu lực của các quy tắc Runtime/Permanent
Trong FirewallD, các quy tắc được cấu hình thời gian hiệu lực Runtime hoặc Permanent.
* **Runtime**(mặc định): có tác dụng ngay lập tức, mất hiệu lực khi reboot hệ thống.
* **Permanent**: không áp dụng cho hệ thống đang chạy, cần reload mới có hiệu lực, tác dụng vĩnh viễn cả khi reboot hệ thống.
Ví dụ, thêm quy tắc cho cả thiết lập Runtime và Permanent:

> firewall-cmd --zone=public --add-service=http

> firewall-cmd --zone=public --add-service=http --permanent

> firewall-cmd --reload

Việc Restart/Reload sẽ hủy bộ các thiết lập Runtime đồng thời áp dụng thiết lập Permanent mà không hề phá vỡ các kết nối và session hiện tại. Điều này giúp kiểm tra hoạt động của các quy tắc trên tường lửa và dễ dàng khởi động lại nếu có vấn đề xảy ra.

**Lưu ý**: Các ví dụ thiết lập trong bài sử dụng cả Runtime và Permanent.
## 2. Cài đặt FirewallD
FirewallD được cài đặt mặc định trên CentOS 7. Cài đặt nếu chưa có:
> yum install firewalld

Khởi động FirewallD:

> systemctl start firewalld

Kiểm tra tình trạng hoạt động

***
> systemctl status firewalld

> ● firewalld.service - firewalld - dynamic firewall daemon

>    Loaded: loaded (/usr/lib/systemd/system/firewalld.service; disabled; vendor preset: enabled)

>    Active: **active (running)** since Wed 2020-10-8 16:43:20 +07; 30s ago

>      Docs: man:firewalld(1)

>  Main PID: 12696 (firewalld)

>    CGroup: /system.slice/firewalld.service

>            └─12696 /usr/bin/python -Es /usr/sbin/firewalld --nofork --nopid

***

