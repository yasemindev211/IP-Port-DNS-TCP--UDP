IP (Internet Protocol) — Adresleme sistemi

IP, internetin posta sistemi gibidir.

 Türleri:
IPv4 → 192.168.1.1 (en yaygın)
IPv6 → 2001:0db8:85a3::8a2e:0370:7334 (gelecek)
 Önemli ayrım:
Public IP → internette görünen adres
Private IP → yerel ağ içi (örn: 192.168.x.x)
 NAT (Network Address Translation)

Evde tek IP ile birden fazla cihazın internete çıkmasını sağlar.

 Router şöyle davranır:

“Bu istek telefondan mı geldi, bilgisayardan mı?”

 Port — Uygulama kapıları

IP cihazı bulur, port uygulamayı bulur.

 0–65535 arası portlar:
Well-known (0–1023) → sistem servisleri
Registered (1024–49151)
Dynamic (49152–65535)
 Örnek:
192.168.1.10:443 → HTTPS sunucusu

 Aynı IP’de:

Web server
Database
SSH
aynı anda çalışabilir çünkü portlar farklıdır.
 DNS — İnternetin telefon rehberi

DNS sistemi tek bir sunucu değil, hiyerarşik bir yapıdır.

 DNS çözümleme süreci:
Tarayıcı → “google.com IP nedir?”
Local cache kontrol edilir
ISP DNS’e gider
Root DNS → .com DNS
.com → Google DNS
IP geri döner

 Bu sürece:
DNS Resolution denir.

 TCP — Güvenilir iletişim (detaylı)

TCP, veri kaybını önlemek için ekstra mekanizmalar kullanır.

 3-way handshake:
SYN → “Bağlanabilir miyiz?”
SYN-ACK → “Evet”
ACK → “Tamam”
 Özellikler:
Sequence number → paket sırası
ACK → alındı bilgisi
Retransmission → kaybolan paket yeniden gönderilir
Flow control → karşı tarafı boğmaz
Congestion control → ağı tıkamaz

 Kullanıldığı yerler:

HTTP/HTTPS
FTP
SMTP
 UDP — Minimum overhead, maksimum hız

TCP’deki kontrol mekanizmaları yoktur.

 Özellikler:
Bağlantı yok (connectionless)
Sıra garantisi yok
Paket kaybı olabilir

 Kullanıldığı yerler:

Online oyunlar
Video streaming
DNS sorguları
 2) Paket yapısı (Gerçek teknik bakış)

Bir veri gönderildiğinde aslında katman katman sarılır.

Bu modele:
 OSI Model denir.

 Katmanlı yapı:
1. Application Layer
HTTP, FTP, DNS
Kullanıcı verisi
2. Transport Layer
TCP / UDP
Port bilgisi eklenir
3. Network Layer
IP adresleri eklenir
4. Data Link Layer
MAC adresi eklenir
 Paket içeriği:
[IP Header][TCP Header][DATA]
 IP Header:
Source IP
Destination IP
 TCP Header:
Source port
Destination port
Sequence number
 DATA:
Mesaj (örn: HTTP request)
 Gerçek hayatta ne olur?
Sen bir site açarsın
DNS → IP bulunur
TCP bağlantısı kurulur
HTTP request gönderilir
Paketler parçalanır
İnternetten farklı yollardan gider
Sunucuda birleşir

 Buna:
Packet Switching denir.

 3) Ping – Traceroute – Nslookup (Derin kullanım)
 Ping
 Nasıl çalışır?
ICMP (Internet Control Message Protocol) kullanır
“Echo request” gönderir
“Echo reply” alır
 Ne ölçer?
RTT (Round Trip Time)
Packet loss

 Örnek problem:

Ping var → server çalışıyor
Ping yok → firewall / network sorunu
 Traceroute
 Nasıl çalışır?
TTL (Time To Live) değerini artırarak paket gönderir
Her router TTL’i düşürür
0 olunca “ben buradayım” der

 Böylece:

Tüm ara noktalar görünür
 Ne işe yarar?
Nerede gecikme var?
Hangi hop problemli?
 Nslookup
 DNS sorgularını analiz eder

Örnek:

nslookup google.com
 Ne gösterir?
IP adresi
Hangi DNS server cevap verdi

 Debug için:

“Domain neden açılmıyor?”
“Yanlış IP’ye mi gidiyor?”
 Büyük Resim (En kritik kısım)

Bir siteye girerken aslında:

DNS → IP bulunur
TCP → bağlantı kurulur
HTTP → veri gönderilir
Paketler → internetten geçer
Server → cevap verir

 Yani yazılım aslında:

“Paket gönderip alma sanatı”

 Kazanç (gerçek seviyede)

Bunu öğrenince:

API timeout neden olur anlarsın
“Connection refused” ne demek çözersin
Load balancer mantığını kavrarsın
Mikroservislerin nasıl konuştuğunu anlarsın


| Özellik | TCP | UDP |
|--------|-----|-----|
| Güvenilirlik | ✔ | ❌ |
| Hız | ❌ | ✔ |
| Kullanım | Web, Email | Oyun, Video |