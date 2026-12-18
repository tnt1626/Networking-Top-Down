# Chương 2 — Application Layer

> **Câu hỏi trung tâm:** Ứng dụng tìm đối tác, gửi thông điệp và tổ chức dịch vụ trên Internet như thế nào?

**Mục tiêu:** giải thích socket và client/server; phân tích HTTP, DNS, email, P2P và CDN; tính RTT và thời gian phân phối dữ liệu.

## 2.1. Principles of network applications

Ứng dụng mạng gồm các process chạy ở end systems. Hai process trao đổi message qua socket; router lõi không cần chạy logic ứng dụng.

- **Client-server:** server cung cấp dịch vụ ở địa chỉ/port có thể tìm tới; client chủ động gửi yêu cầu. Ví dụ Web.
- **Peer-to-peer (P2P):** peer vừa yêu cầu vừa cung cấp dữ liệu cho peer khác. Khả năng upload có thể tăng khi số peer tăng; discovery, bảo mật và churn phức tạp hơn.
- **Socket:** giao diện giữa ứng dụng và transport. Một địa chỉ IP nhận diện interface/host ở network; port giúp transport đưa dữ liệu tới process/socket thích hợp.

Yêu cầu ứng dụng khác nhau: reliability (file, giao dịch), throughput (video), timing (thoại), security. TCP cung cấp byte stream tin cậy, có flow/congestion control; UDP gửi datagram best-effort, không mặc định có các cơ chế đó. Không giao thức nào mặc định bảo đảm deadline cứng.

Một application-layer protocol quy định loại message, cú pháp, ngữ nghĩa, cách trao đổi. HTTP là protocol; browser và web server là chương trình thực thi protocol.

## 2.2. HTTP và Web

Web page gồm tài liệu HTML và các object tham chiếu (ảnh, CSS, JS). URL xác định cách và nơi lấy tài nguyên, ví dụ:
`https://example.net:443/docs/index.html?lang=vi`.

HTTP dựa trên mô hình request/response. HTTP **stateless** ở cấp protocol: mỗi request có thể được xử lý độc lập; ứng dụng có thể lưu session bằng cookie/token/database.

![HTTP request-response trên kết nối TCP](../assets/02-http.png)

### Message HTTP/1.1 (ví dụ tự tạo)

```http
GET /docs/index.html HTTP/1.1
Host: example.net
Accept: text/html
Connection: keep-alive

```

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 12

