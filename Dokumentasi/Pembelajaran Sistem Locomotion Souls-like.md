# Pembelajaran Sistem Locomotion Souls-like

> **Milestone 2 — Walk / Jog / Run / Jump / Dodge-Roll**
> Proyek: *EpicOfMrVictim* · UE 5.9 · 100% Blueprint · DX11/SM5 · GT 640 / i5-3470
> **Prasyarat:** Milestone 1 selesai. Baca `Pembelajaran Sistem Third Person.md` dulu kalau belum.

---

## CARA BACA DOKUMEN INI (WAJIB DIBACA DULU)

Dokumen ini sengaja dibagi dua bagian supaya kamu tidak bingung mana yang harus dikerjakan:

| Label | Artinya | Apa yang harus kamu lakukan |
|---|---|---|
| ✅ **KERJAKAN** | Langkah tutorial, **wajib dan berurutan** | Ikuti persis di editor. Jangan loncat. |
| 🔍 **CEK** | Verifikasi hasil | Kalau gagal, **jangan lanjut**. Buka Bagian 3 (Troubleshooting). |
| ℹ️ **INFO** | Penjelasan / alasan | **Boleh dibaca, tidak perlu dikerjakan.** |
| ⚠️ **CATATAN** | Koreksi atau pengecualian | Baca sebelum mengerjakan langkah terkait. |

**Kalau target kamu cuma "jadi": kerjakan BAGIAN 1 (Langkah 1, 1B, 2–12) saja.**
**BAGIAN 2 sampai 4 adalah referensi — dibaca kalau penasaran atau ada masalah.**

### Istilah yang paling sering bikin bingung

> ℹ️ **"Buat event" di dokumen ini = menambahkan node `EnhancedInputAction <Nama>` di EventGraph.**
> Bukan *Custom Event*, bukan *Event Dispatcher*.
>
> **Cara membuatnya:** di EventGraph, **klik kanan di area kosong** → ketik nama Input Action
> (mis. `IA_Walk`) → pilih **EnhancedInputAction IA_Walk** (ikon petir). Setelah dibuat, node itu
> akan muncul juga di panel **My Blueprint → GRAPHS**, sama seperti `IA_Move`/`IA_Look` di proyekmu.
>
> Node ini punya beberapa **pin putih (exec)** di sisi kanan:
>
>| Pin | Kapan menyala | Dipakai untuk |
>|---|---|---|
>| `Started` | **Sekali** saat tombol ditekan | Walk mulai, tombol ditekan |
>| `Triggered` | **Terus** selama tombol ditahan / nilainya berubah | Sprint, Look, Move |
>| `Completed` | **Sekali** saat tombol dilepas | Walk selesai, Sprint selesai |
>| `Canceled` | Saat input dibatalkan | Jarang dipakai di milestone ini |
>
> Jadi kalau ada tulisan **`[IA_Walk Started]`**, itu bukan node yang sudah ada — itu **petunjuk
> untuk membuat node `EnhancedInputAction IA_Walk`, lalu memakai pin `Started`-nya.**

---

## 0. Peta Jalan 13 Langkah (termasuk Langkah 1B)

| Langkah | Hasil akhir | Selesai? |
|---|---|---|
| 1 | Cek aset animasi yang tersedia | ☐ |
| **1B** | **Normalisasi animasi: Force Root Lock + Loop (WAJIB sebelum Blend Space)** | ☐ |
| 2 | `BS_Locomotion` (Blend Space 2D) jadi | ☐ |
| 3 | Variabel di `ABP_MrVictim` jadi | ☐ |
| 4 | Anim Graph: Blend Space → Slot → Output | ☐ |
| 5 | `Speed` & `Direction` terisi otomatis | ☐ |
| 6 | Mesh pakai `ABP_MrVictim` | ☐ |
| 7 | 4 Input Action baru dibuat | ☐ |
| 8 | Semua tombol masuk `IMC_Default` | ☐ |
| 9 | Mode Walk (Alt) jalan | ☐ |
| 10 | Sprint + clamp diagonal jalan | ☐ |
| 11 | Jump (wajib lari) + Roll jalan | ☐ |
| 12 | Compile, test PIE, `stat unit` | ☐ |

---

# BAGIAN 1 — TUTORIAL: KERJAKAN BERURUTAN

## ✅ Langkah 1 — Cek aset animasi

**KERJAKAN:**

1. Buka Content Browser, masuk ke `Content/3D_Animations/FIKIFOW_Souls_Locomotions/`.
2. Pastikan 13 aset ini ada:

