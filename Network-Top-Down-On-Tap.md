# Computer Networking: A Top-Down Approach — Tài liệu ôn thi cuối kỳ

**Bản ôn tập tiếng Việt, theo khung 8th Edition**

Tài liệu tổng hợp 8 chương, phần luyện đề và 43 sơ đồ tự vẽ. Đây là bản biên soạn độc lập, không phải bản dịch từng slide. Giữ nguyên thư mục assets sau khi giải nén. Xem [hướng dẫn và nguồn](README.md).

## Mục lục

1. [Chương 1 — Computer Networks and the Internet](#chuong-01)
2. [Chương 2 — Application Layer](#chuong-02)
3. [Chương 3 — Transport Layer](#chuong-03)
4. [Chương 4 — Network Layer: Data Plane](#chuong-04)
5. [Chương 5 — Network Layer: Control Plane](#chuong-05)
6. [Chương 6 — Link Layer and LANs](#chuong-06)
7. [Chương 7 — Wireless and Mobile Networks](#chuong-07)
8. [Chương 8 — Network Security](#chuong-08)
9. [Tổng ôn và đề thi thử](#chuong-09)

---

<a id="chuong-01"></a>

# Chương 1 — Computer Networks and the Internet

> **Câu hỏi trung tâm:** Điều gì xảy ra khi dữ liệu được gửi từ một máy tính đến một máy tính khác, và điều gì quyết định tốc độ truyền?

**Mục tiêu:** phân biệt Internet với dịch vụ chạy trên Internet; hiểu packet switching, circuit switching, cấu trúc mạng; tính delay, throughput và nhận diện bottleneck; giải thích mô hình phân tầng.

## 1.1. Internet và protocol

Internet là mạng của nhiều mạng liên kết với nhau. Máy tính, điện thoại, máy chủ và thiết bị IoT là **hosts/end systems**. Link (cáp, quang, sóng vô tuyến) chuyên chở bit; routers và switches chuyển tiếp dữ liệu. Mỗi đường truyền có tốc độ truyền (transmission rate) tính theo bit/s, không phải tốc độ di chuyển của tín hiệu.

![Cấu trúc Internet: hosts, access router và ISP](assets/01-network-map.png)

Một **protocol** quy định định dạng thông điệp, trình tự trao đổi và hành động của các bên khi gửi/nhận thông điệp. Ví dụ: HTTP quy định cách client yêu cầu tài nguyên; TCP quy định cách thiết lập kết nối, đánh số byte và xử lý mất dữ liệu.

- **Network edge:** các ứng dụng chạy tại end hosts.
- **Access network:** đường kết nối host tới router đầu tiên (FTTH, DSL, cable, Wi-Fi, Ethernet, cellular).
- **Network core:** hệ thống router và link nối các mạng với nhau.
- **ISP:** tổ chức vận hành mạng, kết nối với ISP khác qua peering hoặc transit. Internet không có một router trung tâm quản lý toàn bộ.
- **IXP:** điểm trao đổi lưu lượng giữa các mạng. Content providers còn có backbone và CDN riêng, đưa nội dung tới gần người dùng.

Internet cung cấp hạ tầng cho ứng dụng giao tiếp qua giao diện lập trình (socket). Application không cần điều khiển từng router.

### Môi trường truyền dẫn

| Môi trường | Đặc trưng chính |
|---|---|
| Twisted pair (cáp xoắn đôi) | Tín hiệu điện, thông dụng trong LAN |
| Coaxial cable | Chia sẻ băng thông trong hệ thống cable access |
| Fiber optics | Tín hiệu ánh sáng, dung lượng cao, suy hao thấp |
| Radio | Không dây, chịu nhiễu, fading, chia sẻ phổ |
| Satellite | Vùng phủ rộng; độ trễ phụ thuộc khoảng cách/quỹ đạo |

FTTH dùng cáp quang tới nhà; Wi-Fi nối thiết bị với access point; đường uplink từ access point tới ISP là phần khác của hệ thống. Không nhầm tốc độ Wi-Fi với tốc độ Internet thực tế.

## 1.2. Network core: packet switching và circuit switching

### Packet switching

Host chia thông điệp thành các packet. Router nhận packet, đọc header và chọn output link. Nhiều luồng chia sẻ cùng tài nguyên theo nhu cầu (statistical multiplexing).

Hai khái niệm quan trọng:

- **Forwarding:** hoạt động tại từng router, tra bảng và chọn cổng ra cho packet.
- **Routing:** tính toán đường đi hoặc quy tắc chuyển tiếp ở cấp mạng. Các giao thức routing tạo thông tin để forwarding sử dụng.

Với **store-and-forward**, router phải nhận toàn bộ packet trước khi truyền nó tiếp (mô hình cơ bản; thiết bị thực có thể có cơ chế khác). Nếu packet dài $L$ bit và link có tốc độ $R$ bit/s, thời gian đưa toàn bộ packet lên link là $L/R$.

Nếu tốc độ đến lớn hơn tốc độ phục vụ trong thời gian đủ dài, hàng đợi tăng. Buffer hữu hạn dẫn tới **packet loss** khi không còn chỗ chứa.

### Circuit switching

![So sánh tài nguyên dành trước và chia sẻ động](assets/01-switching.png)

Hệ thống dành trước tài nguyên cho một circuit trước khi trao đổi dữ liệu. Tài nguyên đã dành thường không được dùng bởi circuit khác ngay cả lúc circuit nhàn rỗi.

- **FDM:** chia phổ tần thành các dải; mỗi circuit sử dụng dải riêng.
- **TDM:** chia thời gian thành các slot theo chu kỳ; mỗi circuit có slot định trước.

| So sánh | Packet switching | Circuit switching |
|---|---|---|
| Tài nguyên | Chia sẻ động | Dành trước |
| Khi tải thấp/bursty | Tận dụng tốt | Có thể bỏ phí phần dành |
| Trễ hàng đợi | Có thể thay đổi mạnh | Ít biến động hơn khi circuit đã thiết lập |
| Quá tải | Delay, drop | Từ chối circuit mới nếu không đủ |
| Thiết lập | IP forwarding không cần circuit riêng | Thường cần call setup |

**Ví dụ:** link 10 Mb/s, mỗi user đang hoạt động cần 2 Mb/s. Circuit switching hỗ trợ tối đa 5 user đồng thời. Packet switching có thể phục vụ nhiều user đăng ký hơn nếu mỗi user chỉ hoạt động trong phần nhỏ thời gian; không có nghĩa mọi user cùng gửi 2 Mb/s mà vẫn không nghẽn.

Nếu $N$ user độc lập, mỗi user hoạt động với xác suất $p$, số user hoạt động $X\sim Binomial(N,p)$. Xác suất quá tải khi link phục vụ được tối đa $k$ user:

$$P(X>k)=\sum_{i=k+1}^{N}{N\choose i}p^i(1-p)^{N-i}.$$

## 1.3. Delay, loss và throughput

![Bốn loại delay tại một router](assets/01-delay.png)

Mỗi hop có thể có bốn thành phần:

| Thành phần | Ý nghĩa | Công thức/đặc điểm |
|---|---|---|
| Processing delay | Kiểm tra lỗi, đọc header, lookup | Phụ thuộc thiết bị |
| Queuing delay | Chờ các packet trước | Tăng khi tải cao |
| Transmission delay | Đưa bit của packet lên link | $d_{trans}=L/R$ |
| Propagation delay | Tín hiệu đi từ đầu này tới đầu kia | $d_{prop}=d/s$ |

$$d_{nodal}=d_{proc}+d_{queue}+\frac LR+\frac ds.$$

Trong đó $d$ là chiều dài link (m), $s$ là vận tốc truyền tín hiệu (m/s), $L$ tính theo bit, $R$ theo bit/s. Time tính bằng giây. Với nhiều link, cộng các thành phần phù hợp từng hop.

**Đừng nhầm:** tăng $R$ làm giảm transmission delay; giảm khoảng cách $d$ làm giảm propagation delay. Packet dài hơn không làm bit đầu tiên chạy chậm hơn.

### Queuing

Cho tốc độ packet đến trung bình $a$ packet/s, mỗi packet $L$ bit, link $R$ bit/s:

$$\rho=\frac{La}{R}.$$

- $\rho$ thấp: ít chờ trung bình.
- $\rho$ gần 1: queue dễ tăng mạnh khi arrivals biến động.
- $\rho>1$ kéo dài: lưu lượng đến vượt năng lực phục vụ, queue tích tụ nếu buffer vô hạn; buffer hữu hạn sẽ drop.

Không thể suy ra chính xác delay hàng đợi chỉ từ $\rho$ nếu không biết mô hình arrivals và phục vụ. Trong bài đơn giản có $q$ packet dài $L$ đứng trước và không có packet đang truyền, thời gian chờ là $qL/R$.

### Throughput và bottleneck

**Throughput** là tốc độ dữ liệu thực đến đích. **Goodput** chỉ tính dữ liệu hữu ích ở ứng dụng (không tính overhead/retransmission). Nếu một luồng đi qua các link có tốc độ $R_1,\ldots,R_n$, không có lưu lượng cạnh tranh và đã đạt trạng thái ổn định:

$$T\le\min(R_1,R_2,\ldots,R_n).$$

Link có giá trị nhỏ nhất là bottleneck. Với nhiều flows chia sẻ, mỗi flow còn phụ thuộc scheduling, congestion control và số flow. Không mặc định mỗi flow nhận công bằng.

### Pipeline nhiều packet

Giả sử $P$ packet cùng kích thước $L$, $N$ link tốc độ bằng $R$, store-and-forward, không queue ngoài pipeline, propagation mọi link $d_p$:

$$T_{complete}=(N+P-1)\frac LR+Nd_p.$$

Packet đầu cần $N$ lần serialization; mỗi packet sau hoàn thành cách packet trước một $L/R$ khi pipeline đã đầy.

**Traceroute** khai thác TTL/Hop Limit để thăm dò các hop. Các RTT đo tới router không phải chính xác delay một chiều của từng link (đường đi/đường về và xử lý ICMP có thể khác).

### Bài mẫu 1 — End-to-end delay

Packet 1.500 byte qua 2 link có tốc độ 4 Mb/s và 12 Mb/s. Chiều dài lần lượt 300 km và 200 km, $s=2\times10^8$ m/s. Bỏ processing và queuing.

- $L=1500\times8=12000$ bit.
- Transmission: $12000/(4\times10^6)=3$ ms; $12000/(12\times10^6)=1$ ms.
- Propagation: $300000/(2\times10^8)=1.5$ ms; $200000/(2\times10^8)=1$ ms.
- Tổng $=6.5$ ms. Bottleneck 4 Mb/s.

### Bài mẫu 2 — Pipeline

3 link 2 Mb/s, 8 packet, mỗi packet 1.000 byte, mỗi link propagation 1 ms. $L/R=4$ ms. Packet cuối tới đích sau $(3+8-1)4+3=43$ ms.

### Bài mẫu 3 — Queuing

Một router đang truyền packet, còn 2.000 bit chưa truyền; trước packet mới có 3 packet, mỗi packet 4.000 bit; link 2 Mb/s. Queue delay của packet mới $(2000+3\times4000)/(2\times10^6)=7$ ms. Không cộng transmission của bản thân packet nếu chỉ hỏi queuing delay.

## 1.4. Protocol layering

![Quá trình đóng gói dữ liệu](assets/01-encapsulation.png)

Mô hình Internet 5 tầng:

| Layer | Đơn vị thường dùng | Vai trò | Ví dụ |
|---|---|---|---|
| Application | Message | Giao tiếp giữa ứng dụng | HTTP, DNS, SMTP |
| Transport | Segment/datagram | Giao tiếp process-to-process | TCP, UDP |
| Network | IP datagram | Địa chỉ và giao tiếp end host qua mạng | IPv4, IPv6 |
| Link | Frame | Chuyển dữ liệu qua một link/LAN | Ethernet, Wi-Fi |
| Physical | Bits/symbols | Biểu diễn và truyền tín hiệu | Quang, điện, radio |

Sender: dữ liệu đi từ trên xuống, mỗi tầng thêm thông tin điều khiển cần thiết (**encapsulation**). Receiver bóc thông tin theo chiều ngược lại. Router xử lý chủ yếu các tầng dưới tới network layer; switch Ethernet xử lý frame. Mô hình OSI 7 tầng có thêm Session, Presentation; Internet stack thường gộp vai trò này vào ứng dụng.

Mỗi tầng cung cấp dịch vụ cho tầng trên, dùng dịch vụ của tầng dưới. Protocol giữa hai tầng ngang là quan hệ logic, còn dữ liệu vật lý đi qua các tầng dưới.

## 1.5. Mạng và bảo mật (giới thiệu)

Packet có thể bị nghe lén, sửa đổi, giả mạo nguồn hoặc làm mất bởi kẻ tấn công; dịch vụ có thể bị quá tải. Bảo mật cần confidentiality, integrity, authentication và availability. Encryption riêng lẻ không bảo đảm mọi thuộc tính. Chi tiết ở Chương 8.

Lịch sử ở mức cần nhớ: packet switching và ARPANET đặt nền tảng; TCP/IP giúp kết nối nhiều mạng khác nhau; Ethernet và DNS mở rộng khả năng sử dụng; Web, broadband, mobile access, CDN/cloud và SDN làm Internet ngày càng đa dạng.

## 1.6. Cheat sheet và tự kiểm tra

| Cần nhớ | Quy tắc |
|---|---|
| Transmission / propagation | $L/R$ và $d/s$ |
| End-to-end delay | Cộng delay từng hop |
| Traffic intensity | $La/R$ |
| Bottleneck | $\min R_i$ khi một flow lý tưởng |
| Pipeline cùng tốc độ | $(N+P-1)L/R+Nd_p$ |
| Forwarding / routing | Quyết định từng packet / tính quy tắc đường đi |
| Encapsulation | Message → segment → datagram → frame → bits |

**Tự làm trước khi xem đáp án**

1. Packet 800 byte, link 8 Mb/s, dài 800 km, $s=2\times10^8$ m/s. Tính transmission và propagation.
2. Luồng đi qua link 100, 20, 50 Mb/s. Bottleneck ở đâu?
3. Tại sao $\rho=0.95$ không có nghĩa mọi packet có cùng delay?
4. 5 packet, 4 link giống nhau, $L/R=2$ ms, bỏ propagation. Tính completion time.
5. Router và Ethernet switch khác nhau ở dữ liệu dùng để forwarding?
6. Một connection 1 Mb/s dành sẵn trên link 10 Mb/s nhưng idle. So sánh sử dụng tài nguyên với packet switching.

**Đáp án:** 1) 0,8 ms và 4 ms. 2) Link 20 Mb/s, tối đa 20 Mb/s theo giả thiết. 3) Arrivals/sizes và queue thay đổi; $\rho$ là trung bình. 4) $(4+5-1)2=16$ ms. 5) Router dựa thông tin network (thường IP prefix); switch L2 dựa MAC/VLAN. 6) Circuit có thể bỏ phí 1 Mb/s đã dành; packet switching cho flow khác sử dụng khi idle.

**Đọc thêm:** [Chương 1 — lecture và knowledge checks](https://gaia.cs.umass.edu/kurose_ross/videos/1/) · [Bài tập tương tác](https://gaia.cs.umass.edu/kurose_ross/interactive/).


---

<a id="chuong-02"></a>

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

![HTTP request-response trên kết nối TCP](assets/02-http.png)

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

![Cache kiểm tra object với origin](assets/02-cache.png)

Nếu origin trả 304, dùng body trong cache. Nếu trả 200, cập nhật representation. Cache không nhất thiết lưu được mọi response.

Nếu cache hit rate $h$, delay hit $D_h$, delay miss $D_m$:

$$E[D]=h D_h+(1-h)D_m.$$

Phân biệt giảm delay trung bình với giảm lưu lượng truy cập origin: cache hit thường không phải lấy toàn bộ object từ origin.

### HTTP/2 và HTTP/3

HTTP/1.1 có thể bị head-of-line blocking khi xử lý response tuần tự. HTTP/2 chia message thành frames và multiplex nhiều stream trên một TCP connection; headers được nén, có thể ưu tiên xử lý. Tuy vậy mất một TCP segment có thể chặn byte stream và ảnh hưởng các HTTP/2 stream khác.

HTTP/3 dùng QUIC trên UDP: reliability, congestion control, mã hóa và quản lý stream được QUIC thực hiện. Mất dữ liệu một stream không mặc định chặn giao dữ liệu stream khác do thứ tự byte của một TCP stream duy nhất; congestion vẫn có thể ảnh hưởng mọi stream.

**Bài mẫu HTTP.** HTML + 5 ảnh; RTT 50 ms, tổng transmission 30 ms, không DNS/TLS. Non-persistent tuần tự: $6\times2\times50+30=630$ ms. Persistent tuần tự không pipelining: $(5+2)50+30=380$ ms. Nếu ảnh song song thì cần giả thiết riêng về chia sẻ link và batch.

## 2.3. Electronic mail

![Luồng gửi và nhận email](assets/02-email.png)

Thành phần: mail user agents, mail servers, mailbox/message queue.

- **SMTP:** push email từ client gửi tới mail server và relay giữa server. Dùng TCP, cổng 25 thường cho server-to-server; submission thường 587, tùy cấu hình.
- **IMAP:** truy cập mailbox trên server, đồng bộ folder/trạng thái message.
- **POP3:** tải thư về client, chế độ lưu/xóa khác nhau.
- Webmail: browser giao tiếp qua HTTP(S) với webmail service; server vẫn có thể relay bằng SMTP.
- MIME biểu diễn kiểu nội dung, attachment, encoding. SMTP envelope (địa chỉ định tuyến) khác header From/To hiển thị.

SMTP server có thể queue mail và retry chuyển giao khi server nhận tạm không có mặt. Không nên hiểu SMTP là protocol đọc thư.

## 2.4. DNS — Domain Name System

Tên miền tiện cho con người; IP cần cho forwarding. DNS là hệ thống dữ liệu phân tán theo cây phân cấp, không phải một máy chủ duy nhất.

![Resolver hỏi root, TLD và authoritative](assets/02-dns.png)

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

![CDN edge và buffer phát video](assets/02-cdn.png)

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


---

<a id="chuong-03"></a>

# Chương 3 — Transport Layer

> **Câu hỏi trung tâm:** Làm sao hai process ở hai host khác nhau trao đổi dữ liệu đúng thứ tự, đúng tốc độ dù IP có thể mất packet?

Đây là chương cần hiểu quy trình và luyện trace. Phân biệt reliability, flow control và congestion control ngay từ đầu.

## 3.1. Transport services

Network layer cung cấp giao tiếp logic host-to-host. Transport cung cấp process-to-process: chia/ghép dữ liệu, port, kiểm tra lỗi, tùy protocol thực hiện reliability và điều chỉnh tốc độ.

![Multiplexing và demultiplexing](assets/03-mux.png)

**Multiplexing:** nhiều process tạo dữ liệu; transport thêm header cho từng luồng. **Demultiplexing:** receiver dựa vào header và socket binding để giao dữ liệu đúng socket.

- UDP đơn giản: datagram đến một destination IP/port thường vào cùng socket dù source khác nhau (còn phụ thuộc cách bind/connect của OS).
- TCP: connection xác định bởi 4-tuple $(srcIP,srcPort,dstIP,dstPort)$ trong cùng network namespace/protocol. Nhiều client kết nối server:443 vẫn có connection riêng.
- Port xác định endpoint logic, không phải NIC hay máy thật. TCP port 53 và UDP port 53 là hai không gian khác nhau.

## 3.2. UDP và Internet checksum

UDP header 8 byte: source port (16 bit), destination port (16), length (16; gồm header và data), checksum (16). UDP không handshake, không bảo đảm delivery hoặc in-order, không retransmission hoặc congestion control tích hợp. Tiện cho DNS, media thời gian thực hoặc protocol tự xây dựng chức năng (QUIC). Ứng dụng vẫn phải tránh gây nghẽn mạng.

Checksum one's complement: chia dữ liệu cần kiểm thành các word 16 bit; cộng có end-around carry (carry vượt bit 16 quay lại cộng bit thấp), đảo tất cả bit. Với UDP/TCP còn tính pseudo-header IP và thông tin length/protocol. Byte lẻ được pad 0 cho phép tính, không nhất thiết truyền padding đó.

**Ví dụ ở 16 bit:** $0xF234+0x3456=0x1268A$. Fold: $0x268A+1=0x268B$. Checksum $\sim0x268B=0xD974$. Receiver cộng các word và checksum được $0xFFFF$ nếu không phát hiện lỗi. Hai lỗi bù nhau có thể thoát kiểm tra; checksum không phải mã xác thực chống giả mạo.

## 3.3. Reliable Data Transfer (RDT): xây dựng dần

Hãy xem RDT như thiết kế finite-state machine (FSM). Sender và receiver có trạng thái, sự kiện đầu vào, hành động và trạng thái kế tiếp. Kênh bên dưới có thể mất/lỗi dữ liệu.

| Phiên bản | Giả định kênh | Cơ chế thêm |
|---|---|---|
| rdt1.0 | Hoàn toàn tin cậy | Gửi/nhận trực tiếp |
| rdt2.0 | Bit error, không loss | Checksum, ACK, NAK, retransmit |
| rdt2.1 | ACK/NAK cũng có thể corrupt | Sequence number 0/1; loại duplicate |
| rdt2.2 | Như 2.1 | ACK duplicate thay NAK |
| rdt3.0 | Error và loss | Timer + retransmit khi timeout |

Vấn đề rdt2.0: nếu ACK corrupt, sender không chắc receiver đã nhận packet chưa. Gửi lại có thể gây duplicate. Sequence number giải quyết phân biệt packet mới/đã nhận.

rdt2.2 receiver ACK cho packet cuối nhận đúng; sender nhận ACK sai số đang chờ hoặc ACK corrupt thì xử lý như tín hiệu chưa thành công. Thêm timer thành rdt3.0 khi packet hoặc ACK có thể biến mất.

### Stop-and-wait rdt3.0

![Mất ACK và retransmission rdt3.0](assets/03-rdt.png)

Sender gửi packet 0, start timer, chờ ACK0. Nếu timeout, gửi lại packet 0. Receiver đã nhận packet 0 và đang chờ packet 1 sẽ không deliver packet 0 lần nữa, nhưng gửi ACK0. Khi sender nhận ACK0 hợp lệ, stop timer và chuyển sang packet 1.

Timer quá ngắn → retransmit không cần thiết; quá dài → mất nhiều thời gian phục hồi. Sequence wrap-around phải phù hợp với giới hạn protocol/lifetime packet.

Nếu bỏ ACK transmission, processing, queuing, thời gian một cycle stop-and-wait là $RTT+L/R$. Sender utilization:

$$U_{sender}=\frac{L/R}{RTT+L/R}.$$

Throughput theo mô hình này: $L/(RTT+L/R)$. Hiệu suất thấp khi RTT lớn so với $L/R$.

**Ví dụ:** $R=100$ Mb/s, $L=10000$ bit, RTT=40 ms. $L/R=0.1$ ms, $U≈0.1/40.1≈0.249\%$, throughput ≈249 kb/s.

### Pipelining: sliding window

Cho gửi nhiều packet trước khi nhận ACK. Window giới hạn lượng chưa xác nhận. Nếu $N$ packet được phép outstanding, utilization lý tưởng gần:

$$U=\min(1,\frac{NL/R}{RTT+L/R}).$$

Để giữ link bận, cần $N\ge\lceil(RTT+L/R)/(L/R)\rceil$. Với ví dụ trên, cần 401 packet theo giả thiết. Bandwidth-delay product $R\times RTT$ là lượng bit gần đúng cần in-flight để tận dụng link.

### Go-Back-N (GBN)

Sender: window kích thước $N$, base là seq nhỏ nhất chưa ACK, nextseqnum là seq kế tiếp có thể gửi. ACK cumulative (theo quy ước ở đây ACK n nghĩa receiver đã nhận liên tục tới packet n). Một timer cho packet cũ nhất chưa ACK. Timeout → retransmit toàn bộ packet đã gửi nhưng chưa được ACK từ base trở đi.

Receiver: chỉ nhận packet đúng expected sequence; packet out-of-order bị bỏ trong mô hình GBN chuẩn, gửi lại cumulative ACK gần nhất.

![GBN khi packet 1 mất](assets/03-gbn.png)

Nếu có $k$ bit sequence ($M=2^k$), cửa sổ sender $N\le M-1$ để tránh nhầm vòng mới/vòng cũ trong mô hình chuẩn.

### Selective Repeat (SR)

Sender: ACK từng packet, timer riêng cho mỗi packet. Timeout packet nào chỉ retransmit packet đó. Window trượt khi các packet đầu window được ACK liên tục.

Receiver: buffer các packet trong receive window đến không theo thứ tự, ACK riêng; đưa dữ liệu lên application khi các packet trước đã đầy đủ.

![Selective Repeat khi packet 1 mất](assets/03-sr.png)

Với send/receive window cùng kích thước $N$, sequence space $M$, yêu cầu $2N\le M$. Nếu cửa sổ lớn hơn nửa sequence space, receiver có thể nhầm retransmission cũ với packet mới sau wrap-around.

| Tiêu chí | GBN | SR |
|---|---|---|
| ACK | Cumulative | Từng packet |
| Receiver out-of-order | Bỏ | Buffer (trong window) |
| Timer | Oldest outstanding | Từng outstanding |
| Timeout | Gửi lại dải unACKed | Gửi lại packet bị timeout |
| Bộ nhớ/logic | Đơn giản | Phức tạp hơn |
| Window tối đa | $2^k-1$ | $2^{k-1}$ (cửa sổ bằng nhau) |

**Bài trace:** sender gửi 0,1,2,3, packet 1 mất, tất cả ACK khác không mất; window đủ chứa 4. GBN receiver deliver 0, bỏ 2,3. Sau timeout 1, gửi lại 1,2,3. SR receiver buffer 2,3, ACK từng packet; timeout chỉ retransmit 1. Khi 1 tới, deliver 1,2,3. Lưu ý TCP thực tế không đồng nhất hoàn toàn với GBN hay SR.

## 3.4. TCP — Connection-oriented transport

TCP full-duplex: mỗi hướng có sequence space riêng. Reliable ordered byte stream, point-to-point, có buffers và congestion control. MSS (Maximum Segment Size) là lượng TCP payload tối đa phù hợp; khác MTU (kích thước IP packet tối đa link hỗ trợ).

TCP header cơ bản tối thiểu 20 byte, gồm source/destination port, sequence number, acknowledgement number, data offset, flags (SYN, ACK, FIN, RST, ECE, CWR...), receive window, checksum, urgent pointer; có thể có options (MSS, window scaling, SACK...). Header không chỉ chứa port.

### Sequence number và ACK number

TCP sequence = số thứ tự của **byte đầu tiên** của payload (trừ quy ước SYN/FIN chiếm một vị trí sequence). ACK = byte tiếp theo receiver mong đợi, cumulative.

**Ví dụ:** segment A seq=1000, len=400; segment B seq=1400, len=300. Nếu nhận A đúng → ACK1400. Nếu nhận B sau A → ACK1700. Nếu B đến trước A và receiver giữ B, vẫn ACK1000; khi A đến, ACK1700. ACK thuần không tự tăng seq; SYN/FIN tiêu thụ 1 sequence number.

TCP không nhất thiết ACK từng segment ngay: delayed ACK có thể gộp. SACK option bổ sung thông tin block đã nhận ngoài cumulative ACK.

### Establishment và termination

![TCP three-way handshake](assets/03-handshake.png)

1. Client SYN seq=x, yêu cầu kết nối.
2. Server SYN+ACK seq=y, ack=x+1.
3. Client ACK seq=x+1, ack=y+1; kết nối được thiết lập theo trạng thái các bên.

Three-way handshake đồng bộ hai sequence spaces và xác nhận giao tiếp hai chiều. Không phải mã hóa — TLS là tầng khác.

Đóng bình thường: mỗi hướng gửi FIN khi không còn data, phía kia ACK; hướng còn lại có thể tiếp tục gửi (half-close) đến FIN thứ hai. Một số segment FIN/ACK có thể gộp. TIME_WAIT giúp xử lý retransmission FIN cuối/segment cũ theo timeout. RST đóng/abort bất thường.

### RTT và retransmission timeout (RTO)

SampleRTT: đo thời gian từ gửi một segment tới ACK phù hợp (tránh mẫu mơ hồ sau retransmission). EstimatedRTT là exponential weighted moving average:

$$EstimatedRTT=(1-\alpha)EstimatedRTT+\alpha SampleRTT$$

$$DevRTT=(1-\beta)DevRTT+\beta|SampleRTT-EstimatedRTT|$$

$$TimeoutInterval=EstimatedRTT+4DevRTT.$$

Bài textbook thường dùng $\alpha=0.125,\beta=0.25$, cập nhật theo công thức của đề. Chuẩn/implementation thực tế có quy tắc khởi tạo, thứ tự lấy RTT variance, granularity, min RTO, exponential backoff.

**Bài mẫu RTT:** EstimatedRTT cũ 100 ms, DevRTT cũ 20 ms, SampleRTT=140 ms. Theo thứ tự công thức trên: Estimated=105 ms, Dev=0.75×20+0.25×35=23.75 ms, Timeout=200 ms.

### TCP reliable transfer

TCP retransmit khi timer của oldest unACKed data timeout; ACK cumulative có thể bao hàm ACK trước bị mất. Khi nhiều ACK duplicate liên tiếp cho thấy một gap, classic TCP dùng **fast retransmit** sau 3 duplicate ACK (không đợi RTO). Mỗi duplicate ACK là ACK giữ cùng giá trị, không phải nhiều ACK tăng dần.

Ví dụ: send seq 500 len 100, 600 len 100 (mất), 700,800,900 mỗi len 100. Receiver ACK600 sau segment đầu, rồi mỗi segment đến sau gap đều phát ACK600 (ba dup ACK) nếu hành vi ACK theo mô hình. Sender retransmit seq600. RTO fallback nếu không đủ duplicate ACK.

### Flow control

![Cửa sổ gửi và receive window](assets/03-window.png)

Receiver có buffer hữu hạn, ứng dụng đọc không tức thời. TCP quảng bá $rwnd$ (receive window), cho sender biết còn bao nhiêu byte có thể nhận.

Mô hình bài tập: $rwnd=RcvBuffer-(LastByteRcvd-LastByteRead)$ (đơn giản hóa cho vùng dữ liệu đang giữ). Sender giới hạn $LastByteSent-LastByteAcked\le rwnd$. Receiver quảng bá 0 → sender ngừng gửi data mới thông thường; zero-window probe giúp phát hiện cửa sổ mở lại. Window scaling mở rộng biểu diễn cửa sổ.

**Flow control bảo vệ receiver. Congestion control bảo vệ mạng.** Cửa sổ thực tế bị giới hạn bởi cả $rwnd$ và $cwnd$:

$$FlightSize\lesssim\min(rwnd,cwnd).$$

Nếu rwnd=9000, cwnd=12000, 4000 byte unACKed thì có thể gửi thêm 5000 byte trong mô hình đơn giản.

## 3.5. Congestion control

Quá nhiều traffic tranh cùng link cho queue delay lớn, drop, retransmission. Retransmission dư thừa tốn bandwidth; packet dropped sau nhiều hop đã tiêu tốn tài nguyên các link trước.

- **End-to-end:** endpoints suy ra nghẽn qua loss, RTT hoặc tín hiệu ACK.
- **Network-assisted:** router báo nghẽn, ví dụ ECN marking nếu hai đầu hỗ trợ.

Phân biệt link capacity với offered load, throughput và goodput. Khi nguồn retransmit quá nhiều do delay, offered load có thể tăng dù goodput giảm.

### TCP classic Reno (mô hình ôn thi)

![Cwnd theo RTT: slow start và AIMD](assets/03-cwnd.png)

- **Slow start:** cwnd nhỏ, tăng xấp xỉ gấp đôi mỗi RTT khi mỗi segment được ACK; thực tế tăng theo ACK.
- **Congestion avoidance:** khi đạt ssthresh, tăng xấp xỉ 1 MSS mỗi RTT.
- **3 duplicate ACK:** fast retransmit; Reno đặt ssthresh ≈ một nửa FlightSize (có giới hạn), fast recovery tạm inflate cwnd, khi ACK dữ liệu mới phù hợp thì cwnd về ssthresh. Tahoe thường reset cwnd về 1 MSS cả với triple duplicate ACK.
- **Timeout:** giảm ssthresh (thường nửa FlightSize theo mô hình); cwnd về 1 MSS, slow start lại.

AIMD (additive increase, multiplicative decrease): tăng tuyến tính để tìm capacity, giảm theo tỷ lệ khi phát hiện congestion. Classic Reno không phải mặc định mọi hệ điều hành hiện nay. CUBIC tăng cửa sổ theo hàm cubic thời gian từ lần giảm, BBR dùng ước lượng bandwidth và RTT; ECN và delay-based điều chỉnh qua tín hiệu khác.

**Bài mẫu cwnd:** giả định cwnd ban đầu 1 MSS, ssthresh=8 MSS, tăng theo vòng RTT, không rwnd limit. Sau RTT 1→2, 2→4, 3→8, 4→9, 5→10. Nếu timeout tại cwnd=10 và FlightSize≈10 MSS, threshold 5, cwnd=1. Nếu Reno triple dup ACK, threshold≈5, sau recovery cwnd≈5; trong fast recovery có inflation tạm thời.

Throughput ước lượng thô nếu sawtooth Reno lý tưởng từ $W/2$ đến $W$ MSS, RTT cố định:

$$\bar T\approx 0.75W\cdot MSS/RTT.$$

Không dùng cho mọi congestion-control algorithm, không áp dụng khi receiver/window hoặc app giới hạn khác.

**Fairness:** $K$ luồng TCP giống nhau qua bottleneck $R$ có khuynh hướng chia gần $R/K$ trong điều kiện lý tưởng; RTT khác, số connection khác, UDP tranh chấp, thuật toán khác làm thay đổi kết quả.

## 3.6. QUIC và transport evolution

QUIC chạy trên UDP, triển khai multiplexed streams, reliable delivery, congestion control và TLS 1.3 tích hợp. Dùng connection ID để hỗ trợ một số thay đổi đường mạng; có handshake 1-RTT hoặc khả năng 0-RTT khi resumption với giới hạn an toàn replay. UDP không tự làm QUIC reliable; QUIC thực hiện chức năng đó.

## 3.7. Cheat sheet và luyện đề

| Dạng | Nhớ |
|---|---|
| UDP / TCP demux | Local endpoint / TCP 4-tuple |
| Checksum | one's complement sum + complement |
| Stop-and-wait | $U=(L/R)/(RTT+L/R)$ |
| GBN / SR | Cumulative/retransmit dải vs selective/đệm |
| Seq / ACK TCP | Byte đầu / byte kế tiếp mong đợi |
| Timeout | EstimatedRTT + 4DevRTT (mô hình) |
| Flight size | Giới hạn bởi min(cwnd,rwnd) |
| Slow start / CA | xấp xỉ ×2 / +1 MSS mỗi RTT |
| Reno loss | Timeout → cwnd 1; triple dup ACK → fast recovery |

**Bài luyện**

1. Sequence space 3 bit: max window GBN và SR?
2. TCP nhận seq=200 len=100, seq=400 len=100 trước seq=300. Trace ACK nếu buffer out-of-order.
3. $R=20$ Mb/s, $L=8000$ bit, RTT=20 ms: utilization stop-and-wait? Window tối thiểu bão hòa link?
4. EstimatedRTT 80 ms, DevRTT 12 ms, SampleRTT 104 ms; tính theo công thức trên.
5. cwnd=20 MSS, FlightSize=20 MSS; sau timeout và sau fast recovery Reno là bao nhiêu, với mô hình đơn giản?
6. Vì sao mất ACK không nhất thiết làm mất dữ liệu?
7. So sánh flow control và congestion control, vì sao cần cả hai?

**Đáp án:** 1) 7 và 4. 2) ACK300, ACK300, ACK500. 3) $L/R=0.4$ ms, $U≈1.96\%$, $N=\lceil20.4/0.4\rceil=51$. 4) Estimated=83; Dev=14.25; RTO=140 ms. 5) ssthresh=10 trong cả hai, timeout cwnd=1, sau Reno recovery cwnd≈10. 6) Cumulative ACK sau có thể bao hàm hoặc retransmission được receiver loại duplicate. 7) Receiver buffer vs tài nguyên mạng; nghẽn một bên không suy ra nghẽn bên kia.

