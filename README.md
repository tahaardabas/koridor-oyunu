# Koridor

Koridor (Quoridor) strateji oyununun tarayıcıda çalışan Türkçe sürümü. Piyonunu karşı kenara ilk ulaştıran kazanır; her oyuncunun rakibinin yolunu uzatmak için 10 duvarı vardır.

**Oyna:** https://tahaardabas.github.io/koridor-oyunu/

## Modlar

- **Bota karşı:** Kolay, Orta, Zor ve Çok zor (alpha-beta minimax) seviyeleri.
- **İki kişi karşılıklı:** Aynı cihazda sırayla.
- **Çevrimiçi arkadaşla oyna:** Biri oda oluşturur, diğeri 6 haneli kodla katılır. Bağlantı PeerJS (WebRTC) ile doğrudan iki tarayıcı arasında kurulur, sunucu veya hesap gerekmez. Maç sırasında sesli sohbet açılabilir.

Profiller, istatistikler ve liderlik tablosu her tarayıcının kendi `localStorage` alanında tutulur.

## Teknik

Tek dosya: `index.html` (HTML, CSS ve JavaScript). Derleme adımı yoktur. Çevrimiçi mod yalnızca o mod açılınca `unpkg.com` üzerinden PeerJS 1.5.4'ü yükler. Mikrofon ve WebRTC için sayfanın HTTPS üzerinden açılması gerekir; GitHub Pages bunu sağlar.

Güncellemek için yeni `index.html` dosyasını depoya yüklemek yeterlidir; GitHub Pages birkaç dakika içinde yayını yeniler.
