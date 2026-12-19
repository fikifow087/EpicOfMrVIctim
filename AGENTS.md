# AGENTS.md — Pedoman Utama Proyek *EpicOfMrVictim*

> Dokumen ini adalah **hukum tertinggi** proyek. Setiap agen AI (termasuk Buffy/Codebuff), dan setiap
> kontributor manusia, **wajib** membaca dan mematuhi aturan di sini sebelum menyentuh aset, Blueprint,
> config, atau dokumentasi.
>
> Terakhir diperbarui: Milestone 1 (Sistem Third Person Dasar).

---

## 1. Identitas & Tujuan Proyek

| Item | Detail |
|---|---|
| Nama proyek | **EpicOfMrVictim** |
| Genre | Action RPG bergaya **Souls-like** (stamina, lock-on, serangan berbobot, checkpoint) |
| Engine | **Unreal Engine 5.9** |
| Bahasa | **100% Blueprint** — TIDAK ADA C++ |
| Target rilis | Game single-player PC, build **Windows DX11 / SM5** |
| Cara kerja | Editor diotomasi/diinspeksi lewat **MCP** (`unreal-mcp`, `http://127.0.0.1:8000/mcp`) |
| Level kerja saat ini | Milestone 1 — Third Person Character Dasar |

**Visi gameplay:** pertarungan lambat dan disengaja (deliberate), stamina sebagai sumber daya utama,
musuh yang bisa dibaca telegraph-nya, dan eksplorasi level yang saling terhubung.

---

## 2. Target Hardware & Aturan Performa (WAJIB)

Proyek ini **harus** berjalan di PC low-spec berikut, dan semua keputusan teknis diuji terhadap
spesifikasi ini — bukan terhadap PC mahal milik developer.

| Komponen | Spesifikasi | Konsekuensi teknis |
|---|---|---|
| CPU | Intel Core i5-3470 (4 core / 4 thread, 3.2 GHz, tanpa HT) | Maksimal 4 worker thread; hindari pekerjaan per-frame berat, animasi kompleks, dan puluhan AI aktif sekaligus |
| GPU | NVIDIA GeForce GT 640, VRAM **1 GB**, **DirectX 11 / Shader Model 5** | **Tidak bisa** DX12/SM6. Tidak ada compute modern. Budget VRAM ketat: 1–2 material per objek, tekstur maks 1024² |
| RAM | Asumsi 8 GB | Level kecil, world partition minimal, hindari streaming agresif |
| Target FPS | **30 FPS stabil** di 1280×720 (upscale bila perlu) | Semua fitur dinilai dari "apakah 30 FPS tetap tercapai?" |

### 2.1 Larangan keras (JANGAN diaktifkan)

1. **Lumen** (Dynamic Global Illumination & Reflections) → pakai *None* + lighting di-bake.
2. **Nanite** → pakai Static Mesh LOD biasa.
3. **Virtual Shadow Maps** → pakai Cascade Shadow Maps (CSM) biasa.
4. **Ray Tracing / Path Tracing / Hardware Ray Tracing**.
5. **Substrate** material system.
6. **Virtual Textures (VT/RVT)** dan **Mesh Distance Fields** (boros memori & build time).
7. **Volumetric Fog berat**, **Heterogeneous Volumes**, **MegaLights**.
8. **Temporal Super Resolution (TSR)** → pakai FXAA atau tanpa AA.
9. **World Partition + Data Layers** untuk level kecil (tambah overhead, tidak perlu).
10. Post-process mahal: Motion Blur, Bloom besar, DOF, Screen Space Reflections, LOD Dithering.

### 2.2 Konfigurasi renderer yang sudah diterapkan

`Config/DefaultEngine.ini` sudah disetel ke jalur DX11/SM5 (lihat `[/Script/WindowsTargetPlatform.WindowsTargetSettings]`
dan `[/Script/Engine.RendererSettings]`):

