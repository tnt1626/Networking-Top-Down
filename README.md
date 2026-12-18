# Mạng máy tính — Ôn tập cuối kỳ theo hướng Top-Down

**Tài liệu ôn tập tiếng Việt · Theo khung Computer Networking: A Top-Down Approach, 8th Edition**

Bản biên soạn độc lập nhằm học hiểu cơ chế, luyện bài tính và tự kiểm tra. Thuật ngữ tiếng Anh được giữ để đối chiếu slide và đề thi. Phạm vi dựa trên cấu trúc 8 chương, mục lục lecture và danh sách bài tập của tác giả; giữ thêm một số chủ đề 8E hay gặp trong đề cũ (Web caching, P2P, IPv4 fragmentation, CDMA, Mobile IP). Không phải bản dịch từng slide, không cam kết từng chi tiết của hơn 800 slide hoặc phạm vi của lớp cụ thể. 

## Mở tài liệu

1. Giải nén **Networking-Top-Down.zip**, giữ nguyên cấu trúc thư mục.
2. Mở `Networking-Top-Down/Network-Top-Down-On-Tap.md` để đọc liền mạch, hoặc đọc từng file trong `chapters/` qua mục lục dưới đây.
3. Dùng VS Code Markdown Preview (hỗ trợ công thức toán khi Math rendering bật), Obsidian hoặc Markdown viewer hỗ trợ LaTeX/KaTeX/MathJax. Công thức để dạng LaTeX chuẩn với delimiters `$` và `$$`.
4. Hình PNG nằm trong `assets/` và được Markdown tham chiếu theo đường dẫn tương đối. Mở bản cùng tên trong `excalidraw/` bằng [Excalidraw](https://excalidraw.com/) → Open để chỉnh sửa các khối, mũi tên và nhãn. Hình thuộc bộ tài liệu là minh họa tự dựng, không lấy ảnh từ PowerPoint gốc.

## Mục lục

| Chương | Nội dung | Kỹ năng cần luyện |
|---|---|---|
| [01 — Introduction](chapters/01-introduction.md) | Internet, core, delay, throughput, layering | Pipeline, bottleneck, queue |
| [02 — Application](chapters/02-application.md) | HTTP, DNS, email, P2P, CDN, sockets | RTT, caching, file distribution |
| [03 — Transport](chapters/03-transport.md) | UDP, RDT, GBN/SR, TCP, congestion control, QUIC | Trace, seq/ACK, RTO, cwnd |
| [04 — Network Data Plane](chapters/04-network-data-plane.md) | Router, IP, CIDR, DHCP, NAT, IPv6, OpenFlow | VLSM, LPM, fragmentation |
| [05 — Network Control Plane](chapters/05-network-control-plane.md) | Dijkstra, DV, OSPF, BGP, SDN, ICMP, management | Bảng đường đi, routing policy |
| [06 — Link Layer](chapters/06-link-layer.md) | CRC, MAC, ARP, Ethernet, VLAN, MPLS, data center | XOR division, switch learning |
| [07 — Wireless/Mobile](chapters/07-wireless-mobile.md) | Wireless channel, CDMA, 802.11, cellular, mobility | SNR, backoff, hidden terminal |
| [08 — Security](chapters/08-security.md) | Crypto, PKI, TLS, IPsec, wireless security, firewall | Phân biệt thuộc tính, RSA toy |
| [09 — Tổng ôn và đề thi thử](chapters/09-thi-thu.md) | Bảng công thức, đề 90 phút, lời giải và trắc nghiệm | Tích hợp cả 8 chương |

Mỗi chương gồm mục tiêu, lý thuyết, hình minh họa, ví dụ, công thức (nếu có), cheat sheet, câu hỏi và đáp án. Mô hình trong bài tính thường đơn giản hóa; với TCP, HTTP, wireless và các chuẩn thực tế, luôn theo giả thiết cụ thể của đề.

## Nguồn và cách đối chiếu

- James F. Kurose & Keith W. Ross, *Computer Networking: A Top-Down Approach*, 8th Edition; [trang PowerPoint chính thức (8E/9E)](https://gaia.cs.umass.edu/kurose_ross/ppt.php), các slide gốc copyright 1996–2025 J.F. Kurose, K.W. Ross.
- [Online lectures và mục lục theo từng chương](https://gaia.cs.umass.edu/kurose_ross/lectures.php) (trang hiện có một số bài cập nhật 9E).
- [Interactive end-of-chapter exercises](https://gaia.cs.umass.edu/kurose_ross/interactive/) — luyện thêm đề số ngẫu nhiên sau khi làm bài trong tài liệu.
- [Retired material](https://gaia.cs.umass.edu/kurose_ross/retired.php) — dùng đối chiếu các chủ đề còn trong 8E nhưng đã được thay đổi/lược ở bản sau.
- [Chapter 8 v8.1 — bản PDF tại Simon Fraser University](https://www.sfu.ca/~ljilja/ENSC835/News/Kurose_Ross/Chapter_8_v8.1.pdf) — đối chiếu tên các phần bảo mật.

**Lưu ý:** Các tài liệu chính thức có chi tiết và animation rộng hơn. Đối với đề thi lớp, ưu tiên slide giảng viên thực tế và cách quy ước công thức/ACK của giảng viên. Nội dung, bài tập và hình minh họa ở đây được viết/vẽ lại độc lập theo mục tiêu ôn cuối kỳ; không phải tài liệu chính thức của Kurose & Ross.
