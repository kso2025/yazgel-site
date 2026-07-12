# Claude Code Brief — Yaz.Gel. Tanıtım Sitesi

*Bu brief'i Claude Code'a olduğu gibi ver. Sonundaki "İLK GÖREV" bölümü tek başına yeterli bir başlangıç talimatıdır.*

---

## 0. Bağlam (ne yapıyoruz, neden)

**Yaz.Gel.** — esnaf için WhatsApp sipariş sekreteri. Müşteri WhatsApp'tan doğal Türkçeyle yazar; sistem anlar, sepeti kurar, teyit alır, siparişi esnafa iletir. Bu repo, ürünün **esnaf kazanım (B2B) tanıtım sitesi** — tek sayfalık, statik.

Sitenin işi üç şey: (1) satış görüşmesinden sonra esnafın "bir bakayım" dediğinde bulacağı ciddi yüz, (2) her CTA'nın önceden dolu mesajla WhatsApp'a düşürmesi, (3) QR/reklam hedefi.

**Kritik tasarım kuralı — form YOK.** Sitede tek bir iletişim input'u bile olmayacak. Bütün dönüşüm `wa.me` linkleriyle. Sebebi hem sürtünmeyi sıfırlamak hem hukuki: ilk mesajı ziyaretçi attığı için iletişim rızası kendiliğinden doğuyor. (Tek istisna: kazanç bölümündeki hesap kaydırıcısı — o bir `input[type=range]`, tamamen yerel çalışır, hiçbir veri gönderilmez. Bu kalabilir.)

---

## 1. Mevcut durum

