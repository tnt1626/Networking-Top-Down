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

![Hidden-terminal: A và C không nghe nhau nhưng cùng gửi tới B](../assets/07-hidden.png)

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

![RTS/CTS tùy chọn giảm chi phí collision với frame dài](../assets/07-wifi.png)

RTS/CTS là tùy chọn: sender gửi RTS nêu duration; AP trả CTS; stations nghe được RTS/CTS defer. Nếu hidden station không nghe RTS nhưng nghe CTS từ AP, nó có thể tránh gửi trong reservation interval. RTS/CTS vẫn có overhead và không loại mọi collision.

**Bài timing:** giả sử một lần gửi thành công, backoff 5 slot ×9 μs, DIFS 34 μs, DATA 200 μs, SIFS 16 μs, ACK 40 μs, bỏ propagation. Tổng $34+45+200+16+40=335$ μs. Payload 1200 B → goodput của cycle là $9600/(335\times10^{-6})≈28.66$ Mb/s. Thời gian cụ thể do PHY/standard quyết định; đây là số bài giả định.

### Frame format và địa chỉ

802.11 frame có Frame Control, Duration/ID, các Address fields (tối đa 4), Sequence Control, tùy QoS/HT control, payload, FCS. Ba hoặc bốn địa chỉ tùy To DS/From DS. Trong infrastructure, cần phân biệt immediate transmitter/receiver radio với source/destination cuối ở distribution system.

Ví dụ station A tới AP để gửi tới host B trong distribution network: receiver radio = AP; transmitter = A; destination cuối = B. Không coi mọi Address1/2/3 luôn giống một Ethernet src/dst mapping.

Các kỹ thuật: adaptive rate, power saving (AP buffer để station ngủ), MIMO, OFDM/OFDMA và aggregation tăng throughput, nhưng tùy phiên bản. Bluetooth dùng mạng cá nhân phạm vi ngắn; có hopping/điều phối theo biến thể.

## 7.4. Cellular: 4G LTE và 5G

![UE, radio access network, mobile core và Internet](../assets/07-cellular.png)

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

![Handover: chuyển base station và cập nhật forwarding](../assets/07-mobility.png)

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
