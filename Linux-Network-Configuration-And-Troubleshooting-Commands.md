## Linux Network Configuration and Troubleshooting Commands
- Các máy tính được kết nối trong một mạng để trao đổi thông tin hoặc tài nguyên với nhau. Hai hoặc nhiều máy tính được kết nối thông qua phương tiện mạng được gọi là mạng máy tính. Có một số thiết bị mạng hoặc phương tiện truyền thông được tham gia để hình thành mạng máy tính. Máy tính được tải với Hệ điều hành Linux cũng có thể là một phần của mạng cho dù đó là mạng nhỏ hay lớn bởi bản chất đa nhiệm và đa người dùng của nó. Duy trì hệ thống và mạng và chạy là một nhiệm vụ của công việc Quản trị viên hệ thống / mạng. Trong bài viết này, chúng ta sẽ xem xét cấu hình mạng được sử dụng thường xuyên và khắc phục các lệnh trong Linux.

***
### Lệnh Ifconfig (ip)
- Lệnh ifconfig (bộ cấu hình giao diện) được sử dụng để khởi tạo giao diện, gán Địa chỉ IP cho giao diện và bật hoặc tắt giao diện theo yêu cầu. Với lệnh này, bạn có thể xem Địa chỉ IP / phần cứng và Địa chỉ MAC được gán cho giao diện và kích thước MTU (Đơn vị truyền tối đa).
> * ifconfig
> * ifconfig -a
> * ip a hoặc ip addr
> * ip link show
- Bạn có thể xem thông tin chi tiết của một giao diện (interface) như địa chỉ IP, địa chỉ MAC,... ví dụ:
> * ifconfig etho0
> * ip a show etho0

### Assigning IP Address and Gateway (địa chỉ IP và cổng)
- Chỉ định Địa chỉ IP và Cổng cho giao diện một cách nhanh chóng. Cài đặt sẽ bị xóa trong trường hợp khởi động lại hệ thống.
> ifconfig etho0 192.168.1.222 netmask 255.255.255.0

### Enable or Disable Specific Interface (bật hoặc tắt giao diện cụ thể)
- Bật giao diện
> * ifup etho0
> * ip link set etho0 up

- Tắt giao diện
> * ifdown etho0
> * ip link set etho0 down

- Kiểm tra lại:
> * ip -s link show
> * ip -br link show

### Setting MTU Size (cài đặt kích thước MTU)

- Maxium Transmission Unit (MTU) là kích thước gói dữ liệu lớn nhất, được đo bằng byte, có thể truyền tải qua một mạng lưới.
- Theo mặc định kích thước MTU là 1500. Bạn có thể đặt kích thước MTU cần thiết bằng lệnh bên dưới. Thay thế XXXX bằng kích thước.
> ifconfig etho0 mtu XXXX

### PING command (lệnh ping)

- Lệnh PING (Packet Internet Groper) là cách tốt nhất để kiểm tra kết nối giữa hai nút. Cho dù đó là Mạng cục bộ (LAN) hay Mạng diện rộng (WAN). Ping sử dụng ICMP (Giao thức tin nhắn điều khiển Internet) để liên lạc với các thiết bị khác. Bạn có thể ping tên máy chủ của địa chỉ IP bằng cách sử dụng lệnh bên dưới.
> * ping 8.8.8.8
> * ping google.com

- Trong Linux, lệnh **ping** tiếp tục thực thi cho đến khi bạn ngắt. Để thoát khỏi lệnh ping thì bạn dùng tổ hợp phím Ctrl + C hoặc bạn có thể thiết lập số gói ping bằng cách thêm sau -c. Ví dụ:
> * ping -c 5 8.8.8.8
> * ping -c 7 google.com

### TRACEROUTE command (lệnh traceroute)

- Traceroute là một tiện ích xử lý sự cố mạng cho thấy số bước nhảy được thực hiện để đến đích cũng xác định đường đi của gói. Dưới đây, bạn đang theo dõi tuyến đường đến Địa chỉ IP máy chủ DNS toàn cầu và có thể đến đích cũng hiển thị đường dẫn của gói đó đang đi.
> * traceroute 8.8.8.8
> *  1  _gateway (192.168.1.254)  1.414 ms  5.085 ms  5.077 ms
> *  2  125.235.249.145.adsl.viettel.vn (125.235.249.145)  19.357 ms  19.353 ms  19.338 ms
> *  3  adsl.viettel.vn (115.79.0.154)  5.015 ms adsl.viettel.vn (115.79.0.152)  5.002 ms adsl.viettel.vn (115.79.0.154)  4.985 ms
> *  4  localhost (27.68.237.65)  34.847 ms localhost (27.68.237.213)  41.643 ms localhost (27.68.237.209)  28.911 ms
> *  5  localhost (27.68.250.126)  28.876 ms  28.841 ms localhost (27.68.236.10)  37.930 ms
> *  6  74.125.50.26 (74.125.50.26)  31.980 ms 72.14.195.97 (72.14.195.97)  23.977 ms 74.125.50.26 (74.125.50.26)  31.798 ms
> *  7  * * dns.google (8.8.8.8)  31.721 ms