| No | Nama aset | Dipakai untuk |
|---|---|---|
| 1 | `Anim_Player_Cowok_Idle` | Idle |
| 2 | `Anim_Player_Cowok_Jalan_Ke_Depan` | Walk (satu-satunya) |
| 3 | `Anim_Player_Cowok_Lari_Ke_Depan` | Run depan |
| 4 | `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kanan` | Run depan-kanan |
| 5 | `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kiri` | Run depan-kiri |
| 6 | `Anim_Player_Cowok_Lari_Samping_Kanan` | Run samping kanan |
| 7 | `Anim_Player_Cowok_Lari_Samping_Kiri` | Run samping kiri |
| 8 | `Anim_Player_Cowok_Lari_Ke_Belakang` | Run belakang |
| 9 | `Anim_Player_Cowok_Lari_Ke_Belakang_Miring_Kanan` | Run belakang-kanan |
| 10 | `Anim_Player_Cowok_Lari_Ke_Belakang_Miring_Kiri` | Run belakang-kiri |
| 11 | `Anim_Player_Mulai_Lompat` | Jump start |
| 12 | `Anim_Player_Akhir_Lompat` | Jump end |
| 13 | `Anim_Player_Rolling` | Roll |

🔍 **CEK:** Semua nama di atas persis (tanpa spasi).

> ⚠️ **CATATAN:** Dokumen referensi lama menyebut 8 animasi **Walk**, tapi yang ter-import hanya
> **nomor 2**. Itu tidak masalah — baca INFO di bawah.
>
> ℹ️ **INFO:** Karena `Orient Rotation to Movement` sudah aktif di Milestone 1, tubuh selalu
> menghadap arah gerak. Jadi animasi Walk forward cukup dipakai untuk semua arah.

---

## ✅ Langkah 1B — Normalisasi animasi (WAJIB sebelum Langkah 2)

**Kenapa langkah ini ada:** semua animasi FIKIFOW ter-import dengan **root bone yang berjalan**
(saat uji MCP, `Anim_Player_Cowok_Lari_Ke_Depan`_root_ bergerak `Y = 0 → 326 → 652 → 978 → 1287`
lalu snap balik ke `0`). Karena `Enable Root Motion = false`, mesh ikut bergeser menjauh dari capsule
dan **kembali mendadak** tiap loop. Di Blend Space preview ini terlihat sebagai character "teleport"
saat pindah sample.

**KERJAKAN (bulk, sekali untuk semua animasi):**

1. Di Content Browser, masuk ke `Content/3D_Animations/FIKIFOW_Souls_Locomotions/`.
2. **Blok pilih semua 13 `AnimSequence`** (Ctrl+A di folder tersebut).
3. Klik kanan → **Asset Actions → Bulk Edit via Property Matrix**
   (di UE 5.9 bisa juga disebut **Animation Matrix**).
4. Di Property Matrix, tekan Ctrl+A pada baris, lalu cari `root`.
5. Set **Force Root Lock = ✓** untuk semua. **Jangan** mengaktifkan `Enable Root Motion` —
   kita memakai `Add Movement Input` dari CharacterMovement, bukan animasi yang menggerakkan actor.
6. Cari `loop`, lalu set:
   - **Loop = ✓** untuk `Idle`, `Walk`, dan 8 animasi `Run`.
   - **Loop = ☐** untuk `Anim_Player_Mulai_Lompat`, `Anim_Player_Akhir_Lompat`, `Anim_Player_Rolling`.
7. Klik **Save All** (Ctrl+Shift+S).
8. **Tutup dan buka ulang tab `BS_Locomotion`** supaya preview memakai data baru.

🔍 **CEK:** Di preview Blend Space, gerakkan control point dengan **Ctrl + klik kiri**. Karakter
harus tetap di tempatnya; hanya pose kaki/tangan yang berubah. Tidak ada loncatan posisi.

> ℹ️ **INFO:** `Force Root Lock` mengunci root bone ke reference pose saat evaluasi, sehingga
> pergerakan yang tertanam di FBX dihapus. Ini berbeda dengan `Enable Root Motion`, yang justru
> menyerahkan pergerakan ke animasi — itu akan membuat karakter makin melayang di setup kita.

---

## ✅ Langkah 2 — Buat `BS_Locomotion`

**KERJAKAN:**

1. Klik kanan di folder animasi → **Animation → Blend Space 2D** → nama `BS_Locomotion`.
2. Saat ditanya skeleton, pilih **skeleton yang sama dengan mesh karakter** di `BP_P_MrVictim`.
3. Double-click `BS_Locomotion`. Di panel **Details → Axis Settings** isi:

