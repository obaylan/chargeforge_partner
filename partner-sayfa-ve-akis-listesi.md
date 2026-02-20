# Chargify Partner Dashboard — Sayfa ve Akış Listesi

> Proje: Ayrı subdomain (ör. partners.chargify.com)
> Teknoloji: React 18 + TypeScript + MUI + Apollo Client
> Kapsam: Partner kullanıcılarının yönetim paneli
> Kullanıcılar: Partner kullanıcıları (OWNER, DEVELOPER, OPERATOR, VIEWER)
> Partner Tipleri: APP_DEVELOPER (uygulama geliştirici), ROAMING (OCPI roaming ortağı) — veya her ikisi
> İlişki: Admin Cognito havuzunda "partner" bağlamıyla giriş yapar

---

## Kimlik Doğrulama

Partner kullanıcıları Admin Cognito havuzundadır. Giriş sonrası "partner" bağlamı seçilir. Bir kullanıcı hem tenant hem partner üyesi olabilir — bağlam değiştirme ile geçiş yapar.

| Sayfa           | Route            | Açıklama                                                                      |
| --------------- | ---------------- | ----------------------------------------------------------------------------- |
| Giriş           | `/login`         | E-posta + şifre (Admin Cognito havuzu)                                        |
| Partner Başvuru | `/apply`         | Partner programına başvuru — tip seçimi (App Developer / Roaming / her ikisi) |
| MFA Doğrulama   | `/mfa`           | TOTP veya SMS                                                                 |
| Davet Kabul     | `/invite/:token` | Partner'a davet kabul                                                         |

**Partner Katılım Akışı:**

```
Chargify hesabı oluştur (veya mevcut hesap)
  → Partner programına başvur (tip seçimi)
  → Tip bazlı aktivasyon:
    ├─ APP_DEVELOPER: Anında aktif (onay gerektirmez)
    └─ ROAMING: Chargify ekibi inceleme → onay (PENDING → ACTIVE)
  → Partner bağlamı eklenir
  → Partner Dashboard erişimi açılır
```

---

## 1. Ortak Bölümler (Tüm Partner Tipleri)