**Đọc thêm:** [Chương 3](https://gaia.cs.umass.edu/kurose_ross/videos/3/) · [Bài tập RDT, TCP RTT, cwnd](https://gaia.cs.umass.edu/kurose_ross/interactive/).


---

<a id="chuong-04"></a>

# Chương 4 — Network Layer: Data Plane

> **Câu hỏi trung tâm:** Một router nhận IP datagram thì xử lý và chọn cổng ra như thế nào?

**Mục tiêu:** hiểu router architecture, forwarding, scheduling; đọc IPv4 header, CIDR, subnetting, DHCP, NAT, IPv6; hiểu match-action.

## 4.1. Data plane vs control plane

Data plane xử lý packet tại router: đọc header, lookup forwarding table (FIB), chuyển qua switching fabric, xếp hàng output và gửi.

Control plane xây dựng forwarding information từ routing protocols/tables hoặc SDN controller. Ví dụ: routing quyết định next hop cho 10.4.16.0/20; forwarding dùng kết quả đó với mỗi packet.

Internet IP service dạng **best-effort**: không mặc định bảo đảm delivery, bandwidth, delay, jitter hoặc thứ tự. Một số kiến trúc/QoS có dịch vụ bổ sung; TCP reliability không biến IP thành reliable service.

## 4.2. Router architecture

![Input ports, switching fabric, output ports, routing processor](assets/04-router.png)

1. **Input port:** physical/link processing, lookup địa chỉ đích hay match theo header; input queue.
2. **Switching fabric:** chuyển dữ liệu từ input tới output.
3. **Output port:** buffering, scheduling, link-layer encapsulation, transmission.
4. **Routing processor:** xử lý control protocols và cấu hình bảng.

Switching via memory: CPU/bus memory chuyển dữ liệu; via bus: cổng chia bus chung; via interconnection network (crossbar/multistage): nhiều chuyển đồng thời nếu không tranh output/path.

Input queuing: nếu fabric không kịp hoặc các input tranh cùng output, packet phải chờ. **Head-of-line (HOL) blocking** xảy ra khi packet đầu bị kẹt làm packet phía sau không tiến được dù output của nó rảnh. Virtual output queues có thể giảm vấn đề.

Output queuing: tổng arrivals vượt output rate → queue, drop. Buffer sizing trade-off giữa giảm loss ngắn hạn và giảm queue delay/bufferbloat. Quy tắc kinh nghiệm bandwidth-delay product $B≈R\overline{RTT}$; với nhiều flow độc lập có thể có mô hình giảm theo $\sqrt N$, không phải định luật chung.

### Packet scheduling

| Chính sách | Cách hoạt động | Điểm cần lưu ý |
|---|---|---|
| FIFO/FCFS | Gửi theo thứ tự đến | Đơn giản, không phân lớp |
| Strict priority | Ưu tiên cao trước | Priority thấp có thể starvation |
| Round robin | Luân phiên queue | Packet khác kích thước → chia byte không đều |
| Weighted fair queuing (WFQ) | Phân chia theo weight gần đúng | Lý tưởng tỷ lệ $w_i/\sum w$ khi cùng active |

Drop-tail bỏ packet mới khi buffer đầy; AQM có thể drop/mark sớm để báo congestion. Net neutrality liên quan cách đối xử lưu lượng, không đồng nhất với một scheduler duy nhất.

**Ví dụ:** link 12 Mb/s có 3 queue đều backlogged, weight 1:2:3. Scheduler chia tốc độ lý tưởng 2,4,6 Mb/s. Nếu một queue idle, tài nguyên có thể được các queue active dùng tùy scheduler work-conserving.

## 4.3. IP forwarding và Longest Prefix Matching

Routing table/FIB có thể chứa nhiều prefix chồng nhau. Khi IP đích match nhiều prefix, chọn prefix dài nhất (**longest prefix match**). Nếu không có route cụ thể, dùng default route /0 nếu có.

![Longest prefix matching với 3 prefix lồng nhau](assets/04-prefix.png)

Ví dụ IP 10.4.18.7 match 10.0.0.0/8, 10.4.0.0/16, 10.4.16.0/20. /20 xác định 16 octet 3 tới 31; do đó chọn output 3, không chọn dòng đầu hoặc route có prefix ngắn hơn. Nếu các route cùng prefix, control-plane policy/metric và ECMP có thể quyết định.

## 4.4. IPv4 datagram

IPv4 địa chỉ 32 bit, thường ghi dotted decimal. Header base 20 byte, options mới tăng độ dài header.

![Các trường header IPv4 chính](assets/04-ip.png)

- Version / IHL: phiên bản và độ dài header (đơn vị word 32 bit).
- DSCP/ECN: phân loại dịch vụ, báo congestion.
- Total Length: tổng header + payload, tối đa 65535 byte.
- Identification, flags, fragment offset: fragmentation/reassembly.
- TTL: giảm tại mỗi router; khi không thể forward vì hết TTL, drop và thường ICMP Time Exceeded. Không phải số giây thực tế.
- Protocol: loại payload (TCP=6, UDP=17, ICMP=1).
- Header checksum: chỉ header IPv4; phải cập nhật khi TTL thay đổi.
- Source, destination IP; options nếu có.

### Fragmentation (kiến thức thường gặp ở các phiên bản/đề cũ)

MTU là kích thước IP datagram lớn nhất trên link. IPv4 có thể fragment khi packet vượt MTU nếu DF không bật; receiver đích reassemble. Nếu DF bật và packet quá lớn, router drop và có thể báo ICMP Fragmentation Needed. Fragment offset tính theo đơn vị 8 byte, MF=1 nếu còn fragment phía sau. Mọi fragment trừ phần cuối cần payload là bội số 8.

Cho header 20 B, total length 4000 B, MTU 1500 B. Payload ban đầu 3980 B. Payload max mỗi fragment (không cuối) $8\lfloor(1500-20)/8\rfloor=1480$ B. Chia 1480,1480,1020. Total length 1500,1500,1040; offset 0,185,370; MF 1,1,0. Identification giống nhau.

IPv6 router không fragment, source sử dụng Fragment extension header khi cần; PMTUD giúp sender điều chỉnh.

## 4.5. IP addressing: CIDR và subnetting

Interface là ranh giới host/router với physical link. IP address gắn với interface; router có nhiều interface. Subnet là các interface có thể giao tiếp qua link/subnet phù hợp mà không qua IP router trung gian. Một router nối nhiều subnet.

CIDR notation $a.b.c.d/p$: $p$ bit đầu là network prefix, $32-p$ bit sau host part.

$$\text{Số địa chỉ} = 2^{32-p}.$$

Trong IPv4 subnet truyền thống: network (mọi host bit=0), broadcast (mọi host bit=1); usable hosts thường $2^{32-p}-2$. /31 point-to-point và /32 host route là ngoại lệ, không trừ 2 máy móc.

Prefix mask: $p$ bit 1 liên tiếp rồi các bit 0.

| Prefix | Mask | Số địa chỉ | Usable thông thường |
|---|---|---:|---:|
| /16 | 255.255.0.0 | 65.536 | 65.534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |

![Bốn block /26 hợp lệ bên trong một /24](assets/04-subnet.png)

### Bài mẫu tìm network & broadcast

IP 172.16.35.77/20.

- Mask 255.255.240.0 → bước nhảy octet thứ 3: $256-240=16$.
- 35 nằm trong [32,47]; network **172.16.32.0/20**.
- Broadcast 172.16.47.255.
- Usable 172.16.32.1–172.16.47.254; 4094 host.
- Cách bit: network = IP AND mask; broadcast = network OR (NOT mask).

### Bài mẫu VLSM

Cho 192.168.10.0/24, cần LAN A 100 host, B 50, C 20 và point-to-point 2 host (dùng /30). Chọn block nhỏ nhất đủ, cấp từ LAN lớn nhất, căn chỉnh boundary:

| LAN | Prefix | Range | Usable |
|---|---|---|---|
| A | 192.168.10.0/25 | .0–.127 | .1–.126 |
| B | 192.168.10.128/26 | .128–.191 | .129–.190 |
| C | 192.168.10.192/27 | .192–.223 | .193–.222 |
| PtP | 192.168.10.224/30 | .224–.227 | .225–.226 |

Còn .228–.255 (không phải một CIDR duy nhất). Không cấp .100/26 tùy ý vì /26 network boundary là bội của 64.

**Route aggregation:** gộp các mạng liên tiếp khi cùng prefix và đúng alignment. 10.0.4.0/24 + 10.0.5.0/24 → 10.0.4.0/23. 10.0.5.0/24 + 10.0.6.0/24 không thể gộp thành đúng một /23 bao phủ chỉ hai mạng này.

Host quyết định địa chỉ đích on-link bằng mask/route. Nếu off-link gửi frame tới next hop/default gateway; IP đích không đổi vì chỉ chọn gateway ở L2 (trừ NAT).

## 4.6. IP address assignment và DHCP

Địa chỉ có thể static hoặc dynamic qua DHCP. DHCP cấp lease kèm cấu hình network: IP, subnet mask, default router, DNS server. Khi host chưa có IP, thường dùng UDP broadcast tới server; relay có thể chuyển tiếp qua subnet.

![DHCP Discover, Offer, Request, ACK](assets/04-dhcp.png)

- Discover: tìm server.
- Offer: đề nghị lease.
- Request: client yêu cầu offer được chọn.
- ACK: server xác nhận.
- Renewal có thể dùng trao đổi rút gọn; NAK nếu không hợp lệ.

Phân bổ địa chỉ Internet theo hệ thống đăng ký và ISP. Địa chỉ private RFC1918: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16. Loopback 127.0.0.0/8. Không phải mọi 172.x.x.x đều private.

## 4.7. NAT (Network Address Translation)

![NAT dùng mapping address:port](assets/04-nat.png)

NAT/PAT cho nhiều hosts nội bộ chia sẻ public IP thông qua mapping:

Outgoing `10.0.0.2:50000 → 198.51.100.7:443`.
NAT thay source thành `203.0.113.9:61001`, cập nhật checksum phù hợp, lưu mapping. Response tới public tuple → NAT thay destination thành internal tuple. Một host khác có thể dùng cùng internal source port nhưng được cấp external mapping khác.

Ưu: tiết kiệm IPv4 public, thay đổi private addresses linh hoạt. Hạn chế: phá một số giả định end-to-end, inbound cần mapping/port forwarding hoặc traversal, state table có timeout/giới hạn. NAT không tự thay thế firewall hoặc mã hóa.

## 4.8. IPv6

IPv6 địa chỉ 128 bit, hex groups. Ví dụ 2001:db8:1:0:0:0:0:5 có thể viết 2001:db8:1::5; chỉ dùng :: một lần. IPv6 base header cố định 40 byte: Version, Traffic Class, Flow Label, Payload Length, Next Header, Hop Limit, 128-bit source/destination. Extension headers nối theo Next Header.

| Đặc điểm | IPv4 | IPv6 |
|---|---|---|
| Địa chỉ | 32 bit | 128 bit |
| Base header | 20 B tối thiểu | 40 B cố định |
| Header checksum | Có | Không |
| TTL | TTL | Hop Limit |
| Router fragmentation | Có thể nếu DF=0 | Không |
| Broadcast | Có | Không, dùng multicast/anycast phù hợp |
| Neighbor discovery | ARP | ICMPv6 Neighbor Discovery |

SLAAC và/hoặc DHCPv6 giúp cấu hình; Router Advertisement có vai trò thông báo prefix/router. IPv4-to-IPv6 migration: dual stack; tunneling (IPv6 packet là payload bên trong IPv4 packet, outer header giữa tunnel endpoints); translation (ví dụ NAT64). Tunneling không đồng nghĩa encryption.

## 4.9. Generalized forwarding, OpenFlow và middleboxes

Forwarding truyền thống match destination IP prefix, action output next hop. Generalized match-action có thể match ingress port, MAC, IP src/dst, TCP/UDP port, VLAN... và action forward, drop, modify header, gửi controller, cập nhật counter. Flow tables có priority, rule matching, counters/actions; thứ tự/priority tùy pipeline.

Ví dụ:
| Priority | Match | Action |
|---:|---|---|
| 100 | src=10.1.0.0/16, TCP dst port=443 | output 2 |
| 90 | dst=192.0.2.0/24 | output 3 |
| 0 | any | drop |

Packet match rule đầu và thứ hai sẽ dùng priority cao hơn, không mặc định dùng longest IP prefix cho mọi OpenFlow field.

Middlebox xử lý ngoài forwarding IP đơn giản: NAT, firewall, load balancer, proxy. Chúng có thể có state/inspection; làm kiến trúc mạng phức tạp, ảnh hưởng end-to-end principle. Network functions có thể triển khai bằng phần mềm/hardware.

## 4.10. Cheat sheet và luyện đề

| Dạng | Quy tắc |
|---|---|
| LPM | Prefix khớp dài nhất |
| Network/broadcast | AND mask / OR complement mask |
| VLSM | Sắp nhu cầu giảm dần; block lũy thừa hai có alignment |
| IPv4 fragment | Payload trừ cuối bội 8; offset đơn vị 8 B |
| DHCP | DORA |
| NAT | Do mapping, thay tuple/checksum |
| IPv6 | 128-bit, base 40 B, no router fragmentation |
| Scheduling | Strict priority có starvation; WFQ chia theo weight active |
| SDN forwarding | Match + action + priority |

1. IP 192.168.50.173/27: network, broadcast, usable range?
2. Các prefix 10.0.0.0/8→1, 10.2.0.0/16→2, 10.2.8.0/21→3, 0/0→4. Chọn port cho 10.2.14.9 và 10.2.16.9.
3. IPv4 total 2500, header 20, MTU 1000. Tìm payload và offset từng fragment.
4. Tại sao NAT sửa cả TCP/UDP checksum?
5. 172.20.0.1 có private không? 172.40.0.1?
6. Chọn kích thước subnet tối thiểu cho 30 hosts và 31 hosts (subnet thông thường).
7. Một datagram đi qua router: link header và TTL thay đổi thế nào?

**Đáp án:** 1) .160/27; .191; .161–.190. 2) 3 và 2. 3) Payload max 976; 976,976,528; offsets 0,122,244; total 996,996,548. 4) Transport checksum tính cả pseudo-header IP và ports/data. 5) Có; không. 6) /27 và /26. 7) Link frame mới theo next hop; TTL giảm 1; IPv4 checksum cập nhật.