| Axis | Field | Nilai |
|---|---|---|
| Horizontal (Direction) | Minimum Axis Value | `-180` |
| Horizontal (Direction) | Maximum Axis Value | `180` |
| Horizontal (Direction) | Grid Divisions | `8` |
| Horizontal (Direction) | **Wrap Input** | **✓ centang** |
| Vertical (Speed) | Minimum Axis Value | `0` |
| Vertical (Speed) | Maximum Axis Value | `600` |
| Vertical (Speed) | Grid Divisions | `2` |

4. Isi sample dengan cara **drag animasi dari Content Browser ke titik grid**:

| Titik (Direction, Speed) | Animasi |
|---|---|
| (0, 0) | `Anim_Player_Cowok_Idle` |
| (0, 300) | `Anim_Player_Cowok_Jalan_Ke_Depan` |
| (0, 600) | `Anim_Player_Cowok_Lari_Ke_Depan` |
| (+45, 600) | `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kanan` |
| (−45, 600) | `Anim_Player_Cowok_Lari_Ke_Depan_Miring_Kiri` |
| (+90, 600) | `Anim_Player_Cowok_Lari_Samping_Kanan` |
| (−90, 600) | `Anim_Player_Cowok_Lari_Samping_Kiri` |
| (+135, 600) | `Anim_Player_Cowok_Lari_Ke_Belakang_Miring_Kanan` |
| (−135, 600) | `Anim_Player_Cowok_Lari_Ke_Belakang_Miring_Kiri` |
| (+180, 600) | `Anim_Player_Cowok_Lari_Ke_Belakang` |
| (−180, 600) | `Anim_Player_Cowok_Lari_Ke_Belakang` |

5. **Save** (Ctrl+S).

🔍 **CEK:** Di grid terlihat 11 titik. `Wrap Input` centang.

> ℹ️ **INFO:** `Wrap Input` bikin transisi −180° ↔ +180° mulus. Tanpa itu, karakter akan
> "memutar" animasi saat arah melintasi belakang.

---

## ✅ Langkah 3 — Buat variabel di `ABP_MrVictim`

**KERJAKAN:**

1. Content Browser → klik kanan → **Animation → Animation Blueprint** → nama `ABP_MrVictim`.
   Pilih skeleton yang sama seperti Langkah 2.
2. Buka `ABP_MrVictim` → tab **My Blueprint** → panel **Variables** → klik **+**.
3. Buat 5 variabel ini satu per satu:

| Nama | Tipe | Default |
|---|---|---|
| `Speed` | Float | `0.0` |
| `Direction` | Float | `0.0` |
| `IsWalking` | Bool | `false` |
| `IsSprinting` | Bool | `false` |
| `IsRolling` | Bool | `false` |

4. Compile & Save.

🔍 **CEK:** Kelima variabel muncul di My Blueprint tanpa error merah.

---

## ✅ Langkah 4 — Susun Anim Graph

**KERJAKAN:**

1. Di `ABP_MrVictim`, buka tab **Anim Graph**.
2. Klik kanan → cari **Blend Space Player** → pilih `BS_Locomotion`.
3. Tarik kabel:
   - Variabel `Speed` → pin **Speed** di Blend Space Player.
   - Variabel `Direction` → pin **Direction** di Blend Space Player.
4. Klik kanan → cari **Slot 'DefaultSlot'** → tambahkan.
5. Sambungkan:
   `Blend Space Player` → `Slot 'DefaultSlot'` → **Output Pose**.

🔍 **CEK:** Tidak ada node mengambang. Compile sukses.

> ℹ️ **INFO:** Slot dipakai supaya montage Roll/Jump bisa diputar **di atas** animasi jalan tanpa
> mengganti Blend Space.

---

## ✅ Langkah 5 — Isi `Speed` dan `Direction` otomatis

> ✅ **Status proyek:** langkah ini **sudah diterapkan lewat MCP** di `BP_A_Locomotion`
> (AnimBP milik proyek; nama dokumen `ABP_MrVictim` adalah target penamaan `AGENTS.md`).
> Kalau kamu ingin memasang manual / mengulang, ikuti urutan pin di bawah ini persis.

**KERJAKAN (pin demi pin):**

1. Buka `BP_A_Locomotion` → tab **EventGraph**.
2. Sudah ada `Event Blueprint Update Animation` → pin putih **`then`** → pin putih **`execute`**
   milik `Cast To BP_P_MrVictim`.
3. **⚠️ Yang sering salah:** pin **`Object`** di `Cast To BP_P_MrVictim` **wajib diisi**.
   Tarik dari **`Return Value`** milik `Try Get Pawn Owner` → **`Object`** milik Cast.
   Kalau pin ini kosong, node akan merah **ERROR!** walaupun pin putihnya sudah tersambung.
4. Tarik dari **`As BP P Mr Victim`** (Cast) → pin **`self`** milik **`Get Velocity`**.
   (Tidak perlu `Get Mesh` — `Get Velocity` bisa dipanggil langsung dari Actor.)
