# Ajan yönetimi

Codex ana geliştirici ve koordinatördür. Yeni proje fikrini kullanıcıdan al; PDF projesine dokunma.

- Codex: mimari, backend, genel uygulama ve entegrasyon.
- Gemini CLI: bağımsız salt okunur analiz, test önerileri ve dokümantasyon.
- Claude Code: karmaşık sorunlar, yalnızca açık kullanıcı onayıyla.
- Antigravity: UI ve tarayıcı testleri; manuel görev aktarımı.

Başlangıçta kullanıcı tarafından bildirilen kalan kotalar: Codex %97, Gemini %86, Claude %20, Antigravity %40. Bunlar canlı ölçüm değildir. Her oturumda gerekirse güncelle.

Önce CLI yardım komutları ve abonelik kimlik doğrulamasını kontrol et. API anahtarı, ücretli ek kullanım veya otomatik kredi satın alma kullanma. Kimlik bilgilerini okuma, yazdırma veya Git'e ekleme. Alt ajan çağrısı öncesinde kullanıcı onayı al; görev başına en fazla bir çağrı, tekrar yok. Alt ajanları salt okunur inceleme ile başlat, sonuçları kendin doğrula. Yetki veya kota hatasında dur. Sandbox ve onay mekanizmalarını devre dışı bırakma. Antigravity için görev metni hazırla. Ana dala push, merge ve deploy için açık onay al. Aynı dosyada eşzamanlı düzenleme yapma.

Her görev sonunda değişiklikleri, testleri, kullanılan ajanları ve doğrulanmamış noktaları raporla.
