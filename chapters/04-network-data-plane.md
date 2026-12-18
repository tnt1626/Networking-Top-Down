# Chương 4 — Network Layer: Data Plane

> **Câu hỏi trung tâm:** Một router nhận IP datagram thì xử lý và chọn cổng ra như thế nào?

**Mục tiêu:** hiểu router architecture, forwarding, scheduling; đọc IPv4 header, CIDR, subnetting, DHCP, NAT, IPv6; hiểu match-action.

## 4.1. Data plane vs control plane

Data plane xử lý packet tại router: đọc header, lookup forwarding table (FIB), chuyển qua switching fabric, xếp hàng output và gửi.

Control plane xây dựng forwarding information từ routing protocols/tables hoặc SDN controller. Ví dụ: routing quyết định next hop cho 10.4.16.0/20; forwarding dùng kết quả đó với mỗi packet.

Internet IP service dạng **best-effort**: không mặc định bảo đảm delivery, bandwidth, delay, jitter hoặc thứ tự. Một số kiến trúc/QoS có dịch vụ bổ sung; TCP reliability không biến IP thành reliable service.

## 4.2. Router architecture

![Input ports, switching fabric, output ports, routing processor](../assets/04-router.png)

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

![Longest prefix matching với 3 prefix lồng nhau](../assets/04-prefix.png)

Ví dụ IP 10.4.18.7 match 10.0.0.0/8, 10.4.0.0/16, 10.4.16.0/20. /20 xác định 16 octet 3 tới 31; do đó chọn output 3, không chọn dòng đầu hoặc route có prefix ngắn hơn. Nếu các route cùng prefix, control-plane policy/metric và ECMP có thể quyết định.

## 4.4. IPv4 datagram

IPv4 địa chỉ 32 bit, thường ghi dotted decimal. Header base 20 byte, options mới tăng độ dài header.

![Các trường header IPv4 chính](../assets/04-ip.png)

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

![Bốn block /26 hợp lệ bên trong một /24](../assets/04-subnet.png)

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

![DHCP Discover, Offer, Request, ACK](../assets/04-dhcp.png)

- Discover: tìm server.
- Offer: đề nghị lease.
- Request: client yêu cầu offer được chọn.
- ACK: server xác nhận.
- Renewal có thể dùng trao đổi rút gọn; NAK nếu không hợp lệ.

Phân bổ địa chỉ Internet theo hệ thống đăng ký và ISP. Địa chỉ private RFC1918: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16. Loopback 127.0.0.0/8. Không phải mọi 172.x.x.x đều private.

## 4.7. NAT (Network Address Translation)

![NAT dùng mapping address:port](../assets/04-nat.png)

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