5. Tarik **`Return Value`** (`Get Velocity`) → pin **`A`** milik **`VectorLengthXY`**
   (di menu cari *Vector Length XY*; ini yang dipakai, **bukan** `VSize 2D`).
6. Tarik **`Return Value`** (`VectorLengthXY`) → pin **`Speed`** milik **`Set Speed`**.
7. Sambung exec berurutan: **`then`** (Cast) → **`execute`** (`Set Speed`) →
   **`execute`** (`Set Direction`).
8. Biarkan pin **`Direction`** di `Set Direction` = **`0.0`**.
9. **Compile** → **Save All**.

Rangkuman kabel:

```
Event BlueprintUpdateAnimation.then → Cast.execute
TryGetPawnOwner.ReturnValue          → Cast.Object        ← WAJIB
Cast.AsBP P Mr Victim                → GetVelocity.self
GetVelocity.ReturnValue              → VectorLengthXY.A
VectorLengthXY.ReturnValue           → SetSpeed.Speed
Cast.then → SetSpeed.execute → SetDirection.execute
SetDirection.Direction = 0.0
```

🔍 **CEK:** Tidak ada node merah `ERROR!`. Saat PIE, `Speed` berubah saat karakter jalan dan
kembali ke 0 saat diam.

> ℹ️ **INFO:** Ini satu-satunya "update tiap frame" di Milestone 2, dan hanya di AnimBP untuk
> membaca Velocity. **Jangan taruh logika gameplay di sini.**
>
> ⚠️ **CATATAN:** `Direction = 0` karena `Orient Rotation to Movement` aktif. Kalau nanti kamu
> mematikan orient rotation dan ingin strafe murni, hitung selisih yaw `Get Actor Rotation` dengan
> `Get Control Rotation`, lalu masukkan ke `Set Direction`.

---

## ✅ Langkah 6 — Pasang ABP ke Mesh

**KERJAKAN:**

1. Buka `BP_P_MrVictim` → klik komponen **Mesh** → panel **Details**.
2. **Animation Mode** = **Use Animation Blueprint**.
3. **Anim Class** = `ABP_MrVictim`.
4. Compile & Save.

🔍 **CEK:** Di viewport karakter tidak lagi T-pose saat PIE.

---

## ✅ Langkah 7 — Buat 4 Input Action baru

**KERJAKAN:**

Di `Content/InputActions/`, klik kanan → **Input → Input Action** empat kali:

| Nama | Value Type | Trigger | Tombol |
|---|---|---|---|
| `IA_Walk` | Digital (bool) | *(default)* | `Left Alt` |
| `IA_Sprint` | Digital (bool) | **Hold**, Threshold `0.2` | `Space Bar` |
| `IA_Dodge` | Digital (bool) | **Tap**, Threshold `0.2` | `Space Bar` |
| `IA_Jump` | Digital (bool) | *(default)* | `Middle Mouse Button` + `TAB` |

> `IA_Jump` sudah ada dari Milestone 1 — cukup **tambahkan `TAB`** di mapping-nya untuk development.
> Hapus TAB sebelum rilis kalau tombol final tetap Middle Mouse.

🔍 **CEK:** `IA_Sprint` punya trigger `Hold`, `IA_Dodge` punya trigger `Tap`, keduanya threshold `0.2`.

> ⚠️ **CATATAN:** `Space Bar` memang dipakai dua kali. Aman karena Trigger berbeda: Tap menyala saat
> tombol dilepas < 0,2 detik; Hold menyala setelah 0,2 detik. Jangan digabung dalam satu Action.

---

## ✅ Langkah 8 — Daftarkan ke `IMC_Default`

**KERJAKAN:**

1. Buka `IMC_Default`.
2. Di panel **Details → Mappings**, klik **+** empat kali dan pilih berturut-turut:
   `IA_Walk`, `IA_Sprint`, `IA_Dodge`, `IA_Jump`.
3. Perbarui binding `IA_Jump` agar punya `Middle Mouse Button` **dan** `TAB`.
4. Save.

🔍 **CEK:** Di `IMC_Default` ada 7 Action: Move, Look, Jump, Walk, Sprint, Dodge (+ map lama).

---

## ✅ Langkah 9 — Graph: Mode Walk

> ✅ **Status proyek:** langkah ini **sudah diperbaiki lewat MCP** di `BP_P_MrVictim`
> (compile & save sukses). Ikuti urutan di bawah kalau ingin mengulang manual.

**KERJAKAN (langkah demi langkah):**

