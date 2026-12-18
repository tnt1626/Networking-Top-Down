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

![Parity hai chiều: giao điểm dòng và cột lỗi](../assets/06-parity.png)

**Two-dimensional parity:** xếp data thành matrix, thêm parity từng hàng và cột. Một bit lỗi tạo một hàng sai và một cột sai, giao điểm xác định bit cần sửa. Không bảo đảm sửa mọi lỗi nhiều bit (mẫu rectangle 4 bit có thể không bị phát hiện).

Hamming distance tối thiểu $d_{min}$ giữa codewords cho khả năng phát hiện tối đa $d_{min}-1$ bit errors và sửa tối đa $\lfloor(d_{min}-1)/2\rfloor$ trong mô hình mã khối đó.

### Checksum

Internet checksum cộng word theo one's complement như Chương 3. Đơn giản, dễ triển khai phần mềm; CRC thường mạnh hơn đối với burst errors theo polynomial được chọn.

### CRC — Cyclic Redundancy Check

![CRC bằng phép chia XOR](../assets/06-crc.png)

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

![Random access có thể va chạm; TDMA chia slot](../assets/06-mac.png)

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

![ARP request broadcast, reply thường unicast](../assets/06-arp.png)

Nếu A và B cùng subnet, A hỏi MAC của B. Nếu B khác subnet, A tìm MAC của default gateway/next hop, không ARP hỏi MAC B ở xa. ARP request thường broadcast; reply thường unicast. Router không relay broadcast ARP giữa các LAN thông thường.

![Hai hop Ethernet: IP endpoints và MAC theo hop](../assets/06-hop.png)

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

![Switch học source MAC và forwarding theo destination](../assets/06-switch.png)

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

![VLAN phân chia broadcast domain logic](../assets/06-vlan.png)

VLAN chia một hạ tầng switch vật lý thành nhiều LAN logic. Access port thuộc một VLAN thường truyền frame untagged tới host. Trunk nối các switch/router, mang nhiều VLAN bằng 802.1Q tag (thường thêm 4 B, VLAN ID 12 bit). Broadcast từ VLAN10 không flood tới VLAN20; liên VLAN cần routing (router-on-a-stick hoặc L3 switch). VLAN không tự mã hóa hay thay thế access control.

## 6.6. Link virtualization: MPLS

MPLS dùng label ở giữa L2/L3 theo cách triển khai phổ biến. Ingress router phân loại packet vào forwarding equivalence class, push label; label switching routers lookup label, swap; egress pop label, xử lý tiếp IP. Có thể xây path theo traffic engineering hoặc VPN. Label có ý nghĩa local/phạm vi, không phải địa chỉ IP global; không tự cung cấp encryption.

## 6.7. Data center networking

Data center có nhiều server/rack. Top-of-Rack switches kết nối servers, fabric nhiều tầng (leaf/spine, fat-tree) cung cấp nhiều path giữa racks. East-west traffic giữa servers có thể lớn so với north-south traffic ra/vào data center. ECMP chia flows qua paths tương đương; oversubscription, incast, latency tail và queue là vấn đề cần quản lý.

Load balancer phân phối requests hoặc connections tới backends. SDN/overlay hỗ trợ cấu hình logic. Không nhầm data center fabric với Internet core dù đều dùng switching/routing.

## 6.8. A day in the life of a web request — tổng hợp stack

Giả sử laptop mới nối LAN, cache rỗng, site ở subnet khác và dùng HTTPS.

![Luồng các protocol khi truy cập Web](../assets/06-web-journey.png)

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