**Đọc thêm:** [Chương 4](https://gaia.cs.umass.edu/kurose_ross/videos/4/) · [Bài tập subnet, NAT, LPM](https://gaia.cs.umass.edu/kurose_ross/interactive/).


---

<a id="chuong-05"></a>

# Chương 5 — Network Layer: Control Plane

> **Câu hỏi trung tâm:** Các router biết nên chuyển packet tới next hop nào bằng cách nào?

**Mục tiêu:** mô hình hóa mạng bằng đồ thị, tính bảng Dijkstra và Distance Vector, phân biệt OSPF/BGP, giải thích SDN controller, ICMP và quản trị mạng.

## 5.1. Kiến trúc control plane

- **Per-router control:** mỗi router có logic routing, trao đổi control messages với router khác, tính routing information rồi tạo forwarding state. OSPF/BGP là ví dụ.
- **Logically centralized control (SDN):** controller nhận trạng thái mạng, tính policy/rules và cài forwarding tables trên thiết bị. Có thể phân tán/replicate về vật lý để tăng reliability.

Data plane không cần chạy Dijkstra cho từng packet. Routing Information Base (RIB) chứa thông tin route; FIB tối ưu lookup theo route đã chọn. Có thể có nhiều route candidate, chính sách chọn và ECMP.

## 5.2. Routing algorithms — mô hình đồ thị

Cho $G=(V,E)$: vertex là router, edge là link, cost $c(x,y)\ge0$ cho bài Dijkstra; nếu không có link thì $\infty$. Cost có thể phụ thuộc bandwidth, administrative weight hoặc các metric khác, không nhất thiết delay vật lý.

Shortest path từ $u$ tới $v$ là đường có tổng edge cost nhỏ nhất. Hai cách tính cơ bản:

- Link-State (LS): thông tin topology toàn mạng (trong phạm vi LS), mỗi router tự tính.
- Distance-Vector (DV): mỗi router biết cost tới neighbor và distance neighbor quảng bá, cập nhật phân tán.

### Dijkstra — link-state

Ký hiệu $N'$: tập nodes đã chốt minimum distance; $D(v)$: tentative distance từ nguồn; $p(v)$: predecessor.

1. $N'=\{s\}$, $D(v)=c(s,v)$, $p(v)=s$ nếu neighbor.
2. Chọn $w\notin N'$ có $D(w)$ nhỏ nhất; thêm vào $N'$.
3. Với mọi neighbor $v$ chưa chốt: nếu $D(w)+c(w,v)<D(v)$ thì cập nhật $D(v)$ và $p(v)=w$.
4. Lặp tới khi không còn node reachable chưa chốt. Truy ngược predecessor để lấy path/next hop.

Dijkstra đúng với edge costs không âm vì đường đi qua node chưa chốt không thể làm giảm distance của node min đã chốt.

![Đồ thị mẫu và shortest-path tree từ A](assets/05-dijkstra.png)

**Bài mẫu.** Cạnh vô hướng: AB=2, AC=5, BC=1, BD=4, CD=2, CE=3, DE=2, DF=4, EF=1. Nguồn A.

Mỗi ô ghi `distance, predecessor`. Dấu — là node đã chốt; $∞$ chưa có đường biết.

| $N'$ sau bước | B | C | D | E | F |
|---|---|---|---|---|---|
| A | 2,A | 5,A | ∞ | ∞ | ∞ |
| AB | — | 3,B | 6,B | ∞ | ∞ |
| ABC | — | — | 5,C | 6,C | ∞ |
| ABCD | — | — | — | 6,C | 9,D |
| ABCDE | — | — | — | — | 7,E |
| ABCDEF | — | — | — | — | — |

Kết quả:

| Đích | Cost | Đường | Next hop từ A |
|---|---:|---|---|
| B | 2 | A-B | B |
| C | 3 | A-B-C | B |
| D | 5 | A-B-C-D | B |
| E | 6 | A-B-C-E | B |
| F | 7 | A-B-C-E-F | B |

Khi tie, có thể chọn một predecessor theo quy tắc đề hoặc giữ nhiều equal-cost next hops nếu bài cho phép. Không cộng chi phí đường đi vòng lại. Complexity bản scan đơn giản $O(V^2)$, dùng heap tùy biểu diễn có thể gần $O((V+E)\log V)$.

LS protocols flood link-state advertisements, dùng sequence/age và đồng bộ database; flooding chính xác mới đảm bảo nodes có topology nhất quán. Nếu link cost phụ thuộc load và các router cùng đổi route, có thể gây oscillation. LS không đảm bảo mạng không bao giờ nghẽn.

### Bellman–Ford / Distance Vector

![Distance vector: dùng thông tin từ neighbor](assets/05-dv.png)

$$D_x(y)=\min_{v\in neighbors(x)}\{c(x,v)+D_v(y)\}.$$

Mỗi node $x$ biết cost tới neighbors. Lưu distance vector của mình và vector nhận từ neighbor; khi cost địa phương hoặc DV nhận được thay đổi, recompute. Nếu DV thay đổi, quảng bá cho neighbor.

**Ví dụ đồng bộ từng vòng:** A–B cost 2, B–C cost 3, A–C cost 9.

| Node | Ban đầu (A,B,C) | Sau trao đổi 1 vòng |
|---|---|---|
| A | (0,2,9) | (0,2,5) |
| B | (2,0,3) | (2,0,3) |
| C | (9,3,0) | (5,3,0) |

A tính $\min(9+0,2+3)=5$, chọn B làm next hop C. Mạng hội tụ trong ví dụ đơn giản ngay vòng đó vì đã có đủ vector. DV trong thực tế trao đổi asynchronous, không cần cùng clock.

### Count-to-infinity

Khi link bị hỏng, thông tin cũ có thể khiến hai router tin lẫn nhau có đường tới đích.

Giả sử X–Y cost 1, Y–Z cost 1, X không có link tới Z. Ổn định: Y đến Z=1; X đến Z=2 via Y. Nếu Y–Z hỏng, Y có thể nhận vector cũ của X (distance 2) và tưởng đường via X cost 3. X sau đó thấy Y=3 nên tăng lên 4; tiếp diễn tới giá trị infinity theo giao thức.

**Poisoned reverse:** nếu X đi Z qua Y, X quảng bá Z=∞ cho Y. Khắc phục nhiều vòng lặp 2 nodes; không giải quyết mọi loop nhiều nodes. Split horizon/triggered updates/giới hạn metric giúp hội tụ. Tin link tốt thường lan nhanh; tin xấu có thể chậm.

| So sánh | Link State | Distance Vector |
|---|---|---|
| Thông tin | Topology toàn vùng | Distance quảng bá từ neighbors |
| Tính toán | Dijkstra | Bellman–Ford |
| Control traffic | Flood LSAs | Trao đổi vectors local |
| Hội tụ | Có thể nhanh nhưng còn database sync | Có thể count-to-infinity |
| Ví dụ | OSPF | RIP (metric hop count, giới hạn) |

## 5.3. Intra-AS routing: OSPF

Internet chia thành Autonomous Systems (AS), mỗi AS có quản trị và chính sách riêng. Intra-AS lựa chọn route trong AS; inter-AS trao đổi reachability giữa AS.

**OSPF (Open Shortest Path First):** link-state IGP, trao đổi LSAs và tính shortest path theo OSPF cost. Routers duy trì link-state database, flood trong phạm vi phù hợp. Hỗ trợ authentication, equal-cost multipath tùy cấu hình, nhiều area.

Hierarchical OSPF: backbone Area 0 kết nối các area, Area Border Router chuyển thông tin giữa area; AS Boundary Router kết nối thông tin định tuyến từ hệ thống khác. Area giảm phạm vi flooding và tính toán. Không nhầm OSPF cost với BGP AS_PATH.

## 5.4. Inter-AS routing: BGP

![BGP quảng bá prefix giữa các AS](assets/05-bgp.png)

BGP là path-vector protocol. Cung cấp reachability tới IP prefixes và thuộc tính để chọn route theo policy. Phiên BGP dùng TCP port 179.

- **eBGP:** giữa router thuộc AS khác nhau.
- **iBGP:** trao đổi BGP routes trong cùng AS (không nhầm với IGP).
- AS_PATH: danh sách AS route đã đi qua, dùng phát hiện loop (AS thường bác route chứa AS của mình).
- NEXT_HOP: địa chỉ next-hop BGP; router phải biết cách đi tới địa chỉ đó qua routing nội bộ.
- LOCAL_PREF: chính sách local trong AS (giá trị cao thường ưu tiên).
- MED: gợi ý điểm vào phù hợp trong một số tình huống.

**Mô hình lựa chọn thường dạy:** chính sách/local preference trước, AS_PATH ngắn hơn trong các route còn lại, sau đó tiêu chí khác như eBGP/iBGP, MED tùy trường hợp, IGP cost tới next hop (hot-potato), tie-breaker. Thứ tự đầy đủ phụ thuộc implementation và policy; không nói BGP luôn chọn ít AS nhất.

Hot-potato routing: khi các tiêu chí BGP trước đó tương đương, một AS có thể cố đưa traffic ra khỏi AS qua exit có IGP cost nhỏ. Exit gần hơn bên trong AS chưa chắc đường toàn Internet nhanh hơn.

**Ví dụ:** hai route đến P: route A AS_PATH dài 2, LOCAL_PREF=100; route B AS_PATH dài 4, LOCAL_PREF=200. Nếu local preference được xét trước thì chọn B. Nếu local-pref bằng nhau và không có tiêu chí khác ưu tiên thì có thể chọn A.

Policy kinh doanh: customer/provider/peer relationships ảnh hưởng route import/export. Một mạng có thể quảng bá route cho customer nhưng không muốn chuyển traffic miễn phí giữa hai provider/peer. BGP không phải thuật toán tối thiểu global link delay.

**Lưu ý:** Route advertisements thông báo khả năng tới prefix, không phải gửi dữ liệu. BGP reachability + IGP next-hop resolution + FIB mới cho forwarding thực tế.

## 5.5. SDN control plane

![Controller quan sát topology, tính flow rules và cài xuống switch](assets/05-sdn.png)

Controller có thể gồm communication, network-wide state, northbound APIs cho applications. Southbound protocol như OpenFlow cho controller cài flow entries, truy vấn stats, nhận sự kiện packet-in/port status. Network application yêu cầu policy (routing, segmentation, traffic engineering); controller triển khai xuống devices.

- Reactive: packet chưa match có thể báo controller, controller tính rồi cài rule.
- Proactive: cài rule trước khi flow tới.
- Challenge: scalability, consistency lúc cập nhật, failure/recovery, security. Logically centralized không có nghĩa một điểm lỗi vật lý duy nhất.

## 5.6. ICMP

ICMP mang thông tin báo lỗi và chẩn đoán network layer, đóng gói trong IP.

- Echo Request/Reply: ping.
- Destination Unreachable: không tới được đích, port, network hoặc lý do phù hợp.
- Time Exceeded: TTL/Hop Limit hết.
- IPv6 Packet Too Big: hỗ trợ PMTUD.

Traceroute gửi probe với TTL/Hop Limit tăng dần. Router bỏ probe khi TTL hết, có thể trả ICMP Time Exceeded. Khi đến đích, dấu hiệu kết thúc tùy loại probe (UDP, ICMP, TCP). Không nhận ICMP có thể do filtering/rate limit, không chứng minh router chết. ICMP không sửa trực tiếp IP datagram đã mất.

## 5.7. Network management

Quản trị gồm fault, configuration, accounting, performance, security. Model manager–managed device: thiết bị có agent, đối tượng quản lý và dữ liệu trạng thái.

- SNMP: manager GET/GETNEXT/GETBULK hoặc SET theo quyền; agent có thể gửi trap/inform. MIB mô tả đối tượng qua OID. SNMPv3 hỗ trợ authentication/privacy.
- NETCONF: giao thức thao tác config/state theo mô hình dữ liệu, thường qua SSH; hỗ trợ operations và datastore tùy capability.
- YANG: ngôn ngữ mô hình hóa dữ liệu config/state, RPC/notification; không phải transport protocol.
- Telemetry: thu thập metrics/events để quan sát mạng, hữu ích kiểm chứng policy.

## 5.8. Cheat sheet và luyện đề

| Khái niệm | Phải nhớ |
|---|---|
| Dijkstra | Chốt min tentative rồi relax |
| DV | $D_x(y)=\min_v[c(x,v)+D_v(y)]$ |
| Count-to-infinity | Router tin route cũ của nhau |
| OSPF | Intra-AS, link state, area |
| BGP | Inter-AS, path vector, policy |
| SDN | Controller phân phối match-action rules |
| ICMP | Error/diagnostic, ping/traceroute |
| SNMP/NETCONF/YANG | Monitor/manage, config protocol, data model |

**Bài luyện**

1. Đồ thị vô hướng S–A=4, S–B=1, B–A=2, A–T=1, B–T=6. Lập bảng Dijkstra từ S, shortest path tới T.
2. X có neighbor A cost 3 và B cost 6; A báo D(A,Z)=7, B báo D(B,Z)=2. X chọn route nào?
3. Khi route tốt ngắn hơn nhưng LOCAL_PREF thấp hơn route khác, BGP có nhất thiết chọn route ngắn?
4. Vì sao iBGP khác OSPF dù đều hoạt động trong AS?
5. Phân biệt controller logic centralized với deployment vật lý.
6. Vì sao ICMP Time Exceeded hữu ích cho traceroute?

**Đáp án:** 1) Sau S: A=4,S; B=1,S; T=∞. Chốt B → A=3,B; T=7,B. Chốt A → T=4,A. Chốt T. Path S-B-A-T, cost 4. 2) Min(3+7,6+2)=8 qua B. 3) Không, policy trước. 4) iBGP mang inter-domain reachability và policy, OSPF cung cấp topology/shortest route nội bộ. 5) Một view/control abstraction có thể chạy nhiều controller replicas. 6) Thăm dò TTL tăng dần khiến các hop trả tín hiệu khi TTL hết.