1. **Buat dulu variabel milik `BP_P_MrVictim`** (ini yang sering terlewat):
   - Panel **My Blueprint → Variables → +**, buat 3 Bool: `IsWalking`, `IsSprinting`, `IsRolling`
     (default `false`).
   - ⚠️ Jangan mengambil variabel dari `BP_A_Locomotion` (AnimBP) lewat Content Browser — nanti
     node `Set IsWalking` bersasar ke kelas AnimBP dan BP jadi error.
2. Buka `BP_P_MrVictim` → tab **EventGraph**.
3. **Buat node event `IA_Walk`:** klik kanan di area kosong → ketik `IA_Walk` → pilih
   **EnhancedInputAction IA_Walk** (ikon petir).
   - Kalau tidak muncul, pastikan `IA_Walk` sudah ada di `IMC_Default` (Langkah 8) dan matikan
     *Context Sensitive* di popup pencarian.
4. Node itu muncul di panel **My Blueprint → GRAPHS** bernama `EnhancedInputAction IA_Walk`.
5. Tambahkan node **`Get Character Movement`** (kategori *Character*). Dari pin
   **`CharacterMovement`**-nya, sambungkan ke pin **`self`** pada **kedua** node `Set Max Walk Speed`.
   ⚠️ Tanpa ini, `Set Max Walk Speed` error karena `Target` kosong.
6. Dari pin putih **`Started`**, sambungkan ke:
   - `Set IsWalking` (milik **BP_P_MrVictim**, kategori `Locomotion`) → `true`
   - `Set Max Walk Speed` → `300`
7. Dari pin putih **`Completed`**, sambungkan ke:
   - `Set IsWalking` (milik **BP_P_MrVictim**) → `false`
   - `Set Max Walk Speed` → `400`

Rangkuman kabel:

```
[EnhancedInputAction IA_Walk]
   │ Started ──► Set IsWalking (true)  ──► Set Max Walk Speed (300)
   │ Completed─► Set IsWalking (false) ──► Set Max Walk Speed (400)
                      ↑
      Get CharacterMovement ──► pin self kedua node Set Max Walk Speed
```

> Cara cepat membuat `Set ...`: tarik pin dari variabel `IsWalking` **di My Blueprint BP_P_MrVictim**
> ke graph → pilih **Set**, atau klik kanan → ketik `Set IsWalking` → pilih yang kategorinya
> **`Locomotion`**, bukan yang bertuliskan `/BP_A_Locomotion_C`.

🔍 **CEK:** Compile sukses, tidak ada node merah. Tahan Alt + WASD → karakter melambat; lepas Alt →
kembali ke kecepatan base.

> ℹ️ **INFO:** Variabel `IsWalking` di AnimBP boleh disinkronkan di Langkah 5 EventGraph:
> `Cast to BP_P_MrVictim` → `Get IsWalking` → `Set IsWalking` (AnimBP). Tidak wajib untuk
> pergerakan, tapi berguna kalau nanti animasi Walk dibedakan.

---

## ✅ Langkah 10 — Graph: Sprint + clamp diagonal

> ✅ **Status proyek:** sudah diperbaiki lewat MCP (compile & save sukses). Prosedur manual di bawah
> sekarang lengkap.

**KERJAKAN:**

1. **Buat node event `IA_Sprint`** dengan cara yang sama seperti Langkah 9 poin 3
   (klik kanan → `IA_Sprint` → **EnhancedInputAction IA_Sprint**).
2. **Siapkan kondisi Branch (`IsWalking == false`):**
   - Tambahkan `Get IsWalking` (kategori `Locomotion`, **milik `BP_P_MrVictim`**).
   - Tambahkan node **`NOT Boolean`** (`Math|Boolean|NOTBoolean`).
   - Sambungkan: `Get IsWalking.IsWalking` → `NOT.A` → **`Branch.Condition`**.
   - ⚠️ Jangan mengambil `Get IsWalking` dari `BP_A_Locomotion` (AnimBP).
3. **Sambungkan pin `Triggered` dan `Completed`:**

```
[EnhancedInputAction IA_Sprint]
   │ Triggered ──► Branch.execute
   │                └─ (then) ──► Set Max Walk Speed (600) ──► Set IsSprinting (true)
   │ Completed ──► Set Max Walk Speed (400) ──► Set IsSprinting (false)

Get IsWalking ──► NOT Boolean ──► Branch.Condition
```

4. **Target `Set Max Walk Speed`:** pakai lagi node **`Get Character Movement`** dari Langkah 9.
   Sambungkan `CharacterMovement` ke pin **`self`** pada node 600 **dan** 400.
   ⚠️ Tanpa ini BP error/warning.
5. ⚠️ **Jangan membuat node `Set IsWalking` di bagian Sprint.** Kalau ada node `Set IsWalking`
   dengan pin `execute` kosong, **hapus** — itu penyebab warning *"was pruned because its Exec pin
   is not connected"*. Yang benar di `Completed` adalah **`Set IsSprinting (false)`**.

