# Pembelajaran Sistem Optimasi Low-Spec

> **Target:** Unreal Engine 5.9 · DX11 / SM5 · Intel Core i5-3470 (4 core / 4 thread, tanpa HT, 3.2 GHz)
> · NVIDIA GeForce GT 640 (1 GB VRAM) · RAM 8 GB · **30 FPS stabil di 1280×720**
> Proyek: *EpicOfMrVictim* · 100% Blueprint · single-player PC.
>
> Dokumen ini menjawab dua pertanyaan:
> 1. Kenapa blueprint scalability di **Level Blueprint `Basic`** terasa tidak berpengaruh?
> 2. Bagaimana cara menampilkan FPS dan monitoring lain untuk **debugging** dan **monetisasi** (menjaga game tetap bisa dimainkan di PC low-end = audiens lebih luas)?

---

## Daftar Isi

1. [Konsep Dasar](#1-konsep-dasar)
2. [Alasan Pemilihan Node ("The Why")](#2-alasan-pemilihan-node-the-why)
3. [Alur Logika (Flow)](#3-alur-logika-flow)
4. [Catatan Performa Low-Spec](#4-catatan-performa-low-spec)
5. [Langkah Praktis](#5-langkah-praktis)
6. [Troubleshooting](#6-troubleshooting)
7. [Checklist Definition of Done](#7-checklist-definition-of-done)
8. [Catatan Perubahan](#catatan-perubahan)

---

## 1. Konsep Dasar

### 1.1 Tiga lapisan pengaturan yang sering tertukar

| Lapisan | Kapan berlaku | Siapa yang mengatur | Efek ke tampilan |
|---|---|---|---|
| **Editor scalability** | Saat kamu *melihat* level di editor (tidak sedang Play) | Toolbar editor: **Settings → Engine Scalability Settings** | Hanya viewport editor |
| **Game User Settings / scalability runtime** | Saat game berjalan (PIE / Standalone / packaged) | `UGameUserSettings` + console `sg.*` | Viewport game / build |
| **Project config (`DefaultEngine.ini`)** | Sejak engine start, jadi dasar semua | `Config/DefaultEngine.ini` | Semua, termasuk editor |

Kesimpulan penting: **Level Blueprint hanya jalan saat level mulai dimainkan** (`Event BeginPlay`).
Kamu tidak akan melihat perubahan di viewport editor saat hanya membuka level. Itu bukan bug.

### 1.2 Apa itu scalability group

Enhanced/Scalability dibagi menjadi grup: `ResolutionQuality`, `ViewDistanceQuality`,
`AntiAliasingQuality`, `ShadowQuality`, `GlobalIlluminationQuality`, `ReflectionQuality`,
`PostProcessQuality`, `TextureQuality`, `EffectsQuality`, `FoliageQuality`, `ShadingQuality`.
Masing-masing memetakan ke console variable `sg.<Nama> Quality` dengan rentang `0` (Low) sampai
`4` (Epic).

**`Set Anti Aliasing Quality`, `Set Shading Quality`, dan `Set Shadow Quality` hanya mengubah 3 grup.**
Grup yang paling mahal untuk GT 640 — `ViewDistanceQuality`, `TextureQuality`, `EffectsQuality`,
`PostProcessQuality` — **tidak ikut berubah**. Inilah alasan utama kenapa "terasa tidak ngaruh".

### 1.3 Status aktual proyek hasil inspeksi MCP (2026-12-07)

```
sg.AntiAliasingQuality      = 0   (sudah diubah Level BP)
sg.ShadingQuality           = 0   (sudah diubah Level BP)
sg.ShadowQuality            = 0   (sudah diubah Level BP)
sg.ViewDistanceQuality      = 3   (masih High)
sg.TextureQuality           = 3   (masih High)
sg.EffectsQuality           = 3   (masih High)
r.VirtualTextures           = 1   ← masih ON, melanggar AGENTS.md 2.1
r.Shadow.Virtual.Enable     = 0
r.DynamicGlobalIlluminationMethod = 0
r.Nanite.ProjectEnabled     = 0
r.AntiAliasingMethod        = 1   (FXAA)
```

Jadi blueprint kamu **terpasang benar dan bekerja** — cuma cakupannya yang terlalu sempit.

### 1.4 Kenapa "makin murah" itu penting untuk monetisasi

Game yang tetap 30 FPS di i5-3470 + GT 640 bisa dimainkan jauh lebih banyak orang daripada game yang
hanya jalan di PC mahal. Lebih banyak pemain = lebih banyak unduhan, ulasan, dan peluang pembelian.
Monitoring yang ringan (stat + log) membantu membuktikan klaim "jalan di PC kentang" tanpa menambah
SDK berat yang justru menurunkan FPS.

---

## 2. Alasan Pemilihan Node ("The Why")

Rangkaian yang benar di **Level Blueprint → Event BeginPlay**:

| Node | Fungsi | Kenapa dipilih | Akibat kalau tidak ada |
|---|---|---|---|
| **Event BeginPlay** | Dipanggil sekali saat level mulai | Inisialisasi sekali, nol biaya per frame | Pengaturan tidak pernah diterapkan |
| **Get Game User Settings** | Mengambil objek settings milik player | Satu-satunya jalan resmi untuk mengubah scalability dari game | Tidak ada target untuk node `Set ... Quality` |
| **Set Overall Scalability Level** (`0` = Low) | Menyetem **semua** grup sekaligus | Satu node menggantikan 10+ node `Set <Group> Quality`, lebih sulit salah | Grup mahal seperti texture/effects tetap High |
| **Apply Settings (Non-Resolution)** | Menerapkan nilai ke runtime | Tanpa ini, nilai hanya tersimpan di objek, belum dipakai renderer | Tidak ada perubahan yang terlihat |
| **Save Settings** | Menulis ke `GameUserSettings.ini` | Supaya pilihan Low bertahan saat game dibuka lagi | Setiap launch kembali ke High |
| **Set Anti Aliasing Quality** (opsional) | Menimpa grup AA setelah Overall | Berguna kalau ingin FXAA tetap menyala meski grup lain Low | AA mengikuti Overall (boleh juga) |

Kenapa **tidak** memakai `Event Tick` untuk monitoring quality? Karena Tick dipanggil 30–60×/detik
dan di i5-3470 tanpa HT setiap pemanggilan Blueprint VM mengurangi budget untuk fisika dan animasi.
Semua pengaturan bersifat sekali saat start → `BeginPlay` sudah cukup.

Kenapa **tidak** menyetel langsung lewat `Console Command` di BeginPlay? Bisa, tetapi string
perintah tidak terikat ke objek settings dan lebih sulit dibaca pemula. Node bertipe jelas lebih
mudah di-debug.

---

## 3. Alur Logika (Flow)

### 3.1 Exec (pin putih)

```
Event BeginPlay
   └─► Get Game User Settings            (pure, tidak punya pin putih)
          └─► Set Overall Scalability Level (Value = 0)
                 └─► Set Anti Aliasing Quality (Value = 0)   [opsional]
                        └─► Apply Settings (Non-Resolution)
                               └─► Save Settings
```

`Get Game User Settings` adalah node **pure** — jangan coba menyambung pin putih ke sana. Sambungkan
`Event BeginPlay` langsung ke `Set Overall Scalability Level`, lalu isi pin `Target` dari Return Value
node pure tersebut.

### 3.2 Data (pin biru)

```
Get Game User Settings.Return Value ──► Set Overall Scalability Level.Target
                                     ──► Set Anti Aliasing Quality.Target
                                     ──► Apply Settings.Target
                                     ──► Save Settings.Target
```

### 3.3 Kapan perubahan terlihat

- **Editor viewport (tidak Play):** tidak berubah. Pakai toolbar editor **Settings → Engine
  Scalability Settings** kalau ingin viewport editor ringan saat kerja.
- **PIE / Standalone / packaged game:** berubah sesuai nilai `sg.*`.
- Cek cepat: buka console (`~`), ketik `sg.TextureQuality` → harus muncul `0` setelah blueprint benar.

---

## 4. Catatan Performa Low-Spec

### 4.1 Prioritas optimasi (urutan paling berdampak)

1. **Matikan fitur yangmustahil di GT 640:** Lumen, Nanite, Virtual Shadow Maps, Ray Tracing,
   Substrate, Virtual Textures, Mesh Distance Fields. (AGENTS.md 2.1 — sudah sebagian benar,
   tetapi `r.VirtualTextures=True` masih perlu diperbaiki.)
2. **Resolution scale:** `r.ScreenPercentage 70` di 1280×720 → internal ~896×504, naik ke 720p
   oleh monitor. Ini penghemat VRAM paling besar tanpa mengubah UI layout.
3. **View distance:** `sg.ViewDistanceQuality 0` + perpendek `r.ViewDistanceScale 0.6`.
4. **Texture:** `sg.TextureQuality 0`, semua tekstur ≤1024², format DXT/BC, 1 material per mesh.
5. **Shadow:** 1 Directional Light, CSM biasa, `sg.ShadowQuality 0`, matikan shadow pada point/spot.
6. **Effects/Foliage:** `sg.EffectsQuality 0`, `sg.FoliageQuality 0`, CPU sprite particle, hindari Niagara GPU sim.
7. **Post-process:** FXAA saja; matikan Motion Blur, Bloom besar, DOF, SSR, LOD Dithering.
8. **Logika:** event-driven, tanpa `Event Tick`, timer interval ≥0.05 kalau terpaksa.

### 4.2 Angka yang dipakai proyek

| Item | Nilai |
|---|---|
| Target frame time | ≤33,3 ms (30 FPS) |
| Game thread | <30 ms |
| Draw thread / RHI | <25 ms |
| VRAM | <900 MB (jangan pernah melewati 1 GB) |
| Resolusi render internal | 70–100% dari 1280×720 |
| Jumlah light berbayang | 1 Directional + maksimal 4–6 shadowless |
| Triangle NPC | ±15k, environment ±50k |

### 4.3 Cara mengukur, bukan menebak

Jalankan PIE/Standalone di 1280×720, lalu bandingkan:
- `stat unit` → kolom **Game**, **Draw**, **GPU**. Yang merah = sumber masalah.
- `stat rhi` → **VRAM usage** dan jumlah draw call.
- Kalau **Game** merah → logika/Blueprint. Kalau **GPU** merah → renderer/quality.

---

## 5. Langkah Praktis

### 5.1 Memperbaiki Level Blueprint `Basic`

Buka level `Basic` → toolbar **Blueprint** → **Open Level Blueprint** → tab **EventGraph**.

Susun ulang `Event BeginPlay` menjadi:

```
Event BeginPlay
  → Get Game User Settings
  → Set Overall Scalability Level   (Value = 0)
  → Apply Settings                  (Non-Resolution = true)
  → Save Settings
```

Simpan node `Set Anti Aliasing Quality` lama sebagai tambahan **setelah** Overall kalau ingin AA
tetap terkunci 0. Hapus 3 node lama (`Set Shading Quality`, `Set Shadow Quality`, dan `Set Anti
Aliasing Quality`) bila ingin versi paling sederhana.

Compile → Save. Uji di **Standalone Game** atau PIE **New Editor Window**, bukan viewport editor.

### 5.2 Engine Scalability Settings di editor

Toolbar editor → **Settings** (atau ikon gerigi dekat viewport) → **Engine Scalability Settings** →
pilih **Low**. Ini hanya membuat editor ringan saat kamu bekerja; tidak mengubah game build.

### 5.3 Menampilkan FPS (wajib dikuasai)

**Cara cepat (console, saat PIE/Standalone):**
1. Tekan tombol **`~`** (tilde) atau **`Tab`** di PIE.
2. Ketik lalu Enter:
   - `stat fps` — FPS + frame time (ms).
   - `stat unit` — Game / Draw / GPU per thread. **Paling penting.**
   - `stat unitgraph` — grafik thread real-time.
   - `stat rhi` — draw call, triangle, VRAM texture.
   - `stat scenerendering` — biaya render per kategori.
3. Matikan dengan mengetik ulang perintah yang sama, atau `stat none`.

**Cara permanen di game (UMG, untuk build debugging):**
- Buat `WBP_DebugOverlay` di `Content/UI/` dengan satu `TextBlock`.
- Di **Event BeginPlay**, `Set Timer by Function Name` → `UpdateFPS` interval `0.5` (bukan Tick).
- Di `UpdateFPS`: `Get World Delta Seconds` → `1 / Delta` → `Format Text` → `Set Text`.
- Pasang widget hanya saat `bDebugMode = true` (console command atau cvar), jangan di shipping release.

### 5.4 Profiling lanjutan

| Kebutuhan | Perintah | Hasil |
|---|---|---|
| Trace frame-by-frame | `stat startfile` … `stat stopfile` | `Saved/Profiling/UnrealStats/*.ue4stats`, buka di **Unreal Insights** |
| Ringkasan ringan | `csvprofile start` … `csvprofile stop` | `Saved/Profiling/CSV/*.csv`, buka di Excel |
| Lihat pass GPU mahal | `profilegpu` | GPU Visualizer (DX11 masih didukung) |
| Uji parameter cepat | `sg.ViewDistanceQuality 0`, `r.ScreenPercentage 70` | Berlaku langsung tanpa restart |
| Kunci FPS | `t.MaxFPS 30` | Mengurangi panas & variasi frame, input tetap responsif |

### 5.5 Monitoring untuk monetisasi (tetap ringan)

- Jangan pasang SDK analytics berat di proyek ini. Untuk membuktikan performa, cukup simpan hasil
  `stat unit` / CSV di `Saved/Profiling/` dan sertakan dicatatan rilis.
- Kalau nanti ada IAP/ads: panggil **sekali** dari event (misalnya tombol di menu), jangan dari Tick.
- Simpan telemetry dengan **batch write** (misal sekali per menit), bukan tiap frame.
- UI toko/iklan: satu atlas tekstur ≤1024², satu material, tanpa translucent bertumpuk.
- Sertakan opsi **Graphics = Low/Medium** di menu; baca dari `GameUserSettings` yang sudah disimpan.

### 5.6 Verifikasi lewat console

```
sg.AntiAliasingQuality   → harus 0
sg.ViewDistanceQuality   → harus 0 setelah perbaikan
sg.TextureQuality        → harus 0 setelah perbaikan
sg.EffectsQuality        → harus 0 setelah perbaikan
r.VirtualTextures        → harus 0 (perbaiki DefaultEngine.ini)
stat unit                → Game/Draw/GPU < 33 ms
```

---

## 6. Troubleshooting

| Gejala | Penyebab paling mungkin | Solusi |
|---|---|---|
| Blueprint scalability "tidak ngaruh" | Dilihat di viewport editor, padahal node jalan hanya saat Play | Lihat di PIE/Standalone; atur editor lewat **Engine Scalability Settings** |
| `sg.AntiAliasingQuality` berubah tapi `sg.TextureQuality` tetap 3 | Node lama hanya menyetel 3 grup | Pakai **Set Overall Scalability Level (0)** + Apply + Save |
| Setting kembali High setelah restart | Tidak ada node **Save Settings** | Tambahkan `Save Settings` setelah `Apply Settings` |
| Kamera/game tetap berat walau semua `sg.* = 0` | `r.VirtualTextures=True`, Lumen, atau resolusi 100% masih aktif | Perbaiki `DefaultEngine.ini`, set `r.ScreenPercentage 70` |
| `stat fps` tidak muncul | Console tertutup atau fokus di widget | Tekan `~`, klik viewport game, ketik ulang |
| FPS naik tapi terasainput lag | VSync aktif atau `t.MaxFPS` terlalu rendah | Matikan VSync, pakai `t.MaxFPS 30` tanpa VSync |
| Angka `stat unit` Game merah | Blueprint Tick / timer terlalu sering / AI aktif banyak | Cari `Event Tick`, ganti ke event/timer, kurangi AI aktif |
| Angka GPU merah | Shader/tekstur/post-process berat | Turunkan `r.ScreenPercentage`, matikan post-process, cek `profilegpu` |
| VRAM mendekati 1 GB | Tekstur >1024² atau banyak material unik | Kompres tekstur, gabungkan material, hapus VT |

---

## 7. Checklist Definition of Done

- [ ] `DefaultEngine.ini`: DX11/SM5, Lumen/Nanite/VSM/RT/Substrate/Mesh Distance Fields **mati**.
- [ ] `r.VirtualTextures=False`, `bEnableVirtualTextureOpacityMask=False`.
- [ ] `r.AntiAliasingMethod=1` (FXAA), `r.TemporalAA.Upsampling=False`.
- [ ] Level Blueprint `Basic` memakai **Set Overall Scalability Level (0) → Apply Settings → Save Settings**.
- [ ] Semua `sg.*` penting bernilai `0` saat PIE/Standalone (verifikasi via console).
- [ ] `stat unit` di 1280×720 menunjukkan Game/Draw/GPU < 33 ms.
- [ ] `stat rhi` menunjukkan VRAM < 900 MB.
- [ ] Tidak ada `Event Tick` baru; timer interval ≥0.05 bila terpaksa.
- [ ] Uji di **Standalone Game**, bukan hanya editor viewport.
- [ ] FPS overlay hanya aktif di build debugging / opsi debug, tidak mengganggu rilis.
- [ ] Telemetry/monetisasi ditulis per event atau batch, bukan per frame.
- [ ] Dokumen ini diperbarui bila ada nilai baru hasil tuning.

---

## 8. Roadmap ke 60 FPS Stabil (setelah baseline 45 FPS)

### 8.1 Baseline hasil tuning pertama (2026-12-07)

Diambil dari `stat unit` / `stat rhi`, PIE 1280×720:

| Metrik | Nilai | Target 60 FPS | Status |
|---|---|---|---|
| FPS | 45,49 | 60 | ⚠️ kurang ~24% |
| Frame time | 21,98 ms | ≤16,67 ms | ⚠️ perlu buang ~5,3 ms |
| Game | 21,98 ms | <16 ms | ⚠️ |
| Draw | 20,09 ms | <16 ms | ⚠️ |
| GPU Time | 21,71 ms | <16 ms | ⚠️ |
| Draws | 193 | <100 | ⚠️ tinggi untuk barebone |
| Prims | 191,1 K | <150 K | ⚠️ |
| VRAM | 302 MB / 445 MB | <900 MB | ✅ aman |
| RenderRes | 99,9% (1279×722) | 70–80% | ⚠️ masih full res |

Kesimpulan: **bukan VRAM yang masalah**, melainkan fill-rate GPU + CPU draw call. Game, Draw, dan
GPU semua berada di ~21 ms → perlu turun ~5 ms secara merata.

### 8.2 Urutan percobaan (dari paling murah ke paling mahal)

1. **Turunkan resolusi internal:** `r.ScreenPercentage 80` (atau 70).
   - 80% = 64% piksel → GPU time berpotensi turun dari ~21,7 ms ke ~14–18 ms.
   - Ini satu perubahan paling menjanjikan untuk menyentuh 60 FPS.
   - Simpan permanen: `r.ScreenPercentage.Default=80` di `Config/DefaultEngine.ini`.
2. **Matikan grup yang masih High.** Cek lagi: `sg.PostProcessQuality` dan `sg.FoliageQuality`
   masih `3` walau grup lain sudah `0`. Tambahkan node `Set Post Process Quality (0)` dan
   `Set Foliage Quality (0)` sebelum `Apply Settings`, atau ketik di console saat uji:
   `sg.PostProcessQuality 0`, `sg.FoliageQuality 0`.
3. **Kurangi draw call level.** Actor di `Basic` saat ini: DirectionalLight, SkyAtmosphere,
   SkyLight, **ExponentialHeightFog**, **VolumetricCloud**, PlayerStart, SM_SkySphere, Floor,
   MCP_TestCube (sisa tes MCP), dan Manny_Unreal_Engine_5.
   - Nonaktifkan/del **VolumetricCloud** — raymarch full-screen ini paling mahal dan dilarang
     oleh `AGENTS.md` 2.1 (*Volumetric Fog berat / Heterogeneous Volumes*).
   - Pertimbangkan matikan `ExponentialHeightFog` atau turunkan density-nya.
   - Hapus `MCP_TestCube` (bukan aset game, hanya artefak tes).
4. **Uji di Standalone Game, bukan PIE editor.** Overhead editor ikut membebani Game thread.
   `stat unit` di Standalone biasanya lebih rendah 2–5 ms.
5. **Batasi FPS hanya setelah stabil:** `t.MaxFPS 60` supaya frame konsisten dan tidak panas.
   Jangan dipakai untuk "menutupi" fetch yang belum 60.

### 8.3 Protokol uji 60 FPS

1. Simpan config → restart editor (cvars dari `.ini` dimuat saat start).
2. Buka `Basic` → **Standalone Game** pada 1280×720.
3. `~` → `stat unit` + `stat rhi` + `stat scenerendering`.
4. Catat tiga angka: **Game, Draw, GPU**. Target semua < 16,67 ms.
5. Kalau GPU masih tertinggi → turunkan `r.ScreenPercentage` ke 70 atau matikan cloud/fog.
6. Kalau Game/Draw tertinggi → kurangi actor, light berbayang, dan komponen blueprint.
7. Ulangi sampai 3 menit berturut-turut tidak turun di bawah 58 FPS.

### 8.4 Realita untuk proyek barebone

60 FPS stabil **sangat mungkin** di tahap ini karena VRAM baru terpakai ~300 MB dan belum ada AI,
combat, animasi kompleks, atau UI. Yang perlu dijaga: jangan sampai fitur Milestone 2–7
menambah draw call atau memakai fitur terlarang. Setiap sistem baru wajib diuji ulang dengan
protokol di 8.3 dan hasilnya dicatat di sini.

---

## Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-07 | Dokumen dibuat. Menjelaskan 3 lapisan scalability, alasan Level Blueprint terasa tidak berpengaruh (cakupan 3 grup saja + hanya runtime), status cvars hasil inspeksi MCP, cara `stat fps`/`stat unit`/`stat startfile`/`csvprofile`, dan panduan monitoring ringan untuk monetisasi. |
| 2026-12-07 | Setelah user memperbarui Level Blueprint dan mematikan Virtual Textures: FPS naik 15 → 45–50. Ditambahkan Bagian 8 (baseline `stat unit`, target 60 FPS, urutan `r.ScreenPercentage 80`, `sg.PostProcessQuality/FoliageQuality 0`, hapus VolumetricCloud/MCP_TestCube, dan protokol uji Standalone). |

### Langkah berikutnya

1. Perbaiki `r.VirtualTextures=True` → `False` di `DefaultEngine.ini` (perlu konfirmasi).
2. Ganti 3 node scalability di Level Blueprint dengan `Set Overall Scalability Level` + `Save Settings`.
3. Ulangi `stat unit` di 1280×720 dan catat angkanya di sini.
