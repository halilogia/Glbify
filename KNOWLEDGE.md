# 🧠 Knowledge Base - Glbify

Bu dosya, kod yazarken **tekrar aynı hataya düşmemek** için mimari değişmezleri, kritik tuzakları
ve depo konvansiyonlarını tek yerde toplar. Format/decoder ayrıntıları için
[docs/KNOWLEDGE.md](docs/KNOWLEDGE.md), katman haritası için [ARCHITECTURE.md](ARCHITECTURE.md),
tasarım token'ları için [DESIGN.md](DESIGN.md) esastır.

## 📌 1. Ürün Değişmezleri

1. **%100 istemci tarafı.** Model, doku veya telemetri hiçbir sunucuya gitmez. Yeni bir özellik
   ağ çağrısı gerektiriyorsa tasarım hatasıdır; offline PWA çalışmaya devam etmelidir.
2. **Sıfır backend.** Parse, dönüştürme, sıkıştırma ve indirme tarayıcıda (gerekirse Worker'da) biter.
3. **Framework yok.** Vite 8 + vanilla ES modülleri + Tailwind 4. React/Vue/Svelte eklenmez.
4. **CDN yok.** Tüm bağımlılıklar bundle'a girer; aksi halde çevrimdışı mod ve PWA precache bozulur.
5. **Tip yok.** Proje düz JavaScript/ES2022; yeni `.js` dosyaları mevcut stile uyar.

## 🧱 2. Katman Sınırları (ihlal = mimari regresyon)

| Katman | Sahip olduğu iş | Yasak |
| --- | --- | --- |
| `src/main.js` | Dosya alma, model yaşam döngüsü, panel/export/animasyon kablolaması | Format mantığı, three.js sahne detayı |
| `src/core` | Sahne, render döngüsü, decoder kaydı, gizmo, mixer, geçmiş | DOM (dosya girişi/indirme hariç), format IO |
| `src/io` | Importer/exporter registry, post-process, materyal, istatistik, dosya IO | UI ve DOM düzeni |
| `src/ui` | DOM kablolaması, panel, toast | **three.js import etmek** |
| `src/utils` | Framework'süz yardımcılar (format, store, share, memory, dispose) | three.js sahne bağımlılığı |
| `src/pwa` | SW kaydı, kurulum istemi, sürüm/önbellek yönetimi | Dönüştürme mantığı |

- `src/ui` yalnızca callback üretir; durumu `main.js` yönetir.
- `src/core` ve `src/io`, DOM'a sadece dosya girdisi ve indirme bağlantısı için dokunur.
- `src/config.js` ve `src/utils/**` **Node'da import edilebilir kalmalı** (Vitest, DOM yok).
  Modül yüklenirken `document`/`window` okuma; URL'leri `assetUrl()` ile tembel çöz.
- Yeni format = `src/io/importers.js` registry; yeni çıktı = `src/io/exporters.js` registry.
  `main.js`'e format-özel `if` zinciri eklenmez.

## 🔁 3. Dönüştürme Hattı Sırası

```
oku → doğrula (boyut/boş/bellek) → parse (Worker veya ana thread) → materyal hazırlığı
→ sahne (center + fit) → gizmo/birim ölçeği → export → [GLB ise] post-process → indirme
```

Post-process içinde sıra **değiştirilemez**:

1. Geometri temizliği: `weld()` → `dedup()` → sınırlı `prune()`
2. Sadeleştirme: `simplify()`
3. Geometri sıkıştırma: `draco()` **veya** `meshopt()` (asla ikisi birlikte)
4. Doku işlemleri (normal ters çevirme, format dönüşümü, normal üretimi)
5. KTX2/Basis sıkıştırma
6. `writeBinary()`

> KTX2 adımı dokudan **sonra** çalışır; aksi halde üretilen payload tekrar decode edilemez.

## ⚠️ 4. Kritik Tuzaklar

### glTF-Transform
- **Çıplak `prune()` yasak.** Yalnızca `PRUNE_PROPERTY_TYPES` (`ACCESSOR`, `MESH`, `NODE`) ile çağır;
  aksi halde yalnızca materyal slotundan referanslanan dokular sessizce silinir.
- glTF 2.0'da alpha, base color dokusunun parçasıdır; `Material.getAlphaTexture()` v4'te yoktur.
- Zaten `image/ktx2` olan dokuya tekrar KTX2 uygulanmaz; veri haritaları kayıplı formata yazılmaz.
- `draco()` içinde `weld()` çalışır ve daima triangulate eder; indekssiz giriş güvenli ama daha büyüktür.

### Worker
- Buffer `postMessage` öncesi **kopyalanır** (`buffer.slice(0)`); orijinali transfer etmek onu detach eder
  ve ana thread fallback'i bozulur.
- Transfer listesi yalnızca gerçekten var olan attribute'lardan kurulur (STL'de index yok).
- OBJ + MTL birlikte bırakıldıysa Worker'a gidilmez: `Image`/`document` yok.
- Worker'da doku için `workerImageShim.js` (`createImageBitmap` tabanlı `WorkerImage`) kullanılır;
  `MTLLoader.parse()` `MaterialCreator` döndürür, `.load()` yoktur → `preload()` + `getAsArray()`.
