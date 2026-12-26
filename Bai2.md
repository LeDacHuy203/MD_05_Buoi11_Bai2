# BÀI 2 — ĐỊNH TUYẾN REQUEST ĐẾN API GATEWAY (PATH-BASED ROUTING)

**Môi trường thực hành:** Ubuntu (WSL2), Nginx 1.28.3. Frontend React (Vite) chạy tại `127.0.0.1:3000`; API Gateway (bản giả lập bằng Python, trả về thông tin request nhận được) chạy tại `127.0.0.1:8080`.

---

## 1. Mô hình

```
                         ┌── /api/*  ─────────► API Gateway  127.0.0.1:8080
Client ──► Nginx :80 ────┤
                         └── /, /about, ... ──► Frontend     127.0.0.1:3000
```

**Path-based routing:** Nginx dựa vào **đường dẫn (URI)** của request để quyết định chuyển tới backend nào. Frontend và API dùng **chung một domain, một port (80)**, nên trình duyệt coi là cùng origin: không phát sinh lỗi CORS, cookie/session dùng chung, chỉ cần mở port 80/443 ra Internet.

---

## 2. Cấu hình Nginx

**File:** `/etc/nginx/sites-available/default` (đã bật bằng symlink sang `/etc/nginx/sites-enabled/default`)

```nginx
# Chỉ gửi "Connection: upgrade" khi client thực sự xin nâng cấp WebSocket
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name localhost domain.com;

    access_log /var/log/nginx/ecommerce_access.log;
    error_log  /var/log/nginx/ecommerce_error.log;

    # ===== Block 1: /api/* → Backend API Gateway (port 8080) =====
    location ^~ /api/ {
        proxy_pass http://127.0.0.1:8080;      # Không có "/" cuối → giữ nguyên URI /api/...

        proxy_http_version 1.1;
        proxy_set_header Host              $host;                       # Domain gốc client gọi
        proxy_set_header X-Real-IP         $remote_addr;                # IP thật của client
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;  # Chuỗi IP qua các proxy
        proxy_set_header X-Forwarded-Proto $scheme;                     # http / https

        proxy_connect_timeout 5s;
        proxy_read_timeout    30s;
        client_max_body_size  10m;
    }

    # ===== Block 2: Mọi request còn lại → Frontend React (port 3000) =====
    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;
        proxy_set_header Upgrade           $http_upgrade;               # WebSocket (Vite HMR)
        proxy_set_header Connection        $connection_upgrade;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
    }
}
```

**Áp dụng:**
```bash
sudo nginx -t && sudo service nginx reload
```

---

## 3. Giải thích cấu hình

### 3.1 Nginx chọn `location` như thế nào
1. Ưu tiên khớp chính xác `location = /path`.
2. Chọn **prefix dài nhất** khớp URI: `/api/products` khớp cả `/` và `/api/`, và `/api/` dài hơn nên được chọn. Mọi URI khác chỉ khớp `/` nên đi về Frontend.
3. Modifier `^~` làm Nginx **dừng tìm kiếm** khi prefix này khớp, không xét các `location ~ regex`. Nhờ đó, nếu sau này thêm regex cache file tĩnh (`~* \.(js|css|png)$`), request `/api/files/a.png` vẫn đi đúng vào Gateway.

### 3.2 Vì sao dùng `/api/` (có `/` cuối)
- `/apiary`, `/api-docs-page` (trang frontend) **không** khớp `/api/`, nên không bị chuyển nhầm sang Gateway.
- Request `/api` (thiếu `/`) được Nginx tự động trả `301` sang `/api/`.

### 3.3 Dấu `/` cuối trong `proxy_pass`

| Cấu hình | Client gọi | Gateway nhận |
|---|---|---|
| `proxy_pass http://127.0.0.1:8080;` *(đang dùng)* | `/api/products?page=2` | `/api/products?page=2` |
| `proxy_pass http://127.0.0.1:8080/;` | `/api/products?page=2` | `/products?page=2` |

