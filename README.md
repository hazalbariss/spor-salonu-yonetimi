# Spor Salonu Yönetim Uygulaması

Bir spor salonu ve online koçluk hizmeti için geliştirdiğim, **Android ve iOS**'ta çalışan mobil uygulama. Koçlar, salon yöneticileri ve üyeler aynı uygulamayı kullanır. Her biri kendi rolüne göre farklı ekranlar görür.

> **Not:** Bu depo bir **vitrin** deposudur, kaynak kod içermez. Uygulama gerçek bir müşteri için geliştirildi. Bu yüzden kod gizli tutuluyor.
> **Kaynak koda erişim veya APK** için benimle [LinkedIn](https://www.linkedin.com/in/hazalbaris/) üzerinden iletişime geçebilirsiniz.

---

## Ekran görüntüleri

| Ana ekran | Antrenman programları | QR ile giriş | Gelişim takibi |
|---|---|---|---|
| <img src="ekran-goruntuleri/ana-ekran.png" width="200"> | <img src="ekran-goruntuleri/antrenman.png" width="200"> | <img src="ekran-goruntuleri/qr-giris.png" width="200"> | <img src="ekran-goruntuleri/gelisim.png" width="200"> |

## Ne işe yarıyor?

Salonun günlük işlerini kâğıt, defter ve WhatsApp grupları yerine tek bir uygulamada topluyor: üye kaydı, ders takvimi, antrenman programları, ödemeler ve koç–üye iletişimi.

## Özellikler

**Üye tarafı**
- Telefon (SMS kodu) veya e-posta ile kayıt ve giriş, "Beni hatırla" ile otomatik giriş
- İlk girişte adım adım tanışma akışı: hedef, deneyim, sakatlık geçmişi, profil fotoğrafı
- Vücut kitle indeksi ve ölçümlerle hesaplanan başlangıç kartı
- Haftalık antrenman programı, hareket detayları ve set/ağırlık kaydı
- Ölçüm ve ilerleme fotoğraflarıyla gelişim takibi
- Beslenme / öğün paylaşımı ve koçtan geri bildirim
- Ders talebi ve ders takvimi
- **QR kod ile salona giriş** (kısa süre geçerli, zaman pencereli kod)

**Koç ve yönetici tarafı**
- Birden fazla salonu tek hesaptan yönetme
- Üye ekleme, davet etme ve katılım isteklerini onaylama
- Üye 360° ekranı: program, ölçüm, ders geçmişi ve paket durumu tek yerde
- Antrenman programı hazırlama (hareket kütüphanesinden seçim)
- Ders takvimi, yaklaşan dersler, ders iptal ve değiştirme
- Paket ve ödeme takibi, bekleyen ödemeler
- Dönemlik kazanç raporu ve yönetici istatistikleri
- Dikkat listesi: paketi bitmek üzere olan veya uzun süredir gelmeyen üyeler

**Ortak**
- **Uçtan uca şifreli mesajlaşma** (koç ve üye arasında)
- Anlık bildirimler (push) ve cihaz içi hatırlatmalar: ders, öğün, paket bitişi
- Türkçe ve İngilizce dil desteği
- KVKK uyumlu gizlilik metni ve uygulama içinden hesap silme

## Kullandığım teknolojiler

| Alan | Teknoloji |
|---|---|
| Mobil uygulama | **Flutter** (Dart), Material Design |
| Sunucu ve veritabanı | **Supabase**: PostgreSQL, kimlik doğrulama, dosya depolama, Edge Functions (TypeScript) |
| Güvenlik | PostgreSQL Row Level Security (RLS) ile rol bazlı veri erişimi |
| Mesaj şifreleme | X25519 anahtar değişimi + HKDF + AES-256-GCM |
| Bildirimler | Firebase Cloud Messaging, yerel bildirimler |
| SMS doğrulama | Twilio |
| Durum yönetimi ve yönlendirme | Provider, go_router, deep link |
| Diğer | QR oluşturma ve tarama, çoklu dil (gen-l10n) |

## Nasıl geliştirdim?

- **Planlama:** Her büyük özelliği (giriş akışı, antrenman programı, kazanç ekranı, tema) kodlamadan önce yazılı bir tasarım ve uygulama planıyla tanımladım.
- **Müşteriyle birlikte:** Salon sahibinden gelen istekleri listeler hâlinde topladım, önceliklendirdim ve gerçek telefonlarda deneme listeleriyle test ettim.
- **Veritabanı:** Tabloları, yetkileri ve iş kurallarını (ders hakkı düşümü, paket tarihleri, ödeme durumu) Supabase üzerinde SQL migration dosyalarıyla adım adım kurdum.
- **Test:** İş mantığı için 45'ten fazla otomatik test dosyası yazdım (ders takvimi, kazanç raporu, paket tarihleri, şifreleme vb.). Veritabanı fonksiyonları için ayrıca SQL testleri var.
- **Sürüm kontrolü:** Git ile her özelliği ayrı dalda geliştirip birleştirdim (180'den fazla commit).

---

### English summary

A cross-platform (Android / iOS) gym and online coaching management app built with **Flutter** and **Supabase**. It has separate flows for members, coaches and gym managers: onboarding, workout programs, lesson scheduling, QR check-in, payments and earnings reports, **end-to-end encrypted messaging**, push notifications, and Turkish/English localization.

This is a **showcase repository without source code**, because the app was built for a client. For source code access or an APK, please contact me via [LinkedIn](https://www.linkedin.com/in/hazalbaris/).

---

© 2026 Hazal Barış. Tüm hakları saklıdır.