**Đọc thêm:** [Chương 5](https://gaia.cs.umass.edu/kurose_ross/videos/5/) · [Bài tập Dijkstra/Bellman–Ford](https://gaia.cs.umass.edu/kurose_ross/interactive/).


---

<a id="chuong-06"></a>

# Chương 6 — Link Layer and LANs

> **Câu hỏi trung tâm:** Hai thiết bị trong cùng một link hoặc LAN truyền frame, phát hiện lỗi, chia sẻ môi trường và tìm địa chỉ MAC như thế nào?

**Mục tiêu:** hiểu error detection/correction, multiple access, ARP, Ethernet switching, VLAN, MPLS, data center; kết nối toàn bộ stack.

## 6.1. Link-layer services

Node: host/router; link: kênh nối các node liền kề; frame: datagram được đóng gói theo link-layer protocol.

- Framing: xác định đầu/cuối frame, thêm header/trailer.
- Link access: khi môi trường chia sẻ, điều phối quyền gửi.
- Error detection có thể drop frame lỗi; error correction có thể sửa.
- Reliable delivery tùy link (Wi-Fi thường link ACK/retry; Ethernet cơ bản không).
- Half-duplex có thể truyền hai hướng nhưng không đồng thời; full-duplex truyền đồng thời.

Hardware NIC và driver triển khai phần lớn link functions. Link-layer reliability chỉ bảo vệ một hop, không thay thế end-to-end TCP.

## 6.2. Error detection and correction

Cho dữ liệu D và error-detection/correction bits EDC. Receiver nhận D', EDC' và kiểm tra tính phù hợp. Không phương pháp hữu hạn nào phát hiện mọi corruption tùy ý.

### Parity

Even parity thêm 1 bit sao tổng số bit 1 chẵn. Phát hiện mọi số lẻ bit lỗi nhưng không phát hiện mọi số chẵn lỗi.

Ví dụ D=1011001 có 4 bit 1 → parity=0. Nếu một bit đổi, tổng parity lẻ.

![Parity hai chiều: giao điểm dòng và cột lỗi](assets/06-parity.png)

**Two-dimensional parity:** xếp data thành matrix, thêm parity từng hàng và cột. Một bit lỗi tạo một hàng sai và một cột sai, giao điểm xác định bit cần sửa. Không bảo đảm sửa mọi lỗi nhiều bit (mẫu rectangle 4 bit có thể không bị phát hiện).

Hamming distance tối thiểu $d_{min}$ giữa codewords cho khả năng phát hiện tối đa $d_{min}-1$ bit errors và sửa tối đa $\lfloor(d_{min}-1)/2\rfloor$ trong mô hình mã khối đó.

### Checksum

Internet checksum cộng word theo one's complement như Chương 3. Đơn giản, dễ triển khai phần mềm; CRC thường mạnh hơn đối với burst errors theo polynomial được chọn.

### CRC — Cyclic Redundancy Check

![CRC bằng phép chia XOR](assets/06-crc.png)

Cho data bitstring D, generator G dài $r+1$ bit (đầu/cuối thường 1). Ta muốn truyền T sao cho modulo-2 division $T/G$ remainder 0.

1. Append $r$ zero vào D (nhân đa thức với $2^r$ theo cách biểu diễn bit).
2. Chia XOR (không carry/borrow) cho G, lấy remainder R dài r bit.
3. T = D concatenated R. Vì modulo 2, phép cộng và trừ đều XOR.
4. Receiver chia T' cho G. Remainder khác 0 → phát hiện lỗi.

$$R=(D\cdot 2^r)\bmod G \quad\text{(phép toán đa thức GF(2)).}$$

**Bài mẫu:** D=1101, G=1011, r=3.

```text
1101000
1011000 XOR (G dịch 3)
-------
0110000
0101100 XOR (G dịch 2)
-------
0011100
0010110 XOR (G dịch 1)
-------
0001010
0001011 XOR (G dịch 0)
-------
0000001
```

R=001, T=1101001. Receiver chia T cho 1011 → remainder 000. Generator phù hợp có thể phát hiện mọi burst dài ≤r và nhiều lỗi khác; CRC không cung cấp chống sửa dữ liệu chủ ý.

## 6.3. Multiple access protocols

Point-to-point như full-duplex switched Ethernet; broadcast/shared medium như Wi-Fi, Ethernet hub lịch sử, upstream cable. Nếu hai truyền dẫn chồng lấn trên môi trường, collision/nhiễu có thể làm mất frame.

![Random access có thể va chạm; TDMA chia slot](assets/06-mac.png)

Một MAC lý tưởng: một node active dùng rate R; nhiều node có thể chia công bằng; decentralize khi phù hợp và đơn giản.

### Channel partitioning

- TDMA: phân chia time slots. Node không data vẫn có thể có slot rỗi.
- FDMA: chia frequency bands.
- CDMA: dùng mã spreading phân tách tín hiệu (Chương 7).

### Random access

**Slotted ALOHA:** tất cả frame dài cùng thời gian slot, nodes đồng bộ thời gian; khi có frame, truyền tại đầu slot. Nếu collision, thử lại với xác suất p ở slot sau. Với N nodes luôn có frame, mỗi node gửi độc lập xác suất p:

$$P(\text{một success})=Np(1-p)^{N-1}.$$

Tối ưu $p=1/N$; khi N lớn $S\to1/e≈0.368$. Pure ALOHA truyền ngay, vulnerable period 2 frame times, throughput lý tưởng cực đại $1/(2e)≈0.184$ dưới mô hình chuẩn.

**CSMA:** listen before transmit. Nếu channel idle, gửi; busy, defer. Vẫn collision vì propagation delay giữa nodes.

**CSMA/CD** (shared half-duplex Ethernet cũ):
1. Sense carrier; gửi khi idle.
2. Theo dõi tín hiệu trong lúc gửi.
3. Collision → abort và jam signal theo cơ chế Ethernet.
4. Binary exponential backoff chọn thời gian chờ ngẫu nhiên rồi thử lại.

Sau collision thứ m, quy tắc textbook Ethernet chọn K trong $\{0,\ldots,2^{\min(m,10)}-1\}$ và chờ K slot times; frame có attempt limit, Ethernet cổ điển slot time 512 bit-times ở các tốc độ liên quan. Không áp dụng cho full-duplex switched Ethernet.

Để sender phát hiện collision tệ nhất khi tín hiệu đi tới node xa rồi phản hồi về, thời gian truyền frame cần $L/R\ge 2d_{prop}$ trong mô hình đơn giản. Suy ra $L_{min}\ge2Rd_{prop}$. CSMA/CD efficiency gần $1/(1+5d_{prop}/d_{trans})$ theo mô hình textbook (ước lượng, không phổ quát).

**Ví dụ:** 10 Mb/s, propagation one-way 20 μs. Min frame bảo đảm điều kiện lý tưởng $2×10^7×20×10^{-6}=400$ bit=50 B; chuẩn Ethernet còn quy định minimum frame 64 B theo cấu hình tiêu chuẩn, không lấy giá trị bài làm thông số chuẩn.

### Taking turns

Polling: controller hỏi từng node; overhead polling và controller failure. Token passing: token luân phiên giữa nodes; chỉ node đang có token truyền, quản lý token mất/collision. DOCSIS cable kết hợp kênh downstream và upstream được điều phối, có contention cho yêu cầu gửi và scheduling cho data; chi tiết phụ thuộc thế hệ.

## 6.4. MAC addresses và ARP

MAC address Ethernet thường 48 bit, hex; broadcast FF:FF:FF:FF:FF:FF. MAC dùng trên local link/LAN, địa chỉ IP dùng routing qua mạng. MAC có thể được thay đổi/randomize; không phải vĩnh viễn không đổi.

ARP giải quyết IPv4 next-hop IP → MAC trên cùng broadcast domain. ARP table có timeout.

![ARP request broadcast, reply thường unicast](assets/06-arp.png)

Nếu A và B cùng subnet, A hỏi MAC của B. Nếu B khác subnet, A tìm MAC của default gateway/next hop, không ARP hỏi MAC B ở xa. ARP request thường broadcast; reply thường unicast. Router không relay broadcast ARP giữa các LAN thông thường.

![Hai hop Ethernet: IP endpoints và MAC theo hop](assets/06-hop.png)

**Ví dụ:** host A (192.168.1.10, MAC A) gửi tới B (192.168.2.8, MAC B) qua router R có interface R1 ở subnet A và R2 ở subnet B.

| Link | IP nguồn → đích | MAC nguồn → đích |
|---|---|---|
| A → R1 | A IP → B IP | A → R1 |
| R2 → B | A IP → B IP | R2 → B |

Giả sử không NAT. IP TTL giảm tại R, header checksum IPv4 cập nhật; transport ports giữ nguyên. Router phải tìm MAC B nếu chưa có ARP entry trên LAN B.

## 6.5. Ethernet và switched LANs

Ethernet frame (các thành phần truyền trên wire): preamble 7 B + SFD 1 B (đồng bộ; không tính trong kích thước MAC frame thông thường), destination MAC 6, source MAC 6, type/length 2, payload/pad 46–1500 B trong Ethernet chuẩn không tag, FCS 4 B. Tối thiểu MAC frame 64 B, tối đa thông thường 1518 B không VLAN tag; jumbo frames/802.1Q thay đổi giới hạn. Inter-frame gap khác header.

Ethernet connectionless và best effort, receiver kiểm tra FCS, frame lỗi drop. Full-duplex point-to-point giữa switch và hosts không dùng CSMA/CD (không shared collision domain thông thường). Hub lặp tín hiệu ra các cổng, shared collision domain; switch học MAC, mỗi port/link riêng.

### Self-learning switch

![Switch học source MAC và forwarding theo destination](assets/06-switch.png)

Khi nhận frame ingress port p, switch:

1. Học hoặc refresh mapping `(VLAN, source MAC) → p`.
2. Nếu destination broadcast/multicast cần flood theo policy, hoặc unknown unicast → flood các ports phù hợp trong VLAN trừ ingress.
3. Nếu destination đã biết trên port khác → forward tới port ấy.
4. Nếu destination đã biết cùng ingress → filter (không gửi lại).
5. Entries age out; loop L2 cần tránh (Spanning Tree hoặc kiến trúc phù hợp).

**Trace bài mẫu:** A port1, B port2, C port3, D port4; switch rỗng.

| Frame | Entry học | Forward ra |
|---|---|---|
| A→C | A:1 | Flood 2,3,4 |
| C→A | C:3 | 1 |
| B→C | B:2 | 3 |
| D→B | D:4 | 2 |
| A→D | A:1 refresh | 4 |

Switch học từ **source**, không học C:3 chỉ vì packet A tới C khi chưa thấy source C.

### VLAN

![VLAN phân chia broadcast domain logic](assets/06-vlan.png)

VLAN chia một hạ tầng switch vật lý thành nhiều LAN logic. Access port thuộc một VLAN thường truyền frame untagged tới host. Trunk nối các switch/router, mang nhiều VLAN bằng 802.1Q tag (thường thêm 4 B, VLAN ID 12 bit). Broadcast từ VLAN10 không flood tới VLAN20; liên VLAN cần routing (router-on-a-stick hoặc L3 switch). VLAN không tự mã hóa hay thay thế access control.

## 6.6. Link virtualization: MPLS

MPLS dùng label ở giữa L2/L3 theo cách triển khai phổ biến. Ingress router phân loại packet vào forwarding equivalence class, push label; label switching routers lookup label, swap; egress pop label, xử lý tiếp IP. Có thể xây path theo traffic engineering hoặc VPN. Label có ý nghĩa local/phạm vi, không phải địa chỉ IP global; không tự cung cấp encryption.

## 6.7. Data center networking

Data center có nhiều server/rack. Top-of-Rack switches kết nối servers, fabric nhiều tầng (leaf/spine, fat-tree) cung cấp nhiều path giữa racks. East-west traffic giữa servers có thể lớn so với north-south traffic ra/vào data center. ECMP chia flows qua paths tương đương; oversubscription, incast, latency tail và queue là vấn đề cần quản lý.

Load balancer phân phối requests hoặc connections tới backends. SDN/overlay hỗ trợ cấu hình logic. Không nhầm data center fabric với Internet core dù đều dùng switching/routing.

## 6.8. A day in the life of a web request — tổng hợp stack

Giả sử laptop mới nối LAN, cache rỗng, site ở subnet khác và dùng HTTPS.

![Luồng các protocol khi truy cập Web](assets/06-web-journey.png)

1. Link: laptop join Ethernet/Wi-Fi. DHCP lấy IP, mask, gateway, DNS.
2. Nếu DNS resolver ở mạng khác: host chọn gateway và ARP lấy MAC gateway; nếu local hỏi MAC resolver.
3. DNS query (UDP/TCP hoặc encrypted DNS tùy cấu hình) đi qua router theo FIB, nhận IP server.
4. Browser thiết lập TCP (HTTP/1.1 hoặc /2) tới server, thực hiện TLS handshake, gửi HTTP request; hoặc QUIC với HTTP/3.
5. Mỗi hop: Ethernet/Wi-Fi frame chứa IP datagram. Switch học MAC và chuyển frame; router bóc frame, tra IP, giảm TTL và đóng frame mới.
6. TCP/QUIC xử lý reliability, flow/congestion control. Server trả dữ liệu, browser parse HTML và yêu cầu tài nguyên.
7. Nếu NAT ở gateway, IP/port mapping được duy trì; nếu CDN/cache, đích có thể là edge/cache.

Câu hỏi thi thường yêu cầu ghi protocol từng tầng, IP/MAC src/dst tại từng đoạn, và thứ tự DHCP–ARP–DNS–TCP/TLS–HTTP. Trình tự thực có cache/IPv6/config khác, đừng khẳng định luôn cần mọi bước.

## 6.9. Cheat sheet và tự kiểm tra

| Dạng | Nhớ |
|---|---|
| CRC | D thêm r zero, XOR division, append remainder |
| Slotted ALOHA | $Np(1-p)^{N-1}$, max tiệm cận 1/e |
| CSMA/CD min size | $L/R\ge2d_{prop}$ (mô hình) |
| ARP | Next-hop IPv4 → MAC local |
| Switch | Learn source; filter/forward/flood destination |
| VLAN | Broadcast domain tách logic; routing qua VLAN |
| MPLS | Push/swap/pop label |
| Ethernet | Header/MAC/FCS; full-duplex khác hub |

1. Data D=1001, G=1011. Tính CRC 3 bit.
2. 4 nodes slotted ALOHA, p=0.25. Xác suất có đúng một node gửi?
3. Link 100 Mb/s, propagation one-way 4 μs. Min frame lý tưởng CSMA/CD?
4. A→B unknown, B→A, C→B trên switch rỗng có ports 1,2,3. Mapping/forward lần lượt?
5. A gửi IP tới khác subnet, A cần MAC của ai?
6. Vì sao Ethernet switch không giảm số broadcast domains nếu không VLAN?
7. FCS có bảo đảm authentication?

**Đáp án:** 1) D||000=1001000; remainder 110; T=1001110. 2) $4×0.25×0.75^3=0.421875$. 3) 800 bit=100 byte theo mô hình, không phải mặc định chuẩn. 4) Learn A:1 flood 2,3; learn B:2 forward 1; learn C:3 forward 2. 5) Next hop gateway. 6) L2 flood broadcast trong VLAN, switch chia collision domains nhưng không tự chia broadcast domains. 7) Không, CRC không chống sửa chủ ý.

