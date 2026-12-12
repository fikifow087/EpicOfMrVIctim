# Pembelajaran Sistem Dodge Roll

> **Memperbaiki bug "gliding" saat karakter bangun dari roll (frame 26)**
> Proyek: *EpicOfMrVictim* · UE 5.9 · 100% Blueprint
> Aset terkait: `Anim_Player_Rolling` (animasi, 44 frame @30fps), `Anim_Player_Rolling_AM` (montage),
> `MrVictim_BP_C` (fungsi `FinishRoll` & `StopRollSlide`).

---

## 1. Konsep Dasar

Saat pemain menekan dodge, `MrVictim_BP_C` melakukan tiga hal supaya roll terasa mulus:

1. `IsRolling = true` (mengunci aksi lain).
2. `GroundFriction = 0` dan `BrakingDecelerationWalking = 0`
   (karakter tidak "rem" selama roll).
3. `Launch Character` dengan dorongan ke depan (XY override).
4. Menyalakan timer `FinishRoll` selama **panjang montage** (±1,47 detik = 44 frame).

Masalahnya: animasi roll sudah selesai berguling dan mulai **bangun** di **frame 26**
(kaki menyentuh lantai), tetapi rem (`GroundFriction`/`BrakingDecelerationWalking`) baru
dikembalikan saat montage **selesai** di frame 44. Akibatnya kapsul karakter masih meluncur
(gliding) selama 18 frame terakhir, padahal badannya sedang berdiri.

**Target perbaikan:** tepat di frame 26, hentikan luncuran → karakter bangun di tempat,
tidak meluncur dan tidak "launch" lagi.

---

## 2. Alasan Pemilihan Node ("The Why")

| Keputusan | Kenapa | Kalau tidak |
|---|---|---|
| **Anim Notify** di frame 26 | Menempel pada animasi: kalau montage di-trim/diubah, notify ikut pindah | Timer berbasis detik (0,867) harus dihitung ulang setiap kali animasi berubah |
| **`AnimNotify`, bukan `AnimNotifyState`** | Kita hanya butuh satu kejadian instan di frame 26 | `AnimNotifyState` berjalan berdurasi (Begin/Tick/End) dan menambah logika yang tidak perlu |
| Notify memanggil `StopRollSlide` | Fungsi ini sudah ada dan memang tugasnya mengembalikan `GroundFriction = 8`, `BrakingDecelerationWalking = 1800` | Harus mengetik ulang nilai yang sama di banyak tempat |
| Tambah **`Stop Movement Immediately`** | Menghapus sisa kecepatan kapsul saat itu juga (bukan menunggu rem) | Karakter masih meluncur ±0,3 detik setelah rem dikembalikan |
| Cast sekali di notify (`Get Owner → Cast`) | Notify hanya jalan sekali per roll, bukan per frame | Mahal & berantakan kalau dipanggil tiap frame |
| Tetap memakai timer `FinishRoll` | Mengunci `IsRolling = false` di akhir montage sebagai jaring pengaman | Aksi bisa dipakai saat animasi bangun masih berjalan |
| Tanpa `Event Tick` | Semua event-driven, sesuai aturan proyek | Boros CPU di i5-3470 |

---

## 3. Alur Logika (Flow)

```
[DODGE DITEKAN]
   IsRolling = true
   Play Montage (Anim_Player_Rolling_AM)
   GroundFriction = 0
   BrakingDecelerationWalking = 0
   Launch Character (dorongan depan)
   Set Timer "FinishRoll" = panjang montage (1,47 s)

[FRAME 26  ->  Anim_Player_Rolling_ANotify]        <-- BARU
   StopRollSlide  (GroundFriction = 8, BrakingDecelerationWalking = 1800)
   Stop Movement Immediately  (kecepatan kapsul = 0)
   (animasi 26..44 tetap jalan: bangun berdiri di tempat)

[FRAME 44  ->  FinishRoll]
   IsRolling = false
   StopRollSlide (jaring pengaman)
```

