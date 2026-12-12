# Pembelajaran Sistem SFX Footsteps

> **Suara langkah kaki natural untuk game Souls-like, berbeda per permukaan.**
> Proyek: *EpicOfMrVictim* · UE 5.9 · 100% Blueprint · Target 30 FPS di GT 640 / i5-3470.
> Aset suara: `/Game/Systems/FIKIFOW_SFX_Footsteps/Footstep_Sounds/` (SoundWave).

---

## CARA BACA DOKUMEN INI

| Label | Artinya |
|---|---|
| ✅ **KERJAKAN** | Langkah tutorial, kerjakan berurutan |
| 🔍 **CEK** | Verifikasi hasil sebelum lanjut |
| ℹ️ **INFO** | Penjelasan saja, tidak perlu dikerjakan |

---

## 0. Peta Aset

Aset suara yang sudah tersedia (semuanya `SoundWave`, one-shot):

| Kelompok | Jumlah | Contoh |
|---|---|---|
| `OneShot_Footsteps_On_Gravel_01..31` | 31 | kerikil / batu |
| `OneShot_Footsteps_On_Bark_And_Leaves_01..38` | 38 | tanah hutan, kulit kayu, dedaunan |
| `OneShot_Footsteps_On_Leaf_Path_01..23` | 23 | jalan setapak berdaun / rumput kering |
| `OneShot_Footsteps_On_Wooden_Bridge_01..09` | 9 | papan kayu |

Aset yang akan kamu buat:

```
Content/Systems/FIKIFOW_SFX_Footsteps/
├── Footstep_Sounds/            (sudah ada)
├── PhysicalMaterials/          PM_Grass, PM_Gravel, PM_LeavesBark, PM_Wood, PM_Stone, PM_Dirt
├── Data/                       S_FootstepSet, BP_FootstepData, DA_FootstepSounds
├── Audio/                      SCA_Footsteps, SCC_Footsteps
└── Notifies/                   AN_Footstep
```

---

## 1. Konsep Dasar

Footstep system menjawab tiga pertanyaan untuk setiap langkah:

1. **KAPAN** kaki menyentuh tanah? → **Anim Notify** di animasi jalan/lari.
2. **DI MANA** kaki menyentuh? → **Get Socket Location** pada tulang kaki + **Line Trace** ke bawah.
3. **SUARA APA** yang diputar? → **Data Asset** yang memetakan *jenis permukaan* → kumpulan sound.

```
Animasi jalan/lari
   └─ AN_Footstep (kiri/kanan)  ── KAPAN
        └─ socket foot_l / foot_r ── DI MANA
             └─ line trace → physical material → surface type
                  └─ DA_FootstepSounds ── SUARA APA
                       └─ random sound + random pitch/volume
                            └─ Play Sound at Location
```

Hasil yang bisa kamu lihat: berjalan di batu → suara batu; pindah ke rumput/daun → suara
daun; di jembatan kayu → suara kayu. Tiap langkah diacak supaya tidak terdengar robotik.

ℹ️ **Kenapa permukaan dibaca dari Physical Material, bukan dari nama mesh?**
Nama mesh bisa berubah-ubah dan satu mesh bisa punya banyak material. Physical Material
adalah data fisik yang menempel langsung di lantai dan bisa diatur per-material.

---

## 2. Alasan Pemilihan Node ("The Why")