- `DefaultGraphicsRHI=DefaultGraphicsRHI_DX11`, `+D3D11TargetedShaderFormats=PCD3D_SM5`
- `r.DynamicGlobalIlluminationMethod=0`, `r.ReflectionMethod=0`, `r.Lumen.HardwareRayTracing=False`
- `r.Nanite.ProjectEnabled=False`, `r.Shadow.Virtual.Enable=0`
- `r.RayTracing=False`, `r.PathTracing=False`, `r.Substrate=False`
- `r.AllowStaticLighting=True`, `r.GenerateMeshDistanceFields=False`
- `r.AntiAliasingMethod=1` (FXAA), `r.TemporalAA.Upsampling=False`, AO default dimatikan

**Aturan:** agen tidak boleh "mengembalikan" setting ini ke default DX12 hanya karena editor
menawarkan/menulis ulang nilainya. Jika editor menulis ulang, perbaiki `.ini` dan catat di log
pembelajaran.

### 2.3 Aturan konten hemat memori

- Tekstur maksimal **1024×1024** (hero 2048 hanya bila benar-benar perlu), format DXT/BC.
- Material: **1 material per mesh**, maksimal 2–3 texture sample; hindari translucent bertumpuk.
- Static Mesh: LOD eksplisit (LOD0 → LOD3), triangle budget NPC ±15k, environment ±50k.
- Cahaya: **1 Directional Light (Movable/Stationary)** + maksimal 4–6 point/spot light *shadowless* per ruang.
- Skeletal Mesh: maksimal 4 bone influence, LOD skeletal aktif.
- Partikel: CPU particle / sprite, hindari GPU sim & ribbon berat.

---

## 3. Aturan Arsitektur Blueprint

Ini bukan preferensi gaya — ini syarat agar 30 FPS tercapai di i5-3470.

1. **Dilarang `Event Tick`** kecuali benar-benar tidak ada alternatif (wajib diberi komentar alasan +
   `Set Tick Interval` ≥ 0.05 dan `bStartWithTickEnabled` diatur). Semua sistem memakai:
   - **Event** (BeginPlay, overlap, input, anim notify, delegate)
   - **Timer** (`Set Timer by Function Name` / `Set Timer by Event`)
   - **Timeline** hanya untuk durasi pendek & terbatas
2. **Event-Driven & modular.** Setiap perilaku mandiri menjadi **Actor Component** (mis.
   `BPAC_Stamina`, `BPAC_LockOn`, `BPAC_Health`), bukan tumpukan node di Character.
3. **Blueprint Interface** untuk komunikasi antar-aktor (Damageable, Interactable, LockOnTarget).
   Jangan `Cast` berlebihan; cast sekali di awal dan simpan referensi.
4. **Event Dispatcher** untuk broadcast (mis. `OnHealthChanged`) ke UI — UI tidak boleh polling.
5. **Blueprint Function Library** untuk perhitungan yang dipakai berulang (damage, curve).
6. **Satu fungsi = satu tugas**, diberi nama jelas & komentar. Graph Character maksimal ±150 node.
7. **Data-driven:** angka gameplay (HP, damage, stamina cost) disimpan di **Data Table / Data Asset**,
   bukan di-hardcode dalam graph.
8. Semua node wajib **di-comment** per kelompok logika (Comment Box berjudul).
9. Animasi: gunakan **Anim Blueprint + State Machine / Blend Space**, bukan menggerakkan mesh per frame.
10. Perpindahan berat (spawn massal, generate level) → **Async / Timer**, jangan di BeginPlay besar.

---

## 4. Standar Penamaan Aset (Unreal Convention)

Format: `Prefix_NamaDeskriptif_Varian`. Tanpa spasi, tanpa huruf kecil di awal kata.

