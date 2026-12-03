# Uygulama Planı

## Mevcut Durum

Glbify v2.2.0: Vite + Tailwind 4 ile derlenen, çevrimdışı çalışan (PWA) tarayıcı tabanlı 3D model
dönüştürücü. FBX/GLB/GLTF/OBJ(+MTL)/STL/PLY/3MF/USD okur; GLB (DRACO/Meshopt + sadeleştirme + KTX2
+ doku dönüşümü), USDZ, STL ve OBJ yazar. Gizmo ile model düzenleme, animasyon kontrolleri, Web Worker
ayrıştırma, bellek koruması, boyut tahmini ve Vitest/Puppeteer test altyapısı var.

## Hedefler (yol haritası özeti)

1. v2.3 Genişletilmiş dönüştürme: toplu işleme, ZIP, preset, doku atlası, geometri sağlık kontrolü
2. v3.0 Profesyonel araç: WebGPU, WebXR/AR, materyal editörü, CLI, FBX/USD yazma, entegrasyonlar

Detaylı liste: `ROADMAP.md`

## Teknik Kararlar

| Karar              | Seçim                       | Gerekçe                                                |
| ------------------ | --------------------------- | ------------------------------------------------------ |
| 3D Engine          | Three.js r186               | Yaygın kullanım, geniş addon ekosistemi                |
| Build              | Vite 8                      | Hızlı dev sunucu, kod bölme, PWA eklentisi             |
| UI                 | Tailwind CSS 4              | Utility-first, küçük çıktı, `@layer components` kontrolü |
| Dosya işleme       | Client-side                 | Sunucu yok, gizlilik, çevrimdışı çalışma               |
| Ana çıktı          | GLB                         | Binary, doku gömülü, engine desteği geniş              |
| Geometri sıkıştırma| DRACO / EXT_meshopt         | İkisi alternatiftir; meshopt + KTX2 VRAM dostu         |
| Sadeleştirme       | meshopt simplifier          | three ile gelen modül, düşük hata payı                 |
| Doku sıkıştırma    | ktx2-encoder (Basis)        | Tarayıcıda çalışan tek WASM encoder                    |
| Düzenleme          | TransformControls + proxy   | Kullanıcı dönüşümü ile birim ölçeğini birleştirmek için |
| Animasyon          | AnimationMixer + Animator   | Klip seçimi, transport, hız, döngü tek sınıfta         |
| Ayrıştırma         | Web Worker (STL/PLY/OBJ)    | UI donmasını önler; doku gereken formatlar ana iş parçacığında |
| Test               | Vitest + Puppeteer          | Vitest depoda; Playwright yerine Puppeteer (tarayıcı indirmesi yok) |

## Mimari

```
┌────────────────────────────────────────────────────────┐
│                     main.js (GlbifyApp)                │
│  dosya alımı · bellek koruması · iptal · gizmo/animasyon│
│  export · tahmin · hata yönetimi                        │
├───────────────┬───────────────┬────────────────────────┤
│   src/ui      │   src/core    │       src/io          │
│  dropzone     │  viewer       │   importers (FBX/GLTF/ │
│  exportPanel  │  decoders     │   OBJ+MTL/STL/PLY/3MF/ │
│  hud (+anim)  │  transform    │   USD)                 │
│  toast        │  animator     │   exporters (GLB/USDZ/ │
│               │               │   STL/OBJ)             │
│               │               │   gltfPostprocess      │
│               │               │   workerParser         │
│               │               │   textureOps, usdz     │
│               │               │   materials, stats     │
│               │               │   estimate, fileReader │
├───────────────┴───────────────┴────────────────────────┤
│  src/utils (format, store, share, dom, dispose, memory)│
├────────────────────────────────────────────────────────┤
│  src/pwa (service worker, install) · src/styles         │
└────────────────────────────────────────────────────────┘
```

## Sonraki Adımlar

1. Sıralı çoklu model dönüştürme ve preset kaydetme
2. Doku atlaslama (UV packer araştırması)
3. Geometri sağlık kontrolü (degenerate triangle, eksik UV)
4. KTX2 kalite seviyesi seçimi ve otomatik ölçek tahmini