| Keputusan | Kenapa | Kalau tidak |
|---|---|---|
| **Anim Notify**, bukan `Event Tick` | Notify hanya jalan saat kaki menyentuh; event-driven sesuai aturan proyek | Tick 60×/detik mengecek kaki terus-menerus, buang CPU |
| **Get Socket Location** (`foot_l`/`foot_r`) | Titik awal trace tepat di kaki, hasil akurat walau badan miring | Trace dari kapsul tengah bisa mengenai lantai yang salah |
| **Line Trace by Channel (Visibility)** | Sederhana, murah, bisa membaca `Phys Material` dari Hit Result | Multi-trace/depan-belakang overkill untuk 1 langkah |
| **Physical Material → Surface Type** | Pemetaan permukaan terpusat di aset, bukan if-else nama mesh | Setiap lantai baru harus ditambah manual di graph |
| **Data Asset (Map)** | Menambah permukaan baru = tambah baris data, tanpa ubah graph | Hardcode di graph melanggar aturan project |
| **Random sound + Random pitch/volume** | Menghilangkan kesan "same sound on repeat" | Langkah terdengar seperti mesin |
| **Play Sound at Location + Attenuation** | Suara 3D mengikuti posisi kaki, ada jarak dengar | 2D selalu terdengar penuh, bikin bising |
| **Sound Concurrency** | Membatasi suara bertumpuk saat lari cepat | Bisa pecah / terlalu keras |
| **Bool `bLeftFoot` di notify** | Satu kelas notify dipakai semua animasi, mudah dipilih per instance | Harus bikin dua kelas notify duplikat |
| **Cek `IsFalling` sebelum bunyi** | Tidak ada langkah saat melompat/jatuh | Suara langkah muncul di udara |

---

## 3. Alur Logika (Flow)

```
AN_Footstep (Received Notify)
 ├─ bLeftFoot? -> socket "foot_l" / "foot_r"
 └─ Cast To MrVictim_BP_C -> panggil PlayFootstep(bLeftFoot)

PlayFootstep (fungsi di karakter)
 ├─ Get Mesh -> Get Socket Location(socket)
 ├─ Line Trace by Channel (Visibility)
 │     Start = socket location
 │     End   = socket location + (0,0,-60)
 │     bIgnoreSelf = true
 ├─ Break Hit Result -> Phys Material -> Get Surface Type
 ├─ FootstepData.Footsteps -> Find(SurfaceType)  (dapat S_FootstepSet)
 │     └─ tidak ketemu -> pakai DefaultFootstep
 ├─ Random Integer in Range(0, Sounds.Length-1) -> Get dari array Sounds
 ├─ Random Float in Range(PitchMin, PitchMax)
 └─ Play Sound at Location (Sound, Location = hit location,
       Volume = VolumeMultiplier, Pitch = hasil random,
       Attenuation = SCA_Footsteps, Concurrency = SCC_Footsteps)
```

Pin putih (exec) menentukan urutan; pin berwarna (data) hanya mengalirkan nilai.
`Play Sound at Location` tidak butuh exec ke mana pun setelahnya (akhir rantai).

---

## 4. Catatan Performa Low-Spec

- **Satu** line trace per langkah (2–4 langkah/detik) → tidak terasa di i5-3470.
- Tidak ada `Event Tick`, tidak ada polling; semua dari Anim Notify (event).
- `Play Sound at Location` memakai komponen audio *fire-and-forget* yang dipool engine,
  bukan membuat komponen baru setiap langkah.
- SoundWave one-shot pendek, sudah dimuat; jangan mengubahnya jadi Sound Cue/MetaSound berat.
- Batasi **Sound Concurrency Max 3** dan attenuation Radius Max ±800 → hemat voice audio.
- Jangan pasang notify lebih dari 2 per siklus animasi (satu per kaki).

---

## 5. Langkah Praktis

### Bagian A — Tambah Surface Type

✅ **KERJAKAN:**

1. **Edit → Project Settings → Physics** → bagian **Physical Surface**.
2. Tambahkan baris (klik **+**), isi **Name**:
   `Grass`, `Gravel`, `Leaves`, `Wood`, `Stone`, `Dirt`, `Metal`, `Water`.
   (Nomor `SurfaceType1..` tetap ada; tidak masalah.)
3. Tutup Project Settings.

🔍 **CEK:** Daftar Surface Type berisi nama-nama di atas.

### Bagian B — Buat Physical Material

✅ **KERJAKAN:**

1. Content Browser → buat folder `PhysicalMaterials`.
2. Klik kanan → **Physics → Physical Material** → nama `PM_Stone` → Enter.
3. Buka `PM_Stone` → Details → **Surface Type = Stone** → Save.
4. Ulangi untuk: `PM_Grass` (Grass), `PM_Gravel` (Gravel), `PM_LeavesBark` (Leaves),
   `PM_Wood` (Wood), `PM_Dirt` (Dirt).
