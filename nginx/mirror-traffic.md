
# 1.  Ví dụ cơ bản

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontFamily': 'Inter, Segoe UI, sans-serif', 'fontSize': '14px'}}}%%
flowchart LR
    Client(["🌐 Client / Người dùng"])

    subgraph NginxHost ["🖥️ Máy chủ Nginx"]
        direction TB
        Port80["<b>Port 80 (Server chính)</b><br/>Nhận Request & Kích hoạt Mirror"]
        Port8088["<b>Port 8088 (127.0.0.1)</b><br/>Hứng bản sao & Xử lý nội bộ"]

        Port80 -.->|"Nhân bản (/mirror)"| Port8088
    end

    Backend[("🗄️ Backend Server<br/>192.168.88.100:8080")]

    Client ==>|"1. HTTP Request"| Port80
    Port80 ==>|"2. Proxy chính"| Backend

    %% Bảng màu hiện đại
    style Client fill:#f8fafc,stroke:#64748b,stroke-width:2px,color:#0f172a
    style NginxHost fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,stroke-dasharray: 4 4,color:#14532d
    style Port80 fill:#16a34a,stroke:#15803d,stroke-width:2px,color:#ffffff
    style Port8088 fill:#0284c7,stroke:#0369a1,stroke-width:2px,color:#ffffff
    style Backend fill:#1e293b,stroke:#0f172a,stroke-width:2px,color:#f8fafc
