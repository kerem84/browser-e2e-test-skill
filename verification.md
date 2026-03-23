# Dogrulama Kontrol Listesi

Her test adiminin oncesinde ve sonrasinda bu kontrol listesini calistir.
Bir adim ANCAK tum gecerli kontroller gecerse PASS olur.

## 1. Sayfa Yuklendi mi?

- **Tool:** `read_page(tabId)`
- **PASS:** Bos olmayan accessibility tree donuyor, en az bir anlamli element var.
- **FAIL:** Bos tree, veya sadece hata durumu elementleri var.
- **Aksyon:** FAIL durumunda 3 saniye bekle ve tekrar dene. Hala bossa "page_crash" olarak siniflandir.

## 2. Console Hatalari

- **Tool:** `read_console_messages(tabId, pattern: "error|Error|exception|Exception|Uncaught|TypeError|ReferenceError|SyntaxError", clear: true)`
- **PASS:** Son kontrol noktasindan beri yeni hata mesaji yok.
- **FAIL:** Yeni hata mesaji var. Tam mesaji ve stack trace'i kaydet.
- **Filtrele (bunlar hata DEGIL):**
  - React development mode uyarilari
  - favicon.ico 404
  - `[HMR]` veya `[vite]` bilgi mesajlari
  - Chrome extension kaynaklı mesajlar
- **ONEMLI:** `clear: true` kullan ki bir sonraki adimda ayni hatayi tekrar sayma.

## 3. Network Hatalari

- **Tool:** `read_network_requests(tabId, clear: true)`
- **PASS:** Kritik isteklerde 4xx/5xx yok.
- **FAIL:** Kritik bir istek 4xx/5xx dondu. URL, method ve status kodunu kaydet.
- **Filtrele (bunlar hata DEGIL):**
  - favicon.ico 404
  - source map 404
  - Chrome extension istekleri
- **Siniflandirma:**
  - 400-499: Client hatasi (frontend'de yanlis istek)
  - 500-599: Server hatasi (backend'de hata)

## 4. Beklenen Element Mevcut mu?

- **Tool:** `find(query: "element aciklamasi", tabId)` veya `read_page(tabId)` icerisinde ara
- **PASS:** Element bulundu, dogru role/text ile.
- **FAIL:** Element bulunamadi. Bu bir TEST BASARISIZLIGIDIR.
- **Not:** Element bulunamazsa hemen FAIL verme. Once 2 saniye bekle (async render olabilir), sonra tekrar dene.

## 5. Beklenen Metin/Durum

- **Tool:** `read_page(tabId)` veya `get_page_text(tabId)`
- **PASS:** Beklenen metin sayfa iceriginde mevcut.
- **FAIL:** Metin yok veya yanlis. Gercek degeri kaydet (actual vs expected).

## 6. Gorsel Butunluk (Opsiyonel)

- **Tool:** `computer(action: "screenshot", tabId)`
- **Ne zaman kullan:** Modal acilmasi, sidebar gorunmesi, layout kirilmasi kontrolleri.
- **Bu tamamlayici bir kontroldur,** birincil assertion DEGIL.
- Screenshot'i incele: beklenmeyen bos alan, ust uste binen elementler, kirilan layout var mi?

## Kontrol Sirasi

Her adimdan sonra su sirayla calistir:
1. Sayfa Yuklendi mi? (Faz 1)
2. Console Hatalari (Faz 2)
3. Network Hatalari (Faz 3)
4. Beklenen Element (Faz 4) — sadece verify adimlari icin
5. Beklenen Metin (Faz 5) — sadece verify-text adimlari icin
6. Gorsel Butunluk (Faz 6) — sadece layout kontrol gerektiren adimlar icin

Herhangi bir kontrol FAIL verirse, fix loop'a gir (test-runner.md Faz 3).