5. Pasang ke lantai: pilih actor lantai di level → Details → **Static Mesh → Collision →
   Phys Material Override** = `PM_Stone`.
6. Buat 3–4 platform uji kecil (Cube) di level, masing-masing dengan Phys Material Override
   berbeda (`PM_Grass`, `PM_Gravel`, `PM_Wood`, `PM_LeavesBark`).

🔍 **CEK:** Tiap platform punya Phys Material berbeda di Details.

### Bagian C — Attenuation & Concurrency

✅ **KERJAKAN:**

1. Folder `Audio` → klik kanan → **Sounds → Sound Attenuation** → `SCA_Footsteps`.
   - **Attenuation (Distance) Function → Radius**: Min `100`, Max `800`.
   - **Distance Algorithm**: Logarithmic.
   - **Attenuation Shape**: Sphere.
2. Klik kanan → **Sounds → Sound Concurrency** → `SCC_Footsteps`.
   - **Max Count = 3**, **Resolution Rule = Stop Oldest** (atau Newest).
3. (Opsional) **Sounds → Sound Class** `SC_Footsteps` kalau nanti mau slider volume terpisah.

### Bagian D — Struct & Data Asset

✅ **KERJAKAN:**

1. Folder `Data` → klik kanan → **Blueprints → Structure** → `S_FootstepSet`.
   Tambah anggota:
   | Nama | Tipe | Default |
   |---|---|---|
   | `Sounds` | Array of **Sound Base** (atau Sound Wave) | (kosong) |
   | `VolumeMultiplier` | Float | `0.8` |
   | `PitchMin` | Float | `0.95` |
   | `PitchMax` | Float | `1.05` |
2. Klik kanan → **Blueprint Class** → **All Classes → Data Asset** → nama `BP_FootstepData`.
3. Buka `BP_FootstepData` → **My Blueprint → Variables → +**:
   - `Footsteps` → tipe **Map** → Key Type **EPhysicalSurface**, Value Type **S_FootstepSet**.
   - `DefaultFootstep` → tipe **S_FootstepSet**.
   - Compile & Save.
4. Buat instansnya: klik kanan `BP_FootstepData` → **Miscellaneous → Data Asset** →
   pilih `BP_FootstepData` → nama `DA_FootstepSounds`.
5. Buka `DA_FootstepSounds` → isi `Footsteps`:
   - `Grass` → `Sounds` = semua `Leaf_Path`
   - `Gravel` → `Sounds` = semua `Gravel`
   - `Wood` → `Sounds` = semua `Wooden_Bridge`
   - `Leaves` → `Sounds` = semua `Bark_And_Leaves`
   - `Stone` → `Sounds` = beberapa `Gravel` (atau tambahkan sendiri)
   - `DefaultFootstep` → `Sounds` = beberapa `Gravel`, volume `0.7`.

   💡 Mengisi puluhan sound satu-satu melelahkan: di Content Browser, filter `OneShot_Footsteps_On_Gravel`,
   lalu drag ujung array `Sounds` ke daftar aset (kalau editormu mendukung multi-drag).
   Kalau tidak, minta bantuan skrip Python singkat (lihat lampiran).

### Bagian E — Anim Notify `AN_Footstep`

✅ **KERJAKAN:**

1. Folder `Notifies` → **Blueprint Class → All Classes → AnimNotify** → `AN_Footstep`.
2. Buka → **My Blueprint → Variables → +** → `bLeftFoot` (Boolean).
   - Klik variabel → Details → centang **Instance Editable** (supaya bisa diatur per notify).
3. **FUNCTIONS → Override → Received Notify**.
4. Di graph:
   - `Mesh Comp → Get Owner → Cast To MrVictim_BP_C`.
   - Dari pin `As Mr Victim BP C` → cari fungsi **`Play Footstep`** (dibuat di Bagian F).
   - Pin `bLeftFoot` fungsi ← variabel `bLeftFoot` (drag dari My Blueprint).
   - Exec: `Cast then → Play Footstep → Return Node`.
