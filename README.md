# Bülten

Deutsche Welle (DW) RSS beslemelerinden haber toplayan, kategorize eden ve yapay zeka ile özetleyen akıllı haber toplama ve özet sistemi.

## 🎯 Özellikler

- **Otomatik RSS İşleme**: DW haberlerini otomatik olarak çeker ve işler
- **Yapay Zeka Tabanlı Kategorizasyon**: Makaleleri otomatik olarak konulara ayırır (Politika, Ekonomi, Teknoloji vb.)
- **Çoklu Format Özetler**: Kısa, standart ve detaylı özetler oluşturur
- **Web Scraping**: Web sitelerinden tam makale içeriğini çıkarır (robots.txt uyumlu)
- **İnteraktif Dashboard**: Arama ve filtreleme ile React tabanlı kullanıcı arayüzü
- **Maliyet Takibi**: Yapılandırılabilir limitlerle OpenAI API maliyetlerini izler
- **Yapay Zekâ Modeli Seçimi**: Ayarlar › Yapay Zekâ Modelleri'nden sınıflandırma (bülten dahil) ve özetler için
  ayrı OpenAI modelleri seçilir (yalnızca admin). Her modelin 1M token başına giriş/çıkış fiyatı, kartın üzerine
  gelince görünür. Seçim yapılmadıysa `.env`'deki `DEFAULT_MODEL` / `DETAILED_MODEL` kullanılır (varsayılan `gpt-6-luna`)