Data mengalir dari `Mesh Comp` (pin event notify) → `Get Owner` → `Cast To MrVictim_BP_C`
→ panggil fungsi. Exec mengalir `Received Notify → StopRollSlide → Stop Movement Immediately`.

---

## 4. Catatan Performa Low-Spec

- Notify hanya dieksekusi **sekali** per roll (event), bukan per frame → biaya hampir nol.
- Tidak ada `Event Tick`, tidak ada polling, tidak ada animasi tambahan.
- `Stop Movement Immediately` hanya mengubah nilai kecepatan; tidak menambah draw call.
- Tetap aman untuk GT 640 / i5-3470.

---

## 5. Langkah Praktis (Manual di Editor)

> Semua nama menu memakai UI bahasa Inggris. Teks tebal = nama tombol/node persis.
> Catatan proyek: Anim Notify Blueprint yang dipakai bernama **`Anim_Player_Rolling_ANotify`**.
> Semua langkah di dokumen ini memakai nama aset tersebut apa adanya.

### Bagian A — Anim Notify `Anim_Player_Rolling_ANotify`

1. Content Browser → buka folder tempat `Anim_Player_Rolling_AM` berada.
2. Klik kanan → **New** → **Blueprint Class**.
3. Di jendela **Pick Parent Class**, buka **All Classes**, ketik `AnimNotify`.
   ⚠️ Pilih **`AnimNotify`** (yang langsung di bawah `Object`) — **BUKAN** `AnimNotifyState`.
   - `AnimNotify` = kejadian **sekali** di satu titik frame → ini yang kita butuhkan di frame 26.
   - `AnimNotifyState` = punya **durasi** (Begin → Tick → End) → dipakai untuk efek yang
     berlangsung lama, mis. jendela invincibility.
4. Beri nama: **`Anim_Player_Rolling_ANotify`** (nama aset yang sudah dipakai proyek) → Enter.
5. Double-click `Anim_Player_Rolling_ANotify` untuk membukanya.
6. **Blueprint ini belum punya EventGraph sama sekali saat dibuat** (normal — `AnimNotify`
   bukan Actor, jadi tidak ada `BeginPlay`). Buat event-nya lewat panel **My Blueprint**:
   - Di section **FUNCTIONS**, klik dropdown **Override** (kanan atas section).
   - Pilih **Received Notify** (deskripsinya "Received Notify").
   - Tab **Event Graph** otomatis muncul dengan node event **Received Notify**
     (pin `Mesh Comp` dan `Animation`).
   - (Kalau yang dipilih `AnimNotifyState`, daftar override-nya berisi
     `Received Notify Begin` / `Tick` / `End`.)
7. Dari pin **Mesh Comp** → tarik → **Get Owner**.
8. Dari hasil `Get Owner` → tarik → **Cast To MrVictim_BP_C** (ketik nama Blueprint karakter).
9. Dari pin **then** (cast) → panggil fungsi **`Stop Roll Slide`**
   (klik kanan → ketik `Stop Roll Slide` → pilih milik `MrVictim_BP_C`).
10. Sambungkan exec berikutnya → node **Stop Movement Immediately**
    (klik kanan → ketik `Stop Movement Immediately`; `self` ← komponen Character Movement,
    ambil dari pin cast karakter → **Get Character Movement**).
11. **Compile** → **Save**.

🔍 **CEK:** Tidak ada error merah; rantainya berbentuk
`Received Notify → Cast To MrVictim_BP_C → Stop Roll Slide → Stop Movement Immediately`.

### Bagian B — Pasang notify di montage pada frame 26

1. Buka **`Anim_Player_Rolling_AM`**.
2. Pastikan timeline menampilkan **frame** (bukan detik) dan playhead berada di tepat
   **frame 26** (di 30 fps = 0,867 detik).
3. Di track **Notifies** pada timeline, klik kanan tepat di frame 26 →
   **Add Notify…** → pilih **`Anim_Player_Rolling_ANotify`**.