Hello, Web!
```

(Body thực tế 12 byte nếu có ký tự xuống dòng cuối như minh họa.)

Request line có method, path, version; response line có version, status code, reason phrase (HTTP/1.x). Headers mô tả metadata; body tùy method/status.

| Method | Ý nghĩa thường gặp |
|---|---|
| GET | Lấy biểu diễn tài nguyên |
| HEAD | Lấy header tương ứng GET, không response body |
| POST | Gửi dữ liệu để server xử lý |
| PUT | Tạo/thay thế representation tại URI |
| DELETE | Yêu cầu xóa tài nguyên |

| Status | Ý nghĩa |
|---|---|
| 200 | OK |
| 201 | Created |
| 301/302 | Redirect (permanent/temporary theo ngữ cảnh) |
| 304 | Not Modified — cache validation |
| 400 | Bad Request |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

### Non-persistent và persistent

**RTT (round-trip time):** thời gian thông điệp nhỏ đi tới đích và tín hiệu phản hồi trở lại.

HTTP/1.x non-persistent: mỗi object dùng kết nối TCP riêng. Trong mô hình bỏ DNS, TLS và kích thước request, một object:

$$T\approx RTT_{TCP}+RTT_{HTTP}+L/R\approx 2RTT+L/R.$$

Persistent connection có thể tái sử dụng kết nối. Nếu lấy HTML trước rồi tuần tự $n$ object trên cùng kết nối, không pipelining:

$$T\approx RTT+(n+1)RTT+\sum L_i/R=(n+2)RTT+\sum L_i/R.$$

Nếu dùng $k$ kết nối song song, phải tổ chức theo batch; không nhân đơn giản RTT từng object nếu trao đổi overlap. Mô hình trên là bài tập HTTP/1.x không TLS; HTTPS thêm thiết lập tùy phiên bản và tái sử dụng.

### HTTP cookies và caching

Cookie cho phép client gửi identifier/state qua header. Server có thể lưu session theo identifier; cookies có chính sách thời hạn, domain, path, Secure, HttpOnly, SameSite. Cookie không tự động chứng minh người dùng là ai; phụ thuộc cơ chế xác thực server.

Caching giảm tải origin và latency. Proxy/browser cache có thể trả object fresh ngay; nếu stale, conditional request dùng `If-None-Match` với ETag hoặc `If-Modified-Since` với Last-Modified.

![Cache kiểm tra object với origin](../assets/02-cache.png)

Nếu origin trả 304, dùng body trong cache. Nếu trả 200, cập nhật representation. Cache không nhất thiết lưu được mọi response.

Nếu cache hit rate $h$, delay hit $D_h$, delay miss $D_m$:

$$E[D]=h D_h+(1-h)D_m.$$

Phân biệt giảm delay trung bình với giảm lưu lượng truy cập origin: cache hit thường không phải lấy toàn bộ object từ origin.

### HTTP/2 và HTTP/3

HTTP/1.1 có thể bị head-of-line blocking khi xử lý response tuần tự. HTTP/2 chia message thành frames và multiplex nhiều stream trên một TCP connection; headers được nén, có thể ưu tiên xử lý. Tuy vậy mất một TCP segment có thể chặn byte stream và ảnh hưởng các HTTP/2 stream khác.

HTTP/3 dùng QUIC trên UDP: reliability, congestion control, mã hóa và quản lý stream được QUIC thực hiện. Mất dữ liệu một stream không mặc định chặn giao dữ liệu stream khác do thứ tự byte của một TCP stream duy nhất; congestion vẫn có thể ảnh hưởng mọi stream.

**Bài mẫu HTTP.** HTML + 5 ảnh; RTT 50 ms, tổng transmission 30 ms, không DNS/TLS. Non-persistent tuần tự: $6\times2\times50+30=630$ ms. Persistent tuần tự không pipelining: $(5+2)50+30=380$ ms. Nếu ảnh song song thì cần giả thiết riêng về chia sẻ link và batch.

## 2.3. Electronic mail

![Luồng gửi và nhận email](../assets/02-email.png)

Thành phần: mail user agents, mail servers, mailbox/message queue.

- **SMTP:** push email từ client gửi tới mail server và relay giữa server. Dùng TCP, cổng 25 thường cho server-to-server; submission thường 587, tùy cấu hình.
- **IMAP:** truy cập mailbox trên server, đồng bộ folder/trạng thái message.
- **POP3:** tải thư về client, chế độ lưu/xóa khác nhau.
- Webmail: browser giao tiếp qua HTTP(S) với webmail service; server vẫn có thể relay bằng SMTP.
- MIME biểu diễn kiểu nội dung, attachment, encoding. SMTP envelope (địa chỉ định tuyến) khác header From/To hiển thị.

SMTP server có thể queue mail và retry chuyển giao khi server nhận tạm không có mặt. Không nên hiểu SMTP là protocol đọc thư.

## 2.4. DNS — Domain Name System

Tên miền tiện cho con người; IP cần cho forwarding. DNS là hệ thống dữ liệu phân tán theo cây phân cấp, không phải một máy chủ duy nhất.

![Resolver hỏi root, TLD và authoritative](../assets/02-dns.png)

- **Root server:** chỉ referral tới hệ thống TLD.
- **TLD:** ví dụ .com, .net, .vn; trả referral phù hợp.
- **Authoritative server:** có thông tin chính thức về zone được quản lý.
- **Recursive resolver:** nhận query client và thực hiện các truy vấn cần thiết; lưu cache.

**Recursive query:** bên nhận chịu trách nhiệm lấy kết quả cuối. **Iterative:** bên nhận trả lời nếu biết hoặc giới thiệu nơi hỏi tiếp. Client thường hỏi recursive resolver; resolver hỏi theo referral. TTL xác định thời gian cache hợp lệ, không phải TTL IP.

| RR type | Giá trị |
|---|---|
| A | IPv4 |
| AAAA | IPv6 |
| NS | Name server của zone |
| CNAME | Alias tới canonical name |
| MX | Mail exchanger |
| TXT | Văn bản (ví dụ chính sách xác thực email) |
| PTR | Tên trong reverse DNS |

DNS truyền query/response qua UDP hoặc TCP (truyền thống cổng 53); TCP có thể dùng khi cần response lớn hoặc zone transfer; DoT/DoH là cách bảo vệ đường truy vấn phù hợp.

DNS giúp alias host, tìm mail server, load distribution. Cache có lợi về hiệu năng nhưng cập nhật có thể chưa được thấy ngay. DNSSEC xác thực dữ liệu DNS, không đồng nghĩa mã hóa query.

**Bài mẫu DNS + HTTP:** resolver chưa cache; giả sử 3 RTT truy vấn DNS tuần tự là 12, 20, 30 ms, client–server RTT 40 ms, lấy một object mất 10 ms transmission. HTTP non-persistent không TLS: $12+20+30+2(40)+10=152$ ms. Nếu còn RTT giữa client và resolver thì cộng theo đề; giả định trên đã bỏ thành phần ấy.

## 2.5. P2P file distribution

Giả sử server có file $F$ bit cần phân phối cho $N$ client. Upload server $u_s$, download chậm nhất $d_{min}$, upload peer $u_i$. Bỏ overhead, thời gian khởi động và giới hạn topology.

Client-server: server phải upload $NF$ bit; mỗi client phải download $F$ bit:

$$D_{CS}\ge\max\{NF/u_s,F/d_{min}\}.$$

P2P: server ít nhất đưa một bản sao đầy đủ vào hệ thống; tổng upload tất cả nodes phải đủ chuyển $NF$ bit:

$$D_{P2P}\ge\max\{F/u_s,F/d_{min},NF/(u_s+\sum u_i)\}.$$

Đây là lower bound của mô hình lý tưởng, không phải thời gian bảo đảm trong mạng thực. BitTorrent chia file thành chunks, trao đổi thông tin chunk giữa peers; tracker/DHT hỗ trợ discovery, chính sách trao đổi khuyến khích upload. Rarest-first ưu tiên chunk ít phổ biến.

**Ví dụ:** $F=120$ Mb, $N=10$, $u_s=20$ Mb/s, $d_{min}=10$ Mb/s, mỗi peer upload 4 Mb/s. CS: max(60,12)=60 s; P2P: max(6,12,1200/60)=20 s.

## 2.6. Streaming video và CDN

Video nén có bitrate; mạng cung cấp throughput thay đổi theo thời gian. Player buffer để hấp thụ dao động. Streaming có thể pause nếu buffer cạn.

![CDN edge và buffer phát video](../assets/02-cdn.png)

**DASH (Dynamic Adaptive Streaming over HTTP):**

1. Video tạo nhiều phiên bản bitrate/resolution, chia thành chunks.
2. Manifest mô tả segment và representation.
3. Player ước lượng throughput, quan sát buffer và chọn bitrate cho chunk tiếp.
4. Khi mạng yếu, hạ bitrate để tránh rebuffering; khi mạng tốt nâng chất lượng trong giới hạn.

CDN đặt bản sao nội dung ở nhiều edge locations. DNS/request routing chọn edge phù hợp; có cache miss thì edge lấy nội dung từ origin/parent. Edge gần về mạng không nhất thiết gần nhất về địa lý.

Mô hình buffer: video phát bitrate $b$, download tốc độ $r$ tính bit/s; buffer theo số giây nội dung tăng gần $r/b-1$ giây mỗi giây khi đang tải/phát đều. Nếu $r<b$ kéo dài, buffer giảm.

## 2.7. Socket programming

UDP server tạo socket và bind địa chỉ; nhận datagram kèm source, gửi datagram trả lời. UDP không thiết lập kết nối tin cậy trước khi gửi.

TCP server: `socket → bind → listen → accept → recv/send → close`. Client: `socket → connect → send/recv → close`. Listener nhận kết nối mới; accepted socket là socket dùng cho kết nối riêng.

TCP là byte stream, không giữ message boundaries. Một lần send 100 byte có thể được recv thành nhiều lần hoặc gộp với dữ liệu khác. Ứng dụng cần framing (length prefix, delimiter hoặc định dạng tự mô tả). UDP giữ datagram boundaries nhưng datagram có thể mất/trùng/đổi thứ tự.

## 2.8. Cheat sheet và tự kiểm tra

| Ý chính | Công thức / nhớ |
|---|---|
| HTTP non-persistent, 1 object | $2RTT+L/R$ (bỏ DNS/TLS) |
| Persistent tuần tự HTML + $n$ object | $(n+2)RTT+\sum L_i/R$ |
| Cache delay | $hD_h+(1-h)D_m$ |
| DNS | Root → TLD → authoritative; resolver cache |
| P2P | Tận dụng upload peers |
| TCP socket | Stream; listener ≠ accepted socket |
| UDP | Datagram, không default reliability |
| CDN/DASH | Edge gần người dùng, chọn bitrate theo mạng/buffer |

1. HTTP stateless và cookie/session có mâu thuẫn không?
2. RTT 80 ms, trang HTML + 3 ảnh, tổng transmission 20 ms. Tính non-persistent tuần tự/persistent tuần tự.
3. Cache hit 75%, hit 8 ms, miss 120 ms. Delay trung bình?
4. DNS cache A record hết hạn nhưng NS record còn hạn, resolver có nhất thiết hỏi root lại?
5. $F=100$ Mb, $N=5$, $u_s=10$, $d_{min}=8$, mỗi peer upload 2 Mb/s. Tính lower bound CS và P2P.
6. Tại sao UDP không cung cấp TCP message framing? Tại sao QUIC có thể cung cấp stream đáng tin cậy trên UDP?

**Đáp án:** 1) Không: state có thể lưu ở tầng ứng dụng. 2) $4×160+20=660$ ms; $5×80+20=420$ ms. 3) $0.75×8+0.25×120=36$ ms. 4) Không, tùy referral/cache còn hiệu lực. 5) CS max(50,12.5)=50 s; P2P max(10,12.5,500/20)=25 s. 6) UDP mang datagram; TCP mang stream, còn QUIC xây dựng cơ chế riêng trên UDP.

**Đọc thêm:** [Chương 2 — lectures](https://gaia.cs.umass.edu/kurose_ross/videos/2/) · [Bài tập tương tác](https://gaia.cs.umass.edu/kurose_ross/interactive/).
