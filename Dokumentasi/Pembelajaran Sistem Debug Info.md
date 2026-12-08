# Pembelajaran Sistem Debug Info

> **Sistem Debug — Menampilkan nilai variabel di layar (Screen Space UI / UMG)**
> Proyek: *EpicOfMrVictim* · UE 5.9 · 100% Blueprint · Actor terpisah di level `Basic`.
> **Prasyarat:** Milestone 1 & 2 selesai (`BP_P_MrVictim` sudah punya `IA_Walk`/`IA_Sprint`,
> `ArmLengthCurrent`/`ArmLengthTarget`, dan `IsSprinting`).
>
> ⚠️ **Versi terbaru (2026-12-08):** teks debug sekarang tampil sebagai **Screen Space UI**
> lewat Widget Blueprint `WBP_DebugInfo` (bukan lagi teks 3D `TextRenderComponent` di world space).
> `TextRender` lama tetap ada di actor tetapi disembunyikan. Lihat **BAGIAN 1B**.

Sistem ini menampilkan 4 nilai secara live di atas sphere:

```
Max Walk Speed: 450
Current Speed: 0
Target Arm Length: 200
Current Arm Length: 200
```

---

## CARA BACA DOKUMEN INI

| Label | Artinya |
|---|---|
| ✅ **KERJAKAN** | Langkah tutorial, berurutan |
| 🔍 **CEK** | Verifikasi hasil |
| ℹ️ **INFO** | Penjelasan, tidak perlu dikerjakan |

**Menjembatani antar-actor di Unreal (pengganti cara Unity):** di Unity kamu menyimpan referensi
script lain lalu membaca variabelnya. Di Unreal Blueprint caranya: **Cast** ke kelas Blueprint
target (mis. `Cast To BP_P_MrVictim`), simpan hasilnya ke variabel (`PlayerRef`), lalu baca
variabel/fungsi miliknya lewat pin dari variabel itu. Cast dilakukan **sekali** (di BeginPlay),
bukan tiap frame — dokumen proyek (`AGENTS.md` Bagian 3) memang menganjurkan pola ini.
*Blueprint Interface* adalah cara resmi jangka panjang, tetapi untuk debug actor milik sendiri
pola cast-simpan ini cukup dan sederhana.

---

# BAGIAN 1 — TUTORIAL

## ✅ Langkah 1 — Buat actor `BP_DebugInfo`

**KERJAKAN:**

1. Content Browser → folder `Content/Blueprints/BP_Debug` (buat bila belum ada).
2. Klik kanan → **Blueprint Class** → **Actor** → nama `BP_DebugInfo`.
3. Double-click untuk membuka.

## ✅ Langkah 2 — Tambah sphere + teks

**KERJAKAN:**

1. Tab **Viewport** → panel **Components** → **+ Add** → **Static Mesh** → rename `Sphere`.
   - Details: **Static Mesh = Sphere** (`/Engine/BasicShapes/Sphere`), **Scale = 0,5**.
2. **+ Add** → **Text Render** → rename `TextRender`.
   - Details → Transform **Location Z = 90**, **World Size = 24**.

🔍 **CEK:** Di viewport terlihat bola dengan teks melayang di atasnya.

## ✅ Langkah 3 — Variabel `PlayerRef`

**KERJAKAN:**

1. Panel **My Blueprint → VARIABLES → +** → nama `PlayerRef`.
2. Tipe variabel: pilih **BP_P_MrVictim** (Object Reference).

## ✅ Langkah 4 — BeginPlay: ambil referensi pemain + mulai timer

Buka tab **EventGraph**:

1. Hapus node `Event Tick` dan `Event ActorBeginOverlap` bawaan.
2. Klik kanan → ketik `Get Player Pawn` → pilih. Tarik `Return Value` → ketik `Cast To BP_P_MrVictim`.
3. Dari output cast (`AsBP P Mr Victim`) tarik ke graph → **Set PlayerRef**.
4. Sambungkan exec: `Event BeginPlay` → `Cast` → `Set PlayerRef` →
   **`Set Timer by Function Name`** (`FunctionName = UpdateDebugText`, `Time = 0.1`, `bLooping ✓`).

## ✅ Langkah 5 — Fungsi `UpdateDebugText`

1. **My Blueprint → FUNCTIONS → +** → nama persis `UpdateDebugText` (tanpa spasi).
2. Di dalam fungsi, `Is Valid` memeriksa `PlayerRef`:
   - **`Is Not Valid`** → `Get Player Pawn` → `Cast To BP_P_MrVictim` → `Set PlayerRef`
     (menangkap pawn yang belum ada saat BeginPlay).
   - **`Is Valid`** → `Cast To CharacterMovementComponent` → `Cast To TextRenderComponent` →
     `Set Text`. (Node Cast **wajib** masuk rantai exec, kalau tidak BP error.)
