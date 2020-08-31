### Khi bạn Lauch Virtual Console iDRAC6 sử sụng Java 8 hoặc Java 11 sẽ bị lỗi Connection Fail hoặc Login Fail. Vậy làm sao để khắc phục sự cố này?


***
Đầu tiên các bạn vào file java.sercurity (tùy bạn sử dụng java 8 hoặc java 11) như đường dẫn sau:
*  sudo vi /etc/java-8-openjdk/security/java.security 
*  sudo vi /etc/java-11-openjdk/security/java.security

***
Sau đó các bạn tìm tất cả các dòng code như bên dưới và chèn dấu thăng ( # ) vào trước và lưu lại file (nếu bạn có cả 2 Java 8 và Java 11 thì làm cho cả 2):
*  jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024
Tiếp theo chúng ta vào iDRAC chọn System -->  Console/Media --> Configuration
* Mục Video Encryption Enabled chúng ta bỏ Tick
* Mục Status trong Virtual Media chúng ta chọn Detach.
Sau đó các bạn Reload lại trang iDRAC và check lại.
### Chúc các bạn thành công!