4. Pastikan notify duduk tepat di frame 26 (bukan 25 atau 27) dan **Duration = 0**
   (notify instan, bukan notify state).
5. **Save** montage.

🔍 **CEK:** Di panel kiri, daftar **Notifies** sekarang bertambah (menampilkan 2 entri),
dan ada penanda kecil di track Notifies pada frame 26.

### Bagian C — (Opsional tapi disarankan) Jaring pengaman di `FinishRoll`

Buka `MrVictim_BP_C` → fungsi **`FinishRoll`** → setelah node `Set BrakingDecelerationWalking`,
tambahkan **Stop Movement Immediately** (self ← `CharacterMovement`).
Tujuannya: kalau notify terlewat karena montage di-blend out lebih awal, karakter tetap berhenti.

✅ **Status di proyek ini (2026-12-12): sudah terpasang.** Rantai `FinishRoll` saat ini:
`Set IsRolling = false → Set GroundFriction = 8 → Set BrakingDecelerationWalking = 1800
→ Stop Movement Immediately` (self ← `CharacterMovement`). Tidak perlu ditambah lagi.

### Bagian D — Uji di PIE

1. **Play** (1280×720).
2. Tekan dodge, lalu perhatikan saat karakter **bangun** (± frame 26):
   kaki menyentuh lantai dan karakter **berhenti di tempat**, tidak meluncur ke depan.
3. Coba dodge sambil bergerak dan sambil berhenti → keduanya harus bangun tanpa glide.

🔍 **CEK:** Tidak ada lompatan posisi mendadak (pop) dan tidak ada luncuran setelah bangun.

---

## 6. Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Masih meluncur setelah frame 26 | Notify tidak terpasang / salah frame | Buka montage, cek posisi notify tepat di frame 26 |
| Notify muncul di list tapi tidak memicu apa-apa | `Received Notify` tidak tersambung ke cast | Sambungkan exec dari event notify ke `Cast To MrVictim_BP_C` |
| EventGraph notify kosong / tidak ada tab Graph | Normal untuk `AnimNotify`; event tidak dibuat otomatis | My Blueprint → FUNCTIONS → dropdown **Override** → **Received Notify** |
| Salah parent class | Memilih `AnimNotifyState` | Buat ulang dengan parent `AnimNotify` (instan), atau pakai event Begin/Tick/End |
| Karakter berhenti terlalu mendadak (kaku) | `Stop Movement Immediately` terlalu keras | Hapus node itu, cukup `StopRollSlide` (rem 1800 akan menghaluskan) |
| Berhenti terlalu awal (roll terasa pendek) | Notify diletakkan sebelum kaki menyentuh lantai | Geser notify ke frame 26–27 |
| Karakter tidak bisa dodge lagi | `IsRolling` tidak dikembalikan | Pastikan timer `FinishRoll` tetap jalan (jangan hapus) |
| Cast gagal (Cast Failed) | Owner bukan `MrVictim_BP_C` (mis. notify dipakai di montage musuh) | Buat interface `BPI_Damageable`-style atau batasi notify hanya untuk pemain |
| Masih gliding padahal rem sudah kembali | Kecepatan kapsul belum nol | Tambahkan `Stop Movement Immediately` atau `Set Velocity (0,0,0)` |

💡 **Alternatif cepat tanpa Anim Notify:** di graph dodge, ubah pin **Time** pada timer
`FinishRoll` dari "panjang montage" menjadi **0,867** (26 ÷ 30 fps). Kekurangannya: angka ini
harus dihitung ulang setiap kali animasi diubah, jadi metode notify lebih aman.

---

## 7. Checklist Definition of Done

- [ ] `Anim_Player_Rolling_ANotify` dibuat dan di-compile tanpa error.
- [ ] Notify terpasang tepat di **frame 26** montage `Anim_Player_Rolling_AM`.
- [ ] `StopRollSlide` + `Stop Movement Immediately` terpanggil saat notify.
- [ ] Timer `FinishRoll` tetap ada sebagai jaring pengaman.
- [ ] PIE 1280×720: karakter bangun tanpa meluncur / launch.
- [ ] Tidak ada `Event Tick` baru.
- [ ] Dokumen ini diperbarui jika frame bangun atau nilai rem berubah.

