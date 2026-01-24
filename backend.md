# 📋 BACKEND DEVELOPER LEARNING CHECKLIST

## 1️⃣ Nền tảng hệ thống & máy tính

### 🔹 Hệ điều hành (Linux)

**Process & Thread**
- [ ] Process là gì? Vòng đời của process (created, running, waiting, terminated)
- [ ] Thread là gì? Khác gì với process?
- [ ] Multi-threading vs Multi-processing
- [ ] Context switching
- [ ] Lệnh: `ps aux`, `top`, `htop`, `pgrep`, `pidof`
- [ ] Parent process vs Child process (fork)
- [ ] Zombie process và cách xử lý

**Memory Management**
- [ ] Stack vs Heap - khác nhau như thế nào?
- [ ] Stack: lưu gì? (local variables, function calls)
- [ ] Heap: lưu gì? (dynamic allocation)
- [ ] Memory leak là gì và cách phát hiện
- [ ] Swap memory - khi nào dùng?
- [ ] Virtual memory
- [ ] Lệnh: `free -h`, `vmstat`, `cat /proc/meminfo`

**File System**
- [ ] Cấu trúc thư mục Linux: `/etc`, `/var`, `/home`, `/tmp`, `/usr`
- [ ] Absolute path vs Relative path
- [ ] Hard link vs Soft link (symbolic link)
- [ ] Inode là gì?
- [ ] Lệnh: `ls`, `cd`, `pwd`, `find`, `locate`, `df`, `du`
- [ ] Mount/Unmount filesystem

**Permission**
- [ ] User, Group, Others
- [ ] Read (r=4), Write (w=2), Execute (x=1)
- [ ] `chmod 755` nghĩa là gì?
- [ ] `chmod +x` vs `chmod u+x`
- [ ] `chown user:group file`
- [ ] SUID, SGID, Sticky bit
- [ ] `umask`

**Signals**
- [ ] Signal là gì? Dùng để làm gì?
- [ ] SIGTERM (15) vs SIGKILL (9) - khác nhau ra sao?
- [ ] SIGINT (Ctrl+C), SIGHUP
- [ ] `kill -l` - list các signal
- [ ] `kill PID` vs `kill -9 PID`
- [ ] `trap` - bắt signal trong script
- [ ] Graceful shutdown là gì?

**Service & Daemon**
- [ ] Daemon process là gì?
- [ ] systemd vs init
- [ ] `systemctl start/stop/restart/status service`
- [ ] `systemctl enable/disable service`
- [ ] Viết service file cơ bản (.service)
- [ ] Log của service: `journalctl -u service_name`
- [ ] Background process: `&`, `nohup`, `screen`, `tmux`

---

### 🔹 Networking

**TCP vs UDP**
- [ ] TCP: Connection-oriented, reliable, có handshake
- [ ] UDP: Connectionless, unreliable, nhanh
- [ ] 3-way handshake (SYN, SYN-ACK, ACK)
- [ ] 4-way termination
- [ ] Khi nào dùng TCP? Khi nào dùng UDP?
- [ ] Port number: Well-known (0-1023), Registered (1024-49151)

**IP & DNS**
- [ ] IPv4 vs IPv6
- [ ] Private IP vs Public IP
- [ ] Subnet mask, CIDR notation (192.168.1.0/24)
- [ ] DNS: Domain → IP
- [ ] DNS record types: A, AAAA, CNAME, MX, TXT
- [ ] DNS resolution process
- [ ] Lệnh: `ping`, `traceroute`, `nslookup`, `dig`, `host`

**HTTP/HTTPS**
- [ ] HTTP là gì? Request-Response model
- [ ] HTTP methods: GET, POST, PUT, PATCH, DELETE, OPTIONS, HEAD
- [ ] HTTP version: 1.0, 1.1, 2.0, 3.0 - khác nhau gì?
- [ ] HTTPS = HTTP + TLS/SSL
- [ ] Certificate, Public key, Private key
- [ ] Man-in-the-middle attack

**Request & Response**
- [ ] Cấu trúc HTTP Request: Method, URL, Headers, Body
- [ ] Cấu trúc HTTP Response: Status code, Headers, Body
- [ ] Query string vs Request body
- [ ] Form-data vs JSON payload
- [ ] Content-Type header

