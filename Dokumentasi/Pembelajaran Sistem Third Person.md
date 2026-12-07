# Pembelajaran Sistem Third Person

> **Milestone 1 — Sistem Third Person Character Dasar**
> Proyek: *EpicOfMrVictim* · Unreal Engine 5.9 · 100% Blueprint · Target: DX11 / GT 640 (1 GB VRAM) / i5-3470
>
> Dokumen ini bukan sekadar "sambungkan A ke B". Kita akan membedah **kenapa** setiap komponen dan
> node dipilih, **bagaimana** urutan eksekusinya, dan **mengapa** cara ini aman untuk PC low-spec.
>
> Baca sambil membuka editor. Setiap langkah menyebutkan nama panel dan menu persisnya.

---

## Daftar Isi

1. [Konsep Dasar](#1-konsep-dasar)
2. [Hasil Akhir Milestone 1](#2-hasil-akhir-milestone-1)
3. [Peta Aset yang Akan Dibuat](#3-peta-aset-yang-akan-dibuat)
4. [Langkah 1 — Cek Konfigurasi Proyek](#langkah-1--cek-konfigurasi-proyek)
5. [Langkah 2 — Membuat Character Blueprint Kosong](#langkah-2--membuat-character-blueprint-kosong)
6. [Langkah 3 — Menyusun Hierarchy Komponen](#langkah-3--menyusun-hierarchy-komponen)
7. [Langkah 4 — Setup Skeletal Mesh](#langkah-4--setup-skeletal-mesh)
8. [Langkah 5 — Setup SpringArm & Camera](#langkah-5--setup-springarm--camera)
9. [Langkah 6 — Tuning Character Movement (Feel Souls-like)](#langkah-6--tuning-character-movement-feel-souls-like)
10. [Langkah 7 — Membuat Aset Enhanced Input](#langkah-7--membuat-aset-enhanced-input)
11. [Langkah 8 — Graph: Mendaftarkan Mapping Context](#langkah-8--graph-mendaftarkan-mapping-context)
12. [Langkah 9 — Graph: Jalan (Move)](#langkah-9--graph-jalan-move)
13. [Langkah 10 — Graph: Kamera (Look)](#langkah-10--graph-kamera-look)
14. [Langkah 11 — Menjadikan Karakter sebagai Default Pawn](#langkah-11--menjadikan-karakter-sebagai-default-pawn)
15. [Langkah 12 — Uji di PIE](#langkah-12--uji-di-pie)
16. [Bedah Node: "The Why"](#bedah-node-the-why)
17. [Alur Logika: Kenapa Urutannya Begitu](#alur-logika-kenapa-urutannya-begitu)
18. [Catatan Performa Low-Spec](#catatan-performa-low-spec)
19. [Troubleshooting](#troubleshooting)
20. [Checklist Definition of Done](#checklist-definition-of-done)
21. [Catatan Perubahan](#catatan-perubahan)

---

## 1. Konsep Dasar

### 1.1 Apa itu "Third Person Character" dan kenapa ini fondasi Souls-like?

Dalam game Souls-like (Dark Souls, Elden Ring, Lies of P), pemain **melihat karakter dari belakang**
dengan kamera yang bisa diputar bebas. Ini bukan pilihan estetika — ini keputusan desain yang
mempengaruhi seluruh combat:

- **Kamera bebas** membuat pemain bisa mengamati *telegraph* serangan musuh sambil tetap bergerak.
  Inilah inti "read and react" combat Souls-like.
- **Lock-on** (Milestone 5) hanya masuk akal jika kamera sudah bisa berputar mengelilingi karakter.
- **Dodge roll berarah** (Milestone 2) membutuhkan gerakan relatif terhadap kamera, bukan relatif
  terhadap arah hadap karakter — karena itu kamera harus terpisah dari tubuh.
- **Berat dan momentum** (stamina, animasi lambat) terasa hanya jika pergerakan punya akselerasi dan
  deselerasi, bukan bergerak instan.

Jadi Milestone 1 membangun **kerangka saraf** game: tubuh yang bergerak, kamera yang mengamati, dan
input yang menyampaikan niat pemain.

### 1.2 Arsitektur besar yang kita pakai

```
        INPUT (keyboard/mouse)
                │
                ▼
   Enhanced Input (IMC + IA)
                │  event, bukan polling
                ▼
   BP_MrVictim (Character Blueprint)
        ├── CapsuleComponent   → tabrakan & ukuran fisik
        ├── SkeletalMesh       → visual & animasi (nanti)
        ├── SpringArmComponent → "tongkat kamera" yang anti-tembus-dinding
        │      └── CameraComponent → mata pemain
        └── CharacterMovementComponent → fisika gerak, gravitasi, lantai, lompat
                │
                ▼
   Controller (PlayerController) → menyimpan rotasi kamera (Control Rotation)
```

Yang penting dipahami pemula: **Character = tubuh**, **Controller = jiwa/pikiran**. Rotasi kamera
disimpan di Controller, sedangkan tubuh mengikuti atau tidak mengikuti rotasi itu tergantung
pengaturan. Seluruh "rasa" kamera third-person muncul dari pemisahan ini.

---

## 2. Hasil Akhir Milestone 1

Setelah dokumen ini selesai diikuti, di PIE (Play In Editor) kamu bisa:

- [x] Melihat karakter dari belakang (kamera menempel di SpringArm).
- [x] Memutar kamera dengan mouse (yaw kiri-kanan, pitch atas-bawah, dibatasi ±60°).
- [x] Berjalan dengan WASD; karakter **berputar menghadap arah gerak** (bukan strafe).
- [x] Kamera **tidak menembus dinding** (SpringArm collision).
- [x] Kamera sedikit "mengekor" dengan halus (camera lag) → terasa berat, bukan kaku.
- [x] Tidak ada satu pun `Event Tick` di Blueprint.

Yang **belum** ada (dan memang bukan Milestone 1): animasi, lompat, sprint, roll, stamina, combat.

---

## 3. Peta Aset yang Akan Dibuat

| Aset | Tipe | Folder | Fungsi |
|---|---|---|---|
| `BP_MrVictim` | Blueprint Class → Character | `Content/Blueprints/` | Karakter pemain |
| `BP_PlayerController_Souls` | Blueprint Class → Player Controller | `Content/Blueprints/` | Mengarahkan ke camera manager + nanti UI |
| `BP_PlayerCameraManager_Souls` | Blueprint Class → Player Camera Manager | `Content/Blueprints/` | Tempat sebenarnya `View Pitch Min/Max` diset (−60/60) |
| `BP_GameMode_Souls` | Blueprint Class → Game Mode Base | `Content/Blueprints/` | Menentukan pawn default |
| `IA_Move` | Input Action (Axis2D) | `Content/Input/` | WASD |
| `IA_Look` | Input Action (Axis2D) | `Content/Input/` | Mouse / stick kanan |
| `IA_Jump` (opsional) | Input Action (Digital) | `Content/Input/` | Middle Mouse (lompat saat lari) |
| `IMC_Default` | Input Mapping Context | `Content/Input/` | Mengikat IA ke tombol |

> Semua nama mengikuti `AGENTS.md` Bagian 4. Jangan memakai nama seperti `NewBlueprint2`.
>
> **Path aktual di proyek saat ini:** `BP_P_MrVictim` ada di `Content/Blueprints/BP_Characters/`,
> `BP_GM_Souls` di `Content/Blueprints/BP_GameMode/`, `BP_PlayerController_Souls` dan
> `BP_PlayerCameraManager_Souls` di `Content/Blueprints/BP_PlayerController/`, dan seluruh aset input
> di `Content/InputActions/`. Nama di tabel di atas adalah target penamaan `AGENTS.md`; gunakan path
> aktual ini saat membuka aset di editor.
>
> **Basis struktur Content Browser saat ini:** `Content/3D_Model/Characters/` (aset karakter/Skeletal Mesh), `Content/3D_Animations/FIKIFOW_Souls_Locomotions/` (aset animasi locomotion Souls-like), `Content/Blueprints/`, dan `Content/Levels/`. Folder `Content/Input/` dibuat pada Langkah 7 saat mulai membuat aset Enhanced Input.

---

## Langkah 1 — Cek Konfigurasi Proyek

**Kenapa lebih dulu?** Karena GT 640 hanya mendukung DX11/SM5. Jika proyek masih memakai DX12/Lumen,
editor akan terasa lambat dan build akhir bisa gagal berjalan — semua tuning setelahnya jadi menyesatkan.

1. Menu atas: **Edit → Project Settings**.
2. Panel kiri: **Engine → Rendering**.
3. Cek bagian **Lighting**:
   - *Dynamic Global Illumination Method* = **None**
   - *Reflection Method* = **None**
4. Scroll ke bawah, pastikan:
   - *Nanite* (Project Settings → Rendering → Nanite) = **off**
   - *Shadow Map Method* = **Shadow Maps** (bukan Virtual Shadow Maps)
   - *Anti-Aliasing Method* = **FXAA**
   - *Ray Tracing* = off, *Substrate* = off
5. **Project Settings → Platforms → Windows** → *Default RHI* = **DirectX 11**, dan pastikan *Generate Nanite Fallback Meshes* (`bGenerateNaniteFallbackMeshes`) = **True** (wajib di UE 5.9 saat Nanite dimatikan agar tidak muncul warning merah di viewport).
6. Restart editor jika diminta.

Nilai-nilai ini sudah ditulis di `Config/DefaultEngine.ini` oleh Milestone 1. Jika editor menimpa
kembali ke DX12, laporkan — itu bug konfigurasi, bukan preferensi.

> **Catatan:** bila setelah restart editor menampilkan peringatan "SM6 shader format required",
> artinya ada material/aset yang masih memaksa SM6. Hapus/ubah aset itu, jangan naikkan target RHI.

---

## Langkah 2 — Membuat Character Blueprint Kosong

**Kenapa Character, bukan Pawn?** `Character` adalah turunan `Pawn` yang **sudah membawa
`CharacterMovementComponent` dan `CapsuleComponent`**. Komponen itu berisi ribuan baris logika
(fisika jalan, lantai miring, langkah, lompat, gravitasi, jaringan) yang sudah dioptimalkan Epic.
Jika kita mulai dari `Pawn` kosong, kita harus menulis ulang semua itu — mustahil di Blueprint dan
boros performa. Untuk game action third-person, `Character` adalah pilihan standar yang benar.

1. Buka **Content Browser** (panel bawah editor).
2. Masuk ke folder `Content/Blueprints` (buat jika belum ada: klik kanan → **New Folder** → `Blueprints`).
3. Klik kanan di area kosong → **Blueprint Class**.
4. Di dialog *Pick Parent Class*, klik **Character** (ada di daftar All Classes; ketik "Character" di
   kotak pencarian).
5. Beri nama `BP_MrVictim` → Enter.
6. Double-click untuk membuka **Blueprint Editor**.

**Panel yang perlu kamu kenal di Blueprint Editor:**

| Panel | Posisi | Isi |
|---|---|---|
| **Components** | kiri atas | Daftar komponen (Capsule, Mesh, dll.) |
| **My Blueprint** | kiri bawah | Variabel, fungsi, event, macro |
| **Details** | kanan | Properti objek/komponen yang sedang dipilih |
| **Viewport** | tengah | Tampilan 3D karakter |
| **Event Graph** | tab bawah | Tempat node logika |
| **Toolbar** | atas | Compile, Save, Play, Debug |

Di **Event Graph** sudah ada tiga node bawaan: `Event BeginPlay`, `Event ActorBeginOverlap`,
`Event Tick`. **Hapus `Event Tick` dan `Event ActorBeginOverlap`** (klik → Delete). Kita tidak akan
memakainya. Menghapusnya sekarang mencegah kebiasaan buruk "isi logika di Tick".

---

## Langkah 3 — Menyusun Hierarchy Komponen

Klik tab **Viewport**, lalu lihat panel **Components**. Urutan bawaan biasanya:
`DefaultSceneRoot` → `CapsuleComponent` → `ArrowComponent` → `CharacterMesh0` → `CharacterMovement`.

### 3.1 Rename agar rapi

Klik kanan tiap komponen → **Rename**:

| Nama bawaan | Nama baru | Alasan |
|---|---|---|
| `CapsuleComponent` | `Capsule` | Root tabrakan |
| `CharacterMesh0` | `Mesh` | Visual karakter |
| `CharacterMovement` | `CharMove` | Konsisten dengan istilah dokumen |

`ArrowComponent` boleh dihapus (hanya penanda arah di editor, tidak ikut runtime).

### 3.2 Tambah SpringArm dan Camera

1. Di panel **Components**, klik **+ Add** → cari **Spring Arm** → pilih `SpringArmComponent`.
   Komponen baru ini otomatis menjadi child dari komponen yang sedang terpilih. **Pastikan
   parent-nya `Capsule`** (drag di panel Components jika salah).
2. Klik **+ Add** lagi → **Camera** → `CameraComponent`. **Pastikan parent-nya `SpringArm`**
   (drag ke bawah SpringArm bila perlu).

### 3.3 Hierarchy akhir (harus persis seperti ini)

```
BP_MrVictim (Self)
└── Capsule                ← root, pusat tabrakan & titik "kaki" karakter
    ├── Mesh               ← Skeletal Mesh visual
    ├── SpringArm          ← tongkat kamera, mendeteksi dinding
    │   └── Camera         ← pandangan pemain
    └── CharMove           ← komponen gerak (bukan visual, tidak punya transform)
```

**Kenapa Capsule jadi root?** Tabrakan, lantai, dan langkah karakter dihitung dari root. Capsule
adalah bentuk tabrakan termurah (bukan mesh kompleks) dan paling stabil untuk karakter yang bergerak
di tangga/lereng. Jika root-nya Mesh, tabrakan mengikuti bentuk tubuh (mahal + sering tersangkut).

**Kenapa Mesh jadi child Capsule, bukan sebaliknya?** Agar rotasi Capsule (dari sistem gerak) tidak
memaksa mesh ikut memutar secara tidak wajar, dan agar offset visual (turun 89 unit) tidak mengubah
titik tabrakan.

**Kenapa SpringArm ada di antara Capsule dan Camera?** Karena SpringArm adalah satu-satunya komponen
yang bisa "memendek sendiri" ketika ada dinding di belakang karakter. Camera langsung menempel ke
Capsule akan menembus dinding setiap kali pemain mendekat ke tembok — fatal untuk game Souls-like
yang bertarung di koridor sempit.

> **Catatan penting:** Pastikan SpringArm dan Camera **tidak** di-parent ke `Mesh`. Kalau iya, kamera
> akan ikut bergoyang mengikuti animasi tubuh (mual) dan ikut rotasi mesh (−90°) sehingga pandangan
> menyamping.

---

## Langkah 4 — Setup Skeletal Mesh

**Kenapa butuh mesh sekarang, padahal belum ada animasi?** Karena kita perlu memastikan skala,
offset, dan arah hadap benar **sebelum** menulis logika. Memperbaiki ini setelah animasi masuk jauh
lebih merepotkan.

1. Klik komponen **Mesh** di panel Components.
2. Di panel **Details**, bagian **Skeletal Mesh** → dropdown *Skeletal Mesh Asset*.
   - Gunakan skeletal mesh yang tersedia di proyek/template Third Person, atau **Mixamo** yang sudah
     diimpor (format FBX, skala 1.0).
   - Tidak punya aset? Klik **Settings** (ikon gerigi) di pojok kanan Content Browser → centang
     **Show Engine Content**, lalu cari `/Engine/EditorMeshes/SkeletalMesh/...` untuk uji sementara.
3. Set **Transform** komponen Mesh (Details → Transform):
   - **Location** = `X 0, Y 0, Z −89`
   - **Rotation** = `X 0, Y 0, Z −90`
   - **Scale** = `1, 1, 1`

**Kenapa Z = −89?** Capsule memiliki *Half Height* 88, jadi pusat capsule berada 88 unit di atas
kaki. Mesh (yang titik asalnya di antara kedua telapak kaki) harus diturunkan 89 unit agar kakinya
menyentuh lantai. Angka 89 (bukan 88) memberi 1 unit ruang agar tidak "berenang" di lantai.

**Kenapa yaw = −90?** Standar mesh karakter (termasuk Mannequin UE) menghadap **+Y**, sedangkan
Unreal menganggap "depan" sebuah aktor adalah **+X**. Rotasi −90° memutar model agar menghadap +X.

4. Di panel **Details** komponen Mesh, bagian **Animation** → *Animation Mode* = **Use Animation
   Blueprint** (nanti, setelah ABP dibuat). Untuk sekarang biarkan **Use Animation Asset** atau
   **None**; karakter akan T-pose. Itu normal di Milestone 1.
5. Tab **Details** milik **Self** (klik nama `BP_MrVictim` paling atas di Components), bagian
   **Pawn**:
   - *Use Controller Rotation Pitch* = **unchecked**
   - *Use Controller Rotation Yaw* = **unchecked**
   - *Use Controller Rotation Roll* = **unchecked**
   - *Auto Possess Player* = **Disabled** (kita atur lewat GameMode nanti)

**Kenapa ketiga "Use Controller Rotation" dimatikan?** Kalau Yaw dicentang, tubuh akan ikut berputar
setiap kali mouse digerakkan — karakter jadi "berputar di tempat" seperti tank, dan animasi jalan
akan selalu lurus ke depan sambil menyamping (strafe). Souls-like memakai **Orient Rotation to
Movement**: tubuh menghadap arah gerak, kamera bebas. Itu sebabnya Yaw harus mati.

**Kenapa Pitch/Roll juga dimatikan?** Agar tubuh tidak ikut menunduk/miring ketika pemain melihat ke
atas/bawah. Hanya kamera (lewat Controller) yang boleh pitch.

---

## Langkah 5 — Setup SpringArm & Camera

### 5.1 SpringArm

Klik komponen **SpringArm**, atur di panel **Details**:

| Properti | Nilai | Alasan |
|---|---|---|
| **Target Arm Length** | `320` | Jarak kamera ke karakter. Souls-like cenderung dekat (300–400) agar musuh terasa besar & mengancam |
| **Socket Offset** | `X 0, Y 45, Z 65` | Menggeser kamera sedikit ke kanan-atas → karakter tidak menutupi tengah layar (over-the-shoulder) |
| **Target Offset** | `X 0, Y 0, Z 0` | Titik pivot tetap di dada karakter |
| **Use Pawn Control Rotation** | **checked** | SpringArm mengikuti rotasi Controller (mouse) — inilah yang membuat kamera berputar |
| **Enable Camera Lag** | **checked** | Kamera menyusul dengan halus saat bergerak → terasa berbobot |
| **Camera Lag Speed** | `8` | Semakin kecil = semakin "malas"/berat. 8 = lambat tapi responsif |
| **Enable Camera Rotation Lag** | **checked** | Rotasi kamera juga menyusul halus |
| **Camera Rotation Lag Speed** | `12` | Sedikit lebih cepat dari lag posisi agar tidak mual |
| **Camera Collision Test** | **checked** | Mencegah kamera menembus dinding |
| **Probe Size** | `12` | Radius deteksi dinding |
| **Probe Channel** | `Camera` | Channel tabrakan khusus kamera (default) |
| **Do Collision Test** | **checked** | (nama lama: *Do Collision Test*) |

> **WAJIB — jangan sampai terlewat:** `Use Pawn Control Rotation` harus **checked**. Kalau tidak,
> SpringArm memakai rotasi **actor** (bukan Controller). Gejalanya khas: mouse seolah tidak memutar
> kamera, kamera hanya berubah saat karakter berbelok karena berjalan; dan WASD terasa salah arah
> setelah karakter berputar (mis. `D` tampak ke kiri). Ini sudah diverifikasi lewat MCP di proyek ini
> dan diperbaiki dengan menyetel properti itu ke `True` pada `BP_P_MrVictim`.

### 5.2 Camera

Klik komponen **Camera**:

| Properti | Nilai | Alasan |
|---|---|---|
| **Field of View** | `90` | FOV lebar khas action game; 90 nyaman di 16:9 dan tidak terlalu "fisheye" |
| **Relative Location** | `0, 0, 0` | Kamera duduk di ujung SpringArm |
| **Constrain Aspect Ratio** | unchecked | Biar mengikuti rasio jendela |

### 5.3 Batas pitch kamera

Pitch tanpa batas membuat pemain bisa melihat dari bawah tanah atau dari langit. Batasnya **tidak**
ada di Camera, dan di UE 5.9 juga **tidak** ada di `PlayerController`:

- `View Pitch Min` / `View Pitch Max` adalah properti milik **PlayerCameraManager** (terverifikasi
  lewat API: `PlayerCameraManager.view_pitch_min` / `view_pitch_max`).
- Dari `PlayerController` hanya ada pengaturan **Player Camera Manager Class** yang memilih kelas
  manager mana yang dipakai.

Jadi prosedurnya: buat `BP_PlayerCameraManager_Souls`, set `−60/60` di Class Defaults-nya, lalu
pilih kelas itu di `BP_PlayerController_Souls` → lihat Langkah 7.6.

**Kenapa ±60?** Lebih dari 60° membuat kamera menyusup ke tubuh karakter dan lantai; kurang dari 45°
membuat pemain sulit melihat langit-langit/musuh besar.

---

## Langkah 6 — Tuning Character Movement (Feel Souls-like)

Klik komponen **CharMove** (CharacterMovement) → panel **Details**.

### 6.1 Rotasi & orientasi

| Properti | Nilai | Penjelasan |
|---|---|---|
| **Orient Rotation to Movement** | **checked** | Tubuh berputar mengikuti arah gerak |
| **Rotation Rate** | `X 0, Y 0, Z 540` | Kecepatan berputar (derajat/detik). 540 = cepat tapi tidak instan |
| **Use Controller Desired Rotation** | **unchecked** | Jangan dipakai bersamaan dengan Orient Rotation to Movement |

**Kenapa 540 dan bukan 0 atau 1000?** 0 berarti karakter berputar instan (terasa seperti mainan).
1000 berarti terlalu responsif, hilang rasa "berat". 360–720 adalah rentang Souls-like. Mulai dari
540, rasakan, lalu sesuaikan.

### 6.2 Kecepatan & akselerasi

| Properti | Nilai | Alasan |
|---|---|---|
| **Max Walk Speed** | `300` | Jalan santai Souls-like. (Sprint 550 akan ditambahkan di Milestone 2) |
| **Max Accel** (Max Acceleration) | `1400` | Butuh ~0.2 detik untuk kecepatan penuh → terasa berbobot |
| **Braking Deceleration Walking** | `1800` | Berhenti tidak langsung "nempel", ada luncuran kecil |
| **Ground Friction** | `8` | Friksi standar; lebih rendah = licin seperti es |
| **Braking Friction Factor** | `0.5` | Kombinasi dengan friksi untuk deselerasi halus |
| **bUseSeparateBrakingFriction** | unchecked | Biarkan default |

### 6.3 Fisika & lingkungan

| Properti | Nilai | Alasan |
|---|---|---|
| **Gravity Scale** | `1.35` | Gravitasi lebih kuat → lompatan jatuh lebih cepat, terasa berat. Soul-like banget |
| **Jump Z Velocity** | `480` | (meski lompat baru dipakai nanti) cukup untuk lompatan rendah |
| **Air Control** | `0.15` | Kontrol udara sangat kecil → pemain tidak bisa "terbang" mengubah arah |
| **Max Step Height** | `45` | Bisa naik tangga/undakan rendah tanpa tersangkut |
| **Walkable Floor Angle** | `45` | Lereng >45° dianggap tidak bisa dijalani |
| **Max Walk Speed Crouched** | `150` | Untuk roll/crouch nanti |

> **Kenapa angka-angka ini penting untuk Souls-like?** Perasaan "berat" bukan dari animasi saja.
> Akselerasi 1400 + gravitasi 1.35 + air control 0.15 membuat setiap gerakan punya *commitment*:
> pemain harus berpikir sebelum melangkah. Inilah fondasi combat yang adil.

### 6.4 Simpan

Klik **Compile** (toolbar kiri atas) lalu **Save** (Ctrl+S). Jika muncul error, baca pesannya —
biasanya ada properti yang salah tempat, bukan error fatal.

---

## Langkah 7 — Membuat Aset Enhanced Input

**Kenapa Enhanced Input, bukan Input legacy (Axis Mapping lama)?** Input legacy memakai nama string
global (`"MoveForward"`), sulit di-remap, dan tidak mendukung *mapping context* (ganti skema tombol
saat di menu/naik kuda/UI). Enhanced Input memberi: aset nyata (bisa di-rename, di-diff, di-version
control), modifier/modifier per tombol, *trigger* (hold/tap/pressed), dan context stack dengan
prioritas. Untuk Souls-like yang butuh banyak state input (combat vs UI vs lock-on), Enhanced Input
adalah standar UE5.

### 7.1 Buat folder

Content Browser → klik kanan → **New Folder** → `Input`. Di proyek ini `IA_Move` sudah dibuat di
`Content/InputActions/`; tidak apa-apa tetap di sana — yang penting semua aset input dirujuk dari
satu folder yang konsisten.

> **Koreksi UE 5.9 (penting):** editor **Input Action tidak punya panel `Mappings`**. Yang muncul
> hanya panel **Details** (Value Type, Triggers, Modifiers, dll.). Tombol/keyboard **dan modifier per
> tombol** dipetakan di **Input Mapping Context (`IMC_Default`)** — lihat Langkah 7.5. Jadi kalau kamu
> membuka `IA_Move` dan tidak menemukan panel Mappings, itu **normal**, bukan bug dan bukan editor
> yang salah buka.

### 7.2 `IA_Move`

1. Di folder input, klik kanan → **Input → Input Action**. Beri nama `IA_Move`.
2. Double-click `IA_Move`. Di panel **Details**:
   - **Value Type** = `Axis2D (Vector2D)`
   - **Consume Input** = checked
3. Biarkan **Triggers** dan **Modifiers** di aset ini kosong. Keduanya opsional dan (untuk proyek ini)
   akan dipasang per-tombol di `IMC_Default`.
4. Tutup tab `IA_Move`, lalu lanjut ke **7.5 `IMC_Default`** untuk memetakan W/A/S/D.

**Kenapa pakai modifier dan bukan membuat 4 Input Action terpisah?** Karena `Axis2D` menyatukan
W/A/S/D menjadi **satu vektor** `(X, Y)`. Satu event, satu graph, satu nilai — jauh lebih ringan dan
lebih mudah dinormalisasi/di-clamp nanti. Empat Input Action terpisah akan memaksa kita menyimpan 4
boolean dan menghitung arah sendiri. Modifikernya dipasang di IMC, bukan di `IA_Move`.

### 7.3 `IA_Look`

1. Klik kanan → **Input → Input Action** → nama `IA_Look`.
2. **Value Type** = `Axis2D (Vector2D)`.
3. Biarkan Triggers/Modifiers kosong. Tombol `Mouse XY 2D-Axis` dan `Gamepad Right Thumbstick
   2D-Axis` dipetakan di `IMC_Default` (7.5).

**Catatan:** `Mouse XY 2D-Axis` sudah diproses engine menjadi delta gerak (bukan posisi kursor), jadi
tidak perlu mengalikan dengan `Delta Seconds`.

### 7.4 `IA_Jump` (opsional, 2 menit)

Buat `IA_Jump`, **Value Type** = `Digital (bool)`. Tombol `Middle Mouse Button` (dan `Gamepad Left Thumbstick Button` bila perlu)
dipetakan di `IMC_Default` (7.5). **Catatan:** `Space Bar` dicadangkan untuk **Sprint (Hold)** dan **Dodge/Roll (Tap)** ala Dark Souls.

Kita hanya membuat asetnya sekarang; logikanya dipakai di Milestone 2.

### 7.5 `IMC_Default` — di sini semua tombol dipetakan

1. Content Browser → klik kanan → **Input → Input Mapping Context** → nama `IMC_Default`.
2. Double-click `IMC_Default`. Di panel **Details** akan terlihat kategori **Mappings** dengan tombol
   **+** di sebelahnya. Klik **+**, lalu pilih `IA_Move`. Ini membuat satu baris mapping kosong.
3. Klik panah kecil di sisi kiri baris `IA_Move` untuk mengembangkannya. Di dalamnya ada tombol **+**
   untuk menambah *key binding*. Tambahkan satu per satu:

| Tombol | Modifier di baris IMC | Kenapa |
|---|---|---|
| `W` | **Swizzle Input Axis Values** (Order: `YXZ`) | Tombol mentah menghasilkan X=1 (kanan). Swizzle memindahkannya ke Y (depan) |
| `S` | Swizzle (`YXZ`) + **Negate** | Swizzle ke Y, lalu dibalik jadi −1 (mundur) |
| `A` | **Negate** | X = −1 (kiri) |
| `D` | *(tanpa modifier)* | X = +1 (kanan) |
| `Gamepad Left Thumbstick 2D-Axis` | *(tanpa modifier)* | Sudah 2D dan sudah sesuai sumbu |

   Cara cepat memilih key: klik dropdown **None** pada baris → ketik nama tombol, atau klik tombol
   ikon keyboard lalu tekan tombol fisiknya.

   **Catatan `Negate` pada `S` — ini yang sering bikin bingung:** centang X/Y/Z (nilai default)
   **tidak apa-apa**, jangan perlu ada yang di-uncheck. Setelah Swizzle, nilai X dan Z sudah 0,
   jadi negating ketiga sumbu tetap menghasilkan `(0, −1, 0)`. Mencentang Y saja juga benar, tapi
   bukan keharusan. Yang wajib: `A` harus punya `Negate`, `D` tidak.

   **Kapan memang perlu uncheck?** Hanya jika `Negate` dipasang **langsung pada sumbu 2D** yang
   memang terisi, misalnya `Mouse XY 2D-Axis` di `IA_Look` (Langkah 10.2): di situ centang **Y saja**
   agar sumbu X (yaw) tidak ikut terbalik. Kasus `S` berbeda karena Swizzle sudah memindahkan nilai
   ke Y terlebih dahulu.
4. Klik **+** lagi di **Mappings** → pilih `IA_Look`, tambahkan binding:
   - `Mouse XY 2D-Axis` — tanpa modifier (jika pitch terbalik, tambahkan **Negate**, centang **Y** saja).
   - `Gamepad Right Thumbstick 2D-Axis` — tanpa modifier.
5. Klik **+** lagi → pilih `IA_Jump`, tambahkan `Middle Mouse Button`.
6. **Save** (Ctrl+S). Jangan lupa: tidak ada mapping yang "otomatis ikut" dari `IA_Move`; semua key
   harus dibuat satu per satu di IMC.

**Kenapa mapping context terpisah dari Input Action?** Supaya skema tombol bisa diganti tanpa
menyentuh logika: `IMC_Default` untuk gameplay, `IMC_UI` untuk menu (prioritas lebih tinggi, blok
input game), `IMC_Combat` nanti untuk lock-on. Context bisa di-*push*/*pop* saat runtime.

### 7.6 `BP_PlayerController_Souls` + batas pitch

> **Koreksi UE 5.9:** `View Pitch Min/Max` **tidak ditemukan di Class Defaults `PlayerController`**.
> Properti itu milik `PlayerCameraManager`. Kalau kamu membuka `BP_PlayerController_Souls` lalu
> mencari "View Pitch", hasilnya kosong — itu normal. Ikuti prosedur di bawah.

**A. Buat camera manager yang membatasi pitch**

1. Content Browser → `Content/Blueprints` → klik kanan → **Blueprint Class** → klik **All Classes**,
   ketik `PlayerCameraManager` → pilih → nama `BP_PlayerCameraManager_Souls`.
2. Buka Blueprint itu → **Class Defaults** → gunakan kotak **Search** di Details, ketik `View Pitch`.
3. Set:
   - **View Pitch Min** = `−60`
   - **View Pitch Max** = `60`
4. Compile & Save.

**B. Buat PlayerController yang memakai camera manager itu**

1. Content Browser → `Content/Blueprints` → klik kanan → **Blueprint Class** → **Player Controller**
   → nama `BP_PlayerController_Souls`.
2. Buka **Class Defaults** → cari **Player Camera Manager Class** (bisa lewat kotak Search) → set ke
   `BP_PlayerCameraManager_Souls`.
3. Compile & Save. Biarkan Class Defaults `BP_PlayerController_Souls` tanpa `View Pitch` — memang tidak
   ada di sana.

**Kenapa tidak set pitch lewat graph `BeginPlay`?** Bisa saja (`Get Player Camera Manager` → set
properti), tapi itu menambah node dan berjalan saat runtime. Mengatur lewat kelas adalah data murni,
nol biaya, dan lebih mudah di-diff/version control.

---

## Langkah 8 — Graph: Mendaftarkan Mapping Context

Enhanced Input **tidak aktif otomatis**. Context harus didaftarkan ke subsystem milik local player.
Tanpa langkah ini, semua `EnhancedInputAction` tidak akan pernah terpicu — penyebab #1 "kok WASD
tidak jalan".

1. Buka `BP_MrVictim` → tab **Event Graph**.
2. **Jangan langsung mencari `Add Mapping Context` dari ruang kosong** (nanti `Target`-nya menjadi `self` dan tidak akan jalan). Ikuti urutan tarik-kabel berikut dengan **Context Sensitive = ON**:
   - **a. Buat `Get Player Controller` yang benar:**
     - Klik kanan di ruang kosong Event Graph → ketik `Get Player Controller`.
     - **PENTING:** Pilih yang ada di kategori **Game** (di bawah node tertulis `Player Index [0]`), **BUKAN** yang bertuliskan `Target is Player State`!
   - **b. Tarik `Get EnhancedInputLocalPlayerSubsystem`:**
     - Klik dan **tarik kabel dari pin biru `Return Value`** milik `Get Player Controller` ke ruang kosong, lalu lepas.
     - Di menu yang muncul, ketik `Enhanced Input Local Player Subsystem` → pilih **Get EnhancedInputLocalPlayerSubsystem** (pin `Player Controller` otomatis tersambung).
   - **c. Tarik `Add Mapping Context`:**
     - Klik dan **tarik kabel dari pin biru `Return Value`** milik `Get EnhancedInputLocalPlayerSubsystem` ke ruang kosong, lalu lepas.
     - Ketik `Add Mapping Context` → pilih **Add Mapping Context** (pin `Target` otomatis tersambung, bukan `self`).
     - Di node `Add Mapping Context`, ubah **Mapping Context** menjadi `IMC_Default`, biarkan **Priority** = `0`.
   - **d. Sambungkan kabel EXEC (putih):**
     - Tarik kabel putih dari **Event BeginPlay** ke pin putih masuk milik **Add Mapping Context**.

Hasil akhirnya akan persis seperti diagram ini:

**Kabel EXEC (putih) — hanya dua node:**

```
[Event BeginPlay] ──putih──► [Add Mapping Context]
```

**Kabel DATA (biru) — ditarik berurutan dari bawah ke atas:**

```
[Get Player Controller]  (pure, Player Index = 0 — BUKAN Target is Player State)
        │ Return Value
        ▼
[Get EnhancedInputLocalPlayerSubsystem]  ← Target otomatis terisi
        │ Return Value
        ▼
[Add Mapping Context] ← Target otomatis terisi (bukan self)
        ├─ Mapping Context: IMC_Default
        ├─ Priority: 0
        └─ Options: (kosongkan)
```

**Kenapa exec tidak lewat dua node pertama?** `Get Player Controller` dan
`Get EnhancedInputLocalPlayerSubsystem` adalah node **pure** (ikon hijau) — **tidak punya pin exec
putih sama sekali**. Keduanya dievaluasi otomatis saat `Add Mapping Context` dieksekusi dan menarik
nilainya. Jadi sambungkan `Event BeginPlay` **langsung** ke `Add Mapping Context`, lalu isi pin
`Target`-nya dari rantai data di atas. Memaksa menyambung pin putih ke node pure itu mustahil.

**Cara mencari node:** klik kanan di **area graph kosong** (jangan di atas node/pin) → pada kotak
pencarian yang muncul, **matikan `Context Sensitive`** bila masih tercentang → ketik
`getplayercontroller` (tanpa spasi, paling aman).

⚠️ **Pilih varian yang benar:** akan ada beberapa node bernama `Get Player Controller`. Lihat
subtitle di bawah judul node:
- ❌ `Target is Player State` — **jangan dipakai** (punya pin `Target` bertype PlayerState; `Self`
  kamu adalah Character, jadi tidak cocok).
- ✅ `Target is Gameplay Statics` — **yang benar**. Node ini punya pin **`Player Index`** (isi `0`)
      dan `Return Value`, tanpa pin `Target` PlayerState.

Untuk subsystem, ketik `EnhancedInputLocalPlayerSubsystem` dan pilih varian yang menerima
**Player Controller** sebagai input (bukan varian tanpa input).

> **Apa itu `Context Sensitive`?** Filter pada menu pembuatan node (aktif secara default). Saat
> aktif, menu hanya menampilkan node yang **kompatibel dengan konteks saat ini** — misalnya kalau
> kamu menarik pin putih `Event BeginPlay`, hanya node yang punya pin exec yang muncul; node murni
> seperti `Get Player Controller` jadi tersembunyi. Mematikannya menampilkan semua node (termasuk
> yang belum tentu cocok), sehingga lebih mudah mencari node berdasarkan nama. Ini hanya filter UI,
> bukan pengaturan engine — tidak mengubah cara game berjalan.
>
> Kalau kotak pencarian tetap kosong: coba kata kunci tanpa spasi, atau tekan **Ctrl+F** / tombol
> **Find** di toolbar. Pesan *"Graph is not editable"* di panel Details saat graph background dipilih
> adalah normal dan bukan penyebabnya — kotak pencarian yang muncul membuktikan graph bisa diedit.

**Alternatif jika node subsystem tidak muncul:** `Get Player Controller` → `Get Local Player` →
`Get Subsystem` → pilih `EnhancedInputLocalPlayerSubsystem`. Alternatif lain untuk mendapatkan controller
di Character: node **Get Controller** (dari Pawn) lalu cast ke `PlayerController`.

**Kenapa di `BeginPlay`, bukan `Tick` atau `Possessed`?** `BeginPlay` dipanggil sekali saat aktor
mulai hidup, setelah komponen siap. Mendaftarkan context sekali di awal = nol biaya per frame.
`Event Possessed` juga bisa, tapi `BeginPlay` lebih mudah dilacak untuk pemula.

**Kenapa priority 0?** Context dengan prioritas lebih tinggi menang ketika tombol yang sama dipetakan
dua kali. Gameplay kita adalah lapisan dasar (0). UI nanti di atasnya (misal 1) agar bisa menelan
input saat menu terbuka.

**Apa akibat jika lupa `Add Mapping Context`?** Semua tombol diam. Tidak ada error di log, tidak ada
warning — hanya sunyi. Ini jebakan klasik.

Compile & Save.

---

## Langkah 9 — Graph: Jalan (Move)

### 9.1 Tambahkan event

1. Di Event Graph, klik kanan → ketik `IA_Move`.
2. Pilih node **EnhancedInputAction IA_Move** (ikon petir).
3. Node ini punya beberapa pin exec: **Triggered**, **Started**, **Completed**, **Canceled**, dan
   output **Action Value** (Vector2D).

### 9.2 Susun rangkaian

Ikuti urutan tarik-kabel berikut agar tidak bingung saat menyambung pin putih (EXEC) dan pin data:

1. **Sambungkan Input 2D:**
   - Klik kanan di ruang kosong → ketik `Break Vector 2D`.
   - Tarik pin biru **`Action Value`** (`EnhancedInputAction IA_Move`) → ke **`In Vec`** (`Break Vector 2D`).
2. **Buat 2 node `Add Movement Input`:**
   - Klik kanan → ketik `Add Movement Input` (buat 1, lalu tekan `Ctrl + D` untuk menduplikatnya menjadi `#1` dan `#2`).
   - Sambungkan kabel **putih (EXEC)** secara berurutan:
     - `IA_Move` (**`Triggered`**) → `Add Movement Input #1` → `Add Movement Input #2`.
3. **Ambil Arah Datar Kamera (Forward & Right):**
   - Klik kanan di ruang kosong → ketik `Get Control Rotation` (kategori *Pawn*).
   - Tarik pin ungu **`Return Value`** (`Get Control Rotation`) → ketik `Break Rotator`.
   - Klik kanan di ruang kosong → ketik `Make Rotator`.
   - Sambungkan **hanya pin `Z (Yaw)`** dari `Break Rotator` → ke **`Z (Yaw)`** milik `Make Rotator` *(biarkan X dan Y tetap `0` agar karakter tidak mencoba berjalan ke atas/bawah saat kamera mendongak)*.
   - Dari pin ungu **`Return Value`** milik `Make Rotator`, tarik 2 kabel:
     - Kabel 1 → ketik `Get Forward Vector`
     - Kabel 2 → ketik `Get Right Vector`
4. **Sambungkan ke Dua `Add Movement Input`:**
   - **Ke `Add Movement Input #1` (Maju/Mundur):**
     - `Get Forward Vector` (`Return Value`) → **`World Direction`**
     - `Break Vector 2D` (**`Y`**) → **`Scale Value`**
   - **Ke `Add Movement Input #2` (Kiri/Kanan):**
     - `Get Right Vector` (`Return Value`) → **`World Direction`**
     - `Break Vector 2D` (**`X`**) → **`Scale Value`**

```
[EnhancedInputAction IA_Move]
      │ Triggered (putih) ──────────────────────────────────┐
      │ Action Value (biru) ──► [Break Vector 2D]           │
      │                           ├─ Y ──► Scale Value      │
      │                           └─ X ──► Scale Value (#2) │
      ▼                                                     │
[Add Movement Input] #1 ◄───────────────────────────────────┘
      ├─ Target: Self
      ├─ World Direction: [Get Forward Vector] ◄── [Make Rotator (Z=Yaw)] ◄── [Break Rotator] ◄── [Get Control Rotation]
      ├─ Scale Value: Y
      └─ Force: false
      │ (exec lanjut)
      ▼
[Add Movement Input] #2
      ├─ Target: Self
      ├─ World Direction: [Get Right Vector] ◄── (dari Make Rotator yang sama)
      ├─ Scale Value: X
      └─ Force: false
```

**Detail penting:**

- **`Get Actor Forward Vector`** dan **`Get Actor Right Vector`** adalah node *pure* (hijau/biru tanpa
  pin exec). Keduanya mengambil arah hadap aktor dalam ruang dunia.
- **Scale Value** diambil dari hasil **Break Vector 2D**: `Y` untuk maju/mundur, `X` untuk kiri/kanan.
  Ini karena sumbu X dunia = kanan, Y dunia = depan.
- Urutan dua `Add Movement Input` **tidak masalah** karena keduanya **menjumlahkan** vektor, bukan
  saling menimpa. Tetapi tetap sambungkan exec secara berurutan agar jelas dan mudah di-debug.
- Kedua node ini **tidak** butuh `Delta Seconds`: `CharacterMovement` mengalikan sendiri dengan
  delta time di dalam mesin.

### 9.3 Kenapa "Add Movement Input", bukan "Set Actor Location" atau "Add Actor World Offset"?

| Pendekatan | Masalah |
|---|---|
| `Set Actor Location` | Menembus dinding (teleport), mengabaikan lantai & gravitasi, tidak memicu animasi jalan, tidak kompatibel dengan physics |
| `Add Actor World Offset` | Sama: melewati collision sweep dan tidak memperbarui state CharacterMovement |
| **`Add Movement Input`** | **Benar**: meneruskan "niat" ke CharacterMovement, yang lalu melakukan sweep tabrakan, menempel ke lantai, menghitung akselerasi/deselerasi, dan memperbarui `Velocity` & `bIsMoving` untuk animasi |

`Add Movement Input` juga **tidak** memutar karakter secara langsung — rotasi ditangani
`Orient Rotation to Movement` yang kita aktifkan di Langkah 6. Inilah sebabnya hasilnya terasa alami.

### 9.4 Soal kecepatan diagonal

Tanpa normalisasi, menekan W+D menghasilkan vektor `(1, 1)` dengan panjang 1.41 → karakter bergerak
~41% lebih cepat secara diagonal. Template resmi UE membiarkan ini (terasa wajar untuk keyboard).
Jika nanti terasa mengganggu, **jangan** langsung `Normalize` — normalisasi akan merusak input
analog gamepad (stik yang ditekan sedikit akan dianggap penuh). Solusi yang benar (Milestone 2):
`Clamp Vector 2D` dengan panjang maksimum 1, atau `Normalize` hanya bila magnitude > 1.

### 9.5 Compile & Save.

---

## Langkah 10 — Graph: Kamera (Look)

### 10.1 Rangkaian

Ikuti urutan berikut di **Event Graph** `BP_MrVictim` (di area kosong di bawah rangkaian `IA_Move`):

1. **Tambahkan event `IA_Look`:**
   - Klik kanan di ruang kosong → ketik `IA_Look` → pilih **EnhancedInputAction IA_Look** (ikon petir).
2. **Pecah input 2D (X dan Y):**
   - Tarik pin biru **`Action Value`** (`IA_Look`) ke ruang kosong → ketik `Break Vector 2D` → pilih **Break Vector 2D**.
3. **Tambahkan node rotasi kamera (Yaw & Pitch):**
   - Klik kanan di ruang kosong → ketik `Add Controller Yaw Input` → pilih **Add Controller Yaw Input** (kategori *Pawn*).
   - Klik kanan lagi di ruang kosong → ketik `Add Controller Pitch Input` → pilih **Add Controller Pitch Input** (kategori *Pawn*).
4. **Sambungkan kabel putih (EXEC) secara berurutan:**
   - `IA_Look` (**`Triggered`**) → **`Add Controller Yaw Input`** → **`Add Controller Pitch Input`**.
5. **Sambungkan kabel data (hijau):**
   - `Break Vector 2D` (**`X`**) → **`Val`** milik `Add Controller Yaw Input` *(gerak mouse kiri/kanan)*.
   - `Break Vector 2D` (**`Y`**) → **`Val`** milik `Add Controller Pitch Input` *(gerak mouse atas/bawah)*.

```
[EnhancedInputAction IA_Look]
      │ Triggered (putih) ──────────────────────────────────┐
      │ Action Value (biru) ──► [Break Vector 2D]           │
      │                           ├─ X ──► Val (Yaw)        │
      │                           └─ Y ──► Val (Pitch)      │
      ▼                                                     │
[Add Controller Yaw Input] ◄────────────────────────────────┘
      │ (exec lanjut)
      ▼
[Add Controller Pitch Input]
```

**Kenapa `Add Controller Yaw/Pitch Input`, bukan memutar SpringArm langsung?** Karena rotasi kamera
adalah milik **Controller** (Control Rotation). `Add Controller Yaw Input` mengubah rotasi itu, dan
SpringArm yang punya *Use Pawn Control Rotation* akan otomatis mengikuti. Ini membuat:
- Kamera dan karakter tidak "bertengkar" soal rotasi.
- Nanti lock-on (Milestone 5) bisa mengemudikan Control Rotation yang sama.
- Setup multiplayer/possession lain tetap konsisten.

Jika kita memutar SpringArm langsung (`Set Relative Rotation`), Control Rotation tidak berubah,
sehingga `Get Control Rotation` di tempat lain (misal arah serangan, aim) akan salah.

### 10.2 Arah pitch

Bawaan: gerak mouse ke atas menghasilkan pitch positif → kamera melihat ke atas. Jika di komputermu
terasa terbalik, buka `IMC_Default` → pada binding `Mouse XY 2D-Axis` (di bawah `IA_Look`) tambahkan
modifier **Negate**, centang sumbu **Y** saja. Jangan membalik dengan mengalikan −1 di graph — simpan
di mapping agar mudah di-remap pemain.

### 10.3 Compile & Save.

---

## Langkah 11 — Menjadikan Karakter sebagai Default Pawn

Karakter tidak akan muncul kalau game tidak tahu harus men-spawn apa.

1. Buat BP Game Mode Dulu, Content Browser → `Content/Blueprints` → klik kanan → **Blueprint Class** → **Game Mode Base**.
2. Nama `BP_GameMode_Souls`.
3. Buka → **Class Defaults**:
   - **Default Pawn Class** = `BP_MrVictim`
   - **Player Controller Class** = `BP_PlayerController_Souls`
   - **HUD Class** = `HUD` (default, nanti diganti)
4. Compile & Save.
5. Daftarkan sebagai GameMode default: **Edit → Project Settings → Maps & Modes**:
   - *Default GameMode* = `BP_GameMode_Souls`
6. Buka level `Content/Levels/Basic` (saat ini `EditorStartupMap` di `DefaultEngine.ini`).
7. Di level, pastikan ada **Player Start** (drag dari **Place Actors** → *Basic* → **Player Start**),
   diletakkan sedikit di atas lantai, tidak menempel ke dinding.

**Kenapa GameMode, bukan `Auto Possess Player = Player 0` di BP?** Karena `Auto Possess Player`
adalah jalan pintas untuk testing satu level; ia akan bertabrakan dengan sistem spawn GameMode saat
proyek tumbuh (checkpoint, respawn, multiple players). Menaruh di GameMode membuat alur spawn
terpusat dan sesuai arsitektur Souls-like nanti (respawn di bonfire).

---

## Langkah 12 — Uji di PIE

1. Klik **Play** (toolbar, atau Alt+P).
2. Uji daftar ini:

| Uji | Hasil yang diharapkan |
|---|---|
| Gerakkan mouse | Kamera berputar mengelilingi karakter; pitch berhenti di ±60° |
| W / A / S / D | Karakter berjalan dan **berputar menghadap arah gerak** |
| Dekatkan karakter ke dinding, putar kamera | Kamera **memendek**, tidak menembus dinding |
| Lepas tombol | Karakter meluncur sedikit lalu berhenti (bukan berhenti instan) |
| Tekan ` (tilde) → ketik `stat fps` | FPS tampil; target ≥30 di 1280×720 |

3. Jika semua sesuai, **Save All** (Ctrl+Shift+S).

> **Kalau ujian pertama gagal, cek ini dulu sebelum menyalahkan graph input:**
> mouse tidak memutar kamera / kamera hanya berubah saat jalan / `D` terasa ke kiri → buka
> `BP_P_MrVictim` → **SpringArm** → pastikan **Use Pawn Control Rotation = checked**, Compile, lalu
> ulangi PIE. Ini penyebab yang sudah teramati di proyek ini dan diperbaiki lewat MCP.

---

## Bedah Node: "The Why"

Tabel ini menjelaskan setiap komponen & node yang kita pakai, alasan pemilihannya, dan apa yang
hilang jika diganti.

### A. Komponen

| Komponen | Fungsi | Kenapa ini, bukan alternatif | Jika tidak dipakai |
|---|---|---|---|
| **CapsuleComponent** | Bentuk tabrakan karakter (silinder+bola) | Termurah & paling stabil untuk karakter; tidak tersangkut di sudut seperti box; tidak mahal seperti *collision from mesh* | Karakter tersangkut di tangga, tabrakan tidak akurat, atau biaya fisika naik |
| **SkeletalMeshComponent** | Menampilkan mesh beranimasi | Satu-satunya komponen yang bisa memainkan Anim Blueprint | Tidak ada visual/animasi |
| **SpringArmComponent** | Menjaga jarak kamera; memendek saat ada halangan | Satu line trace per frame, sudah built-in, punya lag & probe | Kamera menembus dinding, atau kita harus menulis line trace + interpolasi sendiri (mahal & rumit) |
| **CameraComponent** | Menghasilkan pandangan pemain | Komponen kamera resmi; mendukung FOV, post-process, dan otomatis dipakai `PlayerCameraManager` | Tidak ada viewport pandangan |
| **CharacterMovementComponent** | Fisika gerak: akselerasi, lantai, gravitasi, lompat, step-up | Sudah dioptimalkan Epic & sudah menangani ratusan edge case (lereng, langit-langit, jaringan) | Kita harus menulis ulang fisika karakter di Blueprint → mustahil & sangat lambat |
| **PlayerController** | Menyimpan Control Rotation, input, dan nanti UI | Pemisahan "tubuh vs pikiran" adalah arsitektur standar UE | Rotasi kamera bercampur dengan rotasi tubuh → lock-on & aim jadi kacau |

### B. Node Event Graph

| Node | Jenis | Fungsi | Kenapa dipilih | Akibat jika salah/tidak ada |
|---|---|---|---|---|
| **Event BeginPlay** | Event (exec) | Dipanggil sekali saat aktor mulai | Titik inisialisasi paling murah & deterministik | Context input tidak terdaftar → semua tombol mati |
| **Get Player Controller** | Pure | Mengambil controller pemilik pawn | Dibutuhkan untuk mengakses subsystem input | Tidak bisa menemukan subsystem |
| **Get EnhancedInputLocalPlayerSubsystem** | Pure | Mengambil objek pengelola Enhanced Input milik local player | Hanya subsystem inilah yang bisa menambah Mapping Context | Input Action tidak pernah aktif |
| **Add Mapping Context** | Fungsi (exec) | Mendaftarkan `IMC_Default` ke stack input | Sekali panggil, nol biaya per frame | Tanpa ini, Enhanced Input tidak tahu tombol apa yang dipakai |
| **EnhancedInputAction IA_Move** | Event (exec + data) | Terpicu setiap kali nilai `IA_Move` berubah | Event-driven: hanya dieksekusi saat ada input, bukan setiap frame | Jika memakai Tick + `Get Input Axis`, biaya per frame terus berjalan walau pemain diam |
| **Break Vector 2D** | Pure | Memecah `(X, Y)` jadi dua float | Axis2D menyatukan 4 tombol jadi satu nilai; break memisahkan sumbu | Harus membuat 4 event/boolean terpisah |
| **Get Actor Forward Vector** | Pure | Arah depan aktor (unit vector) | Arah "maju" harus mengikuti hadap karakter, bukan sumbu dunia | Menekan W akan selalu bergerak ke +X dunia, walau karakter menghadap lain |
| **Get Actor Right Vector** | Pure | Arah kanan aktor | Sama, untuk strafe/kiri-kanan | A/D akan salah arah setelah berputar |
| **Add Movement Input** | Fungsi (exec) | Meneruskan niat gerak ke CharacterMovement | Satu-satunya cara yang benar & aman (collision, lantai, akselerasi, animasi) | Memakai Set Actor Location = tembus dinding & tanpa animasi |
| **EnhancedInputAction IA_Look** | Event (exec + data) | Terpicu saat mouse/stick bergerak | Hanya jalan saat ada gerakan | Polling tiap frame membuang CPU di i5-3470 |
| **Add Controller Yaw Input** | Fungsi (exec) | Menambah rotasi horizontal Controller | Control Rotation adalah sumber kebenaran rotasi kamera | Kamera & karakter tidak sinkron; lock-on nanti mustahil |
| **Add Controller Pitch Input** | Fungsi (exec) | Menambah rotasi vertikal Controller | Sama, dan dibatasi oleh ViewPitchMin/Max di PlayerController | Kamera bisa jungkir balik / melihat dari bawah lantai |
| **Event Tick** | — | **TIDAK DIPAKAI** | Semua kebutuhan Milestone 1 bersifat event-driven | Tick kosong pun tetap memanggil fungsi tiap frame; di 4-core tanpa HT ini membuang CPU yang bisa dipakai fisika/animasi |

### C. Properti penting, bukan node

| Properti | Kenapa nilainya begitu |
|---|---|
| **Use Pawn Control Rotation** (SpringArm) | Membuat kamera mengikuti mouse tanpa menulis satu node pun; satu-satunya cara "gratis" |
| **Orient Rotation to Movement** (CharMove) | Tubuh otomatis menghadap arah gerak; animasi jalan jadi benar tanpa node tambahan |
| **Camera Lag** (SpringArm) | Memberi bobot/momentum pada kamera hanya dengan interpolasi internal (sangat murah) |
| **Camera Collision Test** (SpringArm) | Satu line trace/frame — jauh lebih murah daripada menembus dinding lalu memperbaikinya |
| **Max Accel / Braking** (CharMove) | Menentukan "rasa berat"; tanpa ini karakter bergerak seperti puck hoki |
| **View Pitch Min/Max** (PlayerCameraManager) | Membatasi sudut kamera; mencegah glitch visual & motion sickness. Dipilih lewat *Player Camera Manager Class* di PlayerController |

---

## Alur Logika: Kenapa Urutannya Begitu

### 1. Warna pin: putih vs berwarna

- **Pin putih (exec)** = *kapan* sesuatu terjadi. Hanya satu yang berjalan pada satu waktu, berurutan
  dari kiri ke kanan.
- **Pin berwarna (data)** = *nilai* yang mengalir. Tidak "berjalan"; nilainya **ditarik** (pull) saat
  node yang membutuhkannya dieksekusi.

Itu sebabnya `Get Actor Forward Vector` (pure, tanpa exec) bisa diletakkan di mana saja: nilainya
baru diambil ketika `Add Movement Input` berjalan.

### 2. Urutan eksekusi Move

```
Input W ditekan
  → Enhanced Input mengevaluasi modifier (Swizzle/ Negate) → nilai (0, 1)
  → Event IA_Move "Triggered" menyala  ← hanya saat nilai berubah
  → Break Vector 2D → X=0, Y=1
  → Add Movement Input (Forward, scale 1)  → CharacterMovement menambah akselerasi ke depan
  → Add Movement Input (Right, scale 0)    → tidak menambah apa pun
  → Tick CharacterMovement (internal engine) → sweep tabrakan, tempel lantai, update Velocity
  → Orient Rotation to Movement memutar tubuh ke arah Velocity
```

**Kenapa dua Add Movement Input, bukan satu dengan `Make Vector`?** Karena `Add Movement Input`
menerima **arah dunia + skala**. Arah "depan" dan "kanan" adalah dua vektor berbeda yang harus
dikalikan skala masing-masing. Menggabungkannya dengan `Make Vector` akan salah, karena sumbu dunia
(X/Y) bukan sumbu lokal karakter.

### 3. Urutan eksekusi Look

```
Mouse bergerak 5 px
  → IA_Look Triggered → nilai (5, 0)
  → Add Controller Yaw Input (5)   → Control Rotation Yaw bertambah
  → Add Controller Pitch Input (0) → tidak berubah
  → SpringArm (Use Pawn Control Rotation) mengambil Control Rotation → berputar
  → Camera ikut karena child dari SpringArm
```

**Kenapa Yaw dulu, baru Pitch?** Secara teknis tidak wajib (keduanya independen), tetapi urutan ini
membuat graph mudah dibaca dan konsisten dengan cara Control Rotation disimpan. Yang **wajib** adalah
keduanya dipanggil dari event Look yang sama, agar tidak ada frame di mana kursor menggerakkan satu
sumbu saja.

### 4. Mengapa inisialisasi (BeginPlay) harus sebelum input

`Add Mapping Context` harus terjadi sebelum pemain menekan tombol. `BeginPlay` berjalan saat aktor
di-spawn, jauh sebelum frame pertama input diproses. Jika context didaftarkan di Tick atau di event
lain yang lebih lambat, tombol pertama bisa "hilang".

---

## Catatan Performa Low-Spec

| Keputusan | Mengapa aman untuk GT 640 / i5-3470 |
|---|---|
| **Tanpa `Event Tick`** | Tick Blueprint memanggil VM Blueprint setiap frame. Di i5-3470 tanpa Hyper-Threading, VM call per frame mengurangi budget CPU untuk fisika & animasi. Event input hanya berjalan saat ada input (puluhan kali/detik, bukan 60×konstan) |
| **Satu SpringArm + satu Camera** | SpringArm melakukan **1 line trace** per frame (probe tunggal). Ini salah satu trace termurah di engine. Bandingkan dengan 5–10 line trace manual per frame |
| **Camera Lag** | Hanya interpolasi float (beberapa operasi ALU), tidak ada trace tambahan |
| **Capsule sebagai collision** | Bentuk primitif, dihitung di broadphase dengan sangat murah. Menggunakan *complex collision from mesh* akan menambah biaya sweep secara signifikan |
| **CharacterMovement bawaan** | Ditulis dalam C++ dan sudah dioptimalkan (substepping, floor check murah). Menulis ulang di Blueprint akan 10–100× lebih lambat |
| **Enhanced Input** | Event-driven; tidak ada polling. Mapping context di-evaluasi di jalur input engine, bukan di Tick Blueprint |
| **FXAA (bukan TSR/TAA)** | TSR/TAA butuh beberapa render pass + history buffer (VRAM & bandwidth). FXAA satu pass, cocok untuk 1 GB VRAM |
| **Tanpa Lumen/VSM/Nanite** | Ketiganya membutuhkan compute shader modern & memori besar; GT 640 (Kepler, 1 GB) tidak sanggup. DX11/SM5 adalah jalur yang didukung driver-nya |
| **Tidak ada post-process berat** | Motion blur, bloom besar, DOF, SSR semuanya menambah pass layar penuh. Di 720p dengan GT 640, tiap pass layar penuh terasa |
| **Material sederhana** | Satu material per mesh dengan ≤3 texture sample mengurangi draw call & bandwidth — kritis untuk VRAM 1 GB |

**Cara mengukur, bukan menebak:** jalankan PIE di 1280×720, ketik `stat fps` dan `stat unit` di
console (`~`). Jika **Game** thread > 33 ms, masalahnya CPU/Blueprint/logika. Jika **GPU** > 33 ms,
masalahnya renderer. Optimalkan sesuai kolom yang merah, jangan asal menurunkan kualitas.

---

## Troubleshooting

| Gejala | Penyebab paling mungkin | Solusi |
|---|---|---|
| Mouse tidak memutar kamera; kamera hanya berubah saat karakter jalan | **SpringArm `Use Pawn Control Rotation` = false** → kamera mengikuti rotasi actor, bukan Control Rotation | Centang `Use Pawn Control Rotation` di komponen SpringArm, Compile & Save |
| WASD terasa salah arah (mis. `D` ke kiri) setelah karakter berputar | Movement memakai Control Rotation, tapi kamera memakai rotasi actor → dua ruang koordinat berbeda | Sama: aktifkan `Use Pawn Control Rotation` agar kamera dan movement sama-sama pakai Control Rotation |
| Node `Get Player Controller` tidak muncul di pencarian | `Context Sensitive` masih tercentang, klik kanan di atas node, atau kata kunci memakai spasi | Klik kanan di area kosong, matikan `Context Sensitive`, ketik `getplayercontroller` |
| Node `Get Player Controller` punya pin `Target` / tulisan *Target is Player State* | Varian node salah (dari PlayerState) | Pakai varian **Target is Gameplay Statics**, yang punya pin `Player Index = 0` |
| Karakter sama sekali tidak bergerak | `IMC_Default` belum di-*Add Mapping Context*, atau `BP_MrVictim` bukan pawn yang di-spawn | Cek Langkah 8 & 11; pastikan `Default Pawn Class` di GameMode benar |
| Hanya kamera yang bergerak, karakter diam | `Add Movement Input` tidak terhubung ke `Triggered`, atau `World Direction` kosong | Pastikan pin exec dari `Triggered` masuk ke Add Movement Input dan arah vektor terisi |
| A/D bergerak maju/mundur | Sumbu tertukar | Cek modifier `Swizzle Input Axis Values` pada binding W & S di `IMC_Default` (jangan di `IA_Move`) |
| Diagonal terasa lebih cepat | Input `(1,1)` magnitude 1.41 | Normal/Clamp di Milestone 2; jangan pakai `Normalize` global (merusak gamepad) |
| Karakter berputar seperti tank saat mouse digerakkan | *Use Controller Rotation Yaw* tercentang di Self | Matikan (Langkah 4.5) |
| Tubuh ikut menunduk saat melihat ke atas | *Use Controller Rotation Pitch* tercentang | Matikan |
| Kamera di dalam kepala / melihat isi mesh | Mesh Z offset salah, atau Camera ter-parent ke Mesh bukan SpringArm | Set Mesh Z = −89; pindahkan Camera di bawah SpringArm |
| Kamera menembus dinding | *Do Collision Test* / *Camera Collision Test* mati, atau *Probe Channel* salah | Nyalakan, Probe Channel = `Camera` |
| Kamera bergetar hebat | Camera Lag Speed terlalu kecil (mis. 0.5) atau SpringArm ter-parent ke Mesh | Naikkan ke 6–10; perbaiki parent |
| Kamera terbalik atas-bawah | Sumbu Y mouse | Tambah modifier **Negate** (Y) pada binding mouse di `IMC_Default` |
| Pitch tidak berhenti di ±60° | `BP_PlayerCameraManager_Souls` belum dibuat/belum dipilih, atau PlayerController bukan `BP_PlayerController_Souls` | Set `−60/60` di Class Defaults camera manager, lalu pilih kelas itu di *Player Camera Manager Class* & GameMode |
| Karakter menghadap belakang | Mesh yaw bukan −90°, atau orient rotation conflict | Set Mesh yaw −90; matikan `Use Controller Desired Rotation` |
| Muncul peringatan "SM6 shader format required" | Ada material/aset memaksa SM6 | Ubah aset itu; jangan menaikkan RHI |
| PIE sangat lambat walau kosong | Masih DX12/Lumen/TSR | Cek Project Settings → Rendering, restart editor |
| Tombol `Middle Mouse` / `Space` tidak melakukan apa pun | `IA_Jump` dan Sprint/Dodge belum punya logika (memang belum) | Itu benar untuk Milestone 1; diaktifkan di Milestone 2 |
| Spawn di luar level / jatuh terus | Tidak ada `Player Start`, atau Player Start menempel dinding | Tambah/geser Player Start |

---

## Checklist Definition of Done

- [ ] `BP_MrVictim` ada di `Content/Blueprints/` dengan hierarchy Capsule → (Mesh, SpringArm → Camera, CharMove).
- [ ] Mesh Z = −89, yaw = −90, skala 1.
- [ ] SpringArm: Arm Length 320, Socket Offset (0,45,65), Use Pawn Control Rotation ✓, Lag ✓, Collision ✓.
- [ ] Camera FOV 90.
- [ ] CharMove: Max Walk Speed 300, Max Accel 1400, Braking 1800, Ground Friction 8, Orient Rotation to Movement ✓, Rotation Rate Z 540, Gravity 1.35, Air Control 0.15.
- [ ] `IA_Move`, `IA_Look`, `IA_Jump`, `IMC_Default` ada di folder input dengan **modifier per tombol dipasang di `IMC_Default`** (bukan di aset Input Action).
- [ ] `BP_MrVictim` mendaftarkan `IMC_Default` di `BeginPlay`.
- [ ] `BP_PlayerCameraManager_Souls` punya View Pitch Min `−60` / Max `60`, dan dipilih sebagai *Player Camera Manager Class* di `BP_PlayerController_Souls`.
- [ ] `BP_GameMode_Souls` memakai pawn & controller di atas, terdaftar di Project Settings → Maps & Modes.
- [ ] Tidak ada `Event Tick` di Blueprint mana pun.
- [ ] PIE 1280×720 berjalan, WASD + mouse berfungsi, kamera tidak menembus dinding, `stat fps` ≥ 30.
- [ ] Dokumen ini diperbarui bila ada nilai yang diubah saat tuning.

---

## Catatan Perubahan

| Tanggal | Milestone | Perubahan |
|---|---|---|
| 2026-12-06 | 1 | Dokumen dibuat: fondasi third-person (Capsule, Mesh, SpringArm, Camera, CharacterMovement tuning, Enhanced Input Move+Look, GameMode/PlayerController). Konfigurasi renderer proyek dipindah ke DX11/SM5 (Lumen, Nanite, VSM, RT, Substrate, Mesh Distance Fields dimatikan; AA = FXAA; static lighting diaktifkan). |
| 2026-12-07 | 1 | Penyesuaian UE 5.9 & struktur Content Browser: menambahkan catatan `bGenerateNaniteFallbackMeshes=True` di Langkah 1 untuk mencegah warning viewport saat Nanite mati, serta menyelaraskan basis folder `Content/3D_Model/Characters/`, `Content/Blueprints/`, dan `Content/Levels/`. |
| 2026-12-07 | 1 | **Koreksi Langkah 7:** UE 5.9 tidak menyediakan panel `Mappings` di editor Input Action. Semua key binding + modifier (W/A/S/D, Mouse XY, Space) dipindahkan ke panel **Mappings** milik `IMC_Default` (7.5). `IA_Move` cukup berisi `Value Type = Axis2D` dan `Consume Input`. |
| 2026-12-07 | 1 | **Koreksi Langkah 5.3 & 7.6:** `View Pitch Min/Max` bukan properti `PlayerController` melainkan `PlayerCameraManager` (diverifikasi dari API UE 5.9). Ditambahkan aset `BP_PlayerCameraManager_Souls`, dipilih lewat *Player Camera Manager Class* di `BP_PlayerController_Souls`. |
| 2026-12-07 | 1 | **Perbaikan PIE via MCP:** SpringArm `BP_P_MrVictim` memiliki `Use Pawn Control Rotation = False`, menyebabkan mouse tidak memutar kamera dan WASD terasa salah arah (`D` ke kiri). Properti diset `True` lewat `SubobjectDataSubsystem` dan disimpan; diverifikasi di PIE dengan `use_pawn_control_rotation=True`. Dokumen diperbarui dengan gejala & langkah cek cepat. |
| 2026-12-07 | 1 | **Penyesuaian Input & Rencana Locomotion Milestone 2:** `IA_Jump` dipindah ke `Middle Mouse Button` (karena `Space Bar` dicadangkan untuk Sprint Hold & Dodge/Roll Tap ala Dark Souls). Menambahkan referensi folder animasi `/Game/3D_Animations/FIKIFOW_Souls_Locomotions` dan spesifikasi detail Milestone 2 (Walk `ALT+WASD` 1 animasi + disable running, Base/Run speed tuning, Jump saat lari, dan Dodge/Rolling). |

### Langkah berikutnya (Milestone 2)

1. **Anim Blueprint `ABP_MrVictim` + Blend Space 2D (`BS_Locomotion`)** menggunakan aset animasi di `/Game/3D_Animations/FIKIFOW_Souls_Locomotions` (referensi: `Dokumentasi/Nama_pemetaan_blend_space_2d_locomotion_fikifow.md` & `Dokumentasi/Terminologi_Locomotion_AWC.txt`):
   - **Idle:** `Anim_Player_Cowok_Idle`.
   - **Walk (`ALT + WASD`):** hanya menggunakan **1 file animasi** `Anim_Player_Cowok_Jalan_Ke_Depan`. Saat `ALT` ditekan sambil `WASD`, mode Walk aktif dan **menonaktifkan Running** (hold `Space` tidak akan memicu lari selama Walk aktif).
   - **Base Movement (`WASD`) vs Running (`Hold Space + WASD`):** keduanya memakai animasi **Run** 8 arah (`Anim_Player_Cowok_Lari_Ke_Depan`, dll.), dibedakan oleh kecepatan (`Max Walk Speed` lebih pelan agar terasa seperti jalan/jog saat `WASD` saja, dan lebih kencang saat `Hold Space + WASD` agar terasa seperti lari).
2. **Jump (`Versi FInal pake 'Middle Mouse Button' / Untuk Sekarang Development Pake Tombol 'TAB`):** ala Dark Souls, karakter **harus sedang Running** terlebih dahulu baru bisa melompat. Menggunakan animasi `Anim_Player_Mulai_Lompat` dan `Anim_Player_Akhir_Lompat` dari `/Game/3D_Animations/FIKIFOW_Souls_Locomotions`.
3. **Dodge / Rolling (`Tap Space`):** menekan `Space` sekali akan memicu roll ke arah hadap/gerak model menggunakan `Anim_Player_Rolling`.
4. **Normalisasi input diagonal** yang aman untuk gamepad.

> Jangan lupa: setiap sistem baru wajib punya `Dokumentasi/Pembelajaran Sistem <Nama>.md` dengan
> tujuh bagian wajib (lihat `AGENTS.md` Bagian 6).
