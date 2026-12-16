# PROCALS Group Web Sitesi

PROCALS Group için hazırlanmış kurumsal tanıtım ve ürün sitesi. Site canlı olarak **[procalsgroup.com](https://procalsgroup.com)** adresinde yayındadır.

## Özellikler

- Çok sayfalı, mobil uyumlu kurumsal site
- Ürünlerin listelendiği ürünler sayfası
- Ziyaretçilerin sipariş ve keşif talebi bırakabildiği form
- İçeriğin (site metinleri, medya, ürünler) Firestore üzerinden yönetilebilmesi
- E-posta/şifre ile yönetici girişi
- Yönetici dışındaki kullanıcılara yazma izni vermeyen Firestore güvenlik kuralları
- Arama motorları için `sitemap.xml` ve `robots.txt`
- Özel 404 sayfası

## Sayfalar

| Sayfa | Dosya |
|---|---|
| Ana Sayfa | `public/index.html` |
| Hizmetler | `public/hizmetler.html` |
| Ürünler | `public/urunler.html` |
| Neden PROCALS | `public/neden-procals.html` |
| İletişim | `public/iletisim.html` |
| 404 | `public/404.html` |

## Kullanılan Teknolojiler

- **HTML ve JavaScript**: sayfa yapısı ve işlevler
- **Tailwind CSS (CDN)**: tasarım. Ayrı bir CSS dosyası yoktur, stiller doğrudan HTML içinde Tailwind sınıflarıyla yazılmıştır.
- **Font Awesome**: ikonlar
- **Google Fonts**: Inter ve Plus Jakarta Sans yazı tipleri
- **Firebase Hosting**: sitenin yayınlanması
- **Cloud Firestore**: ürün, içerik ve sipariş verilerinin saklanması
- **Firebase Authentication**: yönetici girişi

## Proje Yapısı

```
├── public/              # Yayınlanan site dosyaları
├── firebase.json        # Firebase Hosting ayarları (önbellek, başlıklar)
├── firestore.rules      # Firestore güvenlik kuralları
└── hostingbilgileri.txt # Firebase web yapılandırma bilgileri
```

## Güvenlik

Firestore kuralları şu şekilde çalışır:

- Site içeriği, medya ve ürünleri **herkes okuyabilir**, yalnızca **yönetici yazabilir**.
- Sipariş ve keşif talepleri: ziyaretçiler yalnızca **oluşturabilir** (alan ve uzunluk kontrolleriyle). Okuma, güncelleme ve silme yalnızca yöneticiye aittir.

Firebase web yapılandırması (`apiKey` vb.) istemci tarafında herkese açıktır. Veri güvenliği bu anahtarla değil, yukarıdaki Firestore kurallarıyla sağlanır.

## Yayınlama

Site Firebase Hosting ile yayınlanır:

```bash
npm install -g firebase-tools
firebase login
firebase deploy
```

Alan adı (`procalsgroup.com`) Natro üzerinden satın alınmış ve Firebase Hosting'e bağlanmıştır.

## Geliştirme Süreci

Site Firebase altyapısı kullanılarak geliştirilmiştir. Kodlama sürecinde yapay zeka araçlarından **Claude** ve **Antigravity** yardımcı olarak kullanılmıştır.

## Developer

**Ahmet Tahsin Şen** ([@taso-unit](https://github.com/taso-unit))