**Status Code**
- [ ] 2xx - Success: 200 OK, 201 Created, 204 No Content
- [ ] 3xx - Redirect: 301 Moved Permanently, 302 Found, 304 Not Modified
- [ ] 4xx - Client Error: 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests
- [ ] 5xx - Server Error: 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable

**Connection Management**
- [ ] Keep-Alive - tái sử dụng connection
- [ ] Connection pool
- [ ] Timeout: connection timeout vs read timeout
- [ ] Retry mechanism
- [ ] Exponential backoff

---

## 2️⃣ Kiến thức Web

### 🔹 HTTP nâng cao

**Headers**
- [ ] Request headers quan trọng: User-Agent, Accept, Authorization, Content-Type
- [ ] Response headers: Content-Type, Content-Length, Set-Cookie
- [ ] Custom headers: X-Request-ID, X-Forwarded-For
- [ ] Content negotiation (Accept-Language, Accept-Encoding)

**Cookie vs Session**
- [ ] Cookie: lưu ở client, gửi kèm mỗi request
- [ ] Session: lưu ở server, cookie chỉ chứa session ID
- [ ] Cookie attributes: Domain, Path, Expires, HttpOnly, Secure, SameSite
- [ ] Session storage: in-memory, Redis, database
- [ ] Session expiration & sliding expiration

**CORS**
- [ ] Same-Origin Policy là gì?
- [ ] CORS: Cross-Origin Resource Sharing
- [ ] Preflight request (OPTIONS)
- [ ] Headers: Access-Control-Allow-Origin, Access-Control-Allow-Methods
- [ ] Credentials trong CORS
- [ ] Khi nào cần CORS? Khi nào không?

**Cache-Control**
- [ ] Client-side cache vs Server-side cache
- [ ] Cache-Control directives: public, private, no-cache, no-store, max-age
- [ ] ETag & If-None-Match
- [ ] Last-Modified & If-Modified-Since
- [ ] Stale-while-revalidate

**Idempotent**
- [ ] Idempotent là gì?
- [ ] Methods nào idempotent? GET, PUT, DELETE
- [ ] POST không idempotent - tại sao?
- [ ] Ý nghĩa trong retry logic

**RESTful API**
- [ ] REST principles: Stateless, Client-Server, Cacheable, Uniform Interface
- [ ] Resource-based URL: `/users/123` vs `/getUser?id=123`
- [ ] HTTP methods mapping CRUD
- [ ] HATEOAS (optional nhưng nên biết)
- [ ] API versioning: `/v1/users`, header-based

---

### 🔹 Authentication & Authorization

**Auth vs AuthZ**
- [ ] Authentication: Xác thực "bạn là ai?"
- [ ] Authorization: Phân quyền "bạn được làm gì?"
- [ ] Luôn cần AuthN trước AuthZ

**Session-based Authentication**
- [ ] Login → tạo session → lưu session ID vào cookie
- [ ] Server lưu session data
- [ ] Pros: dễ revoke, server control
- [ ] Cons: khó scale (sticky session), tốn memory

**Token-based Authentication (JWT)**
- [ ] JWT structure: Header.Payload.Signature
- [ ] Stateless - không cần lưu server
- [ ] Access token: short-lived (15 phút - 1 giờ)
- [ ] Pros: dễ scale, không cần session storage
- [ ] Cons: khó revoke, token size lớn
- [ ] Verify signature với secret key

**OAuth2**
- [ ] OAuth2 flow: Authorization Code, Implicit, Client Credentials
- [ ] Roles: Resource Owner, Client, Authorization Server, Resource Server
- [ ] Login with Google/Facebook hoạt động thế nào?
- [ ] Scope & permission
- [ ] OAuth2 vs OpenID Connect (OIDC)

**Refresh Token**
- [ ] Tại sao cần refresh token?
- [ ] Access token + Refresh token pattern
- [ ] Refresh token: long-lived, lưu database
- [ ] Token rotation strategy
- [ ] Revoke refresh token khi logout

**RBAC & ABAC**
- [ ] RBAC (Role-Based Access Control): User → Role → Permission
- [ ] Ví dụ: Admin, Editor, Viewer
- [ ] ABAC (Attribute-Based Access Control): dựa vào attributes
- [ ] So sánh RBAC vs ABAC - khi nào dùng cái nào?