| Sayfa                 | Route                     | Açıklama                                                                             |
| --------------------- | ------------------------- | ------------------------------------------------------------------------------------ |
| Genel Bakış           | `/dashboard`              | Partner profili, aktif tipler, toplam gelir özeti, son olaylar                       |
| Gelir Raporu          | `/revenue`                | Birleşik gelir: uygulama geliri + referral komisyon + roaming geliri (ayrı kalemler) |
| Payout Geçmişi        | `/payouts`                | Ödeme geçmişi, payout durumu, minimum eşik (50 EUR) bilgisi                          |
| Takım                 | `/team`                   | Partner kullanıcıları listesi, rol atamaları                                         |
| Kullanıcı Davet       | `/team/invite`            | E-posta + rol seçimi (DEVELOPER/OPERATOR/VIEWER)                                     |
| Kullanıcı Detay       | `/team/:id`               | Profil, rol değiştirme, silme                                                        |
| Profil Ayarları       | `/settings/profile`       | Partner adı, logo, iletişim bilgileri, banka hesabı (SEPA)                           |
| API Anahtarları       | `/settings/api-keys`      | Partner API anahtarları (tenant API'sinden bağımsız)                                 |
| Anahtar Oluştur       | `/settings/api-keys/new`  | İsim, scope seçimi (PartnerApiScope), son kullanma tarihi                            |
| Webhook Endpoint'leri | `/settings/webhooks`      | Partner webhook endpoint yönetimi                                                    |
| Endpoint Oluştur      | `/settings/webhooks/new`  | URL, partner olay tipleri seçimi, secret üretimi                                     |
| Webhook Logları       | `/settings/webhooks/logs` | Teslim logları, DLQ, yeniden deneme                                                  |

---

## 2. Uygulama Partner'ı Bölümleri (APP_DEVELOPER tipi aktifse)

> Bu bölümler sadece APP_DEVELOPER tipi aktif olan partner'lara gösterilir.

| Sayfa                   | Route                       | Açıklama                                                                                |
| ----------------------- | --------------------------- | --------------------------------------------------------------------------------------- |
| Uygulamalarım           | `/apps`                     | Oluşturulan uygulamalar listesi — durum (DRAFT/IN_REVIEW/PUBLISHED/SUSPENDED), versiyon |
| Uygulama Oluştur        | `/apps/new`                 | Uygulama adı, açıklama, kategori, OAuth client ID/secret üretimi, kapsam seçimi         |
| Uygulama Detay          | `/apps/:id`                 | Düzenleme, OAuth client yönetimi, versiyonlar, yükleme istatistikleri                   |
| Uygulama Versiyonları   | `/apps/:id/versions`        | Versiyon geçmişi, yeni versiyon yayınlama                                               |
| Mağaza Yayın Başvurusu  | `/apps/:id/publish`         | Mağazaya gönderim formu                                                                 |
| Uygulama İstatistikleri | `/apps/:id/stats`           | Yükleme sayısı, aktif kullanıcı, API çağrı metrikleri, gelir                            |
| Geliştirme Mağazaları   | `/dev-tenants`              | Development tenant listesi, konnektör kullanımı, zaman aşımı durumu                     |
| Dev Tenant Oluştur      | `/dev-tenants/new`          | Yeni development tenant oluşturma                                                       |
| Dev Tenant Detay        | `/dev-tenants/:id`          | Tenant yönetimi (partner OWNER olarak), konnektör sayısı, oluşturma tarihi              |
| Dev Tenant Devir        | `/dev-tenants/:id/transfer` | Müşteriye devir başlatma                                                                |
| Referral Gelir          | `/referrals`                | Devredilen tenant'lardan komisyon raporu — aktif/sona ermiş komisyonlar (24 ay)         |

**Uygulama Geliştirme Akışı:**

```
"Yeni Uygulama" → Bilgileri doldur
  → OAuth client ID/secret otomatik üretilir
  → Uygulama durumu: DRAFT
  → Development tenant'ta test et (Development Install)
  → Mağaza yayın başvurusu:
    ├─ Ekran görüntüleri (min 3)
    ├─ Fiyatlandırma modeli (ücretsiz / aylık / kullanım bazlı / freemium)
    ├─ Gizlilik politikası URL
    └─ Destek URL / e-posta
  → Durum: IN_REVIEW
  → Chargify inceleme (5 iş günü SLA):
    ├─ Güvenlik taraması (otomatik)
    ├─ Performans testi (otomatik)
    ├─ Fonksiyonel test (manuel)
    ├─ Kapsam gerekçesi kontrolü (manuel)
    └─ UI/UX kalite kontrolü (manuel)
  → Onay → PUBLISHED (mağazada görünür)
  → Red → Geri bildirim ile DRAFT'a döner
```

**Dev Tenant Devir Akışı:**

```
Dev tenant detay → "Mağazayı Devret"
  → Checklist kontrolü:
    ├─ ✅ Tenant durumu ACTIVE veya TEST
    ├─ ✅ En az bir CPO tanımlı
    ├─ ✅ En az bir istasyon kayıtlı
    ├─ ❌ Development install uygulamalar kaldırılmalı
    ├─ ❌ Test PSP bilgileri temizlenmeli
    └─ ❌ Aktif test oturumları olmamalı
  → Müşteri e-posta adresi gir
  → Davet gönder (7 gün geçerli)
  → Müşteri kabul → Hesap oluştur/mevcut hesap
  → Veri temizliği (test oturumları, test ödeme, test ExternalUser silinir)
  → Müşteri OWNER olarak eklenir, partner tenant'tan çıkar
  → Müşteri plan seçer + production PSP yapılandırır
  → Partner referral komisyon kaydı oluşturulur (%10, 24 ay)
  → tenant.transferred olayı yayınlanır
```

**Dev Tenant Oluşturma:**

```
"Yeni Geliştirme Mağazası"
  → Tenant adı gir
  → Otomatik oluşturulur:
    ├─ Tüm plan özellikleri açık (abonelik ücreti yok)
    ├─ PSP test modunda
    ├─ OCPI roaming kapalı
    ├─ 10 konnektör limiti (artırma için destek bileti)
    ├─ 18 ay zaman aşımı
    └─ Partner OWNER rolüyle eklenir
  → Partner admin panele (chargeforge_admin) yönlendirilir (tenant bağlamında)
```

---

## 3. Roaming Partner'ı Bölümleri (ROAMING tipi aktifse)

> Bu bölümler sadece ROAMING tipi aktif olan partner'lara gösterilir.

| Sayfa             | Route                      | Açıklama                                                        |
| ----------------- | -------------------------- | --------------------------------------------------------------- |
| OCPI Bağlantıları | `/roaming/connections`     | Aktif bağlantılar, credential durumu, son senkronizasyon zamanı |
| Bağlantı Detay    | `/roaming/connections/:id` | Credential yönetimi (Token A/B/C), durum, hata logları          |
| Lokasyonlar       | `/roaming/locations`       | Senkronize edilen lokasyonlar (gelen/giden), durum              |
| Tarifeler         | `/roaming/tariffs`         | Roaming tarifeleri, OCPI Tariff formatında görüntüleme          |
| CDR Yönetimi      | `/roaming/cdrs`            | Gönderilen/alınan CDR'lar, uzlaştırma durumu, uyuşmazlıklar     |
| Oturumlar         | `/roaming/sessions`        | Roaming oturumları, gerçek zamanlı durum                        |
| Token Yönetimi    | `/roaming/tokens`          | OCPI token'ları (eMSP rolünde), yetkilendirme durumu            |

**Roaming Katılım Akışı:**

```
Partner başvurusu onaylanır (ROAMING tipi)
  → Chargify OCPI Token A üretir
  → Partner Token A ile registration endpoint'ine bağlanır
  → Credentials handshake (Token B/C değişimi)
  → Partner rolü: eMSP / CPO / her ikisi
  → İlk veri senkronizasyonu:
    ├─ CPO rolü: Partner lokasyonlarını çeker
    └─ eMSP rolü: Chargify tenant lokasyonlarını gönderir
  → Bağlantı durumu: ACTIVE
```

---

## 4. Ortak Bileşenler

| Bileşen        | Açıklama                                                                        |
| -------------- | ------------------------------------------------------------------------------- |
| Üst Navigasyon | Partner adı, aktif tipler badge'leri, bildirim ikonu, profil menüsü             |
| Yan Menü       | Tip bazlı dinamik: ortak bölümler + APP_DEVELOPER bölümleri + ROAMING bölümleri |
| Profil         | `/profile` — Kişisel bilgiler, şifre, MFA                                       |
| Dil Seçimi     | TR / EN                                                                         |

---

## 5. Yetki Bazlı Erişim Matrisi

| Sayfa Grubu                | OWNER | DEVELOPER | OPERATOR | VIEWER |
| -------------------------- | ----- | --------- | -------- | ------ |
| Dashboard / Genel Bakış    | ✅    | ✅        | ✅       | ✅     |
| Profil Ayarları            | ✅    | ❌        | ❌       | ❌     |
| Takım Yönetimi (davet/rol) | ✅    | ❌        | ❌       | ❌     |
| Uygulama Oluştur/Düzenle   | ✅    | ✅        | ❌       | ❌     |
| OAuth Client Yönetimi      | ✅    | ✅        | ❌       | ❌     |
| Mağaza Yayın Başvurusu     | ✅    | ✅        | ❌       | ❌     |
| Dev Tenant Oluştur         | ✅    | ✅        | ✅       | ❌     |
| Dev Tenant Devir           | ✅    | ❌        | ❌       | ❌     |
| Uygulama İstatistikleri    | ✅    | ✅        | ✅       | ✅     |
| Gelir Raporu               | ✅    | ❌        | ✅       | ✅     |
| OCPI Bağlantı Yönetimi     | ✅    | ❌        | ✅       | ❌     |
| OCPI Credential Yönetimi   | ✅    | ❌        | ❌       | ❌     |
| OCPI Veri Görüntüleme      | ✅    | ❌        | ✅       | ✅     |
| Webhook Logları            | ✅    | ✅        | ✅       | ✅     |
| API Anahtarı Yönetimi      | ✅    | ❌        | ❌       | ❌     |

---

## 6. Sayfa Sayısı Özeti

| Grup                      | Sayfa Sayısı |
| ------------------------- | ------------ |
| Kimlik Doğrulama          | 4            |
| Ortak Bölümler            | 12           |
| APP_DEVELOPER Bölümleri   | 11           |
| ROAMING Bölümleri         | 7            |
| Ortak Bileşenler (profil) | 1            |
| **Toplam**                | **~35**      |
