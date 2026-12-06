

### 1. Reverse proxy dynamic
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

### 2. Forward-Proxy in HTTPS 
Install ngx_http_proxy_connect_module   
https://github.com/chobits/ngx_http_proxy_connect_module
```console
worker_processes  auto;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    # 1. Chỉ cho phép tunnel tới port 443 (HTTPS) và 80 (HTTP)
    map $request_port $allow_port {
        default 0;
        443     1;
        80      1;
    }

    # 2. Kiểm soát tên miền đích (để 1 nếu muốn cho phép tất cả tên miền)
    map $host $allow_host {
        hostnames;
        default       1;
        # Ví dụ chặn 1 tên miền cụ thể:
        # blocked.com 0;
    }

    log_format proxy '$remote_addr - [$time_local] "$request" '
                     '$status $body_bytes_sent "$host:$request_port"';
    log_format tunnel_debug '$time_iso8601 | '
                            'client=$remote_addr:$remote_port | '
                            'method=$request_method | '
                            'target=$host:$request_port | '
                            'request="$request" | '
                            'status=$status | '
                            'upstream_addr=$upstream_addr | '
                            'upstream_status=$upstream_status | '
                            'connect_time=${upstream_connect_time}s | '
                            'total_time=${request_time}s | '
                            'sent=$bytes_sent | '
                            'recv=$request_length | '
                            'ua="$http_user_agent"';
    access_log  /etc/nginx/logs/access.log tunnel_debug;
    error_log   /etc/nginx/logs/error.log warn;

    server {
        listen 3128;

        # Bắt buộc phải có DNS resolver
        resolver 8.8.8.8 1.1.1.1 valid=300s ipv6=off;
        resolver_timeout 5s;

        # Chặn các port hoặc tên miền không hợp lệ
        if ($allow_port != 1) {
            return 403;
        }
        if ($allow_host != 1) {
            return 403;
        }

        # Tùy chọn: Giới hạn dải IP nội bộ được dùng proxy
        # allow 10.0.0.0/8;
        # allow 192.168.0.0/16;
        # deny all;

        # Kích hoạt HTTP CONNECT tunnel
        tunnel_pass;
        tunnel_connect_timeout  10s;
        tunnel_read_timeout     60s;
        tunnel_send_timeout     60s;
        tunnel_buffer_size      16k;
    }
}

```
How to test it?
```console
curl https://dantri.com.vn/ -v -x 127.0.0.1:3128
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