| Tipe aset | Prefix | Contoh |
|---|---|---|
| Blueprint Actor/Character/GameMode | `BP_` | `BP_MrVictim`, `BP_GameMode_Souls` |
| Blueprint Actor Component | `BPAC_` | `BPAC_StaminaComponent` |
| Blueprint Interface | `BPI_` | `BPI_Damageable` |
| Blueprint Function Library | `BPFL_` | `BPFL_CombatMath` |
| Widget Blueprint | `WBP_` | `WBP_HealthBar` |
| Enhanced Input Action | `IA_` | `IA_Move`, `IA_Look` |
| Input Mapping Context | `IMC_` | `IMC_Default` |
| Anim Blueprint | `ABP_` | `ABP_MrVictim` |
| Anim Montage / Sequence | `AM_` / `AS_` | `AM_Attack_Light_01` |
| Blend Space | `BS_` | `BS_Locomotion` |
| Static Mesh | `SM_` | `SM_RuinPillar_01` |
| Skeletal Mesh | `SK_` | `SK_MrVictim` |
| Material / Instance | `M_` / `MI_` | `M_Rock`, `MI_Rock_Mossy` |
| Texture | `T_` | `T_Rock_Albedo` |
| Data Table / Data Asset | `DT_` / `DA_` | `DT_Weapons`, `DA_PlayerStats` |
| Enum / Struct | `E_` / `S_` | `E_CombatState`, `S_DamageInfo` |
| Sound Cue / Wave | `SC_` / `SW_` | `SC_SwordSwing` |
| Level / Map | `L_` | `L_TutorialCrypt` |

**Struktur folder `Content/`** (sesuai struktur Content Browser saat ini; folder tambahan seperti `Components/`, `Interfaces/`, `Input/`, `Data/`, `UI/`, `Materials/`, `Meshes/`, `Audio/`, `VFX/` dibuat saat sistemnya mulai dikerjakan):

```
Content/
├── 3D_Model/
│   └── Characters/  (SK_, ABP_, BS_, AM_ untuk karakter)
├── Blueprints/      (BP_ actor, GameMode, PlayerController)
└── Levels/          (L_)
```

---

## 5. Alur Kerja MCP

- Server: `unreal-mcp` di `http://127.0.0.1:8000/mcp` (terdaftar di `.mcp.json`).
- MCP dipakai untuk **inspeksi** (baca isi level/aktor/aset, statistik) dan **otomasi** (jalankan
  Python editor, buat/ubah aset).
- **Selalu** inspeksi kondisi editor sebelum mengubah: cek apakah editor sedang berjalan, apakah aset
  yang dituju ada, dan apakah ada perubahan belum tersimpan.
- Operasi MCP yang destruktif (hapus aset, overwrite Blueprint, ubah config global) hanya dilakukan
  setelah dikonfirmasi atau setelah dipastikan itu bagian dari tugas.
- Setelah operasi MCP, **verifikasi** hasilnya (baca ulang aset / cek log) dan catat di dokumentasi.
- Jika MCP mati/tidak terhubung: jangan mengklaim sudah membuat aset. Berikan instruksi manual
  langkah-demi-langkah (menu & panel UE) dan tandai status "manual".

---

## 6. Aturan Dokumentasi (WAJIB SETIAP SELESAI MEMBUAT SISTEM)

Setiap kali sebuah sistem/fitur dibuat **atau** diubah secara berarti, buat/perbarui file:

```
Dokumentasi/Pembelajaran Sistem <Nama Sistem>.md
```

Contoh: `Pembelajaran Sistem Third Person.md`, `Pembelajaran Sistem Stamina.md`.

**Isi wajib** (karena pemilik proyek adalah pemula Blueprint):

1. **Konsep Dasar** — apa fungsi sistem ini dalam game Souls-like, dan hasil akhir yang bisa dilihat.
2. **Alasan Pemilihan Node ("The Why")** — mengapa node/komponen ini dipilih; apa yang rusak/hilang
   jika memakai alternatif.
3. **Alur Logika (Flow)** — urutan eksekusi pin putih (exec), alur data (pin berwarna), dan mengapa
   urutannya harus begitu.
4. **Catatan Performa Low-Spec** — mengapa cara ini aman untuk GT 640 / i5-3470.
5. **Langkah Praktis** — letak menu/panel di editor, nama aset persis, nilai default yang dipakai.
6. **Troubleshooting** — gejala umum + penyebab + solusi.
7. **Checklist Definition of Done** — apa yang harus terlihat saat berhasil.

**Definition of Done dokumentasi:** file ada di folder `Dokumentasi/`, memuat 7 bagian di atas, dan
menuangkan semua aset/nilai baru yang dipakai sistem tersebut.

Format nama file pembelajaran: `Pembelajaran Sistem <Nama Sistem>.md` (spasi, bukan underscore).

---

## 7. Roadmap Milestone