- Site tek dosya: `index.html` (~34 KB, hiçbir bağımlılık yok — CSS ve JS gömülü, sadece Google Fonts CDN'i dışarıdan) + `qr.svg` (gerçek WhatsApp karekodu).
- **Şu an yanlış yerde:** Vercel'de `ocak-site` projesi altına **preview** olarak deploy edilmiş durumda. Canlı: `https://ocak-site-ra0iqhyxu-kso2025s-projects.vercel.app`
- Sebep: Claude'un Vercel bağlayıcısı yalnızca `ocak-site` projesine yetkiliydi, yeni proje açamadı. Bu geçici bir çözümdü.
- **OCAK'ın production'ına dokunulmadı** — preview deploy'lar canlı siteyi etkilemez.

## 2. Hedef durum

- Kendi git reposu: `yazgel-site`
- Kendi Vercel projesi: `yazgel-site` (ocak-site'tan tamamen bağımsız)
- Domain: `yazgel.com.tr` (nic.tr'den alınacak) — geçici olarak `yazgel.app` veya `yazgel.co` de olabilir, ikisi de Vercel'den alınabilir durumda
- Akış: kodu düzenle → `git push` → Vercel otomatik deploy (OCAK'taki düzenin aynısı)

---

## 3. Teknik künye

**Stack:** Statik HTML. Build yok, framework yok, paket yok. Vercel'de "Other" / no build command.

**Palet (WhatsApp-yerlisi kimlik — CSS değişkenleri `:root`'ta):**
- `--deep: #075E54` koyu yeşil (hero, kapanış, ikon kutuları)
- `--green: #25D366` parlak yeşil (butonlar, vurgular, noktalar)
- `--teal: #128C7E` orta yeşil
- `--wall: #ECE5DD` WhatsApp sohbet zemini
- `--out: #DCF8C6` giden mesaj balonu
- `--paper: #F5F1E8` sayfa zemini

**Fontlar:** Baloo 2 (başlık/logotip), Figtree (metin) — Google Fonts.

**Marka yazım kuralı:** Resmi ad **YazGel** / **YazGelsin** (tek kelime). Logotip biçimi **Yaz.Gel.** / **Yaz.Gelsin.** — noktalar `--green` renkli, `.logo-dots` sınıfıyla. Metin içinde de "Yaz.Gel." kullanılıyor, bu kasıtlı.

**WhatsApp numarası:** `905325550313` — tüm CTA'lar `https://wa.me/905325550313?text=...` formatında.

**Bölüme özgü dolu mesajlar (ÖNEMLİ — dokunma, bunlar ölçüm mekanizması):**
Her CTA farklı bir ön-dolu mesaj taşıyor. Gelen ilk mesajın metni, hangi bölümün dönüştürdüğünü söylüyor; bot tarafında `kaynak_detay`'a yazılacak. Yani site analitiği WhatsApp'ın içinde yaşıyor.
- Hero / genel: "Merhaba, Yaz.Gel'i dükkânım için merak ediyorum."
- Hesap widget'ı: "Hesabı gördüm — saatimi geri istiyorum."
- Komisyon bölümü: "Komisyon modelini konuşmak istiyorum."
- YazGelsin bölümü: "Kuryem var, Yaz.Gelsin'i konuşalım."

**Sayfa akışı (11 bölüm, saat damgalı bir günün hikâyesi):**
06:58 hero → 07:12 dert haritası → 09:40 kazançlar + hesap widget'ı → 12:05 nasıl çalışır → 15:30 güven bloğu → 18:30 komisyon karşılaştırması + varlık şeridi → 20:15 Canım Çekti (tüketici kanalı) → 21:00 Yaz.Gelsin (kuryeli varyant) → 21:40 SSS → 22:47 kapanış + QR → footer.

Hero'daki telefon mockup'ında **kendi kendine oynayan bir WhatsApp sohbeti** var (yazıyor animasyonu dahil, döngüsel). `prefers-reduced-motion` açıksa statik gösteriliyor.

---

## 4. İLK GÖREV (sırayla)

1. **Repo kur.** Bu klasörde (`index.html`, `qr.svg`) `git init`, `.gitignore` (node_modules, .DS_Store, .vercel), anlamlı bir `README.md`, ilk commit. GitHub'da `yazgel-site` reposu aç ve push et.

2. **Vercel projesi aç.** `vercel` CLI ile (`npm i -g vercel`, `vercel login`, klasörde `vercel link` → yeni proje → ad: `yazgel-site`) ya da Vercel dashboard'dan GitHub reposunu import ederek. **Framework: Other. Build command: yok. Output directory: kök.** Sonra `vercel --prod` ile production'a al.

3. **ocak-site'ı temizle.** Vercel'de `ocak-site` projesinin deployment listesinde bugün atılmış, Yaz.Gel içerikli bir preview deploy var (`dpl_JDrEUktRT8ewcdooRo1sXYwTpi9o`). Onu sil — OCAK projesinin geçmişinde yabancı içerik durmasın. **DİKKAT: `ocak-site`'ın production deployment'ına ve OCAK'a ait diğer hiçbir şeye dokunma.** Yalnızca bu tek preview kaydı silinecek.

4. **Domain bağla.** `yazgel.com.tr` nic.tr'den alınacak (Vercel .tr satmıyor) → alındıktan sonra Vercel projesine ekle, DNS'i Vercel'in verdiği kayıtlara yönlendir. Ara çözüm istenirse `yazgel.app` doğrudan Vercel'den alınıp bağlanabilir.

5. **Doğrula.** Production URL'de: (a) hero sohbeti oynuyor mu, (b) tüm `wa.me` linkleri doğru numaraya ve doğru ön-dolu mesaja gidiyor mu (mobilde test et), (c) QR okutulunca WhatsApp doğru mesajla açılıyor mu, (d) mobil görünüm (esnaf bunu telefonda açacak — asıl hedef cihaz orası), (e) Lighthouse'ta performans/erişilebilirlik makul mü.

---

## 5. Bilinen açık uçlar / sıradaki işler

- **KVKK aydınlatma metni:** footer'da "yayına hazırlanıyor" yazıyor. Metin hazırlanınca `/kvkk.html` olarak eklenecek, footer'dan link verilecek.
- **SSS'de eksik cevap:** "Komisyon nasıl tahsil ediliyor / fatura?" sorusu henüz yok — tahsilat akışı netleşmeden yazılamaz.
- **Logo:** Şu an logotip düz metin (Baloo 2 + renkli noktalar). Vektör logo hazırlanınca değiştirilecek; favicon da o zaman güncellenir (şu an inline SVG: yeşil balon + beyaz poşet).
- **Analitik:** İstenirse çerezsiz, hafif bir analitik (Plausible sınıfı) eklenebilir — KVKK eteğini sade tutar. Google Analytics kullanma.
- **Canım Çekti** (tüketici kanalı) ayrı bir marka ve ileride ayrı bir sayfa/site olacak; bu repoya karıştırma.

## 6. Çalışma tercihleri

- Tek dosya, sıfır bağımlılık felsefesi korunacak. Framework, build step, npm paketi ekleme.
- Değişiklikler küçük ve doğrulanabilir olsun; her anlamlı adımda commit.
- Türkçe metinlerde ton: esnaf ağzı, sıcak ama abartısız. "AI/yapay zekâ" kelimesi sitede geçmiyor — bilinçli. Vaat dili: "telefon susar, poşetler sıralanır."
- Yeni bölüm/metin önerin varsa önce söyle, sonra uygula.