### NETSTAT or SS Command (lệnh netstat hoặc ss)

- Lệnh **netstat** hoặc **ss** sẽ liệt kêt tất cả các giao thức đang hoạt động trên máy của bạn bao gồm các dịch vụ cụ thể.
> * netstat -ntlup4
> * ss -ntlup4

- Giải thích:
> * -t - Show TCP ports.
> * -u - Show UDP ports.
> * -n - Do not try to resolve hostnames.
> * -l - Show only listening ports.
> * -p - Show the processes that are using a particular socket.
> * -4 - Show only IPv4 sockets.

- Hiển thị bảng định tuyến:
> netstat -r

### DIG command (lệnh dig)

- DIG (truy vấn thông tin tên miền) truy vấn thông tin liên quan đến DNS như A Record, CNAME, MX Record, v.v ... Lệnh này chủ yếu sử dụng để khắc phục sự cố truy vấn liên quan đến DNS.DIG
> * dig google.com

### NSLOOKUP Command (lệnh nslookup)

- Lệnh nslookup cũng sử dụng để tìm ra truy vấn liên quan đến DNS. Các ví dụ sau đây cho thấy A Record (Địa chỉ IP) của google.com
> * nslookup google.com
> * Server:		127.0.0.53
> * Address:	127.0.0.53#53
> * 
> * Non-authoritative answer:
> * Name:	google.com
> * Address: 172.217.194.113
> * Name:	google.com
> * Address: 172.217.194.102
> * Name:	google.com
> * Address: 172.217.194.139
> * Name:	google.com
> * Address: 172.217.194.101
> * Name:	google.com
> * Address: 172.217.194.100
> * Name:	google.com
> * Address: 172.217.194.138
> * Name:	google.com
> * Address: 2404:6800:4003:c03::8b
> * Name:	google.com
> * Address: 2404:6800:4003:c03::71
> * Name:	google.com
> * Address: 2404:6800:4003:c03::66

 ### ROUTE Command (lệnh định tuyến)

- Lệnh định tuyến cũng hiển thị và thao tác bảng định tuyến ip. Để xem bảng định tuyến mặc định trong Linux, hãy gõ lệnh sau.
> * route
> * netstat -r
> * ip route show

- Thêm hoặc xóa định tuyến:
> * route add -net 10.10.10.0/24 gw 192.168.0.1
> * route del -net 10.10.10.0/24 gw 192.168.0.1

- Thêm cổng mặc định (default gateway)
> * route add defaul gw 192.168.0.1

### HOST command (lệnh host)

- Lệnh host để tìm tên thành IP hoặc IP thành tên để đặt tên trong IPv4 hoặc IPv6 và cũng truy vấn các bản ghi DNS. Ví dụ:
> * host 8.8.8.8
> * 8.8.8.8.in-addr.arpa domain name pointer dns.google.
***
> * host google.com
> * google.com has address 172.217.194.101
> * google.com has address 172.217.194.102
> * google.com has address 172.217.194.100
> * google.com has address 172.217.194.113
> * google.com has address 172.217.194.138
> * google.com has address 172.217.194.139
> * google.com has IPv6 address 2404:6800:4003:c02::66
> * google.com has IPv6 address 2404:6800:4003:c02::65
> * google.com has IPv6 address 2404:6800:4003:c02::8a
> * google.com mail is handled by 10 aspmx.l.google.com.
> * google.com mail is handled by 20 alt1.aspmx.l.google.com.
> * google.com mail is handled by 40 alt3.aspmx.l.google.com.
> * google.com mail is handled by 50 alt4.aspmx.l.google.com.
> * google.com mail is handled by 30 alt2.aspmx.l.google.com.

- Sử dụng tùy chọn -t, bạn có thể tìm ra DNS Resource Records như CNAME, NS, MX, SOA, v.v. Ví dụ:
> * host -t SOA  google.com
> * google.com has SOA record ns1.google.com. dns-admin.google.com. 322106336 900 900 1800 60

### ARP Command (lệnh ARP)

- ARP (Address Resolution Protocol) giao thức phân giải địa chỉ rất hữu ích để xem / thêm nội dung của các bảng ARP kernel kernel. Để xem bảng mặc định, sử dụng lệnh như sau:
> * arp
> * Address                  HWtype  HWaddress           Flags Mask            Iface
> * _gateway                 ether   24:be:7c:09:4b:7d   C                     wlp3s0
> * 192.168.1.10             ether   54:23:16:26:7f:8a   C                     wlp3s0

### ETHTOOL Command (lệnh ethtool)