---

## 3️⃣ Database

### 🔹 Database Fundamentals

**ACID**
- [ ] Atomicity: All or nothing
- [ ] Consistency: Dữ liệu luôn hợp lệ
- [ ] Isolation: Transaction độc lập
- [ ] Durability: Dữ liệu đã commit không mất

**Transaction**
- [ ] BEGIN, COMMIT, ROLLBACK
- [ ] Khi nào cần transaction?
- [ ] Transaction trong code (begin, try-commit, catch-rollback)
- [ ] Nested transaction, savepoint

**Isolation Level**
- [ ] Read Uncommitted
- [ ] Read Committed (default ở nhiều DB)
- [ ] Repeatable Read
- [ ] Serializable
- [ ] Dirty Read, Non-repeatable Read, Phantom Read
- [ ] Trade-off: isolation level cao = performance thấp

**Lock & Deadlock**
- [ ] Optimistic lock vs Pessimistic lock
- [ ] Row-level lock vs Table-level lock
- [ ] Shared lock vs Exclusive lock
- [ ] Deadlock: 2 transaction chờ nhau
- [ ] Phát hiện & xử lý deadlock
- [ ] `SELECT ... FOR UPDATE`

**Index**
- [ ] Index tăng tốc SELECT, làm chậm INSERT/UPDATE
- [ ] B-Tree index (default, dùng cho range query)
- [ ] Hash index (dùng cho equality check)
- [ ] Unique index
- [ ] Composite index (multi-column)
- [ ] Khi nào nên tạo index?
- [ ] Index trên foreign key

**Query Plan & EXPLAIN**
- [ ] `EXPLAIN` query - đọc execution plan
- [ ] Sequential scan vs Index scan
- [ ] Nested loop, Hash join, Merge join
- [ ] Query optimization: tìm slow query, tối ưu
- [ ] N+1 query problem

---

### 🔹 So sánh các loại Database

**Relational Database (SQL)**
- [ ] PostgreSQL, MySQL, SQL Server
- [ ] Schema cố định, ACID
- [ ] Khi nào dùng: data có quan hệ, cần consistency
- [ ] Normalization (1NF, 2NF, 3NF)
- [ ] JOIN, Foreign key

**NoSQL: Key-Value**
- [ ] Redis, Memcached
- [ ] Siêu nhanh, in-memory
- [ ] Dùng cho: cache, session, counter, queue
- [ ] Data structure: string, list, set, hash, sorted set

**NoSQL: Document**
- [ ] MongoDB, CouchDB
- [ ] Lưu JSON/BSON
- [ ] Schema linh hoạt
- [ ] Khi nào dùng: schema thay đổi nhiều, nested data

**NoSQL: Column-family**
- [ ] Cassandra, HBase
- [ ] Dùng cho: big data, time-series
- [ ] Write-heavy workload
- [ ] Eventual consistency

**Khi nào dùng cái nào?**
- [ ] SQL: transaction, consistency, complex query
- [ ] NoSQL: scalability, flexibility, speed

---

## 4️⃣ System Design

**Scalability**
- [ ] Vertical scaling (scale up) vs Horizontal scaling (scale out)
- [ ] Stateless application để dễ scale
- [ ] Database scaling: replication, sharding

**Load Balancing**
- [ ] Load balancer: phân tải request
- [ ] Algorithm: Round robin, Least connection, IP hash
- [ ] Health check
- [ ] Layer 4 (TCP) vs Layer 7 (HTTP) load balancer

**Stateless vs Stateful**
- [ ] Stateless: mỗi request độc lập, dễ scale
- [ ] Stateful: giữ state, khó scale (cần sticky session)
- [ ] Làm thế nào để chuyển stateful → stateless?

**Cache**
- [ ] Cache-aside pattern
- [ ] Write-through vs Write-back
- [ ] Cache invalidation strategy
- [ ] Redis cho application cache
- [ ] CDN cho static content
- [ ] Cache stampede problem

**Message Queue**
- [ ] Async processing, decouple services
- [ ] Kafka, RabbitMQ, AWS SQS
- [ ] Producer-Consumer pattern
- [ ] At-least-once vs At-most-once vs Exactly-once delivery
- [ ] Dead letter queue

