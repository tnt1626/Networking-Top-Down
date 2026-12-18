# Tổng ôn và đề thi thử

## A. Bản đồ kiến thức xuyên tầng

![Một request Web đi qua nhiều protocol](../assets/06-web-journey.png)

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