**Đọc thêm:** [Chương 6](https://gaia.cs.umass.edu/kurose_ross/videos/6/) · [Interactive CRC, switch, ALOHA](https://gaia.cs.umass.edu/kurose_ross/interactive/).


---

<a id="chuong-07"></a>

# Chương 7 — Wireless and Mobile Networks

> **Câu hỏi trung tâm:** Vì sao truyền không dây khó hơn truyền có dây, và làm sao giữ kết nối khi thiết bị di chuyển?

**Mục tiêu:** hiểu wireless channel, SNR/BER, hidden terminal, CDMA, 802.11 MAC, Wi-Fi association, cellular 4G/5G, mobility management.

## 7.1. Thành phần và phân loại

- Wireless host (UE): thiết bị chạy ứng dụng.
- Wireless link: truyền bằng sóng vô tuyến, bandwidth/phạm vi phụ thuộc công nghệ và môi trường.
- Base station/access point (AP): kết nối wireless hosts với mạng hạ tầng.
- Network infrastructure: wired/core network phía sau.

**Infrastructure mode:** host qua AP/base station. **Ad hoc:** hosts giao tiếp trực tiếp, có thể tự định tuyến multihop. Single-hop vs multi-hop và infrastructure vs ad hoc là hai trục phân loại độc lập.

Wireless không đồng nghĩa mobile: desktop nối Wi-Fi là wireless nhưng thường không di chuyển; thiết bị có thể di chuyển giữa wired networks. Mobility quản lý thay đổi nơi kết nối, wireless quản lý truyền qua radio.

## 7.2. Đặc tính đường truyền không dây

- **Path loss:** công suất thu giảm theo khoảng cách.
- **Interference:** tín hiệu khác cùng hoặc lân cận phổ gây nhiễu.
- **Multipath propagation:** sóng phản xạ đi nhiều đường, đến lệch thời gian/pha.
- **Fading:** chất lượng tín hiệu biến động do môi trường/chuyển động.
- **Noise:** nhiễu nền. **SNR** = công suất tín hiệu trên công suất nhiễu; SINR tính thêm interference.

$$SNR_{dB}=10\log_{10}(P_{signal}/P_{noise}).$$

SNR cao thường cho phép modulation/coding rate cao hơn với cùng BER target. **BER** là xác suất/tỷ lệ bit lỗi. Đặt modulation nhanh hơn trong SNR thấp có thể tăng BER, retransmission và giảm goodput. Rate adaptation chọn MCS phù hợp. Shannon capacity lý tưởng:

$$C=B\log_2(1+SNR)$$

trong đó $B$ là Hz, SNR tuyến tính (không dùng trực tiếp dB). Đây là theoretical bound của mô hình AWGN lý tưởng; throughput Wi-Fi thực thấp hơn do overhead, interference, half-duplex, contention.

**Ví dụ:** signal 100 mW, noise 1 mW → SNR=100=20 dB. Với 1 MHz, Shannon ≈ $10^6\log_2(101)≈6.66$ Mb/s.

![Hidden-terminal: A và C không nghe nhau nhưng cùng gửi tới B](assets/07-hidden.png)

Wireless receiver có thể nhận interference dù sender thấy idle. Hidden terminal: hai sender không nghe nhau nhưng tín hiệu chồng ở receiver. Exposed terminal: nghe một transmission và defer dù gửi tới receiver khác có thể không gây collision. CSMA/CD khó dùng radio vì tín hiệu mình gửi mạnh hơn tín hiệu nhận và collision xảy ra tại receiver, không nhất thiết sender.

### CDMA

CDMA phân tách users bằng spreading codes. Trong mô hình đồng bộ lý tưởng, dùng codes trực giao (inner product 0), chips ±1. Mỗi bit $d\in\{-1,+1\}$ nhân code vector $c$ dài m, tổng tín hiệu là $s=\sum d_i c_i$. Receiver correlate:

$$\hat d_k=\frac{s\cdot c_k}{m}.$$

Nếu codes trực giao và cùng biên độ lý tưởng sẽ lấy đúng bit của user k.

Ví dụ $c_A=(1,1,-1,-1)$, $c_B=(1,-1,1,-1)$; $d_A=+1,d_B=-1$.

$s=c_A-c_B=(0,2,-2,0)$. Dot với $c_A$: 4/4=+1; dot với $c_B$: -4/4=-1. Trong thực tế nhiễu, lệch thời gian, near-far effect làm cần power control và xử lý phức tạp. OFDMA thay vì CDMA là công nghệ access phổ biến trong nhiều hệ mới.

## 7.3. 802.11 Wi-Fi

BSS (Basic Service Set): AP và các stations cùng liên kết với AP. ESS: nhiều BSS kết nối distribution system, có thể dùng cùng SSID. SSID là tên mạng; BSSID thường nhận diện BSS (thường MAC của radio/AP interface). AP dùng beacon và probe để discovery; association thiết lập quan hệ station-AP. Authentication/security và IP configuration (DHCP) là bước liên quan, nhưng association không tự cấp IP.

- Passive scanning: lắng nghe beacon, chọn AP.
- Active scanning: gửi probe request, nhận probe response, association; cách chọn còn phụ thuộc client.
- Channels: phổ chia thành các kênh, một số trùng lấn; 2.4/5/6 GHz tùy thiết bị/vùng.

### CSMA/CA

802.11 MAC tránh collision thay vì detect collision khi truyền. Mô hình DCF:

1. Sense medium. Nếu idle trong khoảng DIFS và theo quy tắc backoff, station có thể bắt đầu truyền.
2. Nếu busy, chọn/random backoff từ contention window khi phù hợp; đếm xuống khi idle, freeze khi channel busy, resume khi idle lại.
3. Khi counter về 0, gửi frame.
4. Receiver nhận đúng, sau SIFS gửi link-layer ACK.
5. Không thấy ACK → có thể do loss/collision; tăng contention window theo giới hạn, thử lại.

SIFS ngắn hơn DIFS, ưu tiên ACK/CTS và các frame đáp ứng. Frame mang duration để stations cập nhật NAV (virtual carrier sensing). 802.11 còn có EDCA/QoS và nhiều biến thể khác; không phải mọi exchange đều theo một timeline y hệt.

![RTS/CTS tùy chọn giảm chi phí collision với frame dài](assets/07-wifi.png)

RTS/CTS là tùy chọn: sender gửi RTS nêu duration; AP trả CTS; stations nghe được RTS/CTS defer. Nếu hidden station không nghe RTS nhưng nghe CTS từ AP, nó có thể tránh gửi trong reservation interval. RTS/CTS vẫn có overhead và không loại mọi collision.

**Bài timing:** giả sử một lần gửi thành công, backoff 5 slot ×9 μs, DIFS 34 μs, DATA 200 μs, SIFS 16 μs, ACK 40 μs, bỏ propagation. Tổng $34+45+200+16+40=335$ μs. Payload 1200 B → goodput của cycle là $9600/(335\times10^{-6})≈28.66$ Mb/s. Thời gian cụ thể do PHY/standard quyết định; đây là số bài giả định.

### Frame format và địa chỉ

802.11 frame có Frame Control, Duration/ID, các Address fields (tối đa 4), Sequence Control, tùy QoS/HT control, payload, FCS. Ba hoặc bốn địa chỉ tùy To DS/From DS. Trong infrastructure, cần phân biệt immediate transmitter/receiver radio với source/destination cuối ở distribution system.

Ví dụ station A tới AP để gửi tới host B trong distribution network: receiver radio = AP; transmitter = A; destination cuối = B. Không coi mọi Address1/2/3 luôn giống một Ethernet src/dst mapping.

Các kỹ thuật: adaptive rate, power saving (AP buffer để station ngủ), MIMO, OFDM/OFDMA và aggregation tăng throughput, nhưng tùy phiên bản. Bluetooth dùng mạng cá nhân phạm vi ngắn; có hopping/điều phối theo biến thể.

## 7.4. Cellular: 4G LTE và 5G

![UE, radio access network, mobile core và Internet](assets/07-cellular.png)

**4G LTE (mô hình textbook):**

- UE: SIM/credentials, radio protocol stack.
- eNodeB: base station, radio resource scheduling, handover coordination.
- EPC (Evolved Packet Core): MME (control/mobility signaling), HSS (subscriber data), Serving Gateway (S-GW), PDN Gateway (P-GW) cho user-plane routing/tunnels, tùy architecture.
- GTP tunnels vận chuyển packet giữa các thành phần core; tunnel identifier phân biệt bearer/session. IP packet của UE là payload trong tunnel network. Không nhầm tunnel outer headers với địa chỉ IP ứng dụng.

Radio channels được chia theo frequency/time/resource blocks. LTE dùng OFDMA downlink và SC-FDMA uplink; scheduler cấp radio resources, không giống hoàn toàn random access Wi-Fi. Có control signaling để attach/authenticate, thiết lập bearer/PDN connection, paging khi UE idle.

**5G:** New Radio (NR), gNodeB, 5G Core service-based. AMF (access and mobility management), SMF (session management), UPF (user plane forwarding), UDM/AUSF (subscriber/authentication roles). 5G hỗ trợ network slicing và các profile dịch vụ khác nhau như eMBB, URLLC, mMTC; giá trị thực tế tùy deployment. NSA có thể dựa hạ tầng 4G; SA dùng 5G core. mmWave có capacity cao nhưng dễ bị block và phạm vi phụ thuộc môi trường; không phải toàn bộ 5G là mmWave.

## 7.5. Mobility management: nguyên lý

Mobile host thay đổi point of attachment. Nếu dùng IP mới khi chuyển subnet, các connections gắn với IP cũ có thể mất. Mobility cần định danh/định vị và cập nhật forwarding sao cho peer vẫn tìm được host.

- Home network: mạng có identity/địa chỉ gốc.
- Visited network: mạng hiện tại.
- Home agent/anchor: nơi biết mapping mobile identity/home address tới current location theo mô hình.
- Care-of address (Mobile IP): địa chỉ/định vị tại visited network.

**Indirect routing:** correspondent gửi tới home network; anchor tunnel tới location hiện tại; có thể tạo triangle routing không tối ưu. **Direct routing:** correspondent/agent cập nhật location rồi gửi trực tiếp, giảm detour nhưng cần signaling, bảo mật cập nhật, quản lý khi host di chuyển.

Mobile IP là mô hình/legacy protocol đáng học để hiểu mobility; mạng cellular hiện đại có cơ chế riêng. QUIC connection migration có thể giúp ứng dụng duy trì connection khi IP thay đổi, không thay thế toàn bộ mobility management.

![Handover: chuyển base station và cập nhật forwarding](assets/07-mobility.png)

## 7.6. Mobility trong thực tế

**Association/handover:** station hoặc mạng đánh giá link quality; chọn/chuẩn bị target cell/AP; chuyển radio connection; cập nhật path/tunnel và state. Handover không nhất thiết đổi IP (đặc biệt trong mobility anchor); có thể brief interruption, loss, duplicate, reordering. Roaming giữa mạng/operator có home credentials, visited network authentication và thỏa thuận chính sách.

Ví dụ LTE: UE đo reference signals; eNodeB và mạng chuẩn bị target, radio handover được thực hiện, user-plane path được chuyển. Core anchor có thể giữ PDN IP trong một phạm vi mobility nhất định. Khi roaming có thể home-routed hoặc local breakout tùy architecture.

## 7.7. Impact on higher-layer protocols

Wireless loss không phải lúc nào do congestion: interference/fading cũng gây loss. TCP loss-based có thể giảm cwnd khi không có congestion thật. Link retransmission giảm residual loss nhưng thêm delay/jitter; handover có thể làm thay đổi RTT hoặc reorder. Ứng dụng streaming dùng buffer, rate adaptation; transport/mobile systems có thể hỗ trợ mobility và recovery thích hợp.

Không được diễn giải Wi-Fi chậm = ISP chậm. Đo riêng RSSI/SNR, retransmissions, contention, link rate, WAN throughput để tìm bottleneck.

## 7.8. Cheat sheet và tự kiểm tra

| Dạng | Nhớ |
|---|---|
| Wireless loss | Noise, interference, path loss, multipath |
| SNR dB | $10\log_{10}(P_s/P_n)$ |
| CDMA | Correlate với spreading code |
| Hidden terminal | Hai sender không nghe nhau, collision tại receiver |
| CSMA/CA | Sense/defer/backoff/ACK; RTS/CTS optional |
| SIFS vs DIFS | SIFS ngắn hơn và ưu tiên phản hồi |
| 4G/5G | Radio access + mobile core, user/control plane |
| Mobility | Identity/location, anchor/tunnel/handover |

1. SNR 30 dB tương ứng tỷ lệ công suất bao nhiêu?
2. Hai sender cùng nghe AP nhưng không nghe nhau. Vì sao CSMA vẫn collision?
3. Có cần RTS/CTS cho mọi Wi-Fi frame? Vì sao?
4. Code A=(1,-1,1,-1), B=(1,1,-1,-1); bit A=-1, B=+1. Tổng s và decode A/B?
5. So sánh direct/indirect routing về path và signaling.
6. Handover có luôn phải thay IP? TCP có thể phản ứng thế nào khi radio drop dù mạng không nghẽn?

**Đáp án:** 1) 1000. 2) Carrier sense tại sender không phát hiện hidden sender; interference gặp tại AP. 3) Không, overhead có thể lớn, nhất là frame ngắn. 4) s=(0,2,-2,0), dot với A=-4/4=-1; B=4/4=+1. 5) Direct có thể path tối ưu hơn nhưng cần cập nhật location; indirect dễ dùng anchor nhưng detour. 6) Không; loss-based TCP có thể giảm cwnd vì suy ra congestion.

