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

![Key establishment và mã hóa dữ liệu đối xứng](../assets/08-crypto.png)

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

![Digital signature và trusted public key](../assets/08-signature.png)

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

![TLS 1.3 handshake đơn giản hóa](../assets/08-tls.png)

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

![ESP tunnel bảo vệ inner datagram](../assets/08-ipsec.png)

Outer header có thể lộ endpoints của tunnel. IPsec không mặc định che mọi traffic metadata; VPN cũng không thay thế authentication ứng dụng hoặc authorization.

## 8.7. Wireless/cellular security

Wi-Fi shared radio dễ bị nghe lén. WEP không còn phù hợp, WPA2 dùng cơ chế mạnh hơn với cấu hình đúng; WPA3 cải thiện authentication/key establishment (ví dụ SAE trong personal mode), tùy thiết bị và môi trường. Enterprise Wi-Fi thường 802.1X/EAP với authentication server. Four-way handshake trong WPA2/WPA3 tương ứng thiết lập traffic keys từ keying material đã có, không gửi plaintext password trực tiếp.

Open Wi-Fi không tự mã hóa link (trừ cơ chế như Enhanced Open tùy mạng); dùng TLS để bảo vệ ứng dụng end-to-end. Không nhầm SSID với danh tính mạng đã xác thực.

Cellular dùng subscriber credentials (SIM/USIM), authentication/key agreement, ciphering/integrity cho các lớp thích hợp, bảo vệ signaling. 5G cải thiện privacy một số identifier và core security so với hệ cũ; không suy ra mọi Internet traffic đều end-to-end encrypted nhờ cellular.

## 8.8. Operational security: firewall, IDS/IPS

![Firewall và IDS/IPS trong phòng vệ nhiều lớp](../assets/08-firewall.png)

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
