# Chương 1 — Computer Networks and the Internet

> **Câu hỏi trung tâm:** Điều gì xảy ra khi dữ liệu được gửi từ một máy tính đến một máy tính khác, và điều gì quyết định tốc độ truyền?

**Mục tiêu:** phân biệt Internet với dịch vụ chạy trên Internet; hiểu packet switching, circuit switching, cấu trúc mạng; tính delay, throughput và nhận diện bottleneck; giải thích mô hình phân tầng.

## 1.1. Internet và protocol

Internet là mạng của nhiều mạng liên kết với nhau. Máy tính, điện thoại, máy chủ và thiết bị IoT là **hosts/end systems**. Link (cáp, quang, sóng vô tuyến) chuyên chở bit; routers và switches chuyển tiếp dữ liệu. Mỗi đường truyền có tốc độ truyền (transmission rate) tính theo bit/s, không phải tốc độ di chuyển của tín hiệu.

![Cấu trúc Internet: hosts, access router và ISP](../assets/01-network-map.png)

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

![So sánh tài nguyên dành trước và chia sẻ động](../assets/01-switching.png)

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

![Bốn loại delay tại một router](../assets/01-delay.png)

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

![Quá trình đóng gói dữ liệu](../assets/01-encapsulation.png)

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
