<div align="center">

# 1743 v16.0 🎶

![GitHub Stars](https://img.shields.io/github/stars/umutxyp/musicbot?style=social)
![GitHub Forks](https://img.shields.io/github/forks/umutxyp/musicbot?style=social)
![GitHub License](https://img.shields.io/github/license/umutxyp/musicbot)

1743, **discord.js v14** ile geliştirilmiş, yüksek ses kalitesine ve gelişmiş özelliklere sahip bir Discord müzik botudur. Bu rehber, hiçbir teknik bilgisi olmayan birinin bile botu kolayca kurabilmesi için en ince ayrıntısına kadar hazırlanmıştır.

</div>

---

## ✨ Neden 1743?

- **Gelişmiş Ses Kalitesi** – Şarkıları önceden indirip yerel önbellekten (cache) çalarak donma ve takılmaları engeller.
- **Kullanıcı Dostu Panel** – Şık embed mesajları ve interaktif butonlar ile kolay kontrol sağlar.
- **Geniş Platform Desteği** – YouTube, Spotify, SoundCloud ve direkt link desteği sunar.
- **Otomatik Oynatma (Autoplay)** – Kuyruk bittiğinde seçtiğiniz türe göre müzik çalmaya devam eder.
- **Tamamen Türkçe ve 20+ Dil Desteği** – Sunucunuzun diline göre otomatik uyum sağlar.
- **Vercel Desteği** – Botun tanıtım sayfasını kolayca Vercel üzerinde barındırabilirsiniz.

---

## 🚀 Adım Adım Kurulum Rehberi (Yeni Başlayanlar İçin)

### 1. Adım: Gerekli Programları Kurun
Botun çalışması için bilgisayarınızda (veya sunucunuzda) şunların kurulu olması gerekir:

1.  **Node.js (Sürüm 24 veya üzeri):** [Node.js resmi web sitesinden](https://nodejs.org/) "LTS" sürümünü indirip kurun. Kurulum sırasında tüm "İleri" (Next) butonlarına basın.
2.  **Git:** [Git web sitesinden](https://git-scm.com/) indirip kurun (Opsiyoneldir, dosyaları ZIP olarak da indirebilirsiniz).

### 2. Adım: Discord Botu Oluşturun
1.  [Discord Developer Portal](https://discord.com/developers/applications) adresine gidin.
2.  **"New Application"** butonuna basın ve botunuza bir isim verin (Örn: 1743).
3.  Sol menüden **"Bot"** sekmesine gidin.
4.  **"Reset Token"** butonuna basın ve size verilen uzun kodu (Token) bir yere not edin. **Bu kod botun şifresidir, kimseyle paylaşmayın!**
5.  Aynı sayfada biraz aşağı inip **"Privileged Gateway Intents"** kısmındaki tüm seçenekleri (Presence, Server Members, Message Content) **AÇIK** hale getirin.
6.  Botu sunucunuza davet etmek için: **OAuth2 -> URL Generator** kısmına gidin. `bot` ve `applications.commands` seçeneklerini işaretleyin. Aşağıdan `Administrator` (Yönetici) yetkisini seçip oluşan linki tarayıcınızda açın.

### 3. Adım: Bot Dosyalarını Hazırlayın
1.  Dosyaları indirin ve bir klasöre çıkartın.
2.  Klasörün içindeki `.env` dosyasını bir metin düzenleyici (Not defteri, VS Code vb.) ile açın.

### 4. Adım: Ayarları Yapılandırın (.env Dosyası)
`.env` dosyasındaki ilgili yerleri şöyle doldurun:

- `DISCORD_TOKEN`: 2. adımda aldığınız Bot Token'ı buraya yapıştırın.
- `CLIENT_ID`: Discord Developer Portal'da botunuzun "General Information" sekmesindeki "Application ID"yi buraya yapıştırın.
- `SPOTIFY_CLIENT_ID` ve `SPOTIFY_CLIENT_SECRET`: Spotify şarkılarını oynatabilmek için [Spotify Developer](https://developer.spotify.com/dashboard/) üzerinden uygulama oluşturup bu kodları almalısınız. (Zorunlu değildir ama önerilir).
- `EMBED_COLOR`: Botun mesaj renklerini belirler. Varsayılan olarak kırmızı (`#FF0000`) ayarlanmıştır.

### 5. Adım: Tanıtım Sayfasını Vercel'e Yükleme (Opsiyonel)
Botun web sitesini ücretsiz olarak Vercel'e yüklemek için:
1.  Bir [Vercel](https://vercel.com/) hesabı oluşturun.
2.  GitHub üzerinden bu repoyu içe aktarın (Import).
3.  Vercel, `vercel.json` dosyasını otomatik tanıyacak ve web sitenizi (`public/index.html`) yayına alacaktır.

### 6. Adım: Botu Çalıştırın
Her şey hazır! Şimdi botu başlatma zamanı:

1.  **Windows Kullanıyorsanız:** Klasördeki `setup.bat` dosyasına çift tıklayın. Bu, gerekli kütüphaneleri yükleyecektir. İşlem bitince `start.bat` dosyasına tıklayarak botu açın.
2.  **Manuel Kurulum (Konsol üzerinden):**
    ```bash
    npm install
    npm start
    ```

---

## 🎵 Komutlar ve Kullanım

Bot tamamen Slash (`/`) komutları ile çalışır. Discord mesaj kutusuna `/` yazdığınızda komut listesi görünecektir:

-   `/play <şarkı adı veya link>`: Şarkı çalar.
-   `/search <kelime>`: YouTube üzerinden arama yapar ve seçenekler sunar.
-   `/nowplaying`: O an çalan şarkı hakkında detaylı bilgi verir.
-   `/queue`: Kuyruktaki şarkıları listeler.
-   `/skip`: Çalan şarkıyı atlar.
-   `/stop`: Müziği tamamen durdurur ve bot kanaldan çıkar.
-   `/language`: Botun dilini değiştirir.
-   `/help`: Tüm komutlar hakkında bilgi verir.

---

## 🛠️ Sıkça Karşılaşılan Sorunlar ve Çözümleri

**1. Komutlar gözükmüyor:**
Botu sunucuya davet ederken `applications.commands` yetkisini verdiğinizden emin olun. Botu çıkarıp tekrar davet etmeyi deneyin.

**2. YouTube "Sign in to confirm you're not a bot" hatası:**
YouTube bazen botları engeller. Çözüm için `.env` dosyasındaki `COOKIES_FROM_BROWSER=chrome` ayarını yapın ve bilgisayarınızda Chrome üzerinde YouTube oturumunuzun açık olduğundan emin olun.

**3. Ses gelmiyor veya bot kanala girmiyor:**
Botun bulunduğu kanalda "Bağlan" ve "Konuş" yetkilerine sahip olduğunu kontrol edin.

---

## 📂 Klasör Yapısı
- `commands/`: Botun komut dosyaları.
- `events/`: Buton tıklamaları ve diğer etkileşimler.
- `src/`: Botun ana beyin takımı (Müzik motoru).
- `languages/`: Dil dosyaları.
- `public/`: Vercel için web sitesi dosyaları.
- `config.js`: Genel ayarlar.

---

## ⚖️ Lisans ve Gizlilik
Bu proje **MIT Lisansı** ile korunmaktadır. Bot hiçbir şekilde sesinizi kaydetmez veya kişisel verilerinizi saklamaz. Sadece sunucu dil tercihinizi kaydeder.

---

**1743** ile müzik dolu dakikalar dileriz! 🎧
