# Đề thi cuối HKI Mạng máy tính – 2024-2025 (23TTH, 23KDL)

> Ba sơ đồ được vẽ lại bằng Excalidraw theo ảnh đề.

## Phần I – Trắc nghiệm (6 điểm)

**Câu 1.** Hãy cho biết trong mô hình mạng dưới đây có bao nhiêu thiết bị không phải là thiết bị đầu cuối?

![Mô hình mạng trong câu 1](assets/de-thi-2024-2025-mo-hinh-mang.png)

[Tệp Excalidraw](excalidraw/de-thi-2024-2025-mo-hinh-mang.excalidraw)

**Câu 2.** Thông điệp HTTP Response gồm bao nhiêu phần?

**Câu 3.** Giao thức HTTP sử dụng loại kết nối mặc định nào?

**Câu 4.** Chồng giao thức TCP/IP có bao nhiêu tầng?

**Câu 5.** Cần bao nhiêu kết nối TCP nếu máy chủ A chuyển 3 tập tin (dùng giao thức FTP) đến máy khách B trong cùng một phiên?

**Câu 6.** FTP Server lắng nghe ở cổng nào?

**Câu 7.** Sự khác biệt chính giữa giao thức HTTP và HTTPS là?

**Câu 8.** Giả sử một kết nối TCP đang truyền một tệp 1000 byte. Byte đầu tiên được đánh số 10001. Số thứ tự của phân đoạn là bao nhiêu nếu tất cả dữ liệu chỉ được gửi trong một phân đoạn?

**Câu 9.** Cấu trúc mạng nào yêu cầu phải có bộ điều khiển trung tâm hoặc hub?

**Câu 10.** Điểm cuối luồng giao tiếp giữa các máy tính trong mô hình mạng client-server gọi là gì?

**Câu 11.** Giao thức thông báo điều khiển Internet (ICMP) được sử dụng bởi…

**Câu 12.** Tầng nào chịu trách nhiệm xử lý quá trình vận chuyển mô hình mạng tổng quát?

**Câu 13.** Thiết bị nào sau đây không phải là thiết bị đầu cuối mạng? (PC, Servers, Switch, Smartphone)

**Câu 14.** Kĩ thuật Multiplexing được sử dụng trong…

**Câu 15.** Hãy cho biết số bit mạng của địa chỉ 136.159.5.20 (lớp B)?

**Câu 16.** Tính internet checksum cho chuỗi bit: `1100 1001 1111 0100 1000 1101 0001 1110`?

**Câu 17.** Chiều dài tối đa của cáp xoắn đôi là bao nhiêu?

**Câu 18.** Khi máy chủ thư điện tử gửi đến một máy chủ thư điện tử khác thì gọi là gì?

**Câu 19.** Trong mạng LAN người ta dùng kĩ thuật nào để mô tả cách thức truyền tin được gửi từ một điểm đến tất cả các điểm trong cùng một mạng?

**Câu 20.** Để gửi thông báo đến chính xác ứng dụng trên máy chủ, thông tin nào là cần thiết?

**Câu 21.** Để hiển thị nội dung trong web, tầng ứng dụng sử dụng giao thức nào?

**Câu 22.** Thiết bị nào sau đây có chức năng chuyển tiếp các gói giữa các mạng bằng cách xử lí thông tin định tuyến bao gồm gói? (Firewall, Hub, Router, Switch)

**Câu 23.** Đơn vị truyền tối đa (MTU) cho gói dữ liệu IP là bao nhiêu?

**Câu 24.** Địa chỉ nào được sử dụng trên mạng Internet dùng trong chồng giao thức TCP/IP?

**Câu 25.** Mạng Internet hoạt động trên chuyển mạch…

**Câu 26.** Tầng vật lý chịu trách nhiệm gì?

**Câu 27.** Hãy cho biết số tầng trong mô hình OSI?

**Câu 28.** Điều gì cho phép giao thức TCP phát hiện các phân đoạn bị mất và lần lượt phục hồi từng phần bị mất đó?

**Câu 29.** Giao thức HTTPS sử dụng cổng nào?

**Câu 30.** So với mô hình TCP/IP thì tầng nào được thêm vào trong mô hình OSI?

## Phần II – Bài tập (4 điểm) – Làm trực tiếp trên đề

### Câu 1 (1 điểm)

Xét ví dụ về đoàn xe (xem hình ở dưới). Giả sử rằng tốc độ di chuyển của xe là 100 km/h, và trạm phải mất 10 s để xử lí 1 xe. Giả sử rằng khoảng cách giữa các trạm chỉ là 50 km và đoàn xe có tới 20 chiếc. Hãy tính độ trễ (end-to-end delay) của đoàn xe từ trạm thứ nhất đến trước trạm thứ ba.