**Clamp diagonal** — sisipkan di antara `Action Value` (`IA_Move`) dan `Break Vector 2D`:

```
Action Value → VSize 2D → Branch (> 1.0)
                              ├─ true  → Normalize 2D
                              └─ false → nilai asli
                         → Break Vector 2D → X, Y
```

6. Bungkus dua `Add Movement Input` dengan `Branch (IsRolling == false)`.

🔍 **CEK:** Hold Space + WASD lebih cepat. W+D tidak 41% lebih cepat. Stick gamepad sedikit tetap pelan.

> ℹ️ **INFO:** `Normalize 2D` tanpa syarat merusak input analog. Itu sebabnya ada Branch `> 1.0`.

---

## ✅ Langkah 11 — Graph: Jump + Roll

**KERJAKAN:**

1. Buat montage dulu:
   - Klik kanan `Anim_Player_Rolling` → **Create → Anim Montage** → nama `AM_Roll`.
   - Pastikan **Slot = DefaultSlot** dan **Enable Auto Blend Out = ✓**. Save.

2. **Buat node event `IA_Jump`** (klik kanan → `IA_Jump` → **EnhancedInputAction IA_Jump**),
   lalu sambungkan **pin `Triggered`**:

```
[EnhancedInputAction IA_Jump]
   └─ Triggered ──► Branch (IsSprinting == true)
                      └─► Jump
```

3. **Buat node event `IA_Dodge`** (klik kanan → `IA_Dodge` → **EnhancedInputAction IA_Dodge**),
   lalu sambungkan **pin `Triggered`**:

```
[EnhancedInputAction IA_Dodge]
   └─ Triggered ──► Branch (IsRolling == false)
          ├─ Set IsRolling = true
          ├─ Play Anim Montage (AM_Roll)
          └─ Set Timer by Function Name "FinishRoll"
                Time = Montage Length
```

4. Buat fungsi `FinishRoll` (di My Blueprint → Functions) yang isinya hanya:
   `Set IsRolling = false`.

🔍 **CEK:** Space diam = roll. Space + WASD lama = lari. TAB/Middle Mouse saat lari = lompat.

---

## ✅ Langkah 12 — Compile, test, ukur

**KERJAKAN:**

1. Compile `ABP_MrVictim`, compile `BP_P_MrVictim`, lalu **Save All** (Ctrl+Shift+S).
2. PIE → tekan `~` → ketik `stat unit` dan `stat fps`.
3. Uji urutan ini:
   - Diam → Idle
   - Alt + WASD → Walk pelan
   - Lepas Alt → Jog
   - Hold Space + WASD → Lari
   - Tap Space → Roll
   - Hold Space + WASD lalu TAB → Lompat
4. Catat angka **Game / Draw / GPU**. Target < 33 ms (atau < 16,7 ms untuk 60 FPS).

🔍 **CEK:** Tidak ada error di Compiler Results. FPS tidak turun drastis dibanding Milestone 1.

---

# BAGIAN 2 — REFERENSI (INFO SAJA, TIDAK DIKERJAKAN)

## Konsep Dasar (INFO)

| Mode | Input | Speed | Animasi |
|---|---|---|---|
| Idle | — | 0 | `Anim_Player_Cowok_Idle` |
| Walk | Hold Alt + WASD | 300 | `Anim_Player_Cowok_Jalan_Ke_Depan` |
| Base/Jog | WASD | 400 | 8 animasi Run |
| Run | Hold Space + WASD | 600 | 8 animasi Run |
| Jump | Middle Mouse / TAB (dev) | — | Start + End |
| Roll | Tap Space | — | `Anim_Player_Rolling` |

Blend Space 2D mengubah `Speed` + `Direction` jadi satu pose dengan interpolasi — lebih murah
daripada puluhan state transition.

## Alasan Pemilihan Node ("The Why") (INFO)

| Keputusan | Kenapa | Kalau tidak |
|---|---|---|
| Blend Space 2D | Satu interpolasi per frame | State Machine banyak transisi, rawan error |
| Walk 1 animasi | Orient Rotation membuat arah = 0 | Harus import 7 animasi ekstra |
| Hold + Tap trigger | Space bisa dua fungsi | Harus pakai Timer di Tick |
| `VSize 2D` dari Velocity | Kecepatan mengikuti akselerasi nyata | Anim berhenti mendadak saat tombol dilepas |
| Montage Roll | Diputar sekali lalu balik ke locomotion | State roll permanen lebih rumit |
| Branch `IsRolling` | Mencegah meluncur saat guling | Karakter geser saat animasi |
| Branch `IsSprinting` | Jump hanya saat lari (Souls-like) | Bisa lompat diam |