---

# MILESTONE 2 — KONSEKUTIF DODGE ROLL (SPAM SPASI)

> Target: seperti Dark Souls — kalau spasi dipencet berulang, roll berikutnya langsung
> dimulai secara mulus begitu roll pertama mencapai fase bangun (**frame 26–28**, ±0,87–0,93 detik @30fps).
> Roll tetap bisa selesai normal kalau tidak ada input.

> ✅ **Status implementasi (2026-12-12): SUDAH DIPASANG di proyek.**
> Window chain dibuka dari **Anim Notify yang sudah ada di frame 26** (`Anim_Player_Rolling_ANotify`),
> bukan notify baru di frame 28. Alasannya: notify di frame 26 sudah terbukti jalan (dipakai untuk
> menghentikan gliding), sedangkan penambahan notify baru lewat skrip tidak bisa diverifikasi masuk
> ke montage. Selisih 26 vs 28 hanya 2 frame (±0,07 detik). Detail graph ada di
> **"Implementasi Aktual"** di bawah; langkah manual berikut tetap berlaku sebagai panduan belajar.

## Konsep Dasar

Ada 3 ide yang dipakai:

1. **Input Buffer** — tekanan spasi saat masih rolling tidak dibuang, tapi disimpan di
   variabel `bRollQueued`.
2. **Combo Window** — jendela waktu (frame 28 sampai akhir montage) di mana chain diizinkan,
   ditandai `bCanChain`.
3. **Restart Roll** — kalau buffer ada saat window terbuka, seluruh logika mulai roll
   dijalankan ulang lewat satu fungsi `StartRoll`.

```
[SPASI DITEKAN saat IsRolling]
   bRollQueued = true
   TryChainRoll  (langsung chain kalau window sudah terbuka)

[FRAME 28 - Notify State Begin]
   bCanChain = true
   TryChainRoll

[TryChainRoll]
   if bCanChain AND bRollQueued:
      bRollQueued = false, bCanChain = false
      Clear Timer (RollTimerHandle)   <-- timer roll lama WAJIB dibatalkan
      StartRoll                        <-- roll baru dari frame 0
```

## Alasan Pemilihan Node ("The Why")

| Keputusan | Kenapa | Kalau tidak |
|---|---|---|
| Buffer `bRollQueued` | Input awal (sebelum frame 28) tetap dihargai | Spam yang ditekan terlalu cepat hilang sia-sia |
| Window `AnimNotifyState` (28 → akhir) | Jendela punya durasi; hanya butuh event Begin & End | Notify instan di 28 tidak menangkap input setelah frame 28 |
| Fungsi `StartRoll` | Satu logika dipakai dua jalur (input & chain) | Menyalin node roll → mudah lupa satu node |
| `Clear and Invalidate Timer by Handle` | Timer `FinishRoll` lama akan mematikan `IsRolling` di tengah roll baru | Karakter berhenti/mematung di tengah chain |
| `RollTimerHandle` disimpan | Timer by Function Name mengembalikan handle yang bisa dibatalkan | Timer lama tidak bisa dimatikan |
| Chain lewat notify, bukan Tick | Event-driven sesuai aturan proyek | Tick 60×/detik membuang CPU i5-3470 |

## Alur Logika (Flow)

```
IA_Dodge (Triggered)
 ├─ IsRolling = false → Set IsRolling = true → pilih roll/dodge-diam → StartRoll
 └─ IsRolling = true  → Set bRollQueued = true → TryChainRoll

Notify State AN_RollChainWindow (28..44)
 ├─ Begin → Set bCanChain = true  → TryChainRoll
 └─ End   → Set bCanChain = false

TryChainRoll
 └─ if (bCanChain AND bRollQueued)
        → reset flag → batalkan timer → StartRoll
```