API Gateway thường định nghĩa route theo `Path=/api/**`, nên cần **giữ nguyên** prefix `/api/`.

### 3.4 Ý nghĩa các header được giữ lại

| Header | Giá trị | Nếu thiếu |
|---|---|---|
| `Host` | `$host`: domain client gọi | Nginx gửi `Host: 127.0.0.1:8080`, khiến backend sinh link/redirect sai domain, CORS/OAuth2 callback lỗi |
| `X-Real-IP` | `$remote_addr`: IP client kết nối tới Nginx | Backend không biết IP thật |
| `X-Forwarded-For` | `$proxy_add_x_forwarded_for`: XFF cũ + `$remote_addr` | Backend không biết IP thật và chuỗi proxy |
| `X-Forwarded-Proto` | `$scheme` | Backend không biết request gốc là HTTPS, sinh redirect `http://` sai |

### 3.5 Lưu ý kế thừa `proxy_set_header`
`proxy_set_header` chỉ kế thừa từ cấp `server` khi trong `location` **không có** dòng `proxy_set_header` nào. Chỉ cần `location` khai báo một header (ví dụ `Upgrade`), toàn bộ header ở cấp `server` bị bỏ qua. Vì vậy cấu hình khai báo đầy đủ header **trong từng `location`**. Có thể rút gọn bằng `include proxy_params;`, file Ubuntu có sẵn chứa `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`.

---

## 4. Bẫy: Tại sao phải truyền `X-Forwarded-For`? Không truyền thì Backend thấy IP của ai?

### Trả lời
Reverse proxy **không chuyển tiếp kết nối của client**. Nginx **mở một kết nối TCP mới** từ chính nó tới backend. Ở tầng TCP, backend chỉ thấy đầu bên kia là **Nginx, `127.0.0.1`**. IP thật của client chỉ Nginx biết (`$remote_addr`), nên phải được ghi vào header `X-Forwarded-For` / `X-Real-IP` để backend đọc được.

**Nếu không truyền**, backend thấy **mọi người dùng đều có IP `127.0.0.1`** (IP của Nginx). Hậu quả:
- **Rate limiting / chống brute-force:** chặn một IP là chặn **toàn bộ** người dùng.
- **Audit log, điều tra bảo mật:** không truy được ai thực hiện giao dịch.
- **Chống gian lận, Geo-IP:** dữ liệu sai hoàn toàn.
- **Whitelist IP cho trang quản trị:** `127.0.0.1` thường được tin cậy, nên có thể vô tình **mở cho tất cả**.

### `X-Real-IP` và `X-Forwarded-For` khác nhau ở đâu?
- `X-Real-IP`: **một** IP, là bên kết nối trực tiếp tới Nginx.
- `X-Forwarded-For`: **chuỗi** IP `client, proxy1, proxy2, ...`. Mỗi proxy nối thêm IP mà nó nhận được, phù hợp khi có nhiều lớp (CDN → Load Balancer → Nginx → Gateway → Service).

---

## 5. Minh chứng thực hành

### 5.1 Các tiến trình đang lắng nghe và cấu hình đang hoạt động
```text
$ ss -ltn | grep -E ':(3000|8080)'
LISTEN 0      5           127.0.0.1:8080      0.0.0.0:*
LISTEN 0      511         127.0.0.1:3000      0.0.0.0:*

$ grep -nE 'location|proxy_pass' /etc/nginx/sites-enabled/*
16:    location ^~ /api/ {
17:        proxy_pass http://127.0.0.1:8080;
31:    location / {
32:        proxy_pass http://127.0.0.1:3000;
```

