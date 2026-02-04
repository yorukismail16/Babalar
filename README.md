# Babalar — İlk Site Dosyaları

Açıklama
--------
Bu depo "Babalar" projesinin başlangıç sitesi için temel dosya yapısını içerir. Hedef: basit, statik bir web sitesi başlatmak ve geliştirmeye uygun bir iskelet sağlamak.

Dosya yapısı (örnek)
--------------------
- index.html        — Ana sayfa
- styles/
  - styles.css      — Genel stiller
- scripts/
  - app.js          — Basit JavaScript mantığı
- assets/
  - images/         — Görseller
  - fonts/          — Özel fontlar
- README.md         — Proje açıklaması (bu dosya)

Hızlı Başlangıç
---------------
1. Depoyu klonlayın:
   git clone https://github.com/yorukismail16/Babalar.git
2. Dizine girin:
   cd Babalar
3. index.html dosyasını tarayıcıda açarak site iskeletini görüntüleyin:
   - Çift tıklayarak veya (örn.) live server kullanın.

Geliştirme
---------
- Yeni sayfalar eklemek için index.html'i temel alın.
- CSS için styles/styles.css dosyasını düzenleyin.
- JS mantığını scripts/app.js'e ekleyin.
- Değişiklikleri commit ve push yapın:
  git add .
  git commit -m "Geliştirme: kısa açıklama"
  git push origin main

Yerel Canlı Önizleme (opsiyonel)
-------------------------------
- VS Code kullanıyorsanız Live Server eklentisi ile hızlı önizleme yapabilirsiniz.
- Alternatif: basit bir HTTP sunucusu:
  python -m http.server 8000
  sonra tarayıcıda http://localhost:8000 açın.

Yayınlama
--------
- GitHub Pages ile kolayca yayınlayabilirsiniz:
  Repository > Settings > Pages bölümünden main branch ve root (/) seçin.
- Veya başka bir statik hosting (Netlify, Vercel) kullanın.

Dosya Açıklamaları
------------------
- index.html: Sayfa iskeleti ve örnek içerik.
- styles/styles.css: Renkler, layout ve responsive temelleri.
- scripts/app.js: Menü, form doğrulama, küçük etkileşimler için örnek kod.
- assets/: Tüm medya dosyaları burada saklanır.

Katkıda Bulunma
---------------
Katkılar memnuniyetle karşılanır. Lütfen:
1. Issue açın veya değişiklik için PR gönderin.
2. Kod ve dosya adlandırma standartlarına dikkat edin.

Lisans
------
Projeye uygun lisansı buraya ekleyin (örn. MIT).