---

## Implementasi Aktual (2026-12-12)

Ini yang benar-benar terpasang di `MrVictim_BP_C` dan `Anim_Player_Rolling_ANotify`:

**Variabel baru di `MrVictim_BP_C`:**

| Nama | Tipe | Fungsi |
|---|---|---|
| `bRollQueued` | Boolean | menampung tekanan spasi saat masih rolling |
| `bCanChain` | Boolean | window chain sedang terbuka (di-set oleh notify frame 26) |
| `LastLaunchVelocity` | Vector | kecepatan launch roll, dipakai ulang saat chain |

**EventGraph (`IA_Dodge → Triggered`)**
- `Branch` dengan kondisi **Is Rolling**:
  - **true** → `Set bRollQueued = true` → `Try Chain Roll`.
  - **false** → `Set Is Rolling = true` → `Set bRollQueued = false` → `Set bCanChain = false`
    → pilih montage (roll / dodge-diam) → `Set GroundFriction 0` / `Set BrakingDecelerationWalking 0`
    → `Launch Character` → `Set LastLaunchVelocity` → `Set Timer by Function Name (FinishRoll)`.

**Fungsi `FinishRoll` (diubah)**
`Branch (Montage Is Playing → Anim_Player_Rolling_AM)`:
- **true** → `Set Timer by Function Name (FinishRoll, 0.1)` lagi (menunggu sampai montage chain benar-benar habis).
- **false** → `Is Rolling = false` → `GroundFriction 8` → `BrakingDecelerationWalking 1800`
  → `Stop Movement Immediately`.

**Fungsi `TryChainRoll` (baru)**
`Branch (BooleanAND(bCanChain, bRollQueued))`:
- **true** → `Set bRollQueued = false` → `Set bCanChain = false`
  → `Get Mesh → Get Anim Instance → Montage Jump to Section ("Default")`
  → `Set GroundFriction 0` → `Set BrakingDecelerationWalking 0`
  → `Launch Character (LastLaunchVelocity)`.

**`Anim_Player_Rolling_ANotify` (frame 26)**
`... → Stop Roll Slide → Stop Movement Immediately → Set bCanChain = true → Try Chain Roll → Return`.

> Catatan: aset `AN_RollChainWindow` (Anim Notify biasa) sempat dibuat tetapi **tidak dipakai**.
> Kalau nanti ingin window persis di frame 28, notify itu bisa ditambahkan manual di montage.

---

## Langkah Praktis

### Langkah 1 — Tambah 3 variabel

`MrVictim_BP_C` → **My Blueprint → VARIABLES → +**:

| Nama | Tipe | Default |
|---|---|---|
| `bRollQueued` | Boolean | false |
| `bCanChain` | Boolean | false |
| `RollTimerHandle` | Timer Handle | (kosong) |

💡 `Timer Handle` dicari di daftar tipe variabel dengan mengetik `Timer Handle`.

### Langkah 2 — Jadikan mulai-roll satu fungsi `StartRoll`

1. Buka `MrVictim_BP_C` → **EventGraph**.
2. Pilih (Ctrl+klik) 5 node roll berikut:
   - `Play Anim Montage` (montage `Anim_Player_Rolling_AM`)
   - `Set Ground Friction` (`0`)
   - `Set Braking Deceleration Walking` (`0`)
   - `Launch Character`
   - `Set Timer by Function Name` (`FinishRoll`)
3. Klik kanan → **Collapse to Function** → beri nama **`StartRoll`**.
4. Buka fungsi `StartRoll` yang baru. Di ujung rantai, tambahkan
   **Set RollTimerHandle** ← `Return Value` dari `Set Timer by Function Name`.
5. Kembali ke EventGraph: pastikan pemanggil lama sekarang lewat node **Start Roll**
   (Collapse biasanya menyambung otomatis; cek exec dan pin datanya).