- Ethtool là sự thay thế của mii-tool. Nó dùng để xem, cài đặt tốc độ và song công của Thẻ giao diện mạng (NIC) của bạn. Bạn có thể đặt song công vĩnh viễn trong /etc/sysconfig/network-scripts/ifcfg-ens0 với biến ETHTOOL_OPTS.
> * ethtool eno1
> * Settings for eno1:
> * 	Supported ports: [ TP ]
> * 	Supported link modes:   10baseT/Half 10baseT/Full 
> * 	                        100baseT/Half 100baseT/Full 
> * 	                        1000baseT/Full 
> * 	Supported pause frame use: No
> * 	Supports auto-negotiation: Yes
> * 	Supported FEC modes: Not reported
> * 	Advertised link modes:  10baseT/Half 10baseT/Full 
> * 	                        100baseT/Half 100baseT/Full 
> * 	                        1000baseT/Full 
> * 	Advertised pause frame use: No
> * 	Advertised auto-negotiation: Yes
> * 	Advertised FEC modes: Not reported
> * 	Speed: Unknown!
> * 	Duplex: Unknown! (255)
> * 	Port: Twisted Pair
> * 	PHYAD: 2
> * 	Transceiver: internal
> * 	Auto-negotiation: on
> * 	MDI-X: Unknown (auto)
> * 	Supports Wake-on: pumbg
> * 	Wake-on: g
> * 	Current message level: 0x00000007 (7)
> * 			       drv probe link
> * 	Link detected: no

### IWCONFIG command (lệnh iwconfig)

- Lệnh iwconfig trong Linux được sử dụng để cấu hình giao diện mạng không dây. Bạn có thể xem và đặt các chi tiết Wi-Fi cơ bản như kênh SSID và mã hóa. Bạn có thể tham khảo trang man của iwconfig để biết thêm. Lệnh iwconfig trong Linux được sử dụng để cấu hình giao diện mạng không dây. Bạn có thể xem và đặt các chi tiết Wi-Fi cơ bản như kênh SSID và mã hóa. Bạn có thể tham khảo trang man của iwconfig để biết thêm.
> * iwconfig wlp3s0
> * wlp3s0    IEEE 802.11  ESSID:"OpenWRT-5GHz"  
> *           Mode:Managed  Frequency:5.2 GHz  Access Point: D8:0D:17:DE:CC:BA   
> *           Bit Rate=270 Mb/s   Tx-Power=15 dBm   
> *           Retry short limit:7   RTS thr:off   Fragment thr:off
> *           Encryption key:off
> *           Power Management:on
> *           Link Quality=66/70  Signal level=-44 dBm  
> *           Rx invalid nwid:0  Rx invalid crypt:0  Rx invalid frag:0
> *           Tx excessive retries:0  Invalid misc:3735   Missed beacon:0

### HOSTNAME Command (lệnh hostname)

- Lệnh hostname được sử dụng để xem tên máy chủ của máy và để đặt tên máy chủ.ostname
> * hostname
> * hoang

- Bạn có thể sử dụng lệnh hostname để đặt tên máy chủ mới cho máy.ostname
> * root@hoang:~# hostname hoangdaptroai
> * root@hoang:~# hostname
> * hoangdaptroai

### GUI tool system-config-network (Công cụ GUI cấu hình hệ thống mạng)

- Nhập system-config-network trong dấu nhắc lệnh để định cấu hình cài đặt mạng và bạn sẽ nhận được Giao diện người dùng đồ họa (GUI) đẹp, cũng có thể sử dụng để định cấu hình Địa chỉ IP, Gateway, DNS, v.v. như sau:
> *  system-config-network 
> * hoăc
> * nmtui

### Lệnh W (who)

- Lệnh w (who) in một bản tóm tắt về hoạt động hiện tại trên hệ thống, bao gồm cả những gì mỗi người dùng đang làm và các quy trình của họ. Đồng thời liệt kê người dùng đã đăng nhập và tải trung bình hệ thống trong 1, 5 và 15 phút trước.
> * root@hoang:~# w
> *  14:48:12 up  5:56,  1 user,  load average: 0,83, 0,94, 1,03
> * USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
> * hoang    tty7     :0               09:04    5:56m  9:34   0.04s /usr/lib/gnome-session/gnome-session-binary --systemd --systemd --session=ubunt

### Lệnh nmap

- nmap là một trong những lệnh mạnh mẽ, kiểm tra cổng đã mở trên máy chủ.
> * nmap google.com
> * Starting Nmap 7.80 ( https://nmap.org ) at 2020-07-21 14:52 +07
> * Nmap scan report for google.com (172.217.194.139)
> * Host is up (0.057s latency).
> * Other addresses for google.com (not scanned): 172.217.194.101 172.217.194.113 172.217.194.102 172.217.194.100 172.217.194.138 2404:6800:4003:c04::64 2404:6800:4003:c04::8b 2404:6800:4003:c04::71
> * Not shown: 998 filtered ports
> * PORT    STATE SERVICE
> * 80/tcp  open  http
> * 443/tcp open  https
> * 
> * Nmap done: 1 IP address (1 host up) scanned in 6.52 seconds

### Lệnh telnet

- telnet kết nối host:port thông qua giao thức telnet nếu kết nối được thiết lập có nghĩa là kết nối giữa hai máy chủ đang hoạt động tốt.ort
> * telnet google.com 80
> * Trying 74.125.130.100...
> * Connected to google.com.
> * Escape character is '^]'.

***
## Chúc các bạn thành công!



