# Test Runner Proseduru

Bu dokuman, browser-e2e-test skill'inin cekirdek test dongusunu tanimlar.
SKILL.md tarafindan referans edilir. Adim adim takip et.

## Faz 0: Test Talimatini Parse Et

1. Kullanicinin dogal dil talimatini al.
2. Test adimlarini cikar. Her adim icin belirle:
   - **Aksiyon:** navigate | click | fill | type | scroll | wait | verify-text | verify-element | verify-url
   - **Hedef:** Element aciklamasi veya URL
   - **Beklenen:** Beklenen sonuc (opsiyonel, verify adimlari icin zorunlu)
3. Parse edilen adimlari terminale yazdir:
   ```
   TEST PLANI:
   1. [navigate] http://localhost:3000/login
   2. [fill] email input -> "admin@test.com"
   3. [fill] password input -> "123456"
   4. [click] login butonu
   5. [verify-text] "Dashboard" metni gorunmeli
   ```
4. Toplam adim sayisini not et.

## Faz 1: Chrome'a Baglan

1. `tabs_context_mcp` cagir (`createIfEmpty: true`).
2. Donen tab ID'yi sakla. Eger mevcut tab varsa onu kullan, yoksa yeni olustur.
3. Eger kullanici URL belirttiyse:
   - `navigate(url: hedef_url, tabId: tab_id)` cagir.
   - Sayfa yuklenene kadar bekle: `read_page(tabId: tab_id)` cagir.
   - Bos accessibility tree donuyorsa 3 saniye bekle ve tekrar dene: `computer(action: "wait", duration: 3, tabId: tab_id)`.
   - Hala bossa HATA olarak kaydet.

## Faz 2: Test Adimlarini Calistir

Her adim icin sirayla:

### Adim 2a: On-kontrol
`verification.md` deki kontrol listesini calistir. Sayfa zaten hata durumundaysa kaydet ama devam et.

### Adim 2b: Aksiyonu Calistir

**navigate:**
```
navigate(url: hedef_url, tabId: tab_id)
```
Sayfa yuklenene kadar `read_page` ile kontrol et.

**click:**
```
find(query: "element aciklamasi", tabId: tab_id)
```
Bulunan elementin ref_id'sini al, sonra:
```
computer(action: "left_click", ref: ref_id, tabId: tab_id)
```

**fill / type:**
```
find(query: "input aciklamasi", tabId: tab_id)
```
Bulunan input'un ref_id'sini al, sonra:
```
form_input(ref: ref_id, tabId: tab_id, value: "deger")
```

**scroll:**
```
computer(action: "scroll", scroll_direction: "down", tabId: tab_id)
```

**wait:**
```
computer(action: "wait", duration: saniye, tabId: tab_id)
```

**verify-text:**
```
get_page_text(tabId: tab_id)
```
veya
```
read_page(tabId: tab_id)
```
Donen metinde beklenen text'i ara. Bulunamazsa FAIL.

**verify-element:**
```
find(query: "element aciklamasi", tabId: tab_id)
```
Element bulunamazsa FAIL.

**verify-url:**
```
javascript_tool(action: "javascript_exec", text: "window.location.href", tabId: tab_id)
```
URL beklenen ile eslesmiyorsa FAIL.

### Adim 2c: Sonrasi Dogrulama
Her aksiyondan sonra `verification.md` kontrol listesini calistir:
1. `read_console_messages(tabId: tab_id, pattern: "error|Error|exception|Exception|Uncaught|TypeError|ReferenceError|SyntaxError", clear: true)` — yeni console error var mi?
2. `read_network_requests(tabId: tab_id, clear: true)` — 4xx/5xx response var mi?
3. Eger verify adimiysa: beklenen sonuc saglanmis mi?

### Adim 2d: Basari
Tum kontroller gecerse: adimi PASS olarak kaydet, sonraki adima gec.

### Adim 2e: Basarisizlik
Herhangi bir kontrol basarisiz olursa: FIX LOOP'a gir (Faz 3).

## Faz 3: Fix Loop (Duzeltme Dongusu)

```
iteration = 0
MAX_ITERATIONS = 3

WHILE adim basarisiz AND iteration < MAX_ITERATIONS:
    iteration++

    1. HATAYI SINIFLANDIR:
       - "console_error": Console'da JS runtime hatasi
       - "network_error": HTTP 4xx/5xx
       - "missing_element": Beklenen element bulunamadi
       - "wrong_content": Element var ama icerik yanlis
       - "page_crash": Sayfa tamamen cevapsiz

    2. KAYNAK DOSYAYI BUL:
       console_error icin:
         - Console hata mesajindan dosya:satir bilgisini cikar
         - Grep ile projede dosyayi bul
       network_error icin:
         - Basarisiz endpoint URL'sini belirle
         - Grep ile route handler veya API call'i bul
       missing_element/wrong_content icin:
         - Grep ile component'i bul (class name, id, text icerigi ile ara)
       page_crash icin:
         - Once console'daki root error'u kontrol et

    3. KAYNAK DOSYAYI OKU:
       Read tool ile dosyayi ac ve hata bolgesini incele.

    4. DUZELTMEYI UYGULA:
       Edit tool ile MINIMAL degisikligi yap.
       - SADECE hataya neden olan kodu duzelt
       - Refactoring YAPMA
       - Ilgisiz kod DEGISTIRME

    5. DUZELTMEYI KAYDET:
       Fix log'a ekle:
       | Dosya | Satir | Eski Kod | Yeni Kod | Sebep |

    6. SAYFAYI YENILE VE TEKRAR TEST ET:
       - Once 3 saniye bekle (HMR icin): computer(action: "wait", duration: 3, tabId)
       - read_console_messages ile yeni hata kontrol et
       - Eger hata hala varsa, hard reload yap: navigate(url: mevcut_url, tabId)
       - Basarisiz adimi tekrar calistir (Adim 2b'den)
       - Dogrulamayi tekrar calistir (Adim 2c'den)

    7. Hala basarisizsa: donguye devam et (adim 1'den)
```

Eger `iteration >= MAX_ITERATIONS`:
- Adimi FAIL olarak isaretle
- Kalici hata detaylarini kaydet
- Faz 4'e gec (rapor)

**ONEMLI:** Iterasyon sayaci ADIM BAZLI ve HATA BAZLIDIR.
- Hata A duzeltilince Hata B ortaya cikarsa, B kendi 3 deneme hakkina sahiptir.
- Ayni hatanin 3 kez tekrarlanmasi durumunda kullaniciya eskalasyon yapilir.

## Faz 4: Rapor Uret

Tum adimlar tamamlandiginda (basarili veya basarisiz), SKILL.md'deki rapor formatini kullanarak terminale yazdir.

Rapor icerigi:
1. **Baslik:** URL, tarih, genel sonuc (BASARILI/BASARISIZ + deneme sayisi)
2. **Adim Tablosu:** Her adimin durumu (PASS, FAIL, FAIL>PASS)
3. **Duzeltme Tablosu:** Yapilan tum fix'ler (bos olabilir)
4. **Saglik Kontrolleri:** Console error sayisi, network error sayisi, sayfa yukleme durumu
