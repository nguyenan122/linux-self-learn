# mTLS. Vị trí nginx as client gọi sang 1 backend https khác. 


Quy trình hoạt động (Bắt tay mTLS - mTLS Handshake)

```mermaid
sequenceDiagram
    autonumber
    actor Client as Máy khách (Client)
    participant Server as Máy chủ (Nginx Server)

    Note over Client, Server: Giai đoạn 1: Khởi tạo & Xác thực Máy chủ
    Client->>Server: 1. Client Hello (Yêu cầu kết nối HTTPS)
    Server-->>Client: 2. Server Hello + server.crt + Certificate Request (Đòi chứng chỉ Client)
    Note right of Client: 3. Kiểm tra server.crt<br/>bằng ca.crt

    Note over Client, Server: Giai đoạn 2: Xác thực Máy khách
    Client->>Server: 4. Gửi client.crt + Chữ ký số (tạo từ client.key)
    Note left of Server: 5. Kiểm tra client.crt<br/>bằng ca.crt

    alt Chứng chỉ Client hợp lệ (SUCCESS)
        Server-->>Client: 6. Xác nhận thành công & Trao đổi khóa phiên (Session Key)
        Note over Client, Server: Kênh truyền mã hóa hai chiều được thiết lập
        Client->>Server: Gửi dữ liệu đã mã hóa (HTTP Request)
        Server-->>Client: Trả về tài nguyên (200 OK)
    else Chứng chỉ thiếu hoặc không hợp lệ
        Server-->>Client: Ngắt kết nối hoặc trả về lỗi 403 Forbidden
    end
```


```console
#config mẫu
server {
    listen 80;
    server_name https://example.com;

    location / {
        # Địa chỉ Backend yêu cầu mTLS (bắt buộc dùng https://)
        proxy_pass https://internal.local;

        # 1. Bộ chứng chỉ của Nginx để xuất trình cho Backend (Client Cert)
        proxy_ssl_certificate     /etc/nginx/cert/client.crt;
        proxy_ssl_certificate_key /etc/nginx/cert/client.key;

        # 2. Xác minh chứng chỉ của Backend (Server Cert)
        proxy_ssl_trusted_certificate /etc/nginx/cert/ca.crt;
        proxy_ssl_verify              on;
        proxy_ssl_verify_depth        2;

        # 3. Tối ưu hóa SNI và tái sử dụng phiên TLS (giảm độ trễ bắt tay)
        proxy_ssl_server_name on;
        proxy_ssl_name        backend.internal.local;
        proxy_ssl_session_reuse on;

        # Các header chuyển tiếp thông thường
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}

```