**Đọc thêm:** [Chương 7](https://gaia.cs.umass.edu/kurose_ross/videos/7/) · [Bài tập CDMA/4G](https://gaia.cs.umass.edu/kurose_ross/interactive/).


---

<a id="chuong-08"></a>

# Chương 8 — Network Security

> **Câu hỏi trung tâm:** Làm sao giao tiếp qua Internet mà người ngoài không đọc, sửa đổi hoặc giả mạo dữ liệu, và dịch vụ vẫn có khả năng hoạt động?

**Mục tiêu:** phân biệt confidentiality, integrity, authentication, availability; hiểu symmetric/public-key cryptography, hash, MAC, signature, certificate, TLS, IPsec, Wi-Fi/cellular security, firewall/IDS.

## 8.1. Mục tiêu và threat model

| Thuộc tính | Câu hỏi |
|---|---|
| Confidentiality | Bên không được phép có đọc được nội dung không? |
| Integrity | Nội dung có bị sửa mà không phát hiện không? |
| Authentication | Bên đang giao tiếp có đúng danh tính không? |
| Availability | Dịch vụ có hoạt động khi cần không? |
| Authorization | Identity đã xác thực được phép làm gì? |

Attacker có thể nghe lén, inject, sửa/thay thứ tự message, replay message hợp lệ cũ, giả mạo identity, làm quá tải dịch vụ. Không thể chỉ dựa vào IP nguồn để xác minh identity. Network security dùng nhiều lớp phòng vệ; encryption không tự giải quyết availability hoặc authorization.

## 8.2. Principles of cryptography

Plaintext M → encryption bằng key → ciphertext C. Receiver decrypt bằng key thích hợp. Thuật toán có thể công khai, key phải được quản lý/bảo vệ.

### Symmetric encryption

Sender và receiver dùng shared secret key K. Ví dụ AES là block cipher; mode sử dụng quyết định thuộc tính. Stream cipher như ChaCha20. AEAD (ví dụ AES-GCM, ChaCha20-Poly1305) kết hợp confidentiality và integrity/authentication dưới shared key, với nonce phải dùng đúng quy tắc. Không tự phát minh crypto protocol. Caesar/substitution chỉ là ví dụ giáo dục, không an toàn.

Key distribution là vấn đề: nếu chưa chia sẻ bí mật, phải có cơ chế thiết lập key tin cậy. Encryption đối xứng hiệu quả dùng cho bulk data.

### Public-key cryptography

Mỗi bên có public key và private key. Một số thuật toán cho encryption: public key của receiver mã hóa, private key giải mã. Một số thuật toán cho signature/key agreement; không mọi key algorithm đều làm cả ba. Diffie–Hellman (DH/ECDH) thiết lập shared secret, cần xác thực chống MITM.

![Key establishment và mã hóa dữ liệu đối xứng](assets/08-crypto.png)

Hybrid: public-key/credential dùng xác thực và trao đổi/thiết lập session key, symmetric AEAD bảo vệ traffic. TLS hiện đại dùng key agreement và traffic keys, không mã hóa toàn bộ stream bằng RSA.

### RSA ở mức toán thi (toy example)

Chọn số nguyên tố p,q; $n=pq$, $\phi(n)=(p-1)(q-1)$. Chọn e với $gcd(e,\phi(n))=1$. Tính $d$ sao $ed\equiv1\pmod{\phi(n)}$. Public=(n,e), private exponent=d (các tham số riêng cần giữ bí mật).

Với message số $0\le m<n$, textbook raw RSA:

$$c=m^e\bmod n,\quad m=c^d\bmod n.$$

**Bài mẫu:** p=5,q=11; n=55, φ=40; e=3, d=27 vì $3×27=81≡1\pmod{40}$. m=9 → $9^3=729$, c=14. $14^{27}\bmod55=9$ (dùng modular exponentiation).

Tính lũy thừa modulo bằng repeated squaring thay vì tạo số quá lớn. Với n=55, đây hoàn toàn là số nhỏ minh họa, không phải tham số bảo mật. Raw RSA không an toàn thực tế; dùng scheme chuẩn với padding (OAEP cho mã hóa, PSS cho signature) và thư viện vetted.

### Diffie–Hellman nguyên lý

Mô hình toán: public prime p, generator g; A chọn a, gửi $g^a\bmod p$; B chọn b, gửi $g^b\bmod p$. Mỗi bên lấy giá trị public đối tác lũy thừa secret của mình, thu $g^{ab}\bmod p$. Người nghe có public data nhưng không dễ suy secret với tham số thích hợp. DH không xác thực một mình: cần signature/certificate/pre-shared key phù hợp.

Toy: p=23,g=5,a=6,b=15. A=8, B=19, shared $19^6\bmod23=8^{15}\bmod23=2$.

## 8.3. Message integrity và authentication

**Hash** H(M): input độ dài tùy ý → digest cố định. Cryptographic hash cần preimage resistance, second-preimage resistance và collision resistance. Collision tồn tại về toán vì domain lớn; cần khó tìm collision. Hash đơn thuần không chống attacker sửa message và tính hash mới.

**Message Authentication Code (MAC)** dùng secret K và message để sinh tag. Receiver có K kiểm tra tag, xác nhận integrity và nguồn có shared key. HMAC dùng hash với cấu trúc keying chuẩn. Không nhầm MAC (Message Authentication Code) với MAC address (Media Access Control).

### Digital signature

![Digital signature và trusted public key](assets/08-signature.png)

Signer dùng private signing key tạo signature ràng buộc message, verifier dùng public key để kiểm tra. Nhiều scheme hash message hoặc xử lý nội bộ theo chuẩn; không diễn giải mọi signature là “encrypt hash bằng private key”. Signature không tự giấu nội dung. Có thể hỗ trợ chứng minh nguồn gốc nhưng non-repudiation còn phụ thuộc quản lý key, identity, context.

Nếu attacker tạo public key của mình và giả là server, verification signature theo key giả vẫn thành công. Vì vậy cần trusted identity-key binding.

### Certificates và PKI

Certificate X.509 chứa identity/subject, public key, issuer, validity, extensions, CA signature. Client kiểm tra chain tới trusted root, hostname, thời hạn, signature, extensions/policy, revocation theo cơ chế/implementation. Certificate không chứa private key của server. CA xác nhận binding theo chính sách của CA, không bảo đảm website không có nội dung xấu.

### Replay và challenge-response

Attacker có thể replay message cũ dù ciphertext/tag hợp lệ. Dùng nonce (giá trị fresh), sequence number, timestamp có kiểm tra cửa sổ, challenge-response và context binding. Ví dụ verifier gửi nonce r; prover trả MAC(K,r || context) hoặc signature; verifier kiểm tra và không reuse nonce. Không gửi password plaintext làm đáp án. Padding/nonce/key management phải theo protocol chuẩn.

## 8.4. Secure email

SMTP/IMAP transport có thể dùng TLS để bảo vệ từng kết nối giữa các hops, nhưng end-to-end email security cần bảo vệ object nội dung.

- Confidentiality theo hybrid: sinh symmetric content key, encrypt message, bảo vệ key cho public key của recipient theo scheme phù hợp.
- Integrity/authorship: sign message với private signing key; recipient verify bằng public key đã xác thực.
- PGP/OpenPGP và S/MIME là các hệ thống có mô hình trust/format khác nhau.
- SPF, DKIM, DMARC hỗ trợ xác thực sender/domain và chính sách; không mặc định mã hóa body hoặc xác thực cá nhân tuyệt đối.
- Metadata (routing headers) không nhất thiết được che ngay cả khi body bảo mật.

## 8.5. TLS — bảo vệ transport/application traffic

TLS nằm trên hoặc tích hợp với transport tùy protocol, dùng cho HTTPS. Mục tiêu: server authentication (client auth tùy chọn), key establishment, confidentiality và integrity.

![TLS 1.3 handshake đơn giản hóa](assets/08-tls.png)

1. ClientHello: versions, algorithms, key share, extensions.
2. ServerHello chọn parameters/key share và hai bên derive handshake secrets.
3. Server gửi EncryptedExtensions, Certificate, CertificateVerify (chứng minh sở hữu signing key bằng transcript signature) và Finished; client kiểm tra hostname/cert chain/signature/transcript.
4. Client Finished xác nhận handshake. Hai đầu derive application traffic keys; encrypted records dùng AEAD.
5. Resumption có thể giảm handshake overhead; 0-RTT early data có replay considerations, không mặc định dùng cho thao tác nhạy cảm.

Sơ đồ trên là certificate-based TLS 1.3 đơn giản, bỏ optional client authentication, HelloRetryRequest, resumption, chi tiết record. TLS 1.2 có handshake và cipher suites khác; đừng áp mô hình RSA key transport cũ cho TLS 1.3. HTTPS = HTTP được bảo vệ bằng TLS (HTTP/3 dùng TLS tích hợp QUIC).

TLS bảo vệ đường truyền giữa endpoints của kết nối; TLS termination ở proxy/CDN là endpoint của kết nối đó. Không tự bảo vệ dữ liệu lúc lưu trữ hoặc server đã bị compromise.

**Bài RTT:** TCP setup ~1 RTT, TLS 1.3 full handshake ~1 RTT trước khi client gửi application request thông thường, HTTP request/first response ~1 RTT, theo mô hình đơn giản. DNS thêm riêng; total time còn transmission, processing, congestion, reuse.

## 8.6. IPsec — network-layer security

IPsec bảo vệ IP traffic dựa trên Security Associations (SA), policies và key management. AH cung cấp integrity/data-origin authentication cho các phần phù hợp, không confidentiality; ESP cung cấp confidentiality và/hoặc integrity theo SA/cipher suite (thường AEAD).

- Transport mode: bảo vệ IP payload, outer IP header vẫn dùng routing.
- Tunnel mode: đóng inner IP packet vào outer IP packet; phổ biến site-to-site VPN/gateway.
- SA thường unidirectional, xác định thuật toán, keys, SPI/địa chỉ, sequence number chống replay.
- IKE/IKEv2 thiết lập SA và keying.
- SPD quyết định traffic phải protect, bypass hay discard; SAD lưu SA state.

![ESP tunnel bảo vệ inner datagram](assets/08-ipsec.png)

Outer header có thể lộ endpoints của tunnel. IPsec không mặc định che mọi traffic metadata; VPN cũng không thay thế authentication ứng dụng hoặc authorization.

## 8.7. Wireless/cellular security

Wi-Fi shared radio dễ bị nghe lén. WEP không còn phù hợp, WPA2 dùng cơ chế mạnh hơn với cấu hình đúng; WPA3 cải thiện authentication/key establishment (ví dụ SAE trong personal mode), tùy thiết bị và môi trường. Enterprise Wi-Fi thường 802.1X/EAP với authentication server. Four-way handshake trong WPA2/WPA3 tương ứng thiết lập traffic keys từ keying material đã có, không gửi plaintext password trực tiếp.

Open Wi-Fi không tự mã hóa link (trừ cơ chế như Enhanced Open tùy mạng); dùng TLS để bảo vệ ứng dụng end-to-end. Không nhầm SSID với danh tính mạng đã xác thực.

Cellular dùng subscriber credentials (SIM/USIM), authentication/key agreement, ciphering/integrity cho các lớp thích hợp, bảo vệ signaling. 5G cải thiện privacy một số identifier và core security so với hệ cũ; không suy ra mọi Internet traffic đều end-to-end encrypted nhờ cellular.

## 8.8. Operational security: firewall, IDS/IPS

![Firewall và IDS/IPS trong phòng vệ nhiều lớp](assets/08-firewall.png)

- Stateless packet filter: quyết theo header/ingress/egress/port/IP/protocol/rule, không nhớ connection state.
- Stateful firewall: duy trì connection/flow state; cho phép response tương ứng session được mở theo policy.
- Application gateway/proxy: hiểu application protocol tại điểm termination, kiểm tra theo logic cụ thể.
- IDS: theo dõi phát hiện sự kiện đáng ngờ, báo alert. IPS: có thể chủ động block.
- Detection có signature-based và anomaly-based; false positive/false negative, encrypted traffic ảnh hưởng khả năng quan sát.
- Segmentation, least privilege, patching, rate limiting, monitoring và incident response bổ sung nhau.

Ví dụ rule table xử lý first-match:
| Rule | Điều kiện | Hành động |
|---|---|---|
| 1 | Established/related hợp lệ | Allow |
| 2 | Inbound TCP dst port 443 tới web server public | Allow |
| 3 | Inbound còn lại | Deny |

Rule ưu tiên có ảnh hưởng kết quả. Firewall không bảo đảm application không có lỗ hổng. NAT chỉ dịch địa chỉ/port; firewall policy là chức năng khác, kể cả hai thường ở cùng thiết bị.

## 8.9. Cheat sheet và luyện đề

| Cơ chế | Confidentiality | Integrity/authentication |
|---|---|---|
| Hash không key | Không | Phát hiện lỗi ngẫu nhiên nếu digest tin cậy; không xác thực nguồn |
| HMAC | Không | Integrity + nguồn sở hữu shared key |
| Encryption đơn thuần | Có (đúng scheme) | Không mặc định |
| Digital signature | Không | Integrity + possession of signing key, identity cần trust |
| AEAD | Có | Tag xác thực/integrity theo key và associated data |
| TLS | Có | Xác thực endpoint theo handshake/credential; record integrity |
| IPsec ESP | Có nếu SA dùng encryption | Integrity nếu SA hỗ trợ/enable |

1. Vì sao gửi M và H(M) không chống sửa dữ liệu bởi attacker chủ động?
2. Alice ký digital signature; Bob dùng key nào kiểm tra? Nếu muốn chỉ Bob đọc message thì cần thêm gì?
3. RSA toy p=3,q=11,e=3. Tìm n,φ,d, c khi m=4.
4. Certificate chứa private server key không? Client cần kiểm tra identity gì trong HTTPS?
5. Phân biệt TLS và IPsec.
6. Vì sao encryption không đủ chống replay?
7. Stateless firewall và IDS khác mục tiêu thế nào?

**Đáp án:** 1) Attacker sửa cả M và digest. 2) Public signing key đã xác thực của Alice; encrypt cho Bob theo hybrid scheme. 3) n=33, φ=20, d=7, c=$4^3\bmod33=31$. 4) Không; hostname và chain/trust/validity/policy. 5) TLS bảo vệ session traffic phía trên/QUIC transport, IPsec bảo vệ IP traffic theo policy/SA. 6) Ciphertext cũ hợp lệ có thể được gửi lại; cần freshness/replay protection. 7) Firewall enforce policy, IDS phát hiện sự kiện đáng ngờ.