**Rate Limiting**
- [ ] Giới hạn số request/user hoặc /IP
- [ ] Algorithm: Token bucket, Leaky bucket, Fixed window
- [ ] Distributed rate limiting (Redis)
- [ ] Response: 429 Too Many Requests

**Circuit Breaker**
- [ ] Ngăn chặn cascade failure
- [ ] State: Closed, Open, Half-Open
- [ ] Timeout & retry với circuit breaker
- [ ] Fallback mechanism

**Monolith vs Microservices**
- [ ] Monolith: 1 codebase, deploy 1 lần
- [ ] Microservices: nhiều service nhỏ, deploy độc lập
- [ ] Trade-off: complexity vs scalability
- [ ] Service discovery, API gateway
- [ ] Khi nào nên dùng microservices?

---

## 5️⃣ DevOps cơ bản

### 🔹 Deployment

**CI/CD**
- [ ] CI (Continuous Integration): merge code thường xuyên, auto test
- [ ] CD (Continuous Deployment): auto deploy lên production
- [ ] Pipeline: Code → Build → Test → Deploy
- [ ] Tool: GitHub Actions, GitLab CI, Jenkins

**Build - Test - Deploy**
- [ ] Build: compile code, tạo artifact
- [ ] Test: unit test, integration test
- [ ] Deploy: đưa code lên server
- [ ] Rollback khi deploy lỗi

**Environment**
- [ ] Development (dev): local hoặc dev server
- [ ] Staging: giống production, dùng test trước khi release
- [ ] Production (prod): server thật, user dùng
- [ ] Environment variables, config khác nhau

---

### 🔹 Container & Cloud

**Docker**
- [ ] Container vs VM
- [ ] Dockerfile: instruction để build image
- [ ] Image vs Container
- [ ] `docker build`, `docker run`, `docker ps`, `docker logs`
- [ ] Docker Compose: chạy multi-container
- [ ] Volume: persist data
- [ ] Network: container giao tiếp nhau

**Kubernetes (K8s)**
- [ ] Container orchestration
- [ ] Pod, Deployment, Service
- [ ] ReplicaSet: đảm bảo số lượng pod
- [ ] Auto-scaling
- [ ] Rolling update, rollback

**Cloud cơ bản**
- [ ] VM (Virtual Machine): EC2 (AWS), Compute Engine (GCP)
- [ ] Object storage: S3 (AWS), Cloud Storage (GCP)
- [ ] Managed Database: RDS, Cloud SQL
- [ ] Serverless: Lambda, Cloud Functions
- [ ] Region, Availability Zone

---

## 6️⃣ Security

**SQL Injection**
- [ ] Tấn công thế nào?
- [ ] Phòng chống: dùng Prepared Statement/Parameterized Query
- [ ] ORM có tự động chống không?
- [ ] Input validation

**XSS & CSRF**
- [ ] XSS (Cross-Site Scripting): inject script vào web
- [ ] Phòng chống XSS: escape output, Content-Security-Policy
- [ ] CSRF (Cross-Site Request Forgery): giả mạo request
- [ ] Phòng chống CSRF: CSRF token, SameSite cookie

**Hash Password**
- [ ] KHÔNG BAO GIỜ lưu plain-text password
- [ ] Hash one-way: không thể decrypt
- [ ] bcrypt, argon2, scrypt
- [ ] Salt: random string thêm vào password trước khi hash
- [ ] MD5, SHA1 KHÔNG an toàn cho password