## Alur Logika (Flow) (INFO)

**Exec Walk:** Started → `IsWalking=true` → Speed 300 → Completed → false → 400.

**Exec Sprint:** Triggered → Branch !Walking → Speed 600 → Completed → 400.

**Exec Move:** Action Value → clamp → Break 2D → AddMovementInput(Right, X) → AddMovementInput(Forward, Y).

**Exec Jump:** Triggered → Branch IsSprinting → Jump.

**Exec Roll:** Triggered → Branch !IsRolling → montage → Timer → `FinishRoll`.

**Data ke AnimBP:** Velocity → VSize2D → `Speed`; Direction = 0 → Blend Space → Slot → Output Pose.

## Catatan Performa Low-Spec (INFO)

- Tidak ada `Event Tick` gameplay. Satu-satunya update per frame ada di AnimBP untuk membaca Velocity.
- 8 animasi Run dipakai ulang untuk Jog dan Sprint — tidak ada VRAM tambahan.
- Montage Roll hanya diputar sekali.
- Clamp diagonal beberapa operasi ALU, hanya saat magnitude > 1.
- Jangan tambah IK, cloth, Niagara, atau layer additive di milestone ini.
- Setiap selesai satu langkah, jalankan `stat unit`. Game/Draw/GPU harus < 33 ms.

---

# BAGIAN 3 — TROUBLESHOOTING (INFO — baca kalau ada masalah)

| Gejala | Penyebab | Solusi |
|---|---|---|
| Karakter teleport / loncat posisi di preview Blend Space | Root bone animasi berjalan, `Force Root Lock` masih mati | **Langkah 1B** — bulk set Force Root Lock ✓, jangan aktifkan Enable Root Motion |
| Karakter balik ke titik awal tiap akhir animasi | `Loop = false` pada Idle/Walk/Run | Langkah 1B — set Loop ✓ untuk locomotion, biarkan mati untuk Jump/Roll |
| Node `IA_Walk` / `IA_Sprint` tidak muncul saat dicari | Input Action belum masuk `IMC_Default`, atau `Context Sensitive` masih aktif | Langkah 8 + matikan Context Sensitive, lalu cari lagi |
| Bingung "buat event" maksudnya apa | Istilah `EnhancedInputAction <Nama>` belum dijelaskan | Lihat **Istilah yang paling sering bikin bingung** di awal dokumen |
| `Set IsWalking` merah / menyasar `/BP_A_Locomotion_C` | Variabel diambil dari AnimBP lewat Content Browser | Langkah 9 poin 1: buat variabel Bool di `BP_P_MrVictim`, pakai node kategori `Locomotion` |
| `Set Max Walk Speed` merah karena `self` kosong | Target CharacterMovement belum diisi | Langkah 9 poin 5: `Get CharacterMovement.CharacterMovement` → pin `self` |
| Warning *"Set IsWalking was pruned because its Exec pin is not connected"* | Ada node `Set IsWalking` sisa/exec kosong di bagian Sprint | Hapus node itu; di `Completed` pakai `Set IsSprinting(false)` (Langkah 10 poin 5) |
| `Branch.Condition` kosong | `Get IsWalking` belum dihubungkan lewat `NOT Boolean` | Langkah 10 poin 2: `GetIsWalking → NOT → Branch.Condition` |
| `Cast To BP_P_MrVictim` merah `ERROR!` | Pin **Object** kosong; hanya pin putih yang tersambung | Langkah 5 poin 3: `TryGetPawnOwner.ReturnValue` → `Cast.Object` |
| Node `VSize 2D` tidak ditemukan | Di proyek ini node yang tersedia bernama `VectorLengthXY` | Langkah 5 poin 5: pakai **Vector Length XY** |
| T-pose | Animation Mode bukan Use Animation Blueprint | Kembali ke Langkah 6 |
| Blend Space diam | `Speed` tidak terisi | Cek Cast di Langkah 5 |
| Walk tidak aktif | `IA_Walk` belum di IMC | Langkah 8 |
| Hold Space tidak lari | Trigger Hold belum ada | Langkah 7 |
| Tap Space tidak roll | Trigger Tap belum ada / `IsRolling` masih true | Langkah 7 + cek `FinishRoll` |
| Sprint + Roll bareng | Threshold beda | Samakan `0.2` |
| Jump tidak jalan | `IsSprinting` false | Lari dulu |
| Roll tapi meluncur | `AddMovementInput` tidak di-gate | Langkah 10 poin 3 |
| Jalan saat diam | `Speed` dari input, bukan Velocity | Langkah 5 |
| W+D cepat | Clamp belum ada | Langkah 10 poin 2 |
| Gamepad sedikit jadi penuh | Normalize tanpa Branch | Langkah 10 poin 2 |