**Nguồn đối chiếu phạm vi:** [PowerPoint chương 8](https://gaia.cs.umass.edu/kurose_ross/ppt.php); [Bản slide v8.1 trên trang đại học Simon Fraser](https://www.sfu.ca/~ljilja/ENSC835/News/Kurose_Ross/Chapter_8_v8.1.pdf). Bài toán RSA/DH, ví dụ protocol và hình minh họa là tự biên soạn.


---

<a id="chuong-09"></a>

# Tổng ôn và đề thi thử

## A. Bản đồ kiến thức xuyên tầng

![Một request Web đi qua nhiều protocol](assets/06-web-journey.png)

| Câu hỏi | Protocol/cơ chế tương ứng | Nhận diện trong đề |
|---|---|---|
| Làm sao lấy config mạng? | DHCP/SLAAC | IP mới, subnet mask, gateway, DNS |
| Làm sao tìm IP dịch vụ? | DNS resolver/cache | domain, TTL, A/AAAA, root/TLD |
| Làm sao tìm process? | UDP/TCP ports, socket demux | tuple, client/server |
| Gửi reliable/in order? | RDT/TCP/QUIC | seq, ACK, timeout |
| Tránh receiver overflow? | TCP rwnd | receive buffer |
| Tránh nghẽn mạng? | cwnd/AIMD/ECN | slow start, dup ACK, timeout |
| Chuyển packet qua từng router? | IP, FIB, LPM | prefix, output port, TTL |
| Hình thành route? | Dijkstra/DV/OSPF/BGP | graph, cost, neighbor, policy |
| Truyền trong LAN? | Ethernet, ARP, switch | MAC, learning, flood, VLAN |
| Chia sẻ radio? | Wi-Fi CSMA/CA | backoff, hidden terminal, RTS/CTS |
| Bảo vệ dữ liệu? | TLS/IPsec/AEAD/signature | identity, key, certificate, tag |

## B. Công thức ôn nhanh

| Công thức | Dùng khi | Cạm bẫy |
|---|---|---|
| $d_{trans}=L/R$ | Serializing L bit lên link | Byte → bit; Mb/s = $10^6$ bit/s |
| $d_{prop}=d/s$ | Signal chạy trên link | km → m |
| $\rho=La/R$ | Tải trung bình | a là packet/s; không tự tính chính xác queue delay |
| $T=(N+P-1)L/R+Nd_p$ | N link bằng tốc độ, P packet pipeline | Không nhân propagation theo mọi packet nếu đo completion time |
| $T\le\min(R_i)$ | Một flow qua serial links | Tốc độ upload/download và cạnh tranh |
| $2RTT+L/R$ | HTTP non-persistent 1 object, bỏ DNS/TLS | Connection setup + HTTP exchange |
| $(n+2)RTT+\sum L_i/R$ | HTML + n object tuần tự persistent | Parallel/pipelined khác |
| $E[D]=hD_h+(1-h)D_m$ | Cache mean latency | Hit rate 0–1 |
| $D_{CS}\ge\max(NF/u_s,F/d_{min})$ | File distribution CS | NF là tổng upload server |
| $D_{P2P}\ge\max(F/u_s,F/d_{min},NF/(u_s+\sum u_i))$ | Ideal P2P | Bound, không phải guarantee |
| $U=\min(1,NL/R/(RTT+L/R))$ | Window N, pipeline lý tưởng | N=1 stop-and-wait |
| $N_{GBN}\le2^k-1, N_{SR}\le2^{k-1}$ | Sequence k bits, SR windows bằng nhau | Không nhầm số bytes TCP với packet RDT |
| $E'=(1-\alpha)E+\alpha S$ | Estimated RTT | Thứ tự update theo đề |
| $Dev'=(1-\beta)Dev+\beta\lvert S-E'\rvert$ | DevRTT mô hình textbook | Dùng đơn vị nhất quán |
| $RTO=E'+4Dev'$ | Timeout mô hình | Protocol thực có min RTO |
| $Flight\le\min(rwnd,cwnd)$ | TCP flow/congestion control | Trừ outstanding để biết còn gửi thêm bao nhiêu |
| $2^{32-p}$ | IPv4 block /p | Usable subnet thường trừ 2, có /31,/32 exceptions |
| $D_x(y)=\min_v(c(x,v)+D_v(y))$ | DV | Neighbor cost + advertised distance |
| $R=(D2^r)\bmod G$ | CRC, polynomial mod2 | XOR, không chia thập phân |
| $S=Np(1-p)^{N-1}$ | Slotted ALOHA | Tất cả N active, attempt độc lập trong slot |
| $L/R\ge2d_{prop}$ | CSMA/CD collision detect ideal | IEEE framing có yêu cầu riêng |
| $SNR_{dB}=10\log_{10}(P_s/P_n)$ | Signal/noise | dB → linear trước Shannon |
| $C=B\log_2(1+SNR)$ | Shannon ideal | Không phải practical throughput |
| $c=m^e\bmod n,m=c^d\bmod n$ | RSA toy | Raw RSA không an toàn thực tế |

## C. Đề thi thử — 90 phút, 10 điểm

Đây là đề **tự biên soạn**, không phải đề chính thức của trường. Hãy giải trước khi xem phần D. Quy đổi Mb/s theo $10^6$, byte=8 bit. Nếu đề không nói khác, bỏ overhead ngoài dữ liệu cho trước, giả sử store-and-forward, RTT đối xứng và không queue ngoại trừ khi hỏi.

### Câu 1 — Introduction (1.0 điểm)

Host A gửi file chia thành 5 packet bằng nhau, mỗi packet 1200 B, qua 3 link 8 Mb/s, mỗi link dài 200 km, tốc độ propagation $2×10^8$ m/s. Không processing/queue cạnh tranh.

a) Transmission và propagation mỗi link?  
b) Khi nào packet đầu và packet cuối đến đích?  
c) Nếu link thứ 2 chậm thành 4 Mb/s thì bottleneck throughput lý tưởng là bao nhiêu?