5. **Compile → Save**.

### Bagian F — Fungsi `PlayFootstep` di `MrVictim_BP_C`

✅ **KERJAKAN:**

1. Buka `MrVictim_BP_C` → **My Blueprint → FUNCTIONS → +** → nama `PlayFootstep`.
2. Tambah parameter input: `bLeftFoot` (Boolean).
3. Di graph fungsi:
   1. **Branch** (Condition = `bLeftFoot`):
      - true → **Set** variabel lokal `SocketName` (Name) = `foot_l`
      - false → **Set** `SocketName` = `foot_r`
        (Buat variabel lokal lewat **My Blueprint → LOCAL VARIABLES** di panel fungsi.)
   2. `Get Mesh → Get Socket Location` (Socket Name ← `SocketName`).
   3. `Line Trace by Channel`:
      - **Trace Channel = Visibility**, `bIgnoreSelf ✓`
      - **Start** ← hasil socket
      - **End** ← socket + (0, 0, −60) (pakai node **Add** vector dengan (0,0,−60))
   4. **Break Hit Result** → pin **Phys Material** → **Get Surface Type**.
      - Kalau `Phys Material` kosong → **To Name** tidak perlu; pakai **Switch/Make**:
        sederhananya hubungkan ke pin `Surface Type` Data Asset lookup; kalau kosong
        kembali `Surface1` → otomatis jatuh ke `DefaultFootstep`.
   5. **Get `FootstepData`** (variabel baru tipe `BP_FootstepData`, default = `DA_FootstepSounds`)
      → `Footsteps` → **Find** (Key = Surface Type) → `Value` + `bFound`.
   6. **Branch** (`bFound`):
      - true → pakai `Value` (S_FootstepSet)
      - false → pakai `DefaultFootstep`
   7. Dari S_FootstepSet terpilih:
      - `Sounds` → **Length** → **Random Integer in Range** (Min 0, Max Length−1) → **Get** → Sound.
      - `PitchMin`/`PitchMax` → **Random Float in Range**.
      - **Play Sound at Location**: Sound, Location = `Hit Location`, Volume = `VolumeMultiplier`,
        Pitch = hasil random, Attenuation = `SCA_Footsteps`, Concurrency = `SCC_Footsteps`.
4. **Compile → Save**.

### Bagian G — Pasang Notify di Animasi

✅ **KERJAKAN (ulangi untuk tiap animasi):**

1. Buka `Anim_Player_Cowok_Jalan_Ke_Depan`.
2. Klik timeline di frame saat kaki **kiri** menyentuh tanah (lihat preview, ± frame kontak) →
   track **Notifies** klik kanan → **Add Notify… → AN_Footstep**.
3. Pilih notify itu → Details → centang **bLeftFoot** untuk notify kaki kiri.
4. Ulangi di frame kontak kaki **kanan** dengan **bLeftFoot tidak dicentang**.
5. Lakukan hal sama di `Anim_Player_Cowok_Lari_Ke_Depan` (dan animasi lari samping/belakang nanti).
6. Save semua animasi.

🔍 **CEK:** Di tiap animasi ada 2 notify per siklus (kiri & kanan).

### Bagian H — Uji & Tuning

✅ **KERJAKAN:**

1. Play di level dengan platform uji tadi.
2. Jalan/lari di platform berbeda → suara harus berganti sesuai Phys Material.
3. Kalau suara terlalu keras/pelan → ubah `VolumeMultiplier` di `DA_FootstepSounds`.
4. Kalau terlalu monoton → pastikan random sound benar-benar memakai `Random Integer in Range`;
   naikkan variasi pitch (`PitchMin 0.92`, `PitchMax 1.08`) untuk efek lebih hidup.
5. Sebagai rasa Souls-like: volume footstep pemain ±0.6–0.8 dari SFX tempur,
   lari lebih keras dari jalan (bisa buat dua baris data atau volume berbeda per notify).

---

## Lampiran (opsional) — Isi Array Sounds Otomatis

