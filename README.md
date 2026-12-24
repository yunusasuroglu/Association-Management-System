# Dernek Yönetim ve Üye Platformu

> Bir derneğin dijital görünürlüğünü, üye işlemlerini ve günlük operasyonlarını tek platformda bir araya getiren web uygulaması.

<p align="center">
  <img src="readme-image/web-homepage.png" alt="Dernek web sitesi ana sayfası" width="100%">
</p>

## Proje hakkında

Bu proje; ziyaretçilere yönelik kurumsal web sitesi, üyelerin kendi işlemlerini takip edebildiği kullanıcı paneli ve dernek ekibinin operasyonları yönettiği yönetim panelinden oluşur. İçerik yönetiminden aidat ve bağış tahsilatına, muhasebe kayıtlarından toplu iletişime kadar farklı süreçleri aynı uygulamada buluşturur.

## Öne çıkan modüller

| Alan | Kapsam |
| --- | --- |
| **Üye yönetimi** | Üye kayıtları ve profilleri, durum takibi, onay süreçleri, üye paneli ve işlem geçmişi |
| **Aidat ve bağış** | Aidat takibi, çevrimiçi tahsilat, bağış işlemleri ve üyeye ait ödeme geçmişi |
| **Ödeme entegrasyonu** | iyzico ödeme servisinin PHP SDK’sı ile kartlı ödeme akışı; başarılı tahsilatların ilgili işlem ve muhasebe kayıtlarına aktarılması |
| **Muhasebe** | Gelir ve gider kayıtları, işlem açıklamaları ve panelde grafiklerle finansal görünüm |
| **Toplu iletişim** | Üye listelerine e-posta ve SMS gönderimi, ayrı mesaj içerikleriyle SMS işlemleri ve iletişim listelerinin yönetimi |
| **Rol ve yetki yönetimi** | Yönetici hesapları, roller ve modül bazında izinler; yönetim rotalarında yetki kontrolü |
| **Envanter** | Dernek envanter kayıtlarının oluşturulması ve yönetilmesi |
| **İçerik yönetimi** | Haberler, kategoriler, kurumsal sayfalar, fotoğraf/video galerileri, medya içerikleri ve yönetim ayarları |
| **Operasyon kayıtları** | Üye ve yönetim panellerinde aidat, bağış ve diğer işlemlerin izlenmesi |

## Ekran görüntüleri

### Yönetim paneli

<p align="center">
  <img src="readme-image/admin-dashboard.png" alt="Yönetici paneli ve genel bakış" width="100%">
</p>

### Üye paneli

<p align="center">
  <img src="readme-image/user-dashboard.png" alt="Üye paneli" width="100%">
</p>

### Aidat ve bağış ödeme deneyimi

<p align="center">
  <img src="readme-image/user-donation-and-dues-checkout.png" alt="Üye tarafında aidat ve bağış işlemleri" width="100%">
</p>

### Toplu SMS yönetimi

<p align="center">
  <img src="readme-image/bulk-sms-send-page-admin.png" alt="Yönetim panelinde toplu SMS gönderimi" width="100%">
</p>

## Teknik yapı

- **Sunucu tarafı:** PHP 8.1+, Laravel 10
- **Arayüz:** Blade, Bootstrap 5, Sass, JavaScript, Vite
- **Veri erişimi:** Laravel Eloquent ve veritabanı migration’ları
- **Kimlik doğrulama ve yetkilendirme:** Laravel Auth, Sanctum ve Spatie Laravel Permission
- **Ödeme:** iyzico PHP SDK
- **Diğer entegrasyonlar:** E-posta gönderimi ve yapılandırılabilir SMS servis API’si
- **Ek araçlar:** Laravel Queue altyapısı, DomPDF ve sitemap üretimi

Uygulama içi iş akışları Laravel web rotaları ve JSON yanıtlarıyla yürütülür. `routes/api.php` dosyasında Sanctum ile korunan kullanıcı uç noktası bulunur; ödeme, üye ve yönetim işlemlerinin ana akışları web rotaları üzerinden sunulur.

## Projede ele aldığım konular

- Farklı kullanıcı tipleri için üye ve yönetici deneyimlerinin ayrıştırılması
- Rol ve izinlerin uygulama modüllerine göre yapılandırılması
- Ödeme sonucunun aidat/bağış, işlem geçmişi ve muhasebe kayıtlarıyla ilişkilendirilmesi
- Üye iletişimi için e-posta ve SMS süreçlerinin yönetim paneline taşınması
- İçerik, finans ve operasyon ekranlarının tek yönetim arayüzünde birleştirilmesi

## Yerel kurulum

```bash
composer install
npm install
copy .env.example .env
php artisan key:generate
php artisan migrate --seed
npm run build
php artisan serve
```

Veritabanı, e-posta, iyzico ve SMS servis ayarları `.env` üzerinden yapılır. Gerçek ödeme veya mesaj gönderimi için ilgili sağlayıcı hesabı ve geçerli servis bilgileri gerekir.

## Güvenlik notu

Bu depo sunum amaçlıdır. `.env`, gerçek API anahtarları, veritabanı dökümleri ve kişisel veriler paylaşılmamalıdır. Ekran görüntülerini herkese açık olarak paylaşmadan önce kişisel veya kuruma özel bilgileri kontrol edin.

---

**Portföy projesi** · Laravel tabanlı dernek yönetimi, üye deneyimi ve dijital operasyon platformu