| # | Milestone | Status |
|---|---|---|
| 1 | **Third Person Character Dasar** (Capsule, Mesh, SpringArm, Camera, Movement, Enhanced Input Move+Look) | 🚧 Sedang dikerjakan |
| 2 | Locomotion Souls-like: sprint, dodge roll, jump/fall, stamina dasar | ⬜ Belum |
| 3 | Sistem Stamina + Health (Actor Component, event-driven) | ⬜ Belum |
| 4 | Combat dasar: light attack, hit detection, damage interface, hit reaction | ⬜ Belum |
| 5 | Lock-on target + kamera combat | ⬜ Belum |
| 6 | Musuh dasar (AI Behavior Tree ringan) + death/respawn + checkpoint (bonfire) | ⬜ Belum |
| 7 | UI (health/stamina bar), save game, menu pause | ⬜ Belum |

Aturan: **jangan melompati milestone**. Setiap milestone selesai → dokumentasi + commit.

---

## 8. Definition of Done (setiap perubahan)

- [ ] Tidak ada `Event Tick` baru tanpa alasan tertulis.
- [ ] Semua aset baru mengikuti standar penamaan & folder di Bagian 4.
- [ ] Tidak ada fitur berat Bagian 2.1 yang aktif.
- [ ] Sudah diuji di **PIE dengan resolusi 1280×720** dan terasa ≥30 FPS.
- [ ] File `Dokumentasi/Pembelajaran Sistem <Nama>.md` dibuat/diperbarui lengkap 7 bagian.
- [ ] Perubahan dicatat di bagian "Catatan Perubahan" pada dokumen pembelajaran terkait.
- [ ] Judul & deskripsi commit disiapkan (Bagian 10).

---

## 9. Larangan Umum

- ❌ Menambah C++ / plugin berat (Chaos Cloth, MetaHuman, Water, Niagara Fluids besar).
- ❌ Mengubah target platform ke DX12/SM6 atau menyalakan Lumen "sementara".
- ❌ Menaruh logika gameplay di Level Blueprint (kecuali trigger level-spesifik).
- ❌ Hardcode angka balancing di graph (pakai Data Table/Data Asset).
- ❌ Menghapus/menimpa aset tanpa konfirmasi.
- ❌ Mengklaim sesuatu "sudah berjalan" tanpa bukti PIE/log.

---

## 10. Format Commit (WAJIB setiap perubahan)

Setiap kali ada permintaan untuk **mengubah, memperbaiki, atau menambahkan** sesuatu, akhiri jawaban dengan **judul commit** dan **deskripsi commit** siap copy-paste (dalam code block), karena commit dilakukan manual oleh pemilik proyek.

**Judul commit** (satu baris, maks ±72 karakter):

```
<tipe>: <ringkasan singkat>
```

| Tipe | Dipakai untuk |
|---|---|
| `feat` | fitur/sistem baru |
| `fix` | perbaikan bug |
| `docs` | dokumentasi saja |
| `refactor` | ubah struktur tanpa ubah perilaku |
| `perf` | optimasi performa |
| `test` | uji coba |
| `chore` | config, aset, pembersihan |

**Deskripsi commit** wajib memuat:

- ringkasan apa yang diubah (bullet),
- aset/file yang tersentuh (path persis),
- status uji: `compile bersih`, `PIE 2 pemain`, atau `belum diuji`.

Contoh:

```
feat: jadikan dodge roll server-authoritative

- Pindahkan start/chain/timer roll ke SRV_RequestRoll di server
- Putar montage roll dan chain lewat event Multicast
- Batasi anim notify roll dan FinishRoll dengan Has Authority

Aset: MrVictim_BP_C, Anim_Player_Rolling_ANotify
Uji: compile bersih, PIE 2 pemain (host + client)
```

Aturan:

- Tulis judul dan deskripsi dalam **bahasa Indonesia**. Istilah teknis (nama node, class, dan nama aset) tetap apa adanya.
- Jangan menulis "sudah diuji" jika belum benar-benar diuji.
- Sebut nama aset persis seperti di Content Browser.
- Satu commit = satu perubahan logis; kalau pekerjaan besar, pecah jadi beberapa commit.