![Minh họa đoàn xe qua trạm thu phí](assets/de-thi-2024-2025-doan-xe.png)

[Tệp Excalidraw](excalidraw/de-thi-2024-2025-doan-xe.excalidraw)

### Câu 2 (1 điểm)

Hãy tính thời gian để một tập tin có kích thước 1 MB từ máy A đến máy B thông qua mạng chuyển mạch (circuit-switched network)? Giả sử rằng tất cả đường truyền có băng thông là 2 Mbps và sử dụng TDM với 32 slots/s. Đồng thời, máy A cũng mất thời gian 1 s để thiết lập mạch truyền tới B trước khi gửi tập tin.

### Câu 3 (1 điểm)

Hầu hết các hộ gia đình chỉ sử dụng một địa chỉ IP (WAN) để truy cập Internet. Để cho phép nhiều thiết bị thông minh trong gia đình có thể truy cập Internet đồng thời, một cách làm phổ biến là triển khai NAT tại cổng mạng (gateway) của thiết bị kết nối Internet tại gia đình. Hình dưới đây minh họa một người dùng trong mạng gia đình có địa chỉ 10.0.0.1 đang yêu cầu một trang web từ máy chủ web có địa chỉ 118.119.40.186 thông qua cổng mạng gia đình. Dựa trên hiểu biết của bạn về cách thức NAT hoạt động, hãy điền địa chỉ IP, số hiệu cổng vào các chỗ trống, bao gồm:

![Sơ đồ NAT và bảng chuyển đổi địa chỉ](assets/de-thi-2024-2025-nat.png)

[Tệp Excalidraw](excalidraw/de-thi-2024-2025-nat.excalidraw)

### Câu 4 (1 điểm)

Kết quả sau khi chạy một lệnh nslookup như sau:

```text
Server: BITSY.MIT.EDU
Address: 18.72.0.3

Non-authoritative answer:
Name: www.facebook.com
Address: 66.220.149.32
```

Hãy trả lời các câu hỏi sau:

- **a.** DNS Server dùng để tìm kiếm là gì?
  - Name: ………………………………
  - Địa chỉ IP: …………………………
- **b.** Nơi cần tìm kiếm là gì?
  - Name: ………………………………
  - Địa chỉ IP: …………………………
- **c.** Non-authoritative answer có nghĩa là gì?

---

## Lời giải

### Phần I – Trắc nghiệm