```


```console
# 1. Server chính (Port 80): Nhận Request & Kích hoạt Mirror
server {
    listen 80;
    server_name _;

    location / {
        # Kích hoạt nhân bản cả Header và Body sang location nội bộ /mirror
        mirror /mirror;
        mirror_request_body on;

        # Luồng 2: Proxy chính tới Backend Server
        proxy_pass http://192.168.88.100:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Location nội bộ xử lý nhánh nhân bản (/mirror)
    location = /mirror {
        internal;

        # Đẩy bản sao sang Port 8088 (127.0.0.1) trên cùng máy chủ Nginx
        proxy_pass http://127.0.0.1:8088$request_uri;
        proxy_http_version 1.1;
        proxy_set_header Connection "";

        # Giữ nguyên thông tin gốc của Client để cổng 8088 ghi log/phân tích
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Original-URI $request_uri;

        # Timeout ngắn để đảm bảo nhánh mirror không bao giờ làm chậm luồng chính
        proxy_connect_timeout 200ms;
        proxy_read_timeout    500ms;
        proxy_send_timeout    500ms;
        proxy_ignore_client_abort on;
    }
}

# 2. Server nội bộ (Port 8088): Hứng bản sao & Xử lý nội bộ
server {
    listen 127.0.0.1:8088;
    server_name _;

    # Ghi nhận riêng toàn bộ lưu lượng được nhân bản
    access_log /var/log/nginx/mirror_access.log;

    location / {
        # Trả về 200 OK để kết thúc nhánh mirror (hoặc proxy tiếp sang WAF/tool kiểm thử tại đây)
        return 200 "MIRROR_OK\n";
    }
}

```

> internal: chỉ cho phép nội bộ nginx gọi. Không cho người dùng ngoài gọi vào và trả về 404.


-----
Refer: https://dev.to/oivoodoo/traffic-mirroring-by-nginx-mirror-module-2i8j


---
---

# Phần 2: Nginx Traffic Mirroring sang OWASP CRS WAF (Docker Compose)

## 2.1. Sơ đồ luồng hoạt động (Mermaid Flow)
Kiến trúc nhân bản lưu lượng thụ động (Shadow WAF): người dùng thật luôn nhận phản hồi trực tiếp từ ứng dụng gốc không độ trễ, trong khi bản sao lưu lượng (gồm cả Header & Body) được đẩy sang container OWASP CRS để rà quét tấn công và ghi nhận toàn bộ bằng chứng vào `audit.log`.

```mermaid
flowchart LR
    Client([Client / Attacker]) -->|1. HTTP Request + Body| MainNginx[Nginx Main Proxy<br/>Port 80]

    %% Luồng chính phục vụ người dùng thật
    MainNginx -->|2a. Forward traffic thật| RealBackend[Real Backend App<br/>Port 3000]
    RealBackend -->|3a. Response thật| MainNginx
    MainNginx -->|4. Trả kết quả bình thường<br/>Không gián đoạn| Client

    %% Luồng nhân bản (Mirror) kiểm tra tấn công thụ động
    MainNginx -.->|2b. Mirror Subrequest<br/>/_waf_mirror + Body| WAF[Container OWASP CRS<br/>Port 8080]

    subgraph Docker_WAF [Container: crs-waf-mirror]
        direction TB
        WAF --> CheckCRS{Quét luật<br/>ModSecurity CRS}
        CheckCRS -->|Phát hiện tấn công<br/>SQLi / XSS / RCE...| BlockWAF[Chặn 403 nội bộ<br/>& Ghi Audit Log JSON]
        CheckCRS -->|Request sạch| DummySink[Dummy Sink Server<br/>127.0.0.1:8081]
        DummySink -->|200 MIRROR_OK| WAF
    end

    BlockWAF -->|Mount Volume| HostLog[(./waf-logs/audit.log)]
    WAF -.->|5. Bỏ qua phản hồi<br/>từ nhánh mirror| MainNginx

    style MainNginx fill:#009639,color:#fff,stroke:#006622
    style RealBackend fill:#2b5b84,color:#fff,stroke:#1d3f5e
    style WAF fill:#d9534f,color:#fff,stroke:#a94442
    style DummySink fill:#5bc0de,color:#000,stroke:#31b0d5
    style HostLog fill:#f0ad4e,color:#000,stroke:#eea236
```

---

## 2.2. Cấu trúc thư mục dự án
```text
waf-mirror/
├── docker-compose.yml     # Khởi chạy Nginx Proxy + Container OWASP CRS
├── nginx-mirror.conf      # Cấu hình nhân bản lưu lượng (mirror_request_body on)
├── dummy_sink.conf        # Server giả lập hứng request sạch bên trong container WAF
└── waf-logs/              # Thư mục lưu audit.log định dạng JSON
```

---

## 2.3. File `docker-compose.yml` (Full Request/Response Header & Body Log)
Sử dụng trực tiếp image chính thức `owasp/modsecurity-crs:4-nginx` với các cờ `SEC_AUDIT_LOG_PARTS=ABCEFHZ` và `SEC_RESPONSE_BODY_ACCESS=On` để ghi đầy đủ **Request Header (`B`), Request Body (`C`), Response Body (`E`), Response Header (`F`) và danh sách luật CRS kích hoạt (`H`)**.

```yaml
services:
  # 1. Nginx chính nhận traffic thật và mirror sang WAF
  nginx-proxy:
    image: nginx:alpine
    container_name: nginx-main-proxy
    ports:
      - "80:80"
    volumes:
      - ./nginx-mirror.conf:/etc/nginx/conf.d/default.conf:ro
    extra_hosts:
      - "host.docker.internal:host-gateway"
    depends_on:
      - crs-waf
    networks:
      - mirror-net
    restart: unless-stopped

  # 2. Container OWASP Core Rule Set kiểm tra tấn công thụ động
  crs-waf:
    image: owasp/modsecurity-crs:4-nginx
    container_name: crs-waf-mirror
    environment:
      - PARANOIA=2
      - ANOMALY_INBOUND=5
      - ANOMALY_OUTBOUND=4
      - SEC_RULE_ENGINE=On

      # --- CẤU HÌNH GHI FULL LOG HEADER & BODY (REQUEST + RESPONSE) ---
      # Đổi thành 'On' nếu muốn log cả request sạch; 'RelevantOnly' chỉ log request nghi ngờ/tấn công
      - SEC_AUDIT_ENGINE=RelevantOnly
      - SEC_AUDIT_LOG_FORMAT=JSON
      - SEC_AUDIT_LOG=/var/log/modsecurity/audit.log
      # Ghi đủ: A(Info), B(Req Header), C(Req Body), E(Res Body), F(Res Header), H(CRS Rules), Z(End)
      - SEC_AUDIT_LOG_PARTS=ABCEFHZ
      # Bật đọc Request Body & Response Body (giới hạn 1MB mỗi chiều)
      - SEC_REQUEST_BODY_ACCESS=On
      - SEC_REQUEST_BODY_LIMIT=1048576
      - SEC_RESPONSE_BODY_ACCESS=On
      - SEC_RESPONSE_BODY_LIMIT=1048576
      - SEC_RESPONSE_BODY_MIME_TYPE=text/plain text/html text/xml application/json application/xml

      # Trỏ backend nội bộ của WAF về server giả lập cổng 8081
      - BACKEND=http://127.0.0.1:8081
    volumes:
      - ./dummy_sink.conf:/etc/nginx/conf.d/dummy_sink.conf:ro
      - ./waf-logs:/var/log/modsecurity
    networks:
      - mirror-net
    restart: unless-stopped

networks:
  mirror-net:
    driver: bridge
```

---

## 2.4. File `nginx-mirror.conf`
```nginx
upstream real_backend {
    # Thay bằng địa chỉ ứng dụng thật của bạn
    server host.docker.internal:3000;
    keepalive 32;
}

upstream waf_mirror_backend {
    server crs-waf:8080;
    keepalive 16;
}

server {
    listen 80;
    server_name _;

    location / {
        # Nhân bản cả header và body sang WAF
        mirror /_waf_mirror;
        mirror_request_body on;

        # Chuyển tiếp lưu lượng chính tới ứng dụng thật
        proxy_pass http://real_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location = /_waf_mirror {
        internal;

        proxy_pass http://waf_mirror_backend$request_uri;
        proxy_http_version 1.1;
        proxy_set_header Connection "";

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Original-URI $request_uri;

        # Timeout ngắn để đảm bảo WAF không bao giờ làm chậm luồng chính
        proxy_connect_timeout 200ms;
        proxy_read_timeout    500ms;
        proxy_send_timeout    500ms;
        proxy_ignore_client_abort on;
    }
}
```

---

## 2.5. File `dummy_sink.conf`
```nginx
server {
    listen 127.0.0.1:8081;
    location / {
        access_log off;
        return 200 "MIRROR_OK";
    }
}
```

---

## 2.6. Script khởi tạo nhanh & Kiểm thử phát hiện tấn công

### Tạo nhanh toàn bộ thư mục và file cấu hình
```bash
mkdir -p waf-mirror/waf-logs && cd waf-mirror
sudo chown -R 101:101 waf-logs

# Khởi chạy hệ thống
docker compose up -d
```

### Gửi thử payload tấn công và kiểm tra log chi tiết
```bash
# 1. Test tấn công SQL Injection qua POST JSON kèm Header tùy chỉnh
curl -X POST "http://localhost/api/login"   -H "Content-Type: application/json"   -H "X-Custom-Attacker: test-header"   -d '{"username": "admin''' OR 1=1--", "password": "123"}'

# 2. Test tấn công XSS qua Query String
curl "http://localhost/?q=<script>alert(1)</script>"

# 3. Trích xuất đầy đủ Header & Body của Request/Response từ audit.log bằng jq
tail -n 1 waf-logs/audit.log | jq '{
  client_ip: .transaction.client_ip,
  request_headers: .transaction.request.headers,
  request_body: .transaction.request.body,
  response_status: .transaction.response.http_code,
  response_headers: .transaction.response.headers,
  response_body: .transaction.response.body,
  matched_rules: [.transaction.messages[].details.ruleId]
}'
```

