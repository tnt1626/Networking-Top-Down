# Chương 3 — Transport Layer

> **Câu hỏi trung tâm:** Làm sao hai process ở hai host khác nhau trao đổi dữ liệu đúng thứ tự, đúng tốc độ dù IP có thể mất packet?

Đây là chương cần hiểu quy trình và luyện trace. Phân biệt reliability, flow control và congestion control ngay từ đầu.

## 3.1. Transport services

Network layer cung cấp giao tiếp logic host-to-host. Transport cung cấp process-to-process: chia/ghép dữ liệu, port, kiểm tra lỗi, tùy protocol thực hiện reliability và điều chỉnh tốc độ.

![Multiplexing và demultiplexing](../assets/03-mux.png)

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

![Mất ACK và retransmission rdt3.0](../assets/03-rdt.png)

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

![GBN khi packet 1 mất](../assets/03-gbn.png)

Nếu có $k$ bit sequence ($M=2^k$), cửa sổ sender $N\le M-1$ để tránh nhầm vòng mới/vòng cũ trong mô hình chuẩn.

### Selective Repeat (SR)

Sender: ACK từng packet, timer riêng cho mỗi packet. Timeout packet nào chỉ retransmit packet đó. Window trượt khi các packet đầu window được ACK liên tục.

Receiver: buffer các packet trong receive window đến không theo thứ tự, ACK riêng; đưa dữ liệu lên application khi các packet trước đã đầy đủ.

![Selective Repeat khi packet 1 mất](../assets/03-sr.png)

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

![TCP three-way handshake](../assets/03-handshake.png)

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

![Cửa sổ gửi và receive window](../assets/03-window.png)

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

![Cwnd theo RTT: slow start và AIMD](../assets/03-cwnd.png)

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
