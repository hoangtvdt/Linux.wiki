# Chào mừng các bạn đến với bài viết Install-Nginx-From-Module !

## Biên dịch và cài đặt từ Source.

- Biên dịch NGINX Open Source cho phép cài đặt từ các gói dựng sẵn: bạn có thể thêm các module cụ thể (từ NGINX hoặc bên thứ ba) và áp dụng các bản vá bảo mật mới nhất.

### Cài đặt các gói phụ thuộc của NGINX.

- PCRE: Hỗ trợ biểu thức chính quy. Bắt buộc cài đặt bởi Nginx Core và Rewrite modules.

***
- $ wget https://ftp.pcre.org/pub/pcre/pcre-8.44.tar.gz
- $ tar -zxf pcre-8.44.tar.gz
- $ cd pcre-8.44
- $ ./configure
- $ make
- $ sudo make install
***
- zlib: Hỗ trợ nén Header. Bắt buộc bởi NGINX Gzip module.

***
- $ wget http://zlib.net/zlib-1.2.11.tar.gz
- $ tar -zxf zlib-1.2.11.tar.gz
- $ cd zlib-1.2.11
- $ ./configure
- $ make
- $ sudo make install

***
- OpenSSL: Hỗ trợ giao thức HTTPS. Bắt buộc bơi NGINX SSL module và nhiều module khác.

***
- $ wget http://www.openssl.org/source/openssl-1.1.1g.tar.gz
- $ tar -zxf openssl-1.1.1g.tar.gz
- $ cd openssl-1.1.1g
- $ ./Configure darwin64-x86_64-cc --prefix=/usr
- $ make
- $ sudo make install

***
### Tải Source Nginx và giải nén.
- $ wget https://nginx.org/download/nginx-1.19.0.tar.gz
- $ tar zxf nginx-1.19.0.tar.gz
- $ cd nginx-1.19.0

***
* Nếu bạn muốn cài đặt các Module mặc định Nginx thì chạy dòng lệnh như sau:
>  $ ./configure
--sbin-path=/usr/local/nginx/nginx
--conf-path=/usr/local/nginx/nginx.conf
--pid-path=/usr/local/nginx/nginx.pid
--with-http_ssl_module
--with-stream
--with-pcre=../pcre-8.44
--with-zlib=../zlib-1.2.11
--without-http_empty_gif_module

 Hoặc bạn có thể thêm Module vào ( tải xuống từ https://docs.nginx.com/nginx/admin-guide/dynamic-modules/dynamic-modules/ ) bằng cách thêm dòng lệnh này vào ./configure :

>  --add-dynamic-module=/usr/build/(module cần cài đặt)

***
- Sau khi chạy xong dòng lệnh bên trên thì tiến hành tạo và cài đặt:
>  make && sudo make install

***
- Sau khi cài đặt xong thì thư mục chứa Nginx nằm tại vị trí: /usr/local/nginx/
- Chạy lệnh sau để khởi động Nginx:
> /usr/local/nginx/nginx
- Kiểm tra: 
> netstat -ntlup


# Chúc các bạn thành công!