### 5.2 Kiểm tra định tuyến
```text
$ for p in / /about /products /apiary /api/products; do ... curl -w '%{http_code} %{content_type}' ...; done
/              200 text/html
/about         200 text/html
/products      200 text/html
/apiary        200 text/html
/api/products  200 application/json; charset=utf-8

$ curl -sI http://localhost/api
HTTP/1.1 301 Moved Permanently
Location: http://localhost/api/
```
- `/`, `/about`, `/products` → Frontend (`text/html`).
- `/apiary` → Frontend: chứng minh `location /api/` không khớp nhầm.
- `/api/products` → Gateway (`application/json`).

### 5.3 Gateway nhận đúng URI và header
```text
$ curl -s 'http://localhost/api/products?page=2'
{
  "service": "mock-api-gateway:8080",
  "method": "GET",
  "path_received": "/api/products?page=2",
  "tcp_peer_ip": "127.0.0.1",
  "headers": {
    "Host": "localhost",
    "X-Real-IP": "::1",
    "X-Forwarded-For": "::1",
    "X-Forwarded-Proto": "http",
    ...
  }
}
```
URI được giữ nguyên `/api/products?page=2`. Header `Host` và `X-Real-IP` được truyền đúng (`::1` là IPv6 loopback vì client gọi từ chính máy chủ).

### 5.4 Chứng minh câu bẫy: client từ máy khác (Windows → Nginx trong WSL)
```text
PS> curl.exe -s http://172.23.178.180/api/whoami
{
  "path_received": "/api/whoami",
  "tcp_peer_ip": "127.0.0.1",              ← IP kết nối TCP tới backend = Nginx
  "headers": {
    "Host": "172.23.178.180",
    "X-Real-IP": "172.23.176.1",           ← IP thật của client (máy Windows)
    "X-Forwarded-For": "172.23.176.1",
    "X-Forwarded-Proto": "http",
    ...
  }
}
```

### 5.5 Request đến backend không có header forward: chỉ còn IP 127.0.0.1
```text
$ curl -s http://127.0.0.1:8080/api/orders
{
  "path_received": "/api/orders",
  "tcp_peer_ip": "127.0.0.1",
  "headers": {
    "Host": "127.0.0.1:8080",
    "User-Agent": "curl/8.18.0",
    "Accept": "*/*"
  }
}
```

**Nhận xét:**
- Ở 5.4, kết nối TCP tới backend **luôn đến từ `127.0.0.1`** (Nginx). IP thật `172.23.176.1` của client **chỉ tồn tại trong header** `X-Real-IP` / `X-Forwarded-For` do Nginx thêm vào.
- Ở 5.5, khi request không mang các header này, thông tin duy nhất backend có là `127.0.0.1`, và `Host` cũng là `127.0.0.1:8080`. Nếu Nginx không truyền header, backend chỉ còn thông tin này: mọi người dùng đều là `127.0.0.1`.

---

## 6. Mở rộng: Rủi ro giả mạo `X-Forwarded-For`

```text
PS> curl.exe -s -H "X-Forwarded-For: 6.6.6.6" http://172.23.178.180/api/orders
    "X-Real-IP": "172.23.176.1",
    "X-Forwarded-For": "6.6.6.6, 172.23.176.1",
```
Client có thể tự gửi XFF giả (`6.6.6.6`), và `$proxy_add_x_forwarded_for` **nối thêm** IP thật vào sau. Nếu backend lấy phần tử **đầu tiên** của XFF, kẻ tấn công có thể giả IP để vượt rate limit hoặc whitelist.

**Biện pháp:**
- Backend chỉ tin XFF từ **proxy tin cậy** và lấy IP **bên phải nhất không thuộc danh sách proxy tin cậy**. Với Spring Boot: `server.forward-headers-strategy: native` kết hợp `server.tomcat.remoteip.internal-proxies`.
- Nếu Nginx là lớp **ngoài cùng** tiếp xúc Internet: ghi đè thay vì nối, `proxy_set_header X-Forwarded-For $remote_addr;`.
- Chỉ cho backend lắng nghe `127.0.0.1` / mạng nội bộ (như bài này) để không ai gọi thẳng 8080 kèm header giả.