---

# BAGIAN 4 — CHECKLIST DEFINITION OF DONE (INFO)

- [ ] Semua 13 animasi: **Force Root Lock ✓**, `Enable Root Motion` tetap mati, Loop sesuai Langkah 1B.
- [ ] Preview Blend Space tidak teleport saat control point digeser.
- [ ] `BS_Locomotion`: Direction −180…180 + Wrap Input ✓, Speed 0…600, 11 sample.
- [ ] `ABP_MrVictim`: 5 variabel, Blend Space Player → Slot → Output Pose.
- [ ] Mesh `BP_P_MrVictim` = Use Animation Blueprint → `ABP_MrVictim`.
- [ ] `IA_Walk`, `IA_Sprint`, `IA_Dodge`, `IA_Jump` terdaftar di `IMC_Default`.
- [ ] Hold = Sprint, Tap = Roll, threshold sama `0.2`.
- [ ] Speed Walk 300 / Base 400 / Sprint 600 sesuai sample Blend Space.
- [ ] `IsWalking` blokir Sprint; `IsSprinting` izinkan Jump; `IsRolling` blokir Move.
- [ ] `AM_Roll` diputar via Slot dan `FinishRoll` mengembalikan `IsRolling=false`.
- [ ] Clamp diagonal bersyarat terpasang.
- [ ] Tidak ada `Event Tick` gameplay baru.
- [ ] PIE: Idle/Walk/Jog/Sprint/Jump/Roll berfungsi, `stat unit` < 33 ms.

---

## Catatan Perubahan

| Tanggal | Milestone | Perubahan |
|---|---|---|
| 2026-12-07 | 2 | Dokumen dibuat dengan desain locomotion Souls-like. |
| 2026-12-07 | 2 | **Ditulis ulang agar jelas:** tutorial dipisah menjadi **BAGIAN 1 (Langkah 1–12, ✅ KERJAKAN)**, INFO dipindah ke **BAGIAN 2**, troubleshooting ke **BAGIAN 3**, checklist ke **BAGIAN 4**. Ditambahkan legenda label dan peta jalan 12 langkah. |
| 2026-12-07 | 2 | **Langkah 1B ditambahkan & diterapkan via MCP:** animasi FIKIFOW punya root bone berjalan (Y 0→1287) dengan Enable Root Motion mati, menyebabkan teleport di preview Blend Space. Bulk set **Force Root Lock = True** pada 13 animasi + Loop True untuk Idle/Walk/Run, Loop False untuk Jump/Roll. |
| 2026-12-07 | 2 | **Langkah 5 diterapkan via MCP & didokumentasikan ulang:** di `BP_A_Locomotion` disambungkan `TryGetPawnOwner → Cast.Object → GetVelocity → VectorLengthXY → SetSpeed`, lalu `SetSpeed → SetDirection(0.0)`. Compile & save sukses. Dokumen diperjelas: pin Object wajib diisi (penyebab `ERROR!`) dan node yang dipakai `VectorLengthXY`, bukan `VSize 2D`. |
| 2026-12-08 | 2 | **Perjelas istilah "buat event":** ditambahkan glosarium `EnhancedInputAction <Nama>` + tabel pin `Started/Triggered/Completed`, Langkah 9–11 ditulis pin-demi-pin, troubleshooting node IA tidak muncul. |
| 2026-12-08 | 2 | **Langkah 9 diperbaiki via MCP:** `Set IsWalking` sebelumnya menyasar AnimBP (`/BP_A_Locomotion_C`) dan `Set Max Walk Speed` punya `self` kosong. Dibuat 3 variabel Bool di `BP_P_MrVictim`, node `Set IsWalking` diganti ke kategori `Locomotion`, ditambah `Get CharacterMovement → self`. Compile & save sukses. |
| 2026-12-08 | 2 | **Langkah 10 diperbaiki via MCP:** dihapus node `Set IsWalking` yatim (penyebab warning *pruned*), ditambahkan `Get IsWalking → NOT Boolean → Branch.Condition`, serta `Get CharacterMovement → self` pada node 600/400. Compile & save sukses. Dokumen Langkah 10 kini memuat langkah CharacterMovement & kondisi Branch. |

### Langkah berikutnya (Milestone 3)

1. `BPAC_Stamina` — stamina untuk Sprint, Roll, dan serangan.
2. `BPAC_Health` + `BPI_Damageable`.
3. Event Dispatcher `OnStaminaChanged` / `OnHealthChanged` ke UI (tanpa polling).
4. `DA_PlayerStats` untuk HP, stamina cost, dan kecepatan (keluar dari hardcode).
