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

![Đồ thị mẫu và shortest-path tree từ A](../assets/05-dijkstra.png)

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

![Distance vector: dùng thông tin từ neighbor](../assets/05-dv.png)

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

![BGP quảng bá prefix giữa các AS](../assets/05-bgp.png)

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

![Controller quan sát topology, tính flow rules và cài xuống switch](../assets/05-sdn.png)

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