Kalau malas mengisi 30+ sound satu per satu, buka **Tools → Script Editor** (Python) dan jalankan
(disesuaikan setelah `DA_FootstepSounds` ada):

```python
import unreal

da = unreal.load_asset("/Game/Systems/FIKIFOW_SFX_Footsteps/Data/DA_FootstepSounds")
folder = "/Game/Systems/FIKIFOW_SFX_Footsteps/Footstep_Sounds"

def sounds(prefix):
    ar = unreal.AssetRegistryHelpers.get_asset_registry()
    assets = ar.get_assets_by_path(folder)
    return [a.get_asset() for a in assets if str(a.asset_name).startswith(prefix)]

footsteps = da.get_editor_property("footsteps")
# Contoh: isi key Gravel
for key in list(footsteps.keys()):
    if "Gravel" in str(key):
        s = footsteps[key]
        s.set_editor_property("sounds", sounds("OneShot_Footsteps_On_Gravel"))
        footsteps[key] = s
da.set_editor_property("footsteps", footsteps)
unreal.EditorAssetLibrary.save_asset(da.get_path_name())
```

ℹ️ Script di atas hanya contoh pola; sesuaikan key dan prefix sound.

---

## 6. Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Tidak ada suara sama sekali | Notify tidak terpasang / cast gagal | Cek notify ada di animasi; `Get Owner` harus `MrVictim_BP_C` |
| Suara selalu sama | Random tidak dipakai / array hanya 1 sound | Pastikan `Random Integer in Range` + `Get`; isi lebih banyak sound |
| Suara dobel di satu langkah | Notify dobel di frame yang sama (animasi + montage) | Hapus salah satu; notify cukup di AnimSequence |
| Bersuara saat melompat | Tidak ada cek jatuh | Tambah `Branch` dengan kondisi `NOT Is Falling` sebelum `PlayFootstep` |
| Permukaan tidak berubah suara | Phys Material belum dipasang di lantai atau Surface Type PM salah | Set **Phys Material Override** di mesh lantai; cocokkan Surface Type PM dengan key Data Asset |
| Suara terlalu kecil/hilang saat menjauh | Radius attenuation terlalu kecil | Naikkan `Max` radius di `SCA_Footsteps` |
| Suara pecah saat lari | Terlalu banyak suara bertumpuk | Batasi concurrency `SCC_Footsteps` Max 3 |
| Notify `AN_Footstep` tidak muncul di daftar | Blueprint belum di-compile | Compile dulu `AN_Footstep`, lalu buka animasi |
| Error "Target must have connection" di notify | Cast output belum disambung ke `self` fungsi | Sambungkan `As Mr Victim BP C` → `self` `Play Footstep` |

---

## 7. Checklist Definition of Done

- [ ] Surface Type baru ditambahkan di Project Settings → Physics.
- [ ] Physical Material dibuat dan dipasang di lantai / platform uji.
- [ ] `SCA_Footsteps` + `SCC_Footsteps` dibuat.
- [ ] `S_FootstepSet` + `BP_FootstepData` + `DA_FootstepSounds` terisi untuk semua permukaan.
- [ ] `AN_Footstep` punya parameter `bLeftFoot` dan memanggil `PlayFootstep`.
- [ ] `PlayFootstep` melakukan trace, lookup data, random sound/pitch, dan memutar suara 3D.
- [ ] Notify terpasang 2× per siklus di animasi Walk & Run.
- [ ] PIE 1280×720: suara berbeda per permukaan, tidak dobel, tidak bersuara saat melompat.
- [ ] Tidak ada `Event Tick` baru.
- [ ] Dokumen ini diperbarui bila menambah permukaan atau animasi baru.

---

## Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-12 | Dokumen dibuat. Konsep: Anim Notify → socket kaki → line trace → Physical Material/Surface Type → Data Asset (Map) → random sound + pitch → Play Sound at Location. Aset suara terverifikasi 4 set: Bark_And_Leaves (38), Gravel (31), Leaf_Path (23), Wooden_Bridge (9). Bone kaki terverifikasi: `foot_l`, `foot_r`, `ball_l`, `ball_r`. Animasi Walk/Run belum punya notify. |