3. Baca 4 nilai (semua pin biru **SEBELUM** `PlayerRef`):
   - **Max Walk Speed:** `Get Component by Class` (`CharacterMovementComponent`) → Cast →
     `Get Max Walk Speed`.
   - **Current Speed:** `Get Velocity` → `Vector Length XY`.
   - **Target Arm Length:** getter variabel `ArmLengthTarget` milik `BP_P_MrVictim`.
   - **Current Arm Length:** getter variabel `ArmLengthCurrent` milik `BP_P_MrVictim`.
4. Ubah tiap angka jadi teks: **`Round`** → **`To String (Integer)`**, lalu rangkai dengan node
   **`Append`** (A/B bertipe String):

```
"Max Walk Speed: " + angkaMax
  + "\nCurrent Speed: " + angkaCurrent
  + "\nTarget Arm Length: " + angkaTarget
  + "\nCurrent Arm Length: " + angkaArm
```

5. Hasil Append terakhir → pin **`Value`** milik node **`Set Text`**
   (klik kanan → ketik `Set Text` → pilih kategori **TextRender**). Pin `self` ← Cast TextRender.
   ⚠️ Pin teksnya bernama `Value` — kalau kosong, compile error.

## ✅ Langkah 6 — Pasang ke level `Basic`

**KERJAKAN:**

1. Buka level **Basic** → dari Content Browser, drag `BP_DebugInfo` ke viewport
   (di dekat PlayerStart, misalnya `X 250, Y -250, Z 150`).
2. Putar actor **Yaw 180°** supaya teks menghadap kamera awal. Kalau teks terbalik, putar 180° lagi.
3. **Save All** (Ctrl+Shift+S).

## ✅ Langkah 7 — Uji

1. **Play**. Teks di atas sphere harus menampilkan 4 nilai.
2. Berjalan → `Current Speed` naik mengikuti kecepatan; Sprint Full → `Max Walk Speed` jadi 700
   dan `Target Arm Length` jadi 450, `Current Arm Length` menyusul halus ke 450.
3. Berhenti → `Current Speed` kembali 0.

🔍 **CEK:** Compile sukses tanpa error merah.

---

# BAGIAN 1B — PINDAH KE SCREEN SPACE UI (UMG)

Tujuan: teks debug tampil sebagai UI layar (UMG) di sudut kanan atas, bukan teks 3D yang
menempel di dunia dan ikut bergerak/berputar bersama kamera.

## ✅ Langkah 8 — Buat Widget Blueprint `WBP_DebugInfo`

**KERJAKAN:**

1. Content Browser → folder `Content/UI` (buat bila belum ada) → klik kanan →
   **User Interface → Widget Blueprint** → pilih **User Widget** → nama `WBP_DebugInfo`.
2. Buka `WBP_DebugInfo` → tab **Designer**:
   - Dari **Palette**, drag **Canvas Panel** ke `Hierarchy` sebagai root.
   - Drag **Text** (TextBlock) ke dalam Canvas Panel → rename **`DebugText`**.
3. Pilih `DebugText` → panel **Details**:
   - **Content → Text:** `Max Walk Speed: 0` (teks awal, nanti ditimpa kode).
   - **Appearance → Font → Size:** `20`.
   - **Appearance → Color and Opacity:** putih.
   - **Appearance → Shadow Offset:** `1, 1`; **Shadow Color and Opacity:** hitam (alpha ±0,75).
   - **Is Variable ✓** (waJIB: di panel Graph, klik kanan `DebugText` → **Expose as Variable**
     bila belum aktif).
4. Atur posisi di layar: pilih `DebugText` → di panel **Details → Slot (Canvas Panel Slot)**:
   - **Anchors:** titik kanan-atas (preset kanan atas).
   - **Alignment:** `1, 0`; **Position X = −40**, **Y = 40**; **Size To Content ✓**.
5. **Compile** lalu **Save**.

🔍 **CEK:** `DebugText` muncul di daftar **My Blueprint → VARIABLES** dengan tipe TextBlock.

## ✅ Langkah 9 — Sambungkan ke `BP_DebugInfo`

**KERJAKAN:**

1. Buka `BP_DebugInfo` → **My Blueprint → VARIABLES → +**:
   - `DebugWidgetRef` → tipe **WBP_DebugInfo** (Object Reference) → kategori `Debug`.
   - `DebugTextRef` → tipe **TextBlock** (Object Reference) → kategori `Debug`.
2. Di **EventGraph**, lanjutkan exec dari `Set Timer by Function Name`:
   `Create Widget` (Class = `WBP_DebugInfo`) → `Add to Viewport` → `Cast To WBP_DebugInfo`
   → `Get DebugText` → `Set DebugTextRef`.
   - `Return Value` milik `Create Widget` masuk ke pin `self` `Add to Viewport` **dan** pin
     `Object` cast.