- "Doku hazır mı" kontrolü `!texture.image?.image` ile yapılır; `TextureLoader` yüklenene kadar
  `texture.image` null bırakır.

### three.js r186
- `USDZLoader` yerine `USDLoader` kullanılır.
- `OBJLoader.parse(text, materials)` ikinci argümanı kabul etmez; materyal için `loader.setMaterials()`.
- `TransformControls` sahneye `getHelper()` ile eklenir.
- DRACO decoder dosyaları bundle içinden çözülür; `setDecoderPath` gerekmez.

### Renderer
- Varsayılan WebGL2; WebGPU `three/webgpu` üzerinden **dinamik import** edilir ve ayrı chunk'tadır.
- `PMREMGenerator` her zaman renderer ile **aynı build'den** alınır.
- WebGPU adaptörü yoksa `init()` hata vermez; `backend.isWebGPUBackend` ile fallback anlaşılır.

### Bellek ve dosya
- Limit yükleme öncesi ve okuma sırasında uygulanır; `utils/memory.js` cihaz belleğine göre erken reddeder.
- Model değişiminde geometri/materyal/doku/render target'ları `utils/dispose.js` ile bırakılır.
- Leak bir takip maddesi değil, hatadır.

### UI / CSS
- Paneller normal akışta kalır (`margin-top: auto`). Mutlak konumlandırılmış panel, başlık büyüyünce
  düğmelerin tıklamasını yutar.
- `hidden` sınıfı kullanılan bileşenin CSS'i `@layer components` içinde olmalı; aksi halde
  `display` kuralı `hidden`'ı ezer.

### Gizmo ve ölçek
- Gizmo **proxy** `Object3D`'yi yönetir, modeli doğrudan değil.
- Yazma anında `model.scale = proxy.scale * unitScale`; hedef yazılım değişimi kullanıcı düzenini silmez.
- Export ölçeği değiştirmez; yalnızca dosya adına etiket yazar.

### Undo/redo
- Geçmiş anlık görüntü tutar; `undo()` bir kare geri yükler.
- Materyal doku geri yüklemesinde `textureLookup` **uuid → texture** eşlemesi olmalı (sarmalayıcı değil).

## 🧾 5. Konvansiyonlar

- **i18n zorunlu:** statik metin `data-i18n*`, dinamik metin `t('key')`. TR/EN anahtar kümeleri eşit;
  birim testi bunu denetler. `<html lang>` `setLanguage()` ile güncellenir.
- **Dosya boyutu:** hedef < 200 satır. Büyümeden önce sorumluluğa göre böl.
- **Hata yutma yasak:** boş `catch {}` yok; bağlamla logla veya toast yüzeyine taşı.
- **Ayar kalıcılığı:** `utils/store.js` üzerinden `localStorage`. Profil alanları `utils/profile.js`
  içindeki `FIELD` tablosunda kısa kodlarla (base64url) yer alır; yeni export seçeneği tabloya eklenir.
- **Commit:** `[type]: kısa açıklama` (`feat`, `fix`, `refactor`, `perf`, `docs`, `build`, `chore`).
- **Git:** yıkıcı komut yok (`reset --hard`, `push --force`, `clean -fd`, `checkout .`).
  `public/draco/` üretilen dosyadır, commit edilmez.

## ✅ 6. Doğrulama (tek geçiş)

```bash
npm test              # Vitest, Node ortamı
npm run test:cli      # @glbify/cli (node:test)
npm run test:desktop  # Electron kabuğu (node:test)
npm run build         # dist/ + sw.js + manifest.webmanifest
npm run preview       # üretim çıktısını sun
npm run test:e2e      # Puppeteer (GLBY_BASE_URL ile adres değiştirilebilir)
```

- E2E dev modda service worker ve offline assertion'larını atlar.
- Fixture'lar `tests/fixtures/` altında commitlidir; `.gitignore` model uzantıları bu dizin için negated.
- `packages/cli` DOM shim'lerine ihtiyaç duyar (`FileReader`, `createImageBitmap`);
  `GLTFLoader`/`STLLoader` gerçek `ArrayBuffer` ister, `Uint8Array` view istemez.
- Manuel kabul listesi [GEMINI.md](GEMINI.md) içindedir.

## 💡 7. Öğrenilen Dersler

- **`base: './'`** bilinçli seçimdir: GitHub Pages alt yolu ve taşınabilir dağıtım için korunur.
- **Node builtin shim'i** (`src/shims/node-builtins.js`) glTF-Transform'un `node:fs`/`node:path`
  importlarını tarayıcıda boşaltmak için var; kaldırılırsa build kırılır.
- **Basis encoder WASM (3.2 MB)** ve WebGPU chunk'ı precache dışındadır; ilk kullanımda runtime cache'e girer.
  Yeni WASM eklerken `globPatterns` ve `maximumFileSizeToCacheInBytes` (12 MB) birlikte kontrol edilir.
