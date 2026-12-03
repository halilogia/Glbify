# Walkthrough

## Kurulum

```bash
npm install
npm run dev      # http://localhost:5173
```

`npm install` sonrası `scripts/sync-decoders.mjs` çalışır ve `public/draco/` altına DRACO encoder
dosyalarını kopyalar. Üretim derlemesi: `npm run build` → `dist/`, yerinde deneme: `npm run preview`.

## Önemli Dosyalar

- `index.html` — uygulama iskeleti, düzenleme araç çubuğu, animasyon paneli, gelişmiş ayarlar
- `src/main.js` — `GlbifyApp`: dosya alımı, bellek koruması, iptal, gizmo/animasyon bağlama, export
- `src/core/viewer.js` — sahne, kamera, ışık, grid, `centerObject` / `fitCamera` / `updateGround`
- `src/core/transformController.js` — proxy üzerinden gizmo, `unitScale` ile birleştirme
- `src/core/animator.js` — klip seçimi, play/pause/stop, hız, döngü, zaman atlama
- `src/io/importers.js` — FBX, GLTF, OBJ(+MTL), STL, PLY, 3MF, USD kayıtları
- `src/io/workerParser.js` + `parseWorker.js` — STL/PLY/OBJ için Web Worker ayrıştırma
- `src/io/gltfPostprocess.js` — weld/dedup/prune, simplify, DRACO|meshopt, doku işlemleri, KTX2
- `src/io/estimate.js` — çıktı boyutu tahmini (vertex/üçgen/doku)
- `src/io/textureOps.js` — canvas tabanlı kodlama, normal ters çevirme, Sobel normal üretimi
- `src/io/materials.js` — Phong → Standard, renk uzayı denetimi, `applyMtlLibrary`
- `src/io/fileReader.js` — limit + boş dosya kontrollü, iptal edilebilir okuma
- `src/utils/memory.js` — cihaz belleği bütçesi ve erken reddetme
- `src/utils/share.js` — ayar linki okuma/üretme (`?scale=100&draco=max`)
- `src/pwa/install.js` — kurulum istemi, sürüm geçmişi, önbellek yönetimi
- `src/styles/main.css` — Tailwind v4 `@source` + `@layer components`
- `tests/unit`, `tests/e2e`, `tests/fixtures` — Vitest, Puppeteer ve örnek modeller

## Temel Akış

```
1. Kullanıcı dosya bırakır / seçer (model + yardımcı dosyalar)
        ↓
2. Uzantı kontrolü → registry'den importer seçimi
        ↓
3. assessFileSize(): limit + bellek bütçesi kontrolü (okuma başlamadan)
        ↓
4. readFile(): File.stream() parçalı okuma + ilerleme + iptal (AbortController)
        ↓
5. worker destekliyorsa parseWorker'a kopyalanmış tampon gönderilir
        ↓
6. importer.parse(buffer, { files })  →  { object, animations, notes }
        ↓
7. prepareModel() + auditColorSpaces()
        ↓
8. viewer.centerObject + fitCamera + updateGround
        ↓
9. transform.setUnitScale() + setTarget() → gizmo etkin
        ↓
10. setupAnimation(): klip paneli, transport, timeline
        ↓
11. refreshEstimate(): yaklaşık çıktı boyutu
        ↓
12. Dışa aktarma: postProcessGlb (weld/dedup/prune → simplify → DRACO|meshopt → doku → KTX2) → Blob
```

## Kritik Fonksiyonlar

### `GlbifyApp.handleFiles(files)`
Uzantıyı doğrular, limiti uygular, okuma ilerlemesini HUD'a bağlar, parse sonrası sahneyi kurar,
gizmo/birim ölçeği/animasyonu açar ve hata durumunda toast üretir.

### `TransformController.apply()`
`model.position/rotation` proxy'den, `model.scale = proxy.scale * unitScale` olarak kopyalanır.
Böylece hedef yazılım değişimi kullanıcı ölçeğini silmez.

### `Animator.update(delta)`
Render döngüsünden beslenir; `onChange` ile UI'a zaman/durum yansıtır. Döngü kapalıyken klip
sonunda otomatik durur.

### `postProcessGlb(buffer, options, onProgress)`
Sıra: geometri temizliği (weld/dedup/prune) → sadeleştirme → DRACO **veya** meshopt → doku işlemleri →
KTX2 → yazım. Hiçbir işlem istenmiyorsa GLB'ye dokunmadan döner. `prune()` yalnızca
ACCESSOR/MESH/NODE ile sınırlıdır; bare çağrı materyal dokularını siler.

### `readFile(file, { limitBytes, onProgress, signal })`
`File.stream()` ile parça parça okur, taşma, boş dosya ve iptal durumlarında net hata fırlatır.

### `isWorkerParseSupported(extension, { hasAuxiliaryFiles, size })`
STL/PLY/OBJ için true; MTL'li OBJ, 192 MB üzeri dosyalar ve worker'ı olmayan ortamlar false.

### `assessFileSize(file, limitBytes)`
`performance.memory` / `navigator.deviceMemory` ile yararlanılabilir belleği tahmin eder; limiti aşan
dosyayı okumadan reddeder, yarısını aşan dosyada uyarır.

## Notlar

- Tüm bağımlılıklar build ile paketlenir; CDN yoktur (çevrimdışı çalışır).
- three r186: `USDLoader` (`USDZLoader` deprecated), `OBJLoader.setMaterials()`,
  `TransformControls.getHelper()`, decoder URL'leri paketten gelir.
- OBJ çıktısı doku/materyal taşımaz; `.gltf` dış kaynakları tarayıcıdan okunamaz.
- Paneller akış içinde yerleşir; mutlak konumlandırma tıklamaları yutar.
- `npm test` (Vitest) ve `npm run test:e2e` (Puppeteer, `GLBY_BASE_URL` ile adres verilebilir).