3. Masih di EventGraph, sembunyikan teks 3D lama: `Get TextRender` → `Set Visibility`
   (`bNewVisibility = false`), disambung setelah `Set DebugTextRef`.
4. Buka fungsi `UpdateDebugText`:
   - **Hapus** node `Get Component by Class (TextRender)`, `Cast To TextRenderComponent`,
     dan `Set Text` milik TextRender.
   - Exec `Cast To CharacterMovementComponent → then` sekarang langsung ke node
     **`Set Text` milik TextBlock** (`Widget|SetText(Text)`).
   - `Get DebugTextRef` masuk ke pin `self`; hasil `To Text (String)` masuk ke pin `InText`.
5. **Compile** (tanpa error) → **Save**.

🔍 **CEK (PIE):** teks tampil di kanan atas layar sebagai UI, mengikuti resolusi layar,
dan teks 3D di atas sphere **hilang**. Nilai tetap berubah 10×/detik.

---

# BAGIAN 2 — REFERENSI (INFO)

## Konsep Dasar (INFO)

Actor debug **terpisah** dari `BP_P_MrVictim` supaya tidak mengotori Blueprint karakter dan bisa
dihapus dari level rilis tanpa menyentuh logika game. Sphere hanya penanda posisi. Informasi
sebenarnya adalah **teks UI layar** (`TextBlock` di dalam `WBP_DebugInfo`) yang ditambahkan ke
viewport sekali di BeginPlay dan diperbarui 10×/detik lewat timer. Versi lama memakai teks 3D
(`TextRenderComponent`) di world space; komponen itu sekarang hanya disembunyikan.

## Alasan Pemilihan Node ("The Why") (INFO)

| Keputusan | Kenapa | Kalau tidak |
|---|---|---|
| Actor terpisah + sphere | Mudah ditemukan di viewport, mudah dihapus dari level rilis | Debug menempel di karakter, susah dibersihkan |
| Cast sekali + simpan (`PlayerRef`) | Murah; dibaca berulang dari variabel yang sama | Cast tiap update membuang waktu (tetapi di sini ada jalur retry kalau referensi kosong) |
| Timer 0.1s looping, bukan `Event Tick` | 10×/detik cukup untuk dibaca manusia; hemat CPU di i5-3470 | Tick 60×/detik membuang budget CPU |
| `Get Component by Class` untuk CharMove & teks | Tidak tergantung nama variabel komponen | Harus tahu nama variabel komponen target |
| `Round` → `To String (Integer)` | Teks bersih: `510`, bukan `509.9999` | Angka panjang berdesimal memenuhi layar |
| **UMG (`WBP_DebugInfo` + `Add to Viewport`)** | Teks selalu menghadap kamera, tetap tajam di resolusi apa pun, posisi tetap di layar | TextRender adalah teks 3D: mengecil/miring menjauhi kamera dan tidak terbaca |
| **`DebugTextRef` disimpan sekali dari cast** | Update 10×/detik cukup memakai referensi yang sudah ada | Cast + `Get Widget from Name` tiap update membuang waktu CPU |
| **`TextRender` disembunyikan, bukan dihapus** | Perubahan kecil, mudah dibalik, komponen tetap ada untuk perbandingan | Menghapus komponen mengubah SCS actor dan sulit dikembalikan |
| **Timer 0.1s tetap dipakai** | Sudah event-driven sesuai aturan proyek | Menambah tick atau binding tiap frame melanggar aturan low-spec |

## Alur Logika (Flow) (INFO)

**BeginPlay:** ambil pawn → cast → simpan → mulai timer → `Create Widget` → `Add to Viewport`
→ cast widget → simpan `DebugTextRef` → sembunyikan `TextRender`.
**Tiap 0,1 detik (`UpdateDebugText`):** cek `PlayerRef` valid → (tidak valid: cast ulang) →
baca 4 nilai → ubah jadi teks → `Set Text` pada `DebugTextRef`.

Exec mengalir `IsValid → CastCharMove → SetText(TextBlock)`; data mengalir dari `PlayerRef`
ke semua getter, dan hasil `To Text` masuk ke pin `InText`. Node Cast **harus** ada di jalur exec
agar outputnya sah dipakai node berikutnya.

## Catatan Performa Low-Spec (INFO)

- Update 10×/detik dengan 4 getter float: nyaris nol biaya, tetapi tetap **jangan taruh aktor ini
  di level rilis** — hapus dari map build final atau jangan place sama sekali.
- Satu widget UMG kecil (satu TextBlock): satu draw call UI, sangat ringan untuk GT 640.
  Tidak ada animasi, tidak ada property binding (binding akan dievaluasi tiap frame).
