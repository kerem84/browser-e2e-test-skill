# Ornek Test Senaryolari

## Ornek 1: Login Akisi Testi

**Kullanici girisi:**
"browser test: localhost:3000/login sayfasina git, email olarak admin@test.com ve sifre olarak 123456 gir, login butonuna bas, dashboard sayfasinin yuklendigini dogrula"

**Parse edilen adimlar:**
```
TEST PLANI:
1. [navigate] http://localhost:3000/login
2. [fill] email input -> "admin@test.com"
3. [fill] password input -> "123456"
4. [click] login butonu
5. [verify-url] /dashboard icermeli
6. [verify-text] "Welcome" veya "Dashboard" metni gorunmeli
```

**Basarili rapor:**
```
============================================
  BROWSER E2E TEST RAPORU
============================================
URL:    http://localhost:3000/login
Tarih:  2026-03-23 14:30
Sonuc:  BASARILI (1. denemede)
============================================

TEST ADIMLARI:
| # | Adim                  | Sonuc | Detay                |
|---|-----------------------|-------|----------------------|
| 1 | Navigate /login       | PASS  | Sayfa yuklendi       |
| 2 | Fill email            | PASS  | Input bulundu        |
| 3 | Fill password         | PASS  | Input bulundu        |
| 4 | Click login           | PASS  | Buton tiklandi       |
| 5 | Verify URL            | PASS  | /dashboard           |
| 6 | Verify text           | PASS  | "Welcome" bulundu    |

YAPILAN DUZELTMELER:
(yok)

SAGLIK KONTROLLERI:
- Console Errors: 0
- Network Errors: 0
- Sayfa Yukleme: OK
============================================
```

---

## Ornek 2: Fix Loop Calisan Senaryo

**Kullanici girisi:**
"sayfayi test et: localhost:5173 ana sayfada Urunler linkine tikla, urun listesinin yuklenmesini dogrula"

**Parse edilen adimlar:**
```
TEST PLANI:
1. [navigate] http://localhost:5173
2. [click] "Urunler" linki
3. [verify-element] urun listesi gorunmeli
```

**Senaryo:** Adim 3 basarisiz — console'da "TypeError: products.map is not a function"

**Fix loop iterasyon 1:**
- Hata sinifi: console_error
- Stack trace: `src/components/ProductList.tsx:24:12`
- Dosya okundu, satir 24: `products.map(p => <ProductCard key={p.id} product={p} />)`
- Sorun: `products` null olabilir, API henuz donmeden render ediliyor
- Duzeltme: `(products ?? []).map(p => <ProductCard key={p.id} product={p} />)`
- Sayfa yenilendi, adim 3 tekrar calistirildi
- Sonuc: PASS

**Rapor:**
```
============================================
  BROWSER E2E TEST RAPORU
============================================
URL:    http://localhost:5173
Tarih:  2026-03-23 15:00
Sonuc:  BASARILI (2. denemede)
============================================

TEST ADIMLARI:
| # | Adim                  | Sonuc     | Detay                |
|---|-----------------------|-----------|----------------------|
| 1 | Navigate /            | PASS      | Sayfa yuklendi       |
| 2 | Click "Urunler"       | PASS      | Link tiklandi        |
| 3 | Verify urun listesi   | FAIL>PASS | 1. denemede hata     |

YAPILAN DUZELTMELER:
| # | Dosya                           | Satir | Degisiklik                              | Sebep                    |
|---|---------------------------------|-------|-----------------------------------------|--------------------------|
| 1 | src/components/ProductList.tsx   | 24    | products.map -> (products ?? []).map    | Null guard eklendi       |

SAGLIK KONTROLLERI:
- Console Errors: 0
- Network Errors: 0
- Sayfa Yukleme: OK
============================================
```

---

## Ornek 3: 3 Deneme Sonrasi Eskalasyon

**Kullanici girisi:**
"chrome test: localhost:3000/api-test sayfasini ac, 'Veri Yukle' butonuna bas, tabloda en az 5 satir gorunsun"

**Senaryo:** API endpoint backend'de calismiyor (500 Internal Server Error). Bu frontend'den duzeltilemez.

**Iterasyon 1:** Network error tespit → API route handler'a bak → dosya bulunamadi (backend ayri repo'da)
**Iterasyon 2:** Frontend'e error handling ekle → hata mesaji goruntulenir ama tablo hala bos
**Iterasyon 3:** Mock data ile fallback dene → ama kullanici gercek veri istedi

**Rapor:**
```
============================================
  BROWSER E2E TEST RAPORU
============================================
URL:    http://localhost:3000/api-test
Tarih:  2026-03-23 16:00
Sonuc:  BASARISIZ (3 deneme tukendi)
============================================

TEST ADIMLARI:
| # | Adim                  | Sonuc | Detay                          |
|---|-----------------------|-------|--------------------------------|
| 1 | Navigate /api-test    | PASS  | Sayfa yuklendi                 |
| 2 | Click "Veri Yukle"    | PASS  | Buton tiklandi                 |
| 3 | Verify 5+ tablo satir | FAIL  | API 500 hatasi, backend sorunu |

YAPILAN DUZELTMELER:
| # | Dosya                | Satir | Degisiklik               | Sebep                    |
|---|----------------------|-------|--------------------------|--------------------------|
| 1 | src/pages/ApiTest.tsx| 38    | Error boundary eklendi   | Kullaniciya hata gosterme|
| 2 | src/pages/ApiTest.tsx| 45    | Loading state eklendi    | UX iyilestirme           |

KALICI SORUN:
- API endpoint GET /api/data 500 Internal Server Error donuyor
- Bu bir BACKEND sorunudur, frontend'den duzeltilemez
- Oneri: Backend loglarini kontrol edin veya API endpoint'ini ayri olarak test edin

SAGLIK KONTROLLERI:
- Console Errors: 1 (fetch failed)
- Network Errors: 1 (GET /api/data 500)
- Sayfa Yukleme: OK
============================================
```