**HTTPS & TLS**
- [ ] HTTPS = HTTP + TLS/SSL encryption
- [ ] Certificate từ CA (Let's Encrypt)
- [ ] Public key encryption
- [ ] TLS handshake process

**Secret Management**
- [ ] Không commit secret vào Git
- [ ] Environment variable
- [ ] Secret manager: AWS Secrets Manager, Vault
- [ ] Rotate secret định kỳ

**Principle of Least Privilege**
- [ ] Chỉ cấp quyền tối thiểu cần thiết
- [ ] Database user chỉ có quyền SELECT, không cần DROP
- [ ] Service account, không dùng root

---

## 7️⃣ Logging - Monitoring - Debug

**Logging Level**
- [ ] DEBUG: chi tiết nhất, chỉ dùng dev
- [ ] INFO: thông tin chung, flow của app
- [ ] WARN: cảnh báo, không phải lỗi nhưng cần chú ý
- [ ] ERROR: lỗi, nhưng app vẫn chạy được
- [ ] FATAL/CRITICAL: lỗi nghiêm trọng, app crash

**Structured Log**
- [ ] Log dạng JSON thay vì plain text
- [ ] Dễ parse, search, filter
- [ ] Include: timestamp, level, message, trace_id, user_id
- [ ] Tool: ELK Stack (Elasticsearch, Logstash, Kibana)

**Monitoring**
- [ ] Metrics: CPU, RAM, Disk, Network
- [ ] Application metrics: request/s, latency, error rate
- [ ] Dashboard: Grafana, Datadog, CloudWatch
- [ ] Golden signals: Latency, Traffic, Errors, Saturation

**Alert**
- [ ] Cảnh báo khi metrics vượt ngưỡng
- [ ] Alert fatigue: quá nhiều alert → bỏ qua
- [ ] On-call rotation

**Trace Request**
- [ ] Distributed tracing: theo dõi request qua nhiều service
- [ ] Trace ID, Span ID
- [ ] Tool: Jaeger, Zipkin, AWS X-Ray
- [ ] Debug performance bottleneck

---

## 8️⃣ Kiến thức nghiệp vụ & tư duy sản phẩm

**Hiểu Business Flow**
- [ ] Đọc requirement kỹ, hỏi BA/PM khi chưa rõ
- [ ] User journey: user làm gì từng bước?
- [ ] Edge case: điều gì có thể xảy ra ngoài luồng chính?

**Hiểu Use Case**
- [ ] Happy path vs Error path
- [ ] Input validation: user có thể nhập gì?
- [ ] Authorization: ai được làm hành động này?

**Event vs State**
- [ ] Event: điều gì đã xảy ra (UserRegistered, OrderPlaced)
- [ ] State: trạng thái hiện tại (User.status = active)
- [ ] Event sourcing pattern

**Data Consistency vs UX**
- [ ] Strong consistency: luôn đúng, nhưng chậm
- [ ] Eventual consistency: nhanh, nhưng có delay
- [ ] Trade-off: UX (fast response) vs correctness
- [ ] Ví dụ: số lượt like có cần chính xác 100% ngay lập tức?

**Trade-off**
- [ ] Performance vs Accuracy
- [ ] Speed vs Correctness
- [ ] Simple vs Flexible
- [ ] Monolith vs Microservices
- [ ] Không có giải pháp hoàn hảo, luôn có trade-off

---

## 9️⃣ Kỹ năng mềm

**Đọc Document**
- [ ] Official docs là nguồn tin chính xác nhất
- [ ] Đọc changelog khi update version
- [ ] Stack Overflow: kiểm tra ngày tháng, version

**Đọc Code người khác**
- [ ] Clone project → chạy thử → đọc code
- [ ] Bắt đầu từ entry point (main, index)
- [ ] Debug step-by-step để hiểu flow
- [ ] Đọc test để hiểu expected behavior

**Viết README**
- [ ] Project là gì?
- [ ] Cài đặt & chạy thế nào?
- [ ] Environment variables cần gì?
- [ ] Cấu trúc folder
- [ ] Ví dụ sử dụng

**Viết API Spec**
- [ ] Endpoint, Method, URL
- [ ] Request: headers, body, query params
- [ ] Response: status code, body structure
- [ ] Error response
- [ ] Tool: Swagger/OpenAPI, Postman

**Giao tiếp với team**
- [ ] FE: API contract, response format, error code
- [ ] QA: test case, môi trường test, data test
- [ ] BA: clarify requirement, confirm business logic
- [ ] Hỏi khi không hiểu, đừng tự đoán

---

## ✅ Lộ trình học

**Junior → Mid**
- Nắm vững 1-3 (Foundation, Web, Database)
- Hiểu 4-5 ở mức cơ bản (System Design, DevOps)
- Biết 6-7 (Security, Logging)

**Mid → Senior**
- Thành thạo 4 (System Design)
- Hiểu sâu 8-9 (Business, Soft skills)
- Có thể design hệ thống từ đầu

**Tip học hiệu quả:**
- ✅ Học theo project thực tế
- ✅ Code một feature nhỏ, apply kiến thức vừa học
- ✅ Đọc code của người khác
- ✅ Viết blog ghi lại những gì học được
