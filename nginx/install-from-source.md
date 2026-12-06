Install package require:  
```console
yum install perl gcc make -y
apt-get install gcc make -y

#Download: https://github.com/PCRE2Project/pcre2/releases
wget https://github.com/PCRE2Project/pcre2/releases/download/pcre2-10.49/pcre2-10.49.tar.gz
tar -zxf pcre2-10.49.tar.gz

#Download Zlib: https://zlib.net/fossils/
wget https://zlib.net/fossils/zlib-1.4.tar.gz
tar -zxf zlib-1.4.tar.gz

#Download OpenSSL method1: https://github.com/openssl/openssl/releases
#Download OpenSSL method2: https://openssl-library.org/source/
wget https://github.com/openssl/openssl/releases/download/openssl-3.5.10/openssl-3.5.10.tar.gz
tar -xvzf openssl-3.5.10.tar.gz
#wget http://www.openssl.org/source/openssl-1.1.1w.tar.gz tar -zxf openssl-1.1.1w.tar.gz
#or https://github.com/openssl/openssl/releases/download/OpenSSL_1_1_1w/openssl-1.1.1w.tar.gz

#Download Nginx: https://nginx.org/en/download.html
wget https://nginx.org/download/nginx-1.31.10.tar.gz
tar -zxf nginx-1.31.10.tar.gz


```
Compile Nginx
```console
cd nginx-1.31.10
./configure --prefix=/etc/nginx --with-pcre=../pcre2-10.49 --with-zlib=../zlib-1.4 --with-http_ssl_module --with-http_v2_module --with-stream --with-openssl=../openssl-3.5.10 --with-http_realip_module --with-http_stub_status_module --with-stream --with-stream_realip_module --with-stream_ssl_module --with-stream_ssl_preread_module

make
make install
```


Create systemd file
```console
cat << EOF > /etc/systemd/system/nginx.service
[Unit]
Description=A high performance web server and a reverse proxy server
After=network.target

[Service]
Type=forking
PIDFile=/etc/nginx/logs/nginx.pid
ExecStartPre=/etc/nginx/sbin/nginx -t -q -g 'daemon on; master_process on;'
ExecStart=/etc/nginx/sbin/nginx -g 'daemon on; master_process on;'
ExecReload=/etc/nginx/sbin/nginx -g 'daemon on; master_process on;' -s reload
ExecStop=-/sbin/start-stop-daemon --quiet --stop --retry QUIT/5 --pidfile /run/nginx.pid
TimeoutStopSec=5
KillMode=mixed

[Install]
WantedBy=multi-user.target
EOF
```


Start and enable NGINX service:
```console
systemctl start nginx.service
systemctl enable nginx.service
```