- `TextRenderComponent` lama tidak lagi tampil (visibility off), jadi tidak ada teks 3D yang
  dirender dua kali.
- Sphere memakai mesh bawaan engine (1 material).

---

# BAGIAN 3 — TROUBLESHOOTING

| Gejala | Penyebab | Solusi |
|---|---|---|
| Semua nilai 0 / teks tidak berubah | `PlayerRef` kosong (cast gagal saat BeginPlay) | Jalur `Is Not Valid` di Langkah 5 harus ada; cek nama fungsi timer persis `UpdateDebugText` |
| Compile error pin `Value` pada Set Text | Pin teks belum tersambung | Sambungkan hasil Append ke pin **`Value`** |
| Error "not a CharacterMovementComponent" | Cast CharMove tidak masuk rantai exec | Sambungkan exec `Is Valid → Cast CharMove → Cast TextRender → Set Text` |
| Teks terbalik / tidak terbaca | Rotasi actor salah menghadap | Putar actor **Yaw 180°** |
| `Max Walk Speed` tidak berubah saat sprint | Yang dibaca CharMove default, bukan node Set | Baca dari `Get Max Walk Speed` milik komponen CharMove (langkah 5), bukan angka ketik |
| Teks muncul tapi nilai beku | Timer tidak looping / `bLooping` tidak dicentang | Centang `bLooping ✓` pada node timer di BeginPlay |
| Teks UI tidak muncul sama sekali | `Add to Viewport` tidak tersambung ke exec `Create Widget`, atau widget tidak dibuat | Pastikan rantai exec `Create Widget → Add to Viewport → Cast → Set DebugTextRef` utuh |
| Crash/error "None" saat `Set Text` | `DebugTextRef` kosong (cast widget gagal / nama widget salah) | Cek nama widget persis `DebugText` dan `Is Variable ✓` di `WBP_DebugInfo` |
| Teks dobel (3D + UI) | `Set Visibility` pada `TextRender` tidak terpasang | Sambungkan `Get TextRender → Set Visibility (false)` di BeginPlay |
| Teks menumpuk di tengah, bukan pojok | Anchors/Alignment slot salah | Set anchors kanan-atas, alignment `1,0`, position `−40, 40`, Size To Content ✓ |

---

# BAGIAN 4 — CHECKLIST DEFINITION OF DONE

- [ ] `BP_DebugInfo` ada di `Content/Blueprints/BP_Debug/` dengan komponen Sphere + TextRender.
- [ ] `WBP_DebugInfo` ada di `Content/UI/` dengan root Canvas Panel dan `TextBlock` bernama `DebugText` (Is Variable ✓).
- [ ] `DebugText` ter-anchor kanan-atas dan tampil sebagai UI layar (bukan teks 3D).
- [ ] `TextRender` lama disembunyikan (`Set Visibility false`).
- [ ] Variabel `PlayerRef`, `DebugWidgetRef`, `DebugTextRef` ter-cast/simpan sekali di BeginPlay (+ retry `PlayerRef` saat tidak valid).
- [ ] Timer `UpdateDebugText` 0.1s looping; tanpa `Event Tick`.
- [ ] Teks menampilkan Max Walk Speed, Current Speed, Target Arm Length, Current Arm Length.
- [ ] PIE: nilai berubah saat jalan/sprint; compile tanpa error.
- [ ] Actor terpasang di level `Basic` dan **tidak** ikut build rilis.
- [ ] Dokumen ini diperbarui bila daftar nilai debug berubah.

---

## Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-08 | Sistem dibuat & dipasang via MCP: `BP_DebugInfo` (sphere + TextRender) di `Content/Blueprints/BP_Debug/`, ditempatkan di level `Basic` (250, −250, 150). Pola jembatan: Cast ke `BP_P_MrVictim` sekali + simpan `PlayerRef` (retry tiap update bila kosong). Verifikasi PIE: teks terbaca live (`Max Walk Speed: 450 / Current Speed: 0 / Target Arm Length: 200 / Current Arm Length: 200` saat idle). |
| 2026-12-08 | **Pindah ke Screen Space UI.** Dibuat `WBP_DebugInfo` di `Content/UI/` (Canvas Panel + TextBlock `DebugText`, anchor kanan-atas, font 20, shadow). `BP_DebugInfo` menambah variabel `DebugWidgetRef` + `DebugTextRef`; BeginPlay: `Create Widget → Add to Viewport → Cast → Set DebugTextRef`, lalu `TextRender` disembunyikan. `UpdateDebugText`: `Set Text` TextRender diganti `Set Text` milik TextBlock. Verifikasi PIE via Python: `DebugText` berisi `Max Walk Speed: 450 / Current Speed: 0 / Target Arm Length: 200 / Current Arm Length: 200`, `TextRender` visible = false. |
