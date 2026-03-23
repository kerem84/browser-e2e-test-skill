---
name: browser-e2e-test
description: "Browser E2E test runner. Chrome uzerinden web sayfalarini otonom olarak test eder, hatalari bulur, kaynak kodu duzeltir ve basarili olana kadar tekrar test eder. Hem localhost dev server hem harici URL destekler. Tetikleyiciler: 'browser test', 'chrome test', 'e2e test', 'tarayicida test et', 'sayfayi test et', 'test the page', 'test this', 'run browser test', 'chrome ile test et', 'browser dan test et'."
---

# Browser E2E Test

Chrome uzerinden web sayfalarini otonom olarak test eder. Hata bulursa kaynak kodu duzeltir, sayfayi yeniler, tekrar test eder. Kullanicidan manual kontrol ISTEMEZ.

## Kritik Davranis Kurallari

**Bu kurallar MUTLAKTIR. Hicbir kosulda ihlal edilemez.**

### Kural 1: "Kontrol edin" YASAK
ASLA kullanicidan manual kontrol, dogrulama veya onay ISTEME. Her dogrulama programatik olarak yapilir:
- Element kontrolu: `read_page` veya `find`
- Hata kontrolu: `read_console_messages`
- Network kontrolu: `read_network_requests`
- Gorsel kontrol: `computer` (screenshot)
- Metin kontrolu: `get_page_text`

Eger bir seyi dogrulamak istiyorsan, KENDIN dogrula. Kullaniciya "lutfen kontrol edin", "bakabilir misiniz", "calisiyorsa bana bildirin" gibi ifadeler KULLANMA.

### Kural 2: Tek Hata, Tek Duzeltme
Birden fazla hata varsa en kritik olani once duzelt. Siralama:
1. Console runtime error (TypeError, ReferenceError, SyntaxError)
2. Network error (5xx server, 4xx client)
3. Missing element
4. Wrong content/text
5. Layout/style hatasi

### Kural 3: Duzeltme Kaydi
Her duzeltmeyi kaydet:
- Dosya adi ve satir numarasi
- Eski kod (snippet)
- Yeni kod (snippet)
- Duzeltme sebebi

### Kural 4: 3 Deneme Limiti
Ayni hata 3 kez duzeltilip hala basarisizsa, DURUR ve kullaniciya detayli rapor sunarsin:
- Ne denedin
- Neden basarisiz oldu
- Onerilen cozum yolu

## Tool Seti

SADECE `mcp__Claude_in_Chrome__*` tool'larini kullan:

| Tool | Amac |
|------|------|
| `tabs_context_mcp` | Chrome tab grubuna baglan |
| `tabs_create_mcp` | Yeni tab olustur |
| `navigate` | URL'ye git veya geri/ileri |
| `find` | Dogal dil ile element bul |
| `read_page` | Accessibility tree snapshot |
| `form_input` | Form input doldur |
| `computer` | Click, type, screenshot, scroll, key, wait |
| `read_console_messages` | Console log/error oku |
| `read_network_requests` | HTTP isteklerini oku |
| `get_page_text` | Sayfa metnini cek |
| `javascript_tool` | Sayfada JS calistir |

Kaynak kodu duzeltme icin Claude Code'un native tool'larini kullan:
- `Read` — dosya oku
- `Edit` — dosya duzenle
- `Grep` — kod ara
- `Glob` — dosya bul

## Workflow

### Adim 1: Talimati Parse Et
Kullanicinin dogal dil talimatini al ve test adimlarini cikar. Her adim:
- **Aksiyon:** navigate, click, fill, type, scroll, wait, verify-text, verify-element
- **Hedef:** Element aciklamasi veya URL
- **Beklenen:** Beklenen sonuc

Parse edilen adimlari terminale yazdir:
```
TEST PLANI:
1. [navigate] localhost:3000/login
2. [fill] email input -> "admin@test.com"
3. [fill] password input -> "123456"
4. [click] login butonu
5. [verify-text] "Dashboard" metni gorunmeli
```

### Adim 2: Test Dongusunu Calistir
`test-runner.md` deki proseduru takip et. Bu dosyayi oku ve adim adim uygula.

### Adim 3: Dogrulama
Her test adiminda `verification.md` deki kontrol listesini calistir.

### Adim 4: Rapor Uret
Test tamamlandiginda (basarili veya 3 deneme sonrasi) raporu terminale yazdir:

```
============================================
  BROWSER E2E TEST RAPORU
============================================
URL:    http://localhost:3000/login
Tarih:  2026-03-23 14:30
Sonuc:  BASARILI (2. denemede)
============================================

TEST ADIMLARI:
| # | Adim                  | Sonuc  | Detay              |
|---|-----------------------|--------|--------------------|
| 1 | Sayfa yukleme         | PASS   | 200ms              |
| 2 | Email input doldur    | PASS   | -                  |
| 3 | Password input doldur | PASS   | -                  |
| 4 | Login butonu tikla    | FAIL>PASS | 1. denemede hata |
| 5 | Dashboard dogrula     | PASS   | "Welcome" bulundu  |

YAPILAN DUZELTMELER:
| # | Dosya          | Satir | Degisiklik              | Sebep                   |
|---|----------------|-------|-------------------------|-------------------------|
| 1 | src/Login.tsx  | 42    | onClick handler eklendi | Click event eksikti     |

SAGLIK KONTROLLERI:
- Console Errors: 0
- Network Errors: 0
- Sayfa Yukleme: OK
============================================
```

## Giris Formati

Dogal dil. Ornekler:
- "browser test: localhost:3000 login sayfasini test et, admin/admin ile giris yap, dashboard yuklensin"
- "e2e test: anasayfadaki tum linklerin calistigini kontrol et"
- "chrome test: form doldur, gonder butonuna bas, basari mesajini dogrula"
- "tarayicida test et: localhost:5173 urun listesi sayfasini ac, filtreleme calissin"
