# Tasks — Glbify

Active work queue. Completed work lives in [CHANGELOG.md](CHANGELOG.md); direction lives in
[ROADMAP.md](ROADMAP.md). Keep this file short — one line per task, no essays.

> Version: post-3.2.0 · Updated: 2026-11-08

## Now — v3.3 Conversion Depth

- [ ] Sequential multi-model conversion: folder drop + queue indicator
- [ ] Load models from inside a ZIP archive
- [ ] File-based preset save / load (profile code sharing already shipped)
- [ ] Merge multiple models into a single GLB scene
- [ ] Material editor: drop a texture file onto a slot
- [ ] KTX2 quality selector surfaced (ETC1S vs UASTC labels)
- [ ] Auto-detect normal map orientation (filename + normalization heuristic)

## Next — Analysis

- [ ] Expand model stats panel: material, texture, and LOD counts
- [ ] Geometry health check: degenerate triangles, missing UVs, draw-call budget
- [ ] Automatic unit detection (mm / cm / m)
- [ ] WebGPU vs WebGL2 benchmark panel (real-device measurement)
- [ ] GPU decimation spike: WGSL edge-collapse prototype for the v3.4 decision

## Later — v3.4 Platform

- [ ] Worker-side texture decode for FBX / GLTF / USD (OffscreenCanvas)
- [ ] WebXR editing: gizmo + AR session
- [ ] Serverless compression-profile sharing: code + visual/QR transfer
- [ ] Signed desktop packages outside Vite (Tauri evaluation, CI)
- [ ] Accessibility pass: focus order, ARIA labels, contrast audit

## Blocked / Needs a Device

- [ ] USDZ Quick Look verification on physical iOS/macOS (structure check is automated)
- [ ] WebGPU adapter measurement — current environment exposes fallback only

## Definition of Done

`npm test` and `npm run test:cli` pass, `npm run build` succeeds, the change is exercised in the
browser at 320px and desktop width, and CHANGELOG.md gets one factual line.

## 📋 Ek Görevler (Önceki Notlardan)

- [ ] Sıralı çoklu model dönüştürme ve ZIP yükleme
- [ ] Doku atlaslama (UV packer araştırması)
- [ ] Geometri sağlık kontrolü (degenerate triangle, eksik UV, draw call)
- [ ] KTX2 kalite seviyesi seçimi ve otomatik ölçek tahmini
- [ ] Web Worker'da doku çözme (OffscreenCanvas)
- [ ] WebGPU renderer geçişi
- [ ] Kemik inceleme aracı (rigged FBX)
- [ ] PLY / OBJ+MTL okuma
- [ ] Model düzenleme gizmosu (ölçek, rotasyon, öteleme)
- [ ] Animasyon kontrolleri (play/pause/stop, timeline, klip seçici)
- [ ] Doku işleme (format dönüşümü, normal map düzeltme)
- [ ] Mesh optimizasyonu (decimation, weld, KTX2)
- [ ] Vitest + Playwright test altyapısı

## ✅ Tamamlanan Arşiv Maddeleri

- [x] Mesh sadeleştirme, weld/dedup/prune, EXT_meshopt_compression, KTX2/Basis
- [x] Export öncesi boyut tahmini
- [x] Web Worker ayrıştırma (STL/PLY/OBJ) + iptal butonu + bellek koruması
- [x] Vitest birim testleri (39) ve Puppeteer e2e paketi (26 kontrol) + CI
- [x] Kurulum istemi, sürüm geçmişi, önbellek yönetimi, paylaşılabilir ayar linki
- [x] PLY ve 3MF okuma
- [x] OBJ + MTL + doku çoklu dosya desteği (ayrı .mtl uygulaması dahil)
- [x] TransformControls gizmo (hareket/döndür/ölçek), sıfırla ve çerçevele
- [x] Canlı birim dönüşüm önizlemesi ve GLB TRS çıktısı
- [x] Doku formatı dönüşümü (PNG/JPEG/WebP) ve kalite ayarı
- [x] Normal map ters çevirme ve diffuse'dan normal üretimi
- [x] Doku renk uzayı denetimi ve uyarı rozeti
- [x] Animasyon kontrolleri (klip, play/pause/stop, timeline, hız, döngü)
- [x] USDZ Quick Look modu ve paket doğrulaması
- [x] Vite + Tailwind CSS 4 build, modular source structure (core/io/ui/utils/pwa).
- [x] Three.js r186 upgrade; no CDN dependencies (offline capable).
- [x] Draco mesh compression on GLB export with quality presets (glTF-Transform).
- [x] STL import/export, USDZ import/export, OBJ import.
- [x] Configurable large file limit with progress reporting and warnings.
- [x] PWA: manifest, service worker, offline support, update notifications.
- [x] Texture resolution selector (2K / 4K / none).
- [x] Mesh / vertex / triangle statistics in the header panel.
- [x] Toast notifications replacing browser alerts.
- [x] Three.js r160 FBX to GLB conversion pipeline with embedded textures.
- [x] Multi-engine scale factor presets (Blender, Unity, Unreal, Godot).
- [x] Real-time 3D preview with OrbitControls and animation player.
- [x] GPL-3.0 License integration.
- [x] Vite + Tailwind 4 build sistemi ve modüler `src/` yapısı
- [x] Three.js r186 yükseltmesi, CDN bağımlılıklarının kaldırılması
- [x] DRACO sıkıştırma (glTF-Transform, 3 kalite seviyesi)
- [x] STL okuma/yazma, USDZ okuma/yazma, OBJ okuma
- [x] Ayarlanabilir dosya limiti ve ilerlemeli okuma
- [x] PWA: manifest, service worker, çevrimdışı kullanım
- [x] Model istatistikleri ve toast bildirimleri
- [x] Proje yapısı oluşturuldu
- [x] FBX/GLB/GLTF dosya yükleme
- [x] GLB export (texture gömülü)
- [x] OBJ export
- [x] Animasyon oynatma
- [x] Ölçekleme seçenekleri
- [x] Modern UI tasarımı
- [x] OrbitControls entegrasyonu
- [x] Material dönüştürme (Phong → Standard)
