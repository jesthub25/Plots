## Arsa 3.4.0

### Yeni / New
- **Arsayı koduyla silme:** `/arsa sil <kod> onayla` · `/plot delete <number> confirm`. Arsanın içinde durmak gerekmez, konsoldan da çalışır. Kod `23` veya `#23` yazılabilir.
  **Delete a plot by number** from anywhere, including the console.
- `/arsa sil <kod>` (onaysız) önce arsanın sahibini, dünyasını, orta koordinatını ve üye sayısını gösterir; yanlış arsayı silmemen için onay ister.
  Without `confirm`, the plot's owner, world, center and member count are shown first.
- Tab tamamlama mevcut arsa kodlarını önerir. / Tab completion suggests existing plot numbers.

### Güvenlik / Safety
- Argüman sırası fark etmez (`sil 23 onayla` = `sil onayla 23`). Eskiden `sil onayla 23` yazınca bulunduğun arsa silinebilirdi; artık her zaman yazdığın kod silinir.
  Argument order no longer matters; the typed number is always the one deleted.
- Geçersiz, bulunamayan veya birden fazla farklı kod yazılırsa hiçbir şey silinmez, açıklayıcı hata verilir.
  Invalid, missing or conflicting numbers delete nothing.
- `/arsa sil onayla` (kodsuz, bulunduğun arsa) eskisi gibi çalışır.

- **Dil dosyaları artık kendini günceller.** `lang/tr.yml` ve `lang/en.yml` içine `dil-surumu` eklendi. Eklenti güncellemesinde metinler değişmişse eski dosya `lang/tr.yml.yedek-<eski>` olarak saklanır, yenisi yazılır; böylece yardım menüsünde eski komut kullanımları kalmaz. Kendi düzenlemelerin yedek dosyada durur.
  **Language files now update themselves**: when texts change, the old file is backed up and a fresh one is written.

### Yükseltme / Upgrade
`Arsa-3.4.0.jar` koy, yeniden başlat. Arsa verileri aynen kalır. İlk açılışta dil dosyaları yedeklenip güncellenir (konsolda yazar).

---

## Arsa 3.3.0

### Düzeltmeler / Fixes
- **Arsa numarası atlama hatası düzeltildi.** Silinen arsanın numarası artık tekrar kullanılıyor: yeni arsa her zaman boştaki **en küçük** numarayı alır (#23 silinirse sonraki arsa yine #23 olur, #24 değil).
  **Plot numbers no longer skip.** Deleted numbers are reused: a new plot always takes the **lowest free** number.
- Tekrar kullanılan numarada eski arsanın sıfırlama şablonu kalmışsa, yeni arsa oluşturulurken silinir; kira bitince yanlış şablon basılmaz.
  A stale reset template left at a reused number is removed on create, so the wrong template is never pasted.
- **WorldEdit / FAWE seçim çubuğu arsa içinde çalışmıyordu.** Tahta balta "blok değiştiren eşya" sayıldığı için sağ tık (pos2) engelleniyordu. Artık gerçek wand (config'deki eşya veya `//wand` ile bağlanan araç), `worldedit.selection.pos` yetkisi olanlar için serbest. Sandık/kapı izinleri yine geçerli.
  **WorldEdit / FAWE wand right-click (pos2) is no longer blocked inside plots** for players with `worldedit.selection.pos`.
- Veri yüklenirken aynı numaraya sahip iki arsa (bozuk/elle düzenlenmiş dosya) varsa ikincisi kaybolmaz, boş numara verilir.
  Duplicate plot numbers in the data file no longer drop a plot on load.

### Yeni / New
- `/arsa sirala onayla` · `/plot renumber confirm` (yetki `arsa.admin.sirala`, `arsa.admin` içinde): mevcut boşlukları kapatır (1, 2, 5, 9 → 1, 2, 3, 4). Sıra korunur, şablon dosyaları güvenli şekilde (iki aşamalı) yeni numaralara taşınır, açık menüler kapatılır, değişen numaralar listelenir.
  Closes existing gaps in plot numbers; order is kept and template files are moved safely.
- `/arsa sil` sonrası bir sonraki arsanın hangi numarayı alacağı gösterilir.
  After deleting, the number the next plot will get is shown.
- Konsol açılışta WorldEdit mi FAWE mi bağlandığını yazar.

### Yükseltme / Upgrade
`Arsa-3.2.0.jar` yerine `Arsa-3.3.0.jar` koy ve sunucuyu yeniden başlat. Veri dosyaları aynen kullanılır. Eskiden kalan boşlukları kapatmak istersen `/arsa sirala onayla`.
Replace the jar and restart. Data is kept. Run `/plot renumber confirm` to close old gaps.

---

## Arsa 3.2.0

### Değişiklik / Change
- Eklentinin adı **GelismisArsa → Arsa** oldu. Jar: `Arsa-3.2.0.jar`, veri klasörü: `plugins/Arsa`.
  The plugin is now named **Arsa**. Jar: `Arsa-3.2.0.jar`, data folder: `plugins/Arsa`.
- Yetki düğümleri `gelismisarsa.*` → **`arsa.*`** (ör. `arsa.admin`, `arsa.admin.liste`, `arsa.kiralama.kirala`).
  Permission nodes renamed `gelismisarsa.*` → **`arsa.*`**.
- Komutlar aynı: `/arsa` (Türkçe), `/plot` (English).

### Yükseltme / Upgrade
1. Eski `GelismisArsa-*.jar` dosyasını sil, `Arsa-3.2.0.jar` dosyasını koy. / Remove the old jar, add the new one.
2. İlk açılışta `plugins/GelismisArsa` içindeki tüm veriler (arsalar, kira, dil tercihleri, şablonlar, ayarlar) otomatik olarak `plugins/Arsa` klasörüne kopyalanır. Eski klasör yedek olarak kalır.
   On first start all data is copied automatically from `plugins/GelismisArsa` to `plugins/Arsa`.
3. LuckPerms vb. yetki eklentisindeki `gelismisarsa.` düğümlerini `arsa.` ile değiştir. / Update `gelismisarsa.` nodes to `arsa.` in your permissions plugin.

### 3.1.0 ile gelenler / Included from 3.1.0
- İki dil (`/arsa` TR, `/plot` EN), tek arsa kuralı, 54 slotluk admin arsa listesi ve detay GUI'si.