- **LangGraph Workflow**: Karmaşık işleme hatları için sağlam agent orkestrasyon
- **Word Bülten Raporu**: Seçilen zaman aralığı ve önem seviyesindeki haberlerden, şablondaki örnek bülten
  yapısında bir Word (.docx) raporu üretir (en fazla `BULLETIN_MAX_ARTICLES` = 50 haber): en başta yapay
  zekanın önceliği en yüksek ve en yeni 10 haber arasından seçtiği en fazla 5 haberlik **Öne Çıkan
  Başlıklar**, ardından kullanıcı tanımlı üst düzey kategoriler (Avrupa, Amerika vb.; Heading1) ve her birinin
  altında haberlerin konularına göre oluşturulan anlamlı alt başlıklar (Heading3). Her haber, oluştururken
  seçilen **özet uzunluğuyla** (`📌 Kaynak / Yazar - Başlık` + `🔹` maddeler) yazılır: varsayılan **Kayıtlı özet**
  haberin mevcut özetini kullanır (detaylı, yoksa standart, yoksa kısa); Detaylı, Standart ya da Kısa da seçilebilir.
  Seçilen özeti olmayan habere aynı özetleyiciyle özet üretilip kaydedilir (Kayıtlı özette Ayarlar › Özet
  Türleri'nde açık olan ilk tür; böylece kapatılmış bir tür eklenmez); üretilemezse başka bir kayıtlı özet kullanılır. İçindekiler hazır doldurulur (Word açılışta güncelleme sormaz); "BAZI KAYNAKLAR"
  listesine takip edilen RSS beslemeleri eklenir. Şablon: `backend/app/resources/bulletin_template.docx`
- **Bülten Aboneliği (e-posta)**: Bülten › Abonelikler'den günlük veya haftalık abonelik oluşturulur. Günlük bülten
  gönderim anından geriye son 24 saatin, haftalık bülten son 7 günün haberlerini alır. Gönderim saati (haftalıkta
  gün de), en fazla haber sayısı, önem seviyesi, üst düzey kategoriler, özet uzunluğu ve format (Word eki, mail
  içinde bülten ya da ikisi) seçilir. Haber sayısı üst sınırdır: daha az haber varsa hepsi alınır, fazlaysa önce önem (Yüksek > Orta >
  Düşük), sonra güncellik sırasına göre kırpılır. İçerik ve Word şablonu elle üretilen bültenle aynıdır; aynı
  filtrelere sahip abonelikler için bülten bir kez üretilir. Kendi hesap adresiniz dışındaki adreslere önce onay
  maili gider. Her mailde girişsiz "Abonelikten çık" bağlantısı (ve tek tıkla çıkma header'ı) vardır; abonelik
  uygulamadan da durdurulur, sürdürülür, silinir. Haber yoksa ya da maliyet limiti dolmuşsa kısa bir bilgi maili
  gider; başarısız gönderim 3 kez denenir, üst üste 3 kez başarısız olan abonelik devre dışı kalır. "Şimdi gönder"
  (arka planda; saatte bir, haber olmadığı için bülten üretilmeyen deneme sayılmaz), gönderim geçmişi ve yöneticiler için tüm aboneler tablosu vardır. Gönderim için `SMTP_*` ayarları
  gerekir (bkz. [Ortam Değişkenleri](#ortam-değişkenleri)).
- **Playground**: Header'daki sekmeden mevcut RSS'lerdeki haberlerden biri seçilip pipeline'ın (sınıflandırma +
  öncelik, kısa/standart/detaylı özet) sonucu görülebilir. Geçerli model ve prompt ayarları gösterilir; prompt'lar
  ve özet talimatları o çalıştırma için geçici olarak değiştirilebilir. Her aşama ayrıntılı incelenir (modele giden
  prompt, ham cevap, token, maliyet, süre). Hiçbir şey veritabanına yazılmaz.
- **Analiz**: Header'daki "Analiz" sekmesi son 7/30/90 günün haberlerini önem seviyesine göre analiz eder:
  Yüksek/Orta/Düşük sayıları, yüksek önemli haberlerin oranı olan "gündem gerginliği" (önceki eşit dönemle
  karşılaştırmalı), günlük önem trendi grafiği, konu × önem ısı haritası ve kaynak (feed) profili. Etiketlenmiş
  haberler sayılır (okunmuş/okunmamış fark etmez); Önemsiz ve hatalı haberler dahil edilmez. Tarih olarak
  yayın tarihi, yoksa çekilme tarihi kullanılır. Ek OpenAI maliyeti yoktur.
- **RSS ve Kategori Grupları**: Sol paneldeki RSS Beslemeleri ve Kategoriler, kullanıcı tanımlı gruplar altında
  katlanabilir başlıklarla listelenir; grup başlığındaki kutu gruptaki tüm öğeleri tek seferde seçer/kaldırır.
  Besleme grupları ile kategori grupları ayrı listelerdir. Ayarlar › RSS Beslemeleri ("Genel ayarlar" / "Beslemeler"
  sekmeleri) ve Kategoriler ("Kategori listesi" / "Düzenle" sekmeleri) listeleri de aynı gruplarla gösterilir; gruplar
  grup başlıklarındaki düğmelerle yeniden adlandırılır ve silinir (yalnızca admin). Yeni grup, besleme veya kategori
  eklerken/düzenlerken grup seçicideki "+ Yeni grup…" ile oluşturulur; kategoriler için Düzenle sekmesinde ayrıca bir
  "Yeni grup" formu vardır. Grubu olmayanlar — ve silinen bir grubun
  üyeleri — "Diğer" altında görünür. Hiç grup yoksa liste eskisi gibi düzdür
- **Kaynak ve Yazar**: Haber kartında RSS beslemesinin adı "Kaynak" olarak, yazarın üstünde gösterilir (besleme
  adı bu yüzden zorunludur). Özetin 📌 başlığında da aynı kaynak kullanılır; yazarı ise özetle birlikte yapay zeka
  belirler — yalnızca gerçek bir kişi adıysa yazılır ("Sputnik Türkiye" gibi kurum adları yazar sayılmaz), yoksa boş kalır
- **Manuel Haber Ekleme**: Admin, Haberler ekranındaki "Haber Ekle" ile kendi haberini formdan (kaynak mevcut
  beslemelerden seçilir; başlık, içerik, URL, yazar, yayın tarihi, görsel) ya da toplu olarak JSON dosyasıyla
  (en fazla 50 haber, satır satır önizleme) ekler. Haberler RSS haberleriyle aynı yoldan işlenir (sınıflandırma →
  konular → özetler); içerik verildiyse sayfa çekilmez, yalnız URL verildiyse sayfa çekilir. Kartta "Manuel"
  etiketiyle görünür. JSON formatı için bkz. [Manuel haber JSON formatı](#manuel-haber-json-formatı)
- **Kaynak Türü Filtresi**: Haberler ekranının sol menüsündeki "Kaynak Türü" bölümüyle yalnızca ücretsiz kaynakta
  eşleşmesi bulunan ("Ücretsiz kaynaktan"), içeriği alınamayan ve ücretsiz kaynakta da bulunamayan ("İçerik alınamadı")
  ya da manuel eklenen ("Manuel eklenen") haberler listelenir; yanlarında
  okunmamış sayıları görünür. Bu bir filtredir: haberler normal listelerde de kalır, diğer filtrelerle birlikte çalışır
- **Sürükle-Bırak Filtre Sırası**: Sol paneldeki bölümler (Kaynak Türü, RSS Beslemeleri, Önem Seviyesi, Kategoriler,
  Yayın/İşlenme Tarihi) yanlarındaki ⠿ tutamacından sürüklenerek ya da tutamaç seçiliyken ↑ / ↓ tuşlarıyla yeniden
  sıralanır. Sıra kullanıcı hesabına kaydedilir, her cihazda aynı görünür

## 🏗️ Mimari

### Backend

- **FastAPI**: Otomatik OpenAPI dokümantasyonu ile modern, hızlı API
- **LangGraph**: Çok-ajanlı iş akışı orkestrasyon
- **PostgreSQL** (Docker `db` servisi; yerel `uvicorn` geliştirmede de aynı DB kullanılır): Makaleler,
  özetler ve meta veriler için veritabanı — bkz. [Docker ile Çalıştırma](#-docker)
- **OpenAI**: Sınıflandırma ve özetleme için Ayarlar'dan seçilen modeller (varsayılan `gpt-6-luna`)

### Frontend

- **React 18**: TypeScript ile modern kullanıcı arayüzü
- **Vite**: Hızlı build aracı ve geliştirme sunucusu
- **TanStack Query**: Verimli veri çekme ve önbellekleme
- **Responsive Tasarım**: Masaüstü, tablet ve mobilde çalışır

## 📋 Gereksinimler

### Manuel Çalıştırma
- **Python 3.9+**
- **Node.js 18+** ve npm
- **OpenAI API Key** ([buradan edinin](https://platform.openai.com/api-keys))

### Docker ile Çalıştırma (önerilen)
- **Docker** 24+
- **Docker Compose** v2+
- **OpenAI API Key**

## 🚀 Kurulum

### 1. Repository'yi klonlayın

```bash
git clone https://github.com/Hid49/Bulten.git
cd Bulten
```

### 2. Backend kurulumu

```bash
cd backend

# Sanal ortam oluştur
python -m venv venv

# Sanal ortamı aktifleştir
# Windows:
venv\Scripts\activate
# Linux/Mac:
# source venv/bin/activate

# Bağımlılıkları yükle
pip install -r requirements.txt

# Tek yapılandırma dosyası: REPO KÖKÜNDEKİ .env
cd ..
copy .env.example .env
# veya Linux/Mac'te:
# cp .env.example .env
```

**Önemli**: Tüm ayarlar (OpenAI, modeller, token/maliyet limitleri, Postgres, JWT, CORS) **repo
kökündeki tek `.env` dosyasında** tutulur. Dosyayı açın ve OpenAI API Key'inizi ekleyin:

```env
OPENAI_API_KEY=sk-your-actual-api-key-here
```

### 3. Frontend kurulumu

```bash
cd ../frontend

# Bağımlılıkları yükle
npm install
```

## 🎮 Uygulamayı Başlatma

### Backend'i başlat (Terminal 1)

```bash
cd backend
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Linux/Mac

uvicorn app.main:app --reload
```

Backend şu adreste çalışır: **http://localhost:8000**

- API Dokümantasyon: **http://localhost:8000/docs**
- Health Check: **http://localhost:8000/health**

### Frontend'i başlat (Terminal 2)

```bash
cd frontend
npm run dev
```

Frontend şu adreste çalışır: **http://localhost:5173**

## 🐳 Docker

Uygulamayı başlatmanın en kolay yolu Docker Compose kullanmaktır. Backend ve frontend otomatik olarak build edilir ve başlatılır – Python ortamları veya Node.js kurulumu gerekmez.

### Gereksinimler

- **Docker** 24+
- **Docker Compose** v2+ (Docker Desktop ile birlikte gelir)

### Hızlı Başlangıç

**1. Repo kökünde `.env` dosyası oluşturun (tek yapılandırma dosyası):**

```bash
cp .env.example .env
```

`.env` dosyasını açın ve OpenAI API Key'inizi girin:

```env
OPENAI_API_KEY=sk-your-actual-api-key-here
```

**2. JWT Secret ayarlayın (Docker'da ZORUNLU)** — container `DEBUG=false` ile çalıştığı için `.env.example`'daki
varsayılan değerle backend başlamayı reddeder. Aynı `.env` dosyasında değiştirin:

```env
JWT_SECRET_KEY=your-very-strong-random-secret
```

Rastgele değer üretmek için: `python -c "import secrets; print(secrets.token_hex(32))"`

**3. Container'ları build edin ve başlatın:**

```bash
docker compose up --build
```

İlk başlatmada image'lar build edilir (yaklaşık 2-3 dakika). Sonrasında:

| Servis   | URL                         |
| -------- | --------------------------- |
| Frontend | http://localhost            |
| Backend API | http://localhost/api     |
| API Docs | http://localhost/api/docs   |

> Frontend **80** portunda çalışır. Nginx reverse proxy `/api` isteklerini otomatik olarak backend'e yönlendirir.

### Yararlı Docker Komutları

```bash
# Container'ları arka planda başlat
docker compose up -d --build

# Logları göster
docker compose logs -f

# Sadece Backend logları
docker compose logs -f backend

# Container'ları durdur
docker compose down

# Container'ları durdur ve Volume'leri sil (Veritabanı sıfırlanır!)
docker compose down -v

# Image'ları yeniden build et (kod değişikliklerinden sonra)
docker compose build --no-cache


# Container durumunu kontrol et
docker compose ps
```

### Sunucuya Bağlanma ve Canlı Loglar

Uygulama `master`a push edildiğinde `.github/workflows/ci-cd.yml` ile sunucuya deploy edilir, kod `~/newssummarizier` dizinine klonlanır ve Docker Compose ile ayağa kaldırılır. Canlı loglara bakmak için:

```bash
# 1. Sunucuya SSH ile bağlan
 ssh root@77.42.89.136  

# 2. Proje dizinine geç
cd ~/newssummarizier

# 3. Tüm servislerin canlı loglarını izle
docker compose logs -f

# Sadece belirli bir servis
docker compose logs -f backend     # FastAPI / agent pipeline
docker compose logs -f frontend    # Nginx
docker compose logs -f db          # PostgreSQL

# Son N satırı görüp sonra takibe devam et
docker compose logs --tail=200 -f backend

# Servislerin ayakta olup olmadığını kontrol et
docker compose ps
```

> `<sunucu-ip>` ve SSH kullanıcı adı deploy'un yapıldığı ortama özeldir (bkz. `.github/workflows/ci-cd.yml` secrets). Loglar Docker'ın container log sürücüsünden okunur; ayrı bir log dosyasına yazılmaz.

### HTTPS ve alan adı

Sunucuda uygulama **https://haberbülteni.de** (punycode: `xn--haberblteni-yhb.de`) adresinden yayınlanır. HTTPS'i
host'a kurulu **Caddy** sağlar: 80/443'ü o dinler, Let's Encrypt sertifikasını kendisi alıp yeniler ve istekleri
frontend container'ına iletir. Bu yüzden sunucunun `.env`'inde `FRONTEND_PORT=127.0.0.1:8080` olmalıdır.

```
# /etc/caddy/Caddyfile
xn--haberblteni-yhb.de, www.xn--haberblteni-yhb.de {
    reverse_proxy 127.0.0.1:8080
}
# IP üzerinden düz HTTP (daily-health workflow'u http://<sunucu-ip>/api/health'i yoklar)
http://77.42.89.136 {
    reverse_proxy 127.0.0.1:8080
}
```

Sunucu `.env`'inde ayrıca `CORS_ORIGINS` alan adını (punycode) içermeli ve `APP_PUBLIC_URL=https://xn--haberblteni-yhb.de`
olmalıdır. `scripts/ensure_env.py` bu iki değeri yalnızca varsayılan/localhost iken IP'ye çevirir, elle girilen alan
adını ezmez. Caddyfile değişince: `systemctl reload caddy`.

### Günlük Sağlık Raporu (Claude)

`.github/workflows/daily-health.yml` sunucuyu **günde bir kez**, Berlin saatiyle 08:00'den sonraki ilk zamanlanmış
çalışmada kontrol eder. GitHub Actions üzerinde, yani sunucunun **dışında** çalışır; bu sayede sunucu tamamen çökse
bile bildirim gelir.

GitHub zamanlanmış çalışmaları çok düzensiz tetikler (sabit saatli cron'lar hiç gelmeyebilir). Bu yüzden workflow sık
bir zamanlamayla (10 dakikada bir) başlar; `gate` job'u (`scripts/daily_health_gate.py`) Berlin'de 08:00 olmadıysa
ya da o günün raporu zaten gönderildiyse rapor job'unu atlar (Actions'ta gri "skipped"). Böylece günde tam bir rapor
üretilir. Elle başlatma (`workflow_dispatch`) her zaman rapor üretir.

> Zamanlama, cron satırını en son değiştiren commit'in yazarı adına çalışır. Bu commit repoda yazma yetkisi olmayan
> bir hesapla atılırsa zamanlama hiç tetiklenmez.

1. `http://<sunucu>/api/health` dışarıdan çağrılır.
2. SSH ile salt-okunur olarak toplanır: `docker compose ps`, restart/health durumu, son 24 saatin hata logları
   (`error|exception|traceback|fatal|oom…`), disk, bellek ve uptime.
3. `scripts/daily_health_report.py` secret'ları, e-postaları ve IP'leri maskeler, veriyi Claude'a (Anthropic API)
   analiz ettirir ve `OK` / `UYARI` / `KRİTİK` derecesini belirler. Health kontrolü ya da SSH başarısızsa derece her zaman `KRİTİK` olur.
4. Sonuç:
   - **UYARI/KRİTİK:** `daily-health` etiketli bir issue açılır (GitHub e-posta gönderir). Açık bir issue varsa yenisi açılmaz, mevcut issue'ya yorum eklenir.
   - **OK:** açık issue varsa otomatik kapatılır.
   - Claude'a ulaşılamazsa issue yine açılır, bu durumda ham bulgular kullanılır.

**Uygulama çalışmıyorsa e-posta bildirimi:** `gate` job'u her çalışmada (yaklaşık 10 dakikada bir) `/api/health`'i
dışarıdan kontrol eder. Yanıt 200 değilse saatten bağımsız olarak yukarıdaki log analizi hemen çalışır ve sonuç
(özet, bulgular, öneriler, issue linki) `scripts/send_health_mail.py` ile **`HEALTH_ALERT_EMAIL`** adresine mail
olarak gönderilir. Issue `app-down` etiketiyle işaretlenir; bu etiket açık kaldıkça aynı kesinti için tekrar mail
gitmez. Uygulama yeniden 200 dönünce `recover` job'u etiketi kaldırır ve "Uygulama tekrar çalışıyor" maili gönderir.
Mail gönderilemezse (ayar eksik / SMTP hatası) adım kırmızı olur.

> GitHub zamanlanmış çalışmaları düzensiz tetiklediği için kesintinin fark edilmesi 10 dakikadan uzun sürebilir.

**Kurulum:** repo → *Settings → Secrets and variables → Actions* altına `ANTHROPIC_API_KEY` ekleyin.
`SERVER_HOST`, `SERVER_USER` ve `SSH_PRIVATE_KEY` deploy için tanımlı olanlardır. Kesinti maili için
`HEALTH_ALERT_EMAIL` (alıcı; virgülle birden fazla adres yazılabilir) secret'ını ekleyin. SMTP ayarları bülten maili için
tanımlanan `SMTP_HOST`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_FROM` secret'larıdır. Port 587 değilse *Variables*
altına `SMTP_PORT` (465 → SSL), STARTTLS kapatılacaksa `SMTP_USE_TLS=false` ekleyin. İsteğe bağlı olarak *Variables* sekmesindeki `CLAUDE_MODEL`
ile model değiştirilebilir (varsayılan `claude-opus-5`). Elle denemek için: *Actions → Daily Health → Run workflow*.

> Zamanlanmış workflow'lar yalnızca varsayılan dalda (`master`) çalışır. GitHub, 60 gün commit almayan public repolarda
> zamanlanmış workflow'ları devre dışı bırakır; bu durumda Actions sekmesinden yeniden etkinleştirin.

### Ortam Değişkenleri

Tüm değişkenler repo kökündeki **tek `.env`** dosyasından gelir (şablon: `.env.example`);
`docker-compose.yml` bu dosyayı hem `${VAR}` substitution'ı için hem de backend container'ının
`env_file`'ı olarak yükler. Sunucuda dosya `scripts/ensure_env.py` ile ilk deploy'da otomatik üretilir
(rastgele `POSTGRES_PASSWORD` ve `JWT_SECRET_KEY` dahil), sonraki deploy'larda mevcut değerlere dokunulmaz.
Aşağıdaki tablo öne çıkanlardır; tam liste `.env.example`'dadır. Container içinde yalnızca `DATABASE_URL`
(`db` host'una çevrilir), `BULLETIN_STORAGE_DIR` ve `DEBUG=false` compose tarafından ezilir; ayrıca `APP_VERSION` (aşağıya bakın) deploy'da CI'dan gelirse `.env`'yi ezer.

| Değişken | Varsayılan | Açıklama |
|---|---|---|
| `OPENAI_API_KEY` | – | **(Zorunlu)** OpenAI API Key |
| `JWT_SECRET_KEY` | – (şablondaki placeholder yalnızca `DEBUG=true`'da kabul edilir) | JWT imza anahtarı — **`DEBUG=false` iken varsayılan değerde bırakılırsa uygulama başlamayı reddeder** |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | – | İlk admin kullanıcısını oluşturmak için (ikisi de set edilmelidir). Boş bırakılırsa hiç admin oluşturulmaz — bkz. `db/seed.py` |
| `DEV_AUTO_LOGIN` | `false` | Yalnızca lokal geliştirme: `DEBUG=true` ile birlikte `true` yapılırsa giriş sayfası atlanır, uygulama admin kullanıcısıyla açılır (`POST /api/auth/dev-login`). Container'da `DEBUG=false` olduğu için etkisizdir |
| `POSTGRES_USER` | `bulten` | PostgreSQL kullanıcı adı (`db` servisine ve backend'in `DATABASE_URL`'ine enjekte edilir) |
| `POSTGRES_PASSWORD` | `changeme` | PostgreSQL şifresi — **production'da güçlü bir değer olmalı** (deploy rastgele üretir) |
| `POSTGRES_DB` | `bulten` | PostgreSQL veritabanı adı |
| `FRONTEND_PORT` | `80` | Frontend container'ının host'ta yayınlandığı port (yalnızca docker compose okur). Önünde HTTPS reverse proxy (Caddy) olan sunucuda `127.0.0.1:8080` yapılır, bkz. [HTTPS ve alan adı](#https-ve-alan-adı) |
| `DATABASE_URL` | `postgresql+psycopg2://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}` | Backend'in bağlandığı veritabanı — `db` servisine işaret eder, doğrudan override edilmez |
| `APP_VERSION` | `2.0.0` | Uygulama sürümü (`/api/info`, arayüzde profil menüsü) — deploy'da CI otomatik ayarlar, bkz. [Sürümleme](#sürümleme) |
| `DEBUG` | `false` | Debug modu (container'da her zaman `false`) |
| `CORS_ORIGINS` | `http://localhost:5173,...` | İzin verilen CORS origin'leri (deploy sunucu IP'sine ayarlar) |
| `DEFAULT_MODEL` / `DETAILED_MODEL` | `gpt-6-luna` / `gpt-6-luna` | Sınıflandırma (+ bülten) ve özet modelleri için yedek değerler; Ayarlar › Yapay Zekâ Modelleri'nde seçilen model önceliklidir |
| `MAX_TOKENS_OUTPUT_BRIEF` / `_STANDARD` / `_DETAILED` | `1500` / `3000` / `10000` | Özet tipine göre çıktı token limiti |
| `DAILY_COST_LIMIT` / `MONTHLY_COST_LIMIT` | `10.0` / `100.0` | Maliyet limitleri (USD) — sınıflandırma, özet, bülten ve Playground dahil tüm OpenAI çağrılarının toplamı |
| `FEED_REFRESH_INTERVAL` | `3600` | Otomatik feed yenileme aralığının varsayılanı (saniye); admin Ayarlar › RSS Beslemeleri'nden değiştirir |
| `MAX_ARTICLE_AGE_HOURS` | `72` | Bu kadar saatten eski RSS kayıtları alınmaz (`0` = sınır yok); varsayılan değer, admin Ayarlar › RSS Beslemeleri'nden değiştirir |
| `SMTP_HOST` / `SMTP_PORT` | – / `587` | Bülten aboneliği maillerinin gönderildiği SMTP sunucusu. `SMTP_HOST` boşken mail gönderilmez, Bülten › Abonelikler'de uyarı görünür |
| `SMTP_USERNAME` / `SMTP_PASSWORD` | – | SMTP kimlik bilgileri (boşsa kimlik doğrulama yapılmaz) |
| `SMTP_FROM` | – (boşsa `SMTP_USERNAME`) | Gönderen adres, ör. `Bülten <bulten@example.com>` — teslim edilebilirlik için alan adının SPF/DKIM kayıtları bu sunucuya izin vermeli |
| `SMTP_USE_TLS` | `true` | 587'de STARTTLS; port `465` ise otomatik SSL kullanılır |
| `APP_PUBLIC_URL` | `http://localhost:5174` | Maillerdeki onay / abonelikten çık linklerinin başı — sunucuda uygulamanın dışarıdan erişilen adresi (deploy `http://<sunucu-ip>` yapar) |
| `NEWSLETTER_TIMEZONE` | `Europe/Berlin` | Abonelik gönderim saati/gününün yorumlandığı saat dilimi (IANA adı; yaz/kış saati otomatik) |
| `CHAT_MODEL` / `CHAT_FAST_MODEL` | `gpt-6-luna` / `gpt-6-luna` | Asistan: plan, adım yürütme ve rapor modeli (Asistan sayfasında model seçilmezse) / soruyu anlama ve adım değerlendirme modeli |
| `CHAT_MAX_CLARIFY_ROUNDS` | `2` | Asistan'ın netleştirici soru turu; sonra varsayımla planlar |
| `CHAT_MAX_STEPS` / `CHAT_MAX_TOOL_CALLS_PER_STEP` | `6` / `4` | Analiz planı adım sınırı (yeniden planlama dahil) / adım başına araç çağrısı |
| `CHAT_MAX_COST_PER_RUN` | `0.5` | Bir analiz çalıştırmasının bütçesi (USD); aşılınca ajan durur ve elindekini raporlar |
| `CHAT_SQL_TIMEOUT_MS` / `CHAT_SQL_MAX_ROWS` | `5000` / `200` | Asistan'ın salt-okunur SQL sorgusu için süre ve satır sınırı |
| `EMBEDDING_MODEL` / `EMBEDDING_DIMENSIONS` | `text-embedding-3-large` / `1536` | Vektör arama için embedding modeli ve vektör boyutu (boyut değişirse vektörler yeniden üretilmeli) |
| `EMBEDDING_CHUNK_TOKENS` / `EMBEDDING_CHUNK_OVERLAP` | `400` / `50` | Haber metninin (tam metin, yoksa RSS metni) vektörleştirilirken bölündüğü parça boyutu ve örtüşme (token) |

### Sürümleme

Her deploy (`master`'a push → testler → `ci-cd.yml`) uygulamaya otomatik bir sürüm verir; `scripts/next_version.py` hesaplar:

- **Minor her deploy'da artar** (`2.0.0` → `2.1.0` → `2.2.0`); patch hep `0`.
- **Major, `frontend/src/data/features.json`'daki en yüksek `vN`'dir.** Yeni ana sürüm başlatmak için oraya yeni bir
  `vN` bloğu ekleyin; sonraki deploy `N.0.0` olur, sonra yine minor artar.
- Mevcut sürüm git tag'lerinden (`vX.Y.Z`) okunur; deploy başarılı olunca yeni tag push'lanır.
- Sürüm container'a `APP_VERSION` olarak iletilir, `/api/info` döndürür ve arayüzde profil simgesine tıklayınca
  açılan menüde ve Ayarlar › Features'ta görünür.

### Veritabanı Kalıcılığı

Veritabanı, Docker Compose ile çalıştırıldığında **PostgreSQL** (`db` servisi, `postgres:16-alpine`)
üzerinde tutulur; verisi adlandırılmış bir Docker volume'ünde (`postgres_data`) kalıcı olur:

```yaml
volumes:
  - postgres_data:/var/lib/postgresql/data
```

Üretilen Word bültenleri ise ayrıca host'taki `./data/` dizinine
mount edilir (repo'nun git ağacının dışında, asla commit'lenmez):

```yaml
volumes:
  - ./data:/app/data
```

Bu şu anlama gelir: Veriler `docker compose down` ve `git pull`/`reset --hard` sonrasında bile
korunur. Sadece `docker compose down -v` (Postgres volume'ünü de siler) veya `./data` dizinini
silmek veriyi kaldırır.

Yerel geliştirmede (`uvicorn` ile) de aynı Docker Postgres'i kullanılır: `db` servisi
`127.0.0.1:5432` üzerinden yalnızca localhost'a açılır. Önce `docker compose up -d db` ile DB'yi
başlat, kök `.env` içinde
`DATABASE_URL=postgresql+psycopg2://bulten:changeme@localhost:5432/bulten` olsun (kullanıcı/şifre/DB
adı `POSTGRES_*` değerleriyle aynı olmalı). Böylece yerel `uvicorn` ve Docker'daki backend aynı
veriyi görür.

**Var olan bir SQLite veritabanını Postgres'e taşımak için** (ör. önceki bir sürümden yükseltme),
backend'i normal başlatmadan ÖNCE (aksi halde `seed_database()` topics/feeds/system_prompts'a
seed verisi ekler ve migrasyon aynı satırları tekrar eklemeye çalışıp unique constraint hatası alır):

```bash
docker compose up -d db                                  # sadece Postgres
docker compose run --rm backend python migrate_sqlite_to_postgres.py \
    --sqlite-path /app/data/news_summary.db
docker compose up -d                                      # migrasyondan sonra her şeyi başlat
```

Script kaynak/hedef satır sayılarını karşılaştırıp özet basar; hedef tablolar zaten doluysa
(yanlışlıkla ikinci kez çalıştırmayı önlemek için) durur.

### Proje Yapısı (Docker ile)

```
Bulten/
├── backend/
│   ├── Dockerfile          # Python 3.12-slim Image
│   ├── migrate_sqlite_to_postgres.py  # Bir kerelik SQLite → Postgres veri göçü
│   └── ...
├── frontend/
│   ├── Dockerfile          # Multi-Stage: Node build → Nginx serve
│   ├── nginx.conf          # Nginx Konfigürasyonu (API-Proxy + SPA-Fallback)
│   └── ...
├── docker-compose.yml      # Servis orkestrasyon (db: Postgres, backend, frontend)
├── scripts/ensure_env.py   # Sunucuda .env üretir/günceller (deploy tarafından çağrılır)
├── scripts/next_version.py # Deploy sürümünü hesaplar (major: features.json, minor: git tag'leri)
├── .env.example            # Tek yapılandırma şablonu
├── .env                    # TÜM ayarlar + secret'lar — tek dosya (Git'e eklemeyin!)
└── README.md
```

---

## 📖 Kullanım

### İlk Adımlar

1. **Backend'i başlat**: Sistem otomatik olarak:
   - PostgreSQL tablolarını oluşturur
   - Kategorileri ekler (Politika, Ekonomi, Teknoloji vb.)
   - DW RSS Feed'ini ekler
   - Arka planda ilk veri çekmeyi başlatır

2. **Frontend'i aç**: http://localhost:5173 adresine gidin

3. **Makaleler belirir**: 1-2 dakika sonra makaleler görünmeye başlar

### Dashboard Özellikleri

- **Konu Filtresi**: Filtrelemek için sidebar'daki konulara tıklayın; grup başlığındaki kutu gruptaki tüm konuları
  (veya beslemeleri) birlikte seçer
- **Arama**: Makale başlığı ve içeriğinde arama yapın
- **Özetleri Göster**:
  - "Özeti Göster"e tıklayın
  - Kısa, Standart, Detaylı arasından seçin
- **Orijinali Aç**: Tam makale için "Orijinali Aç"a tıklayın
- **Playground**: Header'daki "Playground" sekmesinde bir RSS kaynağı/haber seçin, isterseniz sınıflandırma ve
  özetleme prompt'larını (ve özet türü talimatlarını) düzenleyip "Sınıflandır", "Özetle" veya "Tümünü
  çalıştır" ile sonucu aşama aşama inceleyin. Düzenlenen prompt'lar kaydedilmez; kalıcı değişiklik için
  Ayarlar › Sistem Promptları kullanılır. Çalıştırmalar OpenAI'ye gerçek istek atar (maliyet oluşur, ancak
  günlük/aylık limit hesabına dahil edilmez). Başlıktaki "Sistem ayarlarına döndür" butonu, düzenlenen
  prompt'ları, özet türü talimatlarını ve özet türü seçimini Ayarlar'daki güncel değerlere geri alır.
- **Sınıflandırma promptu**: Ayarlar › Sistem Promptları ve Playground'da yalnızca kriterler (önem filtresi,
  keyword listesi, öncelik seviyeleri) düzenlenir. Uygulama mantığının dayandığı kısım — güncel konu listesi
  (mevcut konular ve açıklamaları), JSON çıktı formatı ve `confidence >= 0.5` kuralı — her çağrıda sistem
  tarafından otomatik eklenir; editörün altında "kilitli" olarak, modele giden haliyle görünür ama değiştirilemez.
  Böylece prompt ne kadar değiştirilirse değiştirilsin sonuç ayrıştırılabilir kalır.
- **Özetleme promptu**: Ayarlar › Sistem Promptları'nda düzenlenen metin system mesajıdır. Özet türlerinin
  (kısa/standart/detaylı) talimatı, haberin kaynağı (besleme adı) ile RSS'teki yazar ipucu, JSON çıktı formatı
  (`{"summary": ..., "author": ...}`) ve sabit dil satırı ("Write the summary in Turkish.") haber metniyle
  birlikte kullanıcı mesajına sistem tarafından eklenir; editörün altında "kilitli" olarak görünür, değiştirilemez.
  Ayarlar'da yalnızca **etkin** özet türleri listelenir (Özet Türleri'ni değiştirip kaydedince güncellenir);
  Playground'da ise o çalıştırma için **işaretli** türler ve (düzenlenmişse) talimatları gösterilir.

### API Endpoints

#### Beslemeler (Feeds)

- `GET /api/feeds` - Tüm RSS beslemelerini listele
- `POST /api/feeds` - Yeni besleme ekle (`title` zorunlu: haberlerde "Kaynak" olarak görünür; boşsa 422;
  isteğe bağlı `group_id`, `null` = "Diğer")
- `PUT /api/feeds/{id}` - Beslemeyi güncelle (`group_id: null` beslemeyi "Diğer"e taşır, gönderilmezse değişmez)
- `POST /api/feeds/{id}/refresh` - Beslemeyi manuel olarak yenile

#### Makaleler

- `GET /api/articles` - Makaleleri listele (filtrelerle; `is_error=true` sadece önem etiketi olmayan "Error" haberleri döner; `origin=free_match|unavailable|manual` "Kaynak Türü" grubuna göre süzer)
  - Query params: `skip`, `limit`, `topic_ids`, `search`, `status`, `origin`
  - Her makalede `source` (besleme adı; adı olmayan eski beslemelerde alan adı) ve `author` (özetin belirlediği kişi, yoksa `null`) döner
- `POST /api/articles/mark-read-bulk` - Toplu arşive gönder: `article_ids` ya da `mark_all=true` + liste filtreleri (`origin` dahil); `mark_all` ile `anchor_id` + `direction` (`above`/`below`) verilirse yalnızca o haber ve listede üstündekiler/altındakiler arşivlenir
- `GET /api/articles/{id}` - Tek bir makale
- `GET /api/articles/topic/{topic_name}` - Konuya göre makaleler
- `POST /api/articles/topic/{topic_id}/delete-all` - Konudaki tüm okunmamış makaleleri sil
- `POST /api/articles/topic/{topic_id}/archive-all` - Konudaki tüm okunmamış makaleleri arşive gönder
- `POST /api/articles/unimportant/delete-all` - Tüm okunmamış önemsiz makaleleri sil
- `POST /api/articles/unimportant/archive-all` - Tüm okunmamış önemsiz makaleleri arşive gönder
- `POST /api/articles/reprocess` - Error haberleri (tek/toplu: `article_ids` veya `all_errors`) arka planda yeniden sınıflandır + özetle
- `GET /api/articles/reprocess-status` - Yeniden işleme ilerlemesi (`idle`/`running`/`done`, `total`, `done`, `failed`)
- `POST /api/articles/manual` - (admin) Kullanıcının kendi haberlerini ekler (`{"articles": [...]}`, 1–50 kayıt) ve
  arka planda işleme kuyruğuna alır; yanıt `created` / `skipped` (URL zaten var) / `errors` (kaynak bulunamadı) /
  `queued`. İlerleme `reprocess-status` ile izlenir

#### Manuel haber JSON formatı

```json
{
  "articles": [
    {
      "title": "Almanya'da yeni göç yasası kabul edildi",
      "feed": "DW - Deutsche Welle",
      "content": "Federal Meclis bugün ... (haberin tam metni)",
      "url": "https://example.com/haber/123",
      "author": "Ayşe Yılmaz",
      "published_at": "2026-11-27T09:30:00Z",
      "image_url": "https://example.com/gorsel.jpg"
    },
    {
      "title": "Sadece URL ile eklenen haber",
      "feed_id": 1,
      "url": "https://example.com/haber/456"
    }
  ]
}
```

- **Zorunlu**: `title` (3–500 karakter); `feed` (beslemenin adı, büyük/küçük harf duyarsız) veya `feed_id`;
  `content` veya `url` alanlarından en az biri
- **Opsiyonel**: `author`, `published_at` (ISO 8601; boşsa eklenme anı), `image_url` (http/https)
- URL verilmezse haber `manual://<uuid>` adresiyle kaydedilir ("Kaynağı aç" bağlantısı gösterilmez). Arayüzde kök
  olarak doğrudan bir dizi (`[...]`) de kabul edilir; "Örnek JSON indir" bu örneği indirir

#### Özetler

- `GET /api/articles/{id}/summaries` - Bir makalenin tüm özetleri
- `GET /api/articles/{id}/summary/{type}` - Belirli bir özet türü (brief/standard/detailed)

#### Konular & İstatistikler

- `GET /api/topics` - Makale sayısıyla birlikte tüm konular (`group_id` dahil)
- `GET /api/stats/costs` - API maliyet istatistikleri
- `GET /api/stats/analysis?days=30` - Analiz sekmesi verileri: günlük önem trendi, toplamlar, konu ve kaynak
  bazında Yüksek/Orta/Düşük dağılımı (`days`: 7, 30 veya 90; diğer değerler 400)

#### Gruplar (sol panel)

- `GET /api/groups?kind=feed|topic` - Beslemelerin veya kategorilerin grupları (`display_order` sırasıyla)
- `POST /api/groups` - Grup ekle (`{kind, name}`; admin). Boş ad ya da ayrılmış "Diğer" adı 422, aynı türde aynı ad 400
- `PUT /api/groups/{id}` - Grubu yeniden adlandır / sırala (admin)
- `DELETE /api/groups/{id}` - Grubu sil; üyeleri "Diğer"e düşer (admin)
- `GET /api/auth/me/sidebar-order` - Giriş yapan kullanıcının sol panel bölüm sırası (`{order: [...] | null}`; `null` = varsayılan)
- `PUT /api/auth/me/sidebar-order` - Sırayı kaydet (`{order: ["origin", "feeds", "priority", "topics", "published", "fetched"]}`;
  bilinmeyen ya da tekrarlanan bölüm 422, eksik bölümler arayüzde sona eklenir)

#### Ayarlar

- `GET /api/settings` - Pipeline ayarlarını getir (kategoriler, özet türleri, yenileme aralığı, seçili
  `classification_model` / `summary_model` — seçilmediyse `null` —, `default_models` ve fiyatlarıyla `available_models`)
- `PUT /api/settings` - Pipeline ayarlarını güncelle (admin). Kısmidir: yalnızca gönderilen alanlar değişir;
  `classification_model` / `summary_model` için `""` seçimi temizler (sunucu varsayılanına döner)

#### Bülten (Word Raporu)

- `GET /api/bulletin/categories` - Üst düzey bülten kategorilerini listele
- `POST /api/bulletin/categories` - Yeni üst düzey kategori ekle (admin)
- `PUT /api/bulletin/categories/reorder` - Kategori görüntüleme sırasını güncelle (admin)
- `POST /api/bulletin/generate` - Filtrelere (tarih aralığı, önem seviyesi) ve `summary_type`'a
  (`stored` varsayılan / `detailed` / `standard` / `brief`) göre Word (.docx) bülten
  raporu oluşturur ve dosya olarak döner

#### Bülten Aboneliği

- `GET /api/newsletter/subscriptions` - Kendi aboneliklerim; `POST` yeni abonelik (kendi adresiniz değilse onay
  maili gönderilir), `PUT`/`DELETE /api/newsletter/subscriptions/{id}` düzenle/sil (sahibi veya admin)
- `POST /api/newsletter/subscriptions/{id}/pause` · `/resume` · `/resend-confirmation` · `/send-now` (202: arka planda
  hazırlanıp gönderilir, sonuç gönderim geçmişinde; saatte bir — bülten üretilmeyen deneme hakkı yakmaz)
- `GET /api/newsletter/subscriptions/{id}/deliveries` - Gönderim geçmişi
- `GET /api/newsletter/status` - Mail gönderimi yapılandırılmış mı, form limitleri
- `GET /api/newsletter/admin/subscriptions` - Tüm abonelikler + son 30 günün maliyeti (admin)
- `GET`/`POST /api/newsletter/public/confirm?token=…` ve `/public/unsubscribe?token=…` - Maildeki bağlantılar
  (JWT gerekmez). GET yalnızca butonlu bir sayfa gösterir, işlemi POST yapar — mail tarayıcıları (ör. Outlook
  Safe Links) linkleri kendiliğinden açtığı için

#### Sistem Promptları

- `GET /api/prompts/{prompt_type}/locked` - Promptun düzenlenemeyen, pipeline'ın kendisinin eklediği kısmı.
  `classification` için güncel konu listesi + JSON çıktı formatı, `summarization` için etkin özet türlerinin
  talimatları + kaynak/yazar ve JSON çıktı kuralı + dil satırı döner; diğer tiplerde boş metin

#### Playground (kayıt yapmayan deneme çalıştırması)

- `GET /api/playground/settings` - Pipeline'ın şu an kullandığı model, prompt (kayıtlı/varsayılan), sınıflandırma
  promptunun kilitli kısmı (`classification_locked_text`), özet türleri ve konu listesi
- `POST /api/playground/run` - Seçilen tek bir haber için sınıflandırma ve/veya özetlemeyi (isteğe bağlı prompt
  değişiklikleriyle) çalıştırıp her aşamanın ayrıntısını döner; veritabanına hiçbir şey yazmaz

## ⚙️ Yapılandırma

### Backend (.env)

```env
# OpenAI
OPENAI_API_KEY=your-key-here
DEFAULT_MODEL=gpt-6-luna
DETAILED_MODEL=gpt-6-luna
OPENAI_TIMEOUT_SECONDS=60.0  # tek bir OpenAI isteği için üst sınır (saniye)

# Veritabanı (Docker'daki Postgres: `docker compose up -d db`)
DATABASE_URL=postgresql+psycopg2://bulten:changeme@localhost:5432/bulten

# RSS Feed
DEFAULT_FEED_URL=https://rss.dw.com/atom/rss-de-all
FEED_REFRESH_INTERVAL=3600  # 1 saat (Ayarlar'dan değiştirilebilir)
MAX_ARTICLE_AGE_HOURS=72   # daha eski RSS kayıtları alınmaz, 0 = sınır yok

# Scraping
SCRAPING_ENABLED=True
SCRAPING_DELAY=1.0  # İstekler arası saniye

# Maliyet Limitleri
DAILY_COST_LIMIT=10.0  # USD
MONTHLY_COST_LIMIT=100.0  # USD

# Bülten Raporu
BULLETIN_CLASSIFICATION_BATCH_SIZE=15  # LLM sınıflandırma çağrısı başına haber sayısı
BULLETIN_MAX_ARTICLES=50  # Tek bir raporda izin verilen maksimum haber sayısı

# Bülten Aboneliği (e-posta) — SMTP_HOST boşken mail gönderilmez
SMTP_HOST=
SMTP_PORT=587
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_FROM=  # ör. Bülten <bulten@example.com>
SMTP_USE_TLS=true
APP_PUBLIC_URL=http://localhost:5174  # maildeki onay / abonelikten çık linklerinin başı
NEWSLETTER_TIMEZONE=Europe/Berlin

# Asistan (analiz sohbeti)
CHAT_MODEL=gpt-6-luna
CHAT_FAST_MODEL=gpt-6-luna
CHAT_MAX_CLARIFY_ROUNDS=2
CHAT_MAX_STEPS=6
CHAT_MAX_TOOL_CALLS_PER_STEP=4
CHAT_MAX_COST_PER_RUN=0.5
CHAT_SQL_TIMEOUT_MS=5000
CHAT_SQL_MAX_ROWS=200
EMBEDDING_MODEL=text-embedding-3-large
EMBEDDING_DIMENSIONS=1536
EMBEDDING_CHUNK_TOKENS=400
EMBEDDING_CHUNK_OVERLAP=50

# CORS
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
```

### Maliyet Yönetimi

Sistem otomatik olarak OpenAI API maliyetlerini takip eder:

- **Sınıflandırma** (her gelen haber): `gpt-6-luna` ile haber başına ~$0.00016 (`gpt-4o-mini` ~$0.00024)
- **Özet** (yalnızca önemli haberler, tür başına): `gpt-6-luna` ile ~$0.0002, `gpt-4o` ile ~$0.005

Model fiyatları Ayarlar › Yapay Zekâ Modelleri'nde (kartın üzerine gelince) görünür. Tüm çağrılar `llm_usage`
tablosuna yazılır; `DAILY_COST_LIMIT` / `MONTHLY_COST_LIMIT` aşılınca yeni çağrı yapılmaz. Bu limitler
uygulamanın kendi sayacıdır — OpenAI hesabındaki bakiye biterse API `429 insufficient_quota` döner ve haberler
`failed` olur; bakiyeyi ayrıca takip edin (auto-recharge önerilir).

Limitler `.env` dosyasında yapılandırılabilir.

## 🧪 Geliştirme

### Veritabanını Sıfırlama

```bash
docker compose down -v    # Postgres volume'ünü siler — TÜM veri gider
docker compose up -d db   # boş DB; backend bir sonraki başlatmada tabloları yeniden oluşturur
```

### Manuel Feed İşleme

```python
from app.tasks.background import process_feed_task

# Python REPL veya script'te
process_feed_task(feed_id=1)
```

### curl ile API Testi

```bash
# Beslemeleri listele
curl http://localhost:8000/api/feeds

# Makaleleri getir
curl http://localhost:8000/api/articles?limit=10

# Özet getir
curl http://localhost:8000/api/articles/1/summary/standard
```

## 📁 Proje Yapısı

```
Bulten/
├── backend/
│   ├── app/
│   │   ├── agents/          # LangGraph Workflow
│   │   │   ├── graph.py     # Workflow tanımı
│   │   │   ├── nodes.py     # Agent Node'ları
│   │   │   ├── state.py     # State Şeması
│   │   │   └── tools.py     # Agent Araçları
│   │   ├── api/
│   │   │   └── routes/      # API Endpoints
│   │   ├── core/            # Config & Exceptions
│   │   ├── db/              # Veritabanı Modelleri & CRUD
│   │   ├── resources/       # Statik dosyalar (Bülten Word şablonu)
│   │   ├── services/        # İş Mantığı
│   │   ├── tasks/           # Arka Plan Görevleri
│   │   └── main.py          # FastAPI Uygulaması
│   ├── Dockerfile           # Python 3.12-slim Image
│   ├── requirements.txt
│   └── migrate_sqlite_to_postgres.py  # Bir kerelik SQLite → Postgres veri göçü
├── frontend/
│   ├── src/
│   │   ├── components/      # React Bileşenleri
│   │   ├── hooks/           # Custom Hook'lar
│   │   ├── services/        # API İstemcisi
│   │   ├── types/           # TypeScript Tipleri
│   │   └── main.tsx         # Giriş Noktası
│   ├── Dockerfile           # Multi-Stage: Node build → Nginx serve
│   ├── nginx.conf           # Nginx Konfigürasyonu (API-Proxy + SPA-Fallback)
│   ├── package.json
│   └── vite.config.ts
├── docker-compose.yml       # Servis Orkestrasyon
└── README.md
```

## 🛠️ Teknoloji Yığını

**Backend:**

- FastAPI (Web Framework)
- LangGraph (Agent Orkestrasyon)
- LangChain (LLM Entegrasyon)
- OpenAI (GPT Modelleri)
- SQLAlchemy (ORM)
- Feedparser (RSS Ayrıştırma)
- Trafilatura (İçerik Çıkarma)
- Aiohttp (Async HTTP)
- python-docx (Word Bülten Raporu Üretimi)
- smtplib (standart kütüphane; bülten aboneliği mailleri) + tzdata (abonelik saat dilimi)

**Frontend:**

- React 18 (UI Framework)
- TypeScript (Tip Güvenliği)
- Vite (Build Aracı)
- TanStack Query (Veri Çekme)
- Axios (HTTP İstemcisi)
- date-fns (Tarih Biçimlendirme)

## 🐛 Sorun Giderme

### Backend başlamıyor

**Sorun**: `ModuleNotFoundError`

```bash
# venv'in aktif olduğundan emin olun
cd backend
venv\Scripts\activate
pip install -r requirements.txt
```

**Sorun**: `OpenAI API Key eksik`

```bash
# .env dosyasını kontrol edin
cat .env  # Linux/Mac
type .env  # Windows
```

### Frontend başlamıyor

**Sorun**: `Cannot find module`

```bash
cd frontend
rm -rf node_modules package-lock.json
npm install
```

### Makaleler görünmüyor

1. Backend loglarını hatalara karşı kontrol edin
2. Feed'in var olup olmadığını kontrol edin: `curl http://localhost:8000/api/feeds`
3. Feed'i manuel olarak yenileyin: `curl -X POST http://localhost:8000/api/feeds/1/refresh`
4. 2-3 dakika bekleyin (işleme zaman alır)

### Kartta kaynak yanlış veya yazar boş

- **Kaynak yanlış/alan adı görünüyor**: Kaynak, beslemenin adıdır. Ayarlar › RSS Beslemeleri'nde adı düzeltin
  (ör. "DW Türkçe"); o beslemenin tüm kartları hemen güncellenir. Özet başlığı ise bir sonraki işlemede değişir.
- **Yazar boş**: Yazar yalnızca metinde veya RSS'te gerçek bir kişi adı varsa yazılır; kurum adları (ör.
  "Sputnik Türkiye") bilinçli olarak gösterilmez. Eski haberler "Tekrar dene" ile yeniden işlenene kadar eski
  yazarı gösterir.

### Yüksek OpenAI maliyetleri

1. `.env` dosyasında `DAILY_COST_LIMIT` değerini düşürün
2. Ayarlar › Yapay Zekâ Modelleri'nde daha ucuz bir model seçin (ör. `gpt-6-luna`; fiyat kartın üzerinde)
3. Ayarlar › RSS Beslemeleri'nde otomatik yenileme aralığını artırın

### Abonelik maili gelmiyor

1. Bülten › Abonelikler'de "E-posta gönderimi yapılandırılmamış" uyarısı varsa `.env`'de `SMTP_HOST` (ve gerekiyorsa
   `SMTP_USERNAME`/`SMTP_PASSWORD`/`SMTP_FROM`) boştur; doldurup backend'i yeniden başlatın. Sunucuda GitHub
   secret'ları (`SMTP_HOST`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_FROM`) tanımlıysa deploy boş değerleri doldurur
2. Abonelik kartındaki **Geçmiş**'e bakın: `Başarısız` satırında SMTP hatası yazar; abonelik "Onay bekliyor" ise
   alıcı onay bağlantısına henüz tıklamamıştır (bağlantı 7 gün geçerli, sonra abonelik silinir)
3. Gönderim her saat başını 5 geçe kontrol edilir; sunucu planlanan saatte kapalıysa en geç 6 saat içinde telafi
   edilir, daha geç açılırsa o dönem atlanır
4. Mailler spam'e düşüyorsa gönderen alan adının SPF/DKIM kayıtlarının SMTP sunucusuna izin verdiğini kontrol edin
5. Yerelde denemek için Mailpit: `docker run -p 1025:1025 -p 8025:8025 axllent/mailpit` →
   `SMTP_HOST=localhost`, `SMTP_PORT=1025`, `SMTP_USE_TLS=false`; gelen mailler http://localhost:8025'te

### Docker sorunları

**Sorun**: Container başlamıyor / Port 80 kullanımda

```bash
# Hangi process'in Port 80 kullandığını kontrol edin
docker compose ps
# Başka bir port kullanın (örn. 8080)
# docker-compose.yml'de: ports: "8080:80"
```

**Sorun**: Backend-Container sağlıksız (`unhealthy`)

```bash
# Backend loglarını kontrol edin
docker compose logs backend

# Yaygın sebep: kök .env'de OPENAI_API_KEY eksik
```

**Sorun**: Koddaki değişiklikler yansımıyor

```bash
# Image'ları yeniden build edin
docker compose build --no-cache
docker compose up -d
```

**Sorun**: Güncelleme sonrası veritabanı hatası

```bash
# Veritabanını sıfırlayın (Dikkat: tüm veriler silinir!)
docker compose down -v   # -v Postgres volume'ünü de siler
docker compose up -d
```

## 📄 Lisans

Bu proje eğitim amaçlı oluşturulmuştur.

## 🙏 Teşekkürler

- RSS beslemeleri için DW Deutsche Welle
- GPT modelleri için OpenAI
- Agent framework için LangGraph Team

## 📞 Destek

Sorular veya sorunlar için GitHub'da bir Issue açın veya geliştirici ile iletişime geçin.

---

**Haber Özetleyicinizle başarılar!** 🎉
