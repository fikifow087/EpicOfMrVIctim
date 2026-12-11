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

## Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-11 | Dokumen dibuat. Diagnosis: `GroundFriction`/`BrakingDecelerationWalking` baru dikembalikan saat montage selesai (frame 44) sehingga kapsul meluncur saat bangun (mulai frame 26). Solusi: Anim Notify di frame 26 → `StopRollSlide` + `Stop Movement Immediately`. |
| 2026-12-12 | Nama aset diseragamkan mengikuti proyek: `Anim_Player_Rolling_ANotify` (sebelumnya ditulis `AN_RollStopSlide`). Tidak ada aset yang di-rename. |
| 2026-12-12 | Dicek via MCP: Bagian C sudah terpasang di `FinishRoll` (`... → Set BrakingDecelerationWalking 1800 → Stop Movement Immediately`). Tidak ada perubahan graph. |
| 2026-12-12 | Klarifikasi parent class: pakai **`AnimNotify`** (instan), bukan `AnimNotifyState` (berdurasi). Blueprint `AnimNotify` baru tidak punya graph sama sekali; event **`Received Notify`** ditambahkan lewat **My Blueprint → FUNCTIONS → dropdown Override**. |