🔍 **CEK:** Compile. EventGraph tidak lagi berisi 5 node tadi, melainkan satu node `Start Roll`.

### Langkah 3 — Buffer input di `IA_Dodge`

Di EventGraph, pada cabang `Branch` yang memeriksa **IsRolling** (node `IfThenElse` setelah
event `IA_Dodge → Triggered`):

- Cabang **then** (artinya sedang rolling) yang tadinya kosong → tambahkan:
  **Set bRollQueued = true** → panggil fungsi **`TryChainRoll`**.
- Cabang **else** (tidak rolling) → biarkan seperti sekarang.

### Langkah 4 — Fungsi `TryChainRoll`

Buat fungsi baru di `MrVictim_BP_C` bernama **`TryChainRoll`**:

1. **Branch** dengan Condition = hasil **AND** dari `bCanChain` dan `bRollQueued`.
2. Jika **true**:
   - **Set bRollQueued = false**
   - **Set bCanChain = false**
   - **Clear and Invalidate Timer by Handle** (Handle ← `RollTimerHandle`)
   - panggil **`StartRoll`**
3. Jika **false**: kosongkan.

### Langkah 5 — (Opsional) Anim Notify State di frame 28

> Implementasi yang sekarang memakai window dari notify frame 26 (lihat "Implementasi Aktual"),
> jadi langkah ini hanya perlu kalau kamu ingin window persis di frame 28.

1. Content Browser → folder animasi → **New → Blueprint Class** → parent **`AnimNotifyState`**
   → nama **`AN_RollChainWindow`**.
   💡 Di sini justru **NotifyState** yang benar, karena kita butuh jendela dengan durasi.
2. Buka `AN_RollChainWindow` → **My Blueprint → FUNCTIONS → Override**:
   - **Received Notify Begin**
   - **Received Notify End**
3. Di **Begin**: `Mesh Comp` → **Get Owner** → **Cast To MrVictim_BP_C** →
   **Set bCanChain = true** → **Try Chain Roll**.
4. Di **End**: cast yang sama → **Set bCanChain = false**.
5. **Compile → Save.**

### Langkah 6 — Pasang window di montage

1. Buka `Anim_Player_Rolling_AM`.
2. Di track **Notifies**, klik kanan tepat di **frame 28** → **Add Notify State…** →
   pilih **`AN_RollChainWindow`**.
3. Tarik ujung kanan notify state sampai **frame 44** (akhir montage).
4. **Save.**

🔍 **CEK:** Di timeline terlihat kotak notify state membentang dari 28 sampai 44.

### Langkah 7 — Uji & tuning

1. **Play** (1280×720).
2. Spam spasi → roll pertama jalan, dan begitu lewat frame 28 roll kedua langsung mulai
   tanpa jeda/mematung.
3. Diamkan tanpa spam → roll selesai normal lalu blend ke idle/sprint.

Tuning yang bisa dicoba:

- Window terlalu cepat/lambat → geser start notify state (frame 28 = 0,933 s).
- Chain terasa patah-patah → naikkan **Blend In** montage (sekarang 0,15) atau **Blend Out**.
- Terlalu jauh meluncur saat chain → turunkan angka `500` di `Launch Velocity`.
- Ingin chain hanya sekali lalu harus lepas spasi → tambahkan syarat `bReleased` di buffer.

## Catatan Performa Low-Spec

- Tidak ada `Event Tick`: semua reaksi dari input event dan Anim Notify State.
- Hanya 3 variabel kecil (2 bool + 1 handle); notify state hanya punya Begin/End (Tick tidak dipakai).
- `StartRoll` dipanggil paling banyak beberapa kali per detik saat spam → biaya sangat kecil.

## Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Roll kedua tidak pernah terjadi | `bCanChain` tidak pernah true | Pastikan notify state Begin terpasang & memanggil `Set bCanChain = true` |
| Roll kedua terjadi tapi karakter mematung/berhenti di tengah | Timer `FinishRoll` lama masih jalan | Tambahkan `Clear and Invalidate Timer by Handle` sebelum `StartRoll` |
| Animasi roll kedua tidak dari awal | `Play Anim Montage` tidak me-restart montage | Tambahkan **Stop All Montages** (blend 0) di `TryChainRoll` sebelum `StartRoll` |
| Chain terus-terusan tanpa menekan spasi | `bRollQueued` tidak di-reset | Set `bRollQueued = false` di `TryChainRoll` |
| Chain terjadi terlalu cepat (karakter masih jatuh) | Window terlalu dini | Geser start window ke frame 28 atau lebih |
| Karakter mematung setelah roll | `Enable Auto Blend Out` montage mati | Centang kembali di Details montage |
| Crash/aneh saat chain | Memanggil Play Montage dari dalam notify | Ganti `StartRoll` di `TryChainRoll` dengan `Set Timer by Function Name` (`StartRoll`, 0.0, non-looping) agar dijalankan frame berikutnya |

## Checklist Definition of Done (Milestone 2)

- [x] Variabel `bRollQueued`, `bCanChain`, `LastLaunchVelocity` ada.
- [x] Input saat rolling menampung ke `bRollQueued` lalu memanggil `TryChainRoll`.
- [x] `TryChainRoll` mereset flag, jump section, relaunch, dan mengembalikan friction ke 0.
- [x] `FinishRoll` menunda penyelesaian selama montage roll masih bermain.
- [x] Window chain dibuka dari notify frame 26 (implementasi saat ini).
- [ ] Spam spasi → chain mulus; tanpa input → roll selesai normal (uji manual di PIE).
- [x] Tidak ada `Event Tick` baru.
- [ ] Dokumentasi ini diperbarui bila frame window atau nilai launch berubah.

---

## Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-11 | Dokumen dibuat. Diagnosis: `GroundFriction`/`BrakingDecelerationWalking` baru dikembalikan saat montage selesai (frame 44) sehingga kapsul meluncur saat bangun (mulai frame 26). Solusi: Anim Notify di frame 26 → `StopRollSlide` + `Stop Movement Immediately`. |
| 2026-12-12 | Nama aset diseragamkan mengikuti proyek: `Anim_Player_Rolling_ANotify` (sebelumnya ditulis `AN_RollStopSlide`). Tidak ada aset yang di-rename. |
| 2026-12-12 | Dicek via MCP: Bagian C sudah terpasang di `FinishRoll` (`... → Set BrakingDecelerationWalking 1800 → Stop Movement Immediately`). Tidak ada perubahan graph. |
| 2026-12-12 | **Milestone 2 ditulis**: konsekutif dodge roll dengan input buffer (`bRollQueued`), combo window, dan fungsi `TryChainRoll`. |
| 2026-12-12 | **Milestone 2 diimplementasikan via MCP** di `MrVictim_BP_C` + `Anim_Player_Rolling_ANotify`: variabel `bRollQueued`, `bCanChain`, `LastLaunchVelocity`; buffer input di `IA_Dodge`; `TryChainRoll` (jump section + relaunch); `FinishRoll` menunda selama montage masih bermain; window dibuka di notify frame 26. `AN_RollChainWindow` dibuat tapi belum dipakai. |
| 2026-12-12 | Debug PIE: notify frame 26 terbukti jalan (GroundFriction 0→8, `bCanChain` true di posisi ±0,87 s). Ditemukan bug: pin `bCanChain` di notify di-set **false**; diperbaiki jadi **true**. Node debug `Print String` sudah dihapus dan BP di-compile ulang. Chain masih perlu diuji manual (timing input otomatis tidak presisi). |
| 2026-12-12 | Klarifikasi parent class: pakai **`AnimNotify`** (instan), bukan `AnimNotifyState` (berdurasi). Blueprint `AnimNotify` baru tidak punya graph sama sekali; event **`Received Notify`** ditambahkan lewat **My Blueprint → FUNCTIONS → dropdown Override**. |