- **Doku işlemleri KTX2'den önce** yapılmalıdır; ters sıra sessiz bozulma üretir.
- **`prune()` kazası** bir kez yaşandı: base color kayboldu. Bu yüzden `PRUNE_PROPERTY_TYPES` sabittir.
- **Panel layout'u** bir kez tıklama yuttu (absolute overlay). Akış düzeni kuralı bu yüzden var.

---

## 🧠 Ek Teknik Notlar ve Bilgi Tabanı

# 🧠 Knowledge Base - Glbify (yerel çalışma kopyası)

> Kanonik sürüm: `docs/KNOWLEDGE.md`. Bu dosya aynı bilginin kısa, çalışma odaklı kopyasıdır.

## Format Özeti

- **FBX**: Autodesk'in proprietary formatı; doku FBX'e gömülü veya yanındaki klasörden gelir.
- **GLB**: glTF 2.0 binary — JSON + binary chunk, tek dosya, önerilen format.
- **GLTF**: JSON; dış `.bin`/doku tarayıcıdan okunamaz (tek dosya yüklemede).
- **OBJ + MTL**: MTL kitaplığı `loader.setMaterials(...)` ile verilir (r186'da `parse(text, mtl)` yok).
  Doku dosyaları data URL olarak MTL metnine yazılır; renkler ve dokular materyale uygulanır.
- **STL**: ASCII (`solid` ile başlar) veya binary (80 bayt başlık + uint32 yüzey sayısı + 50 bayt/yüzey).
- **PLY**: ASCII veya binary little endian.
- **3MF**: ZIP paketi; import yolu `three/addons/loaders/3MFLoader.js` (rakamla başlar).
- **USDZ**: sıkıştırmasız ZIP (USDA + dokular); Apple AR Quick Look için.

## Koordinat Sistemleri

- three.js / glTF: sağ el, Y yukarı
- Unity: sol el, Y yukarı
- Unreal: sol el, Z yukarı, 100x (cm)
- Blender: sağ el, Z yukarı, 1x (m)

## Sıkıştırma ve Post-Process

- Decode: `DRACOLoader` (r186'da decoder dosyaları paketten gelir, `setDecoderPath` gerekmez)
- Encode: `gltfPostprocess.js` → weld/dedup/prune → simplify → DRACO **veya** meshopt → doku → KTX2
- Encoder `public/draco/draco_encoder.js` + `.wasm` olarak tembel yüklenir (`locateFile`)
- Presetler: POSITION/NORMAL/TEX_COORD → high 16/12/14, balanced 14/10/12, max 11/8/10
- `draco()` içinde `weld()` ve triangulasyon yapılır
- glTF-Transform v4'te `Material.getAlphaTexture()` yoktur (alpha base color dokusundadır)
- **Bare `prune()` materyal dokularını siler** → sadece ACCESSOR/MESH/NODE ile çağır
- KTX2 Basis encoder WASM'ı (3.2 MB) precache dışında, ilk kullanımda runtime cache'e alınır
- simplify için three ile gelen `meshopt_simplifier.module.js`, encode için `meshoptimizer` paketi

## Worker

- `parseWorker.js` kendi three import'unu yapar (module worker), geometriyi transferable array olarak
  döndürür
- Buffer **kopyalanarak** aktarılır; orijinali transfer etmek detach eder
- Transfer listesi mevcut attribute'lardan kurulur (STL'de index yoktur)
- Fallback: worker hatası, Worker olmayan ortam, 192 MB üstü dosya, MTL'li OBJ (worker'da `Image` yok)

## Dikkat Edilecekler

- `@gltf-transform/core` `node:fs`/`node:path` import eder; `vite.config.js` bunları
  `src/shims/node-builtins.js` ile değiştirir
- Tailwind `hidden` sınıfı, `@layer components` dışındaki `display` kurallarınca ezilebilir
- Büyük dosya uyarısı bayt cinsinden eşik kullanmalı (`MB` ile çarp)
- Boş (0 bayt) dosyalar okuma öncesi reddedilmeli
- `src/config.js` ve `src/utils/**` Node'da import edilebilir kalmalı (DOM erişimi modül yüklenirken olmaz)

## Düzenleme Modeli

- Gizmo proxy üzerinde çalışır: `model.scale = proxy.scale * unitScale`
- Dışa aktarma ölçeği değiştirmez, yalnızca dosya adına etiket yazar
- Paneller akış içinde (`margin-top: auto`); mutlak konumlandırma tıklamaları yutar
- Ayar linki: `?scale=100&draco=max&meshopt=1&ktx2=0` (utils/share.js)

## Test

- `npm test` → Vitest, `tests/unit/**`, Node ortamı (DOM yok)
- `npm run test:e2e` → Puppeteer, `npm run preview` üzerinde; `GLBY_BASE_URL` adresi değiştirir
- Fixture'lar `tests/fixtures/` altında sürümlü; `.gitignore` model uzantıları bu dizin için negate
