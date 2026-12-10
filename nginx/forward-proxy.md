
### 1. Forward-Proxy (modules ngx_http_tunnel_module ) (support both HTTP/HTTPS)
```console
user nginx;
worker_processes auto;

# Nâng giới hạn file descriptor cho mỗi worker process
worker_rlimit_nofile 65535;

error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    # Số kết nối tối đa mỗi worker (nên <= worker_rlimit_nofile / 2)
    worker_connections 16384;
    use epoll;
    multi_accept on;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    # Giảm thông tin thừa trong header
    server_tokens off;

    include /etc/nginx/conf.d/*.conf;
}
```

```console
# Định dạng log JSON đầy đủ mọi thông số của phiên Tunnel
log_format tunnel_full_json escape=json
    '{'
        '"timestamp":"$time_iso8601",'
        '"msec":"$msec",'
        '"request_id":"$request_id",'
        '"connection":"$connection",'
        '"client_ip":"$remote_addr",'
        '"client_port":"$remote_port",'
        '"client_user":"$remote_user",'
        '"proxy_ip":"$server_addr",'
        '"proxy_port":"$server_port",'
        '"protocol":"$server_protocol",'
        '"method":"$request_method",'
        '"request":"$request",'
        '"target_host":"$host",'
        '"target_port":"$request_port",'
        '"upstream_addr":"$upstream_addr",'
        '"upstream_status":"$upstream_status",'
        '"status":"$status",'
        '"completion":"$request_completion",'
        '"client_bytes_in":"$request_length",'
        '"client_bytes_out":"$bytes_sent",'
        '"upstream_bytes_out":"$upstream_bytes_sent",'
        '"upstream_bytes_in":"$upstream_bytes_received",'
        '"upstream_connect_time":"$upstream_connect_time",'
        '"upstream_session_time":"$upstream_response_time",'
        '"total_session_time":"$request_time",'
        '"tcp_rtt_us":"$tcpinfo_rtt",'
        '"tcp_rttvar_us":"$tcpinfo_rttvar"'
    '}';

# 1. Whitelist các cổng đích được phép tunnel
map $request_port $allow_port {
    default 0;
    443     1;
    22      1;
}

# 2. Whitelist các tên miền đích được phép kết nối
map $host $allow_host {
    hostnames;
    default       0;
    example.com   1;
    *.example.com 1;
    github.com    1;
    *.github.com  1;
}

# 3. Whitelist IP của client được phép dùng proxy
geo $allow_client {
    default         0;
    127.0.0.1       1;
    10.0.0.0/8      1;
    192.168.1.0/24  1;
}

server {
    # reuseport giúp chia đều kết nối mới trực tiếp ở tầng kernel cho các worker
    listen 3128 reuseport;

    # Tắt TCP Nagle (tcp_nodelay) giảm độ trễ cho các gói tin nhỏ (SSH, API, TLS handshake)
    tcp_nodelay on;

    # Ghi log chi tiết bằng format JSON mới tạo (dùng buffer 32k để tối ưu I/O)
    access_log /var/log/nginx/tunnel_access.log tunnel_full_json buffer=32k flush=5s;

    resolver 1.1.1.1 8.8.8.8 valid=300s ipv6=off;
    resolver_timeout 5s;

    if ($request_method != CONNECT) {
        return 405 '{"code": "ERROR", "message": "Wrong method, this api support CONNECT method only"}';
    }

    if ($allow_client != 1)        { return 403; }
    if ($allow_port != 1)          { return 403; }
    if ($allow_host != 1)          { return 403; }

    tunnel_pass;

    tunnel_buffer_size      128k;
    tunnel_connect_timeout  10s;
    tunnel_read_timeout     300s;
    tunnel_send_timeout     300s;
    tunnel_socket_keepalive on;
}
```

How to test:
```
curl -v -x http://127.0.0.1:3128 https://github.com -I
```

### 2. Reverse proxy dynamic domain (Other method.. GET/POST...)
```console
server {
    listen       8888;
    location / {
        #proxy_pass http://$http_host$uri$is_args$args;    #same with http://$host$request_uri
        resolver 8.8.8.8; #must setting option for resolve domain
        proxy_pass $scheme://$host$request_uri;
    }
}

server {
    listen       8889 ssl;
    ssl_certificate      /etc/nginx/conf/cert/ca.crt;
    ssl_certificate_key  /etc/nginx/conf/cert/ca.key;
    location / {
        resolver 8.8.8.8; #must setting option for resolve domain
        proxy_pass $scheme://$host$request_uri;
    }
}

```
How to test it?
```console
curl -vk -H 'Host: dantri.com.vn' http://localhost:8888
<html>
<center><h1>301 Moved Permanently</h1></center>
</html>
```
```console
curl -vk -H 'Host: dantri.com.vn' https://localhost:8889
 > return web content
```



### 3. Forward-Proxy as stream tcp
https://www.alibabacloud.com/blog/how-to-use-nginx-as-an-https-forward-proxy-server_595799

```console
stream {
    resolver 8.8.8.8;
    server {
        listen 3129;
        ssl_preread on;
        proxy_connect_timeout 5s;
        proxy_pass $ssl_preread_server_name:$server_port;
    }
}
```
How to test it?
```console
curl -v --resolve dantri.com.vn:3129:127.0.0.1 https://dantri.com.vn
```