| Câu | Đáp án và giải thích | Lý thuyết |
| ---: | --- | --- |
| 1 | **4 thiết bị** gồm router, bridge, hub và repeater. Client, server và máy in mạng là thiết bị đầu cuối. | [§1.1 Internet và protocol](Network-Top-Down-On-Tap.md#11-internet-và-protocol), [§6.5 Ethernet và switched LANs](Network-Top-Down-On-Tap.md#65-ethernet-và-switched-lans) |
| 2 | **3 phần chính** gồm dòng trạng thái, các trường header và body (có thể vắng). Dòng trống phân cách header với body. | [§2.2 Message HTTP/1.1](Network-Top-Down-On-Tap.md#message-http11-ví-dụ-tự-tạo) |
| 3 | **Kết nối lâu dài (persistent)** mặc định trong HTTP/1.1. HTTP/1.0 mặc định non-persistent. | [§2.2 Non-persistent và persistent](Network-Top-Down-On-Tap.md#non-persistent-và-persistent) |
| 4 | **4 tầng** theo mô hình TCP/IP cổ điển (Application, Transport, Internet, Link). Giáo trình dùng **5 tầng** khi tách Physical khỏi Link. | [§1.4 Protocol layering](Network-Top-Down-On-Tap.md#14-protocol-layering) |
| 5 | **4 kết nối TCP** trong chế độ truyền stream thông thường. Một kết nối điều khiển dùng chung và một kết nối dữ liệu cho mỗi tập tin. | [RFC 959, §2.2 và §3.4](https://www.rfc-editor.org/rfc/rfc959.html) |
| 6 | **TCP 21** cho kết nối điều khiển FTP. | [RFC 959, §5.2](https://www.rfc-editor.org/rfc/rfc959.html#section-5.2) |
| 7 | **HTTPS bảo vệ HTTP bằng TLS**, cung cấp mã hóa, kiểm tra toàn vẹn và xác thực máy chủ qua chứng chỉ. | [§8.5 TLS](Network-Top-Down-On-Tap.md#85-tls--bảo-vệ-transportapplication-traffic) |
| 8 | **10001**. Sequence number là số thứ tự của byte dữ liệu đầu tiên trong segment. | [§3.4 Sequence number và ACK number](Network-Top-Down-On-Tap.md#sequence-number-và-ack-number) |
| 9 | **Mạng hình sao (star)**. Các nút nối đến một thiết bị trung tâm. | [§6.5 Ethernet và switched LANs](Network-Top-Down-On-Tap.md#65-ethernet-và-switched-lans) |
| 10 | **Socket**, điểm cuối giao tiếp của tiến trình. | [§2.1 Principles of network applications](Network-Top-Down-On-Tap.md#21-principles-of-network-applications) |
| 11 | **Host và router IP** dùng ICMP để báo lỗi hoặc chẩn đoán, ví dụ Destination Unreachable hoặc Echo Request/Reply. | [§5.6 ICMP](Network-Top-Down-On-Tap.md#56-icmp) |
| 12 | **Tầng Transport** cung cấp giao tiếp đầu cuối giữa các tiến trình. | [§3.1 Transport services](Network-Top-Down-On-Tap.md#31-transport-services) |
| 13 | **Switch**. PC, server và smartphone là thiết bị đầu cuối. | [§6.5 Ethernet và switched LANs](Network-Top-Down-On-Tap.md#65-ethernet-và-switched-lans) |
| 14 | **Tầng Transport** ghép dữ liệu từ nhiều socket và phân kênh ở đầu nhận. Thuật ngữ multiplexing còn dùng trong chia sẻ đường truyền như TDM và FDM. | [§3.1 Transport services](Network-Top-Down-On-Tap.md#31-transport-services), [§1.2 Circuit switching](Network-Top-Down-On-Tap.md#circuit-switching) |
| 15 | **16 bit mạng** theo địa chỉ phân lớp B, tương ứng mask `255.255.0.0`. | [§4.5 IP addressing](Network-Top-Down-On-Tap.md#45-ip-addressing-cidr-và-subnetting) |
| 16 | **`1010 1000 1110 1100`**. Cộng hai từ 16 bit: `0xC9F4 + 0x8D1E = 0x15712`. Cộng vòng bit nhớ: `0x5712 + 1 = 0x5713`. Đảo mọi bit được `0xA8EC`. | [§3.2 Internet checksum](Network-Top-Down-On-Tap.md#32-udp-và-internet-checksum) |
| 17 | **100 m** cho một đoạn Ethernet cáp xoắn đôi như 100BASE-TX hoặc 1000BASE-T. | [§1.1 Môi trường truyền dẫn](Network-Top-Down-On-Tap.md#môi-trường-truyền-dẫn), [Cisco – thông số cổng Ethernet](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3650/hardware/installation/guide/Cat3650hig_book/HIGINSTL.html) |
| 18 | **Chuyển tiếp thư qua SMTP** giữa các máy chủ thư. | [§2.3 Electronic mail](Network-Top-Down-On-Tap.md#23-electronic-mail) |
| 19 | **Broadcast**. Trong Ethernet, địa chỉ MAC broadcast là `FF:FF:FF:FF:FF:FF`. | [§6.4 MAC addresses và ARP](Network-Top-Down-On-Tap.md#64-mac-addresses-và-arp) |
| 20 | **Số cổng đích** xác định ứng dụng/socket trên máy chủ. Địa chỉ IP đích xác định máy chủ. | [§2.1 Principles of network applications](Network-Top-Down-On-Tap.md#21-principles-of-network-applications), [§3.1 Transport services](Network-Top-Down-On-Tap.md#31-transport-services) |
| 21 | **HTTP** để trình duyệt lấy tài nguyên Web, thường dùng dưới dạng HTTPS. | [§2.2 HTTP và Web](Network-Top-Down-On-Tap.md#22-http-và-web) |
| 22 | **Router**, tra địa chỉ IP đích trong bảng chuyển tiếp để chọn đường ra. | [§4.3 IP forwarding](Network-Top-Down-On-Tap.md#43-ip-forwarding-và-longest-prefix-matching) |
| 23 | **1500 byte** với Ethernet thông thường. MTU phụ thuộc đường truyền. Trường Total Length của IPv4 cho phép datagram dài tối đa 65.535 byte. | [§4.4 IPv4 datagram và fragmentation](Network-Top-Down-On-Tap.md#44-ipv4-datagram) |
| 24 | **Địa chỉ IP** (IPv4 hoặc IPv6). | [§4.5 IP addressing](Network-Top-Down-On-Tap.md#45-ip-addressing-cidr-và-subnetting), [§4.8 IPv6](Network-Top-Down-On-Tap.md#48-ipv6) |
| 25 | **Chuyển mạch gói (packet switching)**. | [§1.2 Packet switching](Network-Top-Down-On-Tap.md#packet-switching) |
| 26 | **Biểu diễn và truyền các bit qua đường truyền** bằng tín hiệu điện, quang hoặc vô tuyến. | [§1.4 Protocol layering](Network-Top-Down-On-Tap.md#14-protocol-layering) |
| 27 | **7 tầng**. | [§1.4 Protocol layering](Network-Top-Down-On-Tap.md#14-protocol-layering) |
| 28 | **Sequence number, ACK và truyền lại**. ACK lặp hoặc hết thời gian chờ giúp phát hiện mất dữ liệu và kích hoạt truyền lại. SACK, nếu được dùng, chỉ rõ các dải byte đã nhận. | [§3.4 TCP reliable transfer](Network-Top-Down-On-Tap.md#tcp-reliable-transfer) |
| 29 | **443** là cổng mặc định của HTTPS. | [§8.5 TLS](Network-Top-Down-On-Tap.md#85-tls--bảo-vệ-transportapplication-traffic) |
| 30 | **Session và Presentation** khi so với Internet stack 5 tầng. So với mô hình TCP/IP 4 tầng, OSI còn tách Link thành Data Link và Physical. | [§1.4 Protocol layering](Network-Top-Down-On-Tap.md#14-protocol-layering) |

### Phần II – Bài tập

#### Câu 1 – Độ trễ của đoàn xe

Dùng số liệu trong câu hỏi, mỗi chặng mất `50/100 = 0,5 giờ = 1800 s`. Theo mô hình đoàn xe của giáo trình, trạm 2 bắt đầu xử lý khi cả đoàn đã đến. Trạm 3 chỉ là điểm đến.

1. Cả đoàn qua trạm 1 sau `20 × 10 = 200 s`.
2. Xe cuối đến trạm 2 tại `200 + 1800 = 2000 s`.
3. Cả đoàn qua trạm 2 sau thêm `200 s`.
4. Xe cuối đến trước trạm 3 tại `2000 + 200 + 1800 = 4000 s`, tức **1 giờ 6 phút 40 giây**.

Nếu trạm 2 xử lý từng xe ngay khi xe đó đến, hai trạm hoạt động theo pipeline. Xe đầu đến trước trạm 3 sau `10 + 1800 + 10 + 1800 = 3620 s`. Xe cuối theo sau `19 × 10 = 190 s`, nên kết quả theo giả thiết này là **3810 s**. [§1.3 Delay, loss và throughput](Network-Top-Down-On-Tap.md#13-delay-loss-và-throughput), [Pipeline nhiều packet](Network-Top-Down-On-Tap.md#pipeline-nhiều-packet)

#### Câu 2 – Truyền tập tin qua mạng chuyển mạch

Giả sử mạch được cấp một trong 32 khe TDM và dùng đơn vị thập phân, `1 MB = 8.000.000 bit`.

- Tốc độ của mạch là `2.000.000 / 32 = 62.500 bit/s`.
- Thời gian gửi là `8.000.000 / 62.500 = 128 s`.
- Cộng thời gian thiết lập mạch, tổng thời gian là **129 s**. [§1.2 Circuit switching](Network-Top-Down-On-Tap.md#circuit-switching)

#### Câu 3 – Điền bảng NAT

Dùng địa chỉ máy chủ **128.119.40.186** in trong sơ đồ. Phần chữ của đề ghi **118.119.40.186**. Nếu lấy theo phần chữ, thay địa chỉ máy chủ ở các bước tương ứng, còn bảng NAT giữ nguyên.

| WAN side | LAN side |
| --- | --- |
| `138.76.29.7:5001` | `10.0.0.1:3345` |

| Bước | Nguồn (S) | Đích (D) |
| --- | --- | --- |
| ① Máy khách gửi đến NAT | `10.0.0.1:3345` | `128.119.40.186:80` |
| ② NAT gửi ra Internet | `138.76.29.7:5001` | `128.119.40.186:80` |
| ③ Máy chủ phản hồi vào NAT | `128.119.40.186:80` | `138.76.29.7:5001` |
| ④ NAT chuyển về máy khách | `128.119.40.186:80` | `10.0.0.1:3345` |

Ở chiều đi, NAT đổi cặp IP và cổng nguồn sang cặp WAN. Ở chiều về, NAT tra bảng để đổi cặp IP và cổng đích về cặp LAN. [§4.7 NAT](Network-Top-Down-On-Tap.md#47-nat-network-address-translation)

#### Câu 4 – Đọc kết quả nslookup

- **a. DNS server được hỏi:** `BITSY.MIT.EDU`, IP `18.72.0.3`. Đọc hai dòng `Server` và `Address` đầu tiên.
- **b. Tên miền được tra:** `www.facebook.com`, IP trả về trong đề là `66.220.149.32`. Đọc hai dòng `Name` và `Address` trong phần kết quả.
- **c. Non-authoritative answer:** Máy chủ DNS trả lời không có thẩm quyền đối với vùng DNS chứa bản ghi. Nó có thể lấy dữ liệu từ cache hoặc từ quá trình phân giải qua các máy chủ DNS khác. [§2.4 DNS](Network-Top-Down-On-Tap.md#24-dns--domain-name-system)
