# Skyhop

Mobil dokunmatik-dostu, portrait bir "yukarı zıpla" oyunu. Vanilla HTML/CSS/JS, tek dosya.

## Çalıştırma
`index.html` dosyasını açman yeterli (statik dosya, sunucu gerektirmez). GitHub Pages, Netlify, Vercel vb. üzerinde de doğrudan barındırılabilir.

## Özellikler
- Ana menü, ayarlar (ses aç/kapa, gece/gündüz tema), duraklatma menüsü
- Rastgele platformlar (statik + hareketli), platforma her yeni inişte +1 puan
- Top ekranın altına düşerse oyun biter
- Dokunarak sürükleme ile top kontrolü, ekran kenarlarından geçiş (wrap-around)
- Web Audio API ile assetsiz ses efektleri

## Cüzdan / Arc Testnet notu
Şu anki cüzdan bağlama ve skor kaydetme akışı **simüledir** (sahte adres, sahte tx hash).
Gerçek zincir entegrasyonu için `index.html` içindeki `saveScoreOnChain` fonksiyonunun
üstündeki yorum bloğunda adım adım yol haritası var: ethers.js ekleme, `window.ethereum`
ile bağlanma, Arc Testnet'i `wallet_addEthereumChain` ile ekleme, basit bir `ScoreBoard`
kontratı deploy etme ve dönen `tx.hash`'i gösterme.
"# skyhop" 