### Câu 2 — Application (1.0 điểm)

Browser lấy HTML và 4 ảnh; DNS cần 3 lần hỏi tuần tự có RTT 10, 15, 20 ms (đã bao gồm thành phần resolver cần tính). RTT web=40 ms, tổng serialization response=25 ms. Không TLS, request nhỏ.

a) HTTP non-persistent tuần tự, mỗi object một connection: total time?  
b) HTTP persistent tuần tự không pipelining: total time?  
c) Nếu HTML đã cache fresh nhưng ảnh vẫn cần lấy, nêu phần latency được tránh.

### Câu 3 — Transport reliability (1.5 điểm)

a) Sender GBN có window 4, gửi pkts 0,1,2,3. Packet 1 mất; packet 0,2,3 đến receiver; ACK không mất. Trace receiver, ACK và retransmission.  
b) Cùng tình huống với SR window=4.  
c) Seq TCP các segment payload: (1000,200), (1200,300), (1500,100), (1600,100), (1700,100). Segment seq1200 mất. Receiver buffer out-of-order và ACK ngay. Viết ACK và điều kiện fast retransmit.

### Câu 4 — TCP (1.0 điểm)

a) EstimatedRTT=120 ms, DevRTT=20 ms, SampleRTT=160 ms; α=0.125, β=0.25. Dùng công thức textbook cập nhật E trước rồi V. Tính RTO.  
b) cwnd=16 MSS, rwnd=10 MSS, in-flight=6 MSS. Có thể gửi thêm bao nhiêu MSS?  
c) Nếu FlightSize=16 MSS và Reno nhận timeout (ở trường hợp riêng không rwnd limit), cwnd/ssthresh mới? Nếu 3 dup ACK và recovery thành công?

### Câu 5 — Data plane (1.5 điểm)

a) IP 10.20.37.121/21. Tìm mask, network, broadcast và số usable host.  
b) FIB có 10.0.0.0/8→P1, 10.20.0.0/16→P2, 10.20.32.0/21→P3, 0/0→P4. Chọn port của IP trên và 10.20.40.1.  
c) Cho 192.168.7.0/24; chia VLSM cho LAN 60, 29, 12 host. Ghi subnet và usable ranges.  
d) Giải thích lý do router có input queuing dù output link rảnh.

### Câu 6 — Control plane (1.5 điểm)

Cho đồ thị vô hướng S-A=3, S-B=7, A-B=2, A-C=6, B-C=2, B-D=6, C-D=1.  
a) Lập bảng Dijkstra từ S với predecessor, tìm cost/path tới D.  
b) Tại router X có hai neighbor Y,Z với link costs 2 và 4; Y báo distance tới D=8, Z báo=3. X chọn neighbor nào?  
c) BGP có 2 đường tới prefix: Path 1 LOCAL_PREF=80, AS_PATH length=2; Path 2 LOCAL_PREF=150,length=4. Trong mô hình local-pref trước, route nào thắng? Giải thích khác Dijkstra.

### Câu 7 — Link layer và wireless (1.0 điểm)

a) CRC D=1010, G=1011: tính remainder và codeword.  
b) Switch rỗng, A port1, B port2, C port3, D port4: A→D, C→A, D→C. Viết mapping sau mỗi frame và port forward.  
c) Hidden terminal là gì? RTS/CTS giúp thế nào?

### Câu 8 — Security và tích hợp (1.5 điểm)

a) So sánh hash, HMAC, digital signature và encryption về mục tiêu chính.  
b) Tại sao TLS cần kiểm tra certificate thay vì chỉ tạo shared key DH không xác thực?  
c) Host A=192.168.1.20/MAC A, gateway LAN1=192.168.1.1/MAC X, LAN2=192.168.2.1/MAC Y; B=192.168.2.30/MAC B. Hai LAN /24, không NAT, A truy cập web B. Bảng IP/MAC src/dst trên hai links, ARP query nào A gửi, và vai trò DNS nếu dùng domain? Giả sử routes đúng.

---

## D. Lời giải đề thi thử

### 1. Introduction

L=9600 bit, $L/R=1.2$ ms; propagation=1 ms mỗi link. Packet đầu: 3(1.2+1)=6.6 ms. Packet cuối: (3+5-1)1.2+3=11.4 ms. Nếu link 2 còn 4 Mb/s thì giới hạn throughput là 4 Mb/s (luồng ổn định, bỏ các bottleneck khác).

### 2. Application

DNS=45 ms. Non-persistent 5 objects: $45+5×80+25=470$ ms. Persistent: TCP 40 ms + 5 HTTP RTT + 25 + DNS45 =310 ms. Fresh cached HTML tránh request/response của HTML và response serialization; vẫn có DNS, TCP setup và các request ảnh nếu chưa có connection/ảnh cache thích hợp.

### 3. Transport

GBN: nhận 0→deliver ACK0; 2 và 3 out-of-order→discard, gửi duplicate ACK0. Timeout packet 1→retransmit 1,2,3; receiver deliver tuần tự, ACK1,2,3 (ACK cumulative). SR: 0 deliver ACK0; 2,3 buffer, ACK2,ACK3; chỉ timer 1 hết→retransmit 1; nhận 1 ACK1, deliver 1 rồi 2,3. TCP: segment 1000 dài200→ACK1200; 1500,1600,1700 đều đến trong khi thiếu 1200→ACK1200 thêm ba lần (3 dup ACK); sender có thể fast retransmit seq1200; nhận đủ thì ACK1800 theo giả thiết buffer.

### 4. TCP

Estimated=125 ms, Dev=0.75×20+0.25×|160-125|=23.75 ms. RTO=220 ms. Effective window=min(16,10)=10 MSS, còn 4 MSS. Timeout: ssthresh=8, cwnd=1. Reno triple dup ACK: ssthresh=8, trong fast recovery có inflation, sau recovery đơn giản cwnd≈8.

### 5. Data plane

/21 mask 255.255.248.0; step 8 ở octet 3; network 10.20.32.0, broadcast 10.20.39.255; usable 2046. IP 10.20.37.121 chọn P3; 10.20.40.1 không match /21 → P2.

| LAN | Prefix | Usable |
|---|---|---|
| 60 | 192.168.7.0/26 | .1–.62 |
| 29 | 192.168.7.64/27 | .65–.94 |
| 12 | 192.168.7.96/28 | .97–.110 |

HOL blocking ở input khi packet đầu đang tranh output khác, chặn packet phía sau dù output của packet phía sau rảnh; hoặc fabric bottleneck.

### 6. Control plane

| Settled | A | B | C | D |
|---|---|---|---|---|
| S | 3,S | 7,S | ∞ | ∞ |
| S,A | — | 5,A | 9,A | ∞ |
| S,A,B | — | — | 7,B | 11,B |
| S,A,B,C | — | — | — | 8,C |
| S,A,B,C,D | — | — | — | — |

Path S-A-B-C-D, cost 8. DV: via Y=10, via Z=7, chọn Z. BGP chọn path 2 vì LOCAL_PREF cao hơn theo giả thiết; mục tiêu là policy, không phải tổng link cost nhỏ nhất global.

### 7. Link/wireless

D||000=1010000; XOR long division by 1011 → remainder 011; codeword 1010011. 

| Frame | Bảng sau khi learn | Port ra |
|---|---|---|
| A→D | A:1 | 2,3,4 |
| C→A | A:1,C:3 | 1 |
| D→C | A:1,C:3,D:4 | 3 |

Hidden terminal là hai wireless senders không sense lẫn nhau nhưng tín hiệu chồng ở receiver. RTS/CTS tùy chọn thông báo reservation duration, giúp node nghe CTS defer; không đảm bảo loại bỏ collision.

### 8. Security/tích hợp

Hash không key tạo digest; HMAC dùng secret bảo vệ integrity và xác thực nguồn sở hữu key; digital signature dùng private signing/public verification key, cần trusted binding; encryption bảo mật nội dung, authentication cần scheme thích hợp (AEAD). DH không xác thực có thể bị MITM thay thông tin public và tạo key riêng với mỗi bên. Certificate/signature phù hợp giúp xác thực server identity và transcript.

| Link | Source IP | Destination IP | Source MAC | Destination MAC |
|---|---|---|---|---|
| LAN1 | 192.168.1.20 | 192.168.2.30 | A | X |
| LAN2 | 192.168.1.20 | 192.168.2.30 | Y | B |

A ARP hỏi 192.168.1.1 (gateway) nếu chưa cache, vì B off-link. R có thể ARP hỏi B trên LAN2. DNS (nếu dùng hostname, chưa cache) tìm IP B; sau đó thiết lập TCP/TLS hoặc QUIC tương ứng.

## E. 20 câu trắc nghiệm nhanh

Mỗi câu một đáp án đúng nhất trong giả định thông thường.

1. Đại lượng nào giảm khi tăng bitrate link mà không đổi độ dài link? A. Propagation B. Transmission C. TTL D. MAC length.
2. Routing có nhiệm vụ nào? A. Tính đường/rules B. CRC C. ACK TCP D. DNS cache.
3. Packet switching quá tải dẫn tới? A. Không bao giờ mất B. Queue/drop C. Tăng MTU vô hạn D. Mã hóa.
4. DNS authoritative cung cấp? A. Thông tin zone B. TCP cwnd C. MAC router xa D. IPv6 checksum.
5. HTTP 304 thường liên quan? A. Đổi packet size B. Cache validation C. Handshake SYN D. CIDR.
6. TCP demux connection dựa? A. Chỉ dst MAC B. Chỉ dst port C. 4-tuple D. TTL.
7. SR timeout một packet trong window? A. Gửi tất cả từ base B. Gửi packet timeout C. Reset IP D. Gửi NAK DNS.
8. TCP ACK=501 nghĩa? A. Packet thứ 501 B. Byte tiếp mong đợi 501 C. MSS 501 D. TTL 501.
9. rwnd bảo vệ? A. Receiver buffer B. Router queue toàn mạng C. DNS D. CA.
10. TCP duplicate ACK có nghĩa? A. ACK value tăng B. Lặp ACK value cho gap C. Port tăng D. ACK mới mọi byte.
11. Prefix /28 gồm? A. 14 total B. 16 total C. 28 total D. 32 total.
12. Longest prefix chọn? A. Row đầu B. Prefix ngắn nhất C. Prefix khớp dài nhất D. AS nhỏ nhất.
13. OSPF dùng mô hình? A. Link state B. HTTP C. ARP D. Slotted ALOHA.
14. DV count-to-infinity liên quan? A. Stale route qua nhau B. RSA C. DNS TTL D. Fragmentation.
15. Switch học MAC từ? A. Destination B. Source C. TCP ACK D. IP checksum.
16. ARP request IPv4 cùng LAN thường? A. Broadcast B. Dijkstra C. DNS recursive D. TLS.
17. Slotted ALOHA N lớn, throughput max lý tưởng? A. 0 B. 1/e C. 1 D. 2.
18. Wi-Fi CSMA/CA dùng gì? A. Collision detection Ethernet bắt buộc B. Backoff và ACK C. BGP path D. NAT.
19. Digital signature được tạo bằng? A. Verifier public key B. Signer private key C. MAC address D. TTL.
20. IPsec tunnel bảo vệ? A. Inner IP datagram theo SA B. Chỉ DNS cache C. Chỉ Ethernet FCS D. Không có key.

**Đáp án:** 1B, 2A, 3B, 4A, 5B, 6C, 7B, 8B, 9A, 10B, 11B, 12C, 13A, 14A, 15B, 16A, 17B, 18B, 19B, 20A.

## F. Lộ trình ôn tập đề xuất (có thể bỏ qua nếu giảng viên có phạm vi khác)

- Buổi 1: Ch1–2; bài delay, HTTP/DNS, P2P.
- Buổi 2: Ch3 RDT, GBN/SR, TCP seq/ACK.
- Buổi 3: Ch3 RTT, flow/congestion control; Ch4 CIDR/VLSM/LPM.
- Buổi 4: Ch5 Dijkstra/DV/OSPF/BGP; Ch6 CRC, switch, ARP.
- Buổi 5: Ch7–8; giải thích bằng lời, vẽ lại sơ đồ.
- Buổi 6: Làm mock test 90 phút, chấm; quay lại đúng phần sai. Dùng bảng công thức để ôn cuối.

**Cách luyện hiệu quả:** tự vẽ timeline hoặc mô hình mạng, ghi giả định và đơn vị trước khi tính; sau khi có đáp án, giải thích *vì sao cơ chế xử lý được trường hợp lỗi*. Đừng học thuộc giá trị ACK, prefix hoặc thứ tự thuật toán mà không biết ý nghĩa.


