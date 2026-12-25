# Pembelajaran Sistem Pivot Crosshair & Lock Target SoulsLike

> **Milestone 1 — Pivot Crosshair + Lock Target (simulasi tanpa musuh)**
> Proyek: *EpicOfMrVictim* · UE 5.9 · 100% Blueprint · Target 30 FPS (GT 640 / i5-3470)
> Folder sistem: `/Game/Systems/FIKIFOW_Crosshair_and_LockOn/`
> Status: **TERIMPLEMENTASI & SELF-CONTAINED** — logika ada di `LockOn_B_AC` (input, crosshair, scan, lock, kamera), target simulasi `TestTarget_B_A`, interface `LockOnTarget_B_I`, crosshair `Crosshair_UI_WB`, input `LockOn_IA` (sudah termapping di `IMC_Default`).
> **Milestone 2 BELUM dikerjakan** dan sengaja ditunda (lihat bagian terakhir).

> **Cek cepat kondisi sekarang:**
>
> | Hal | Kondisi |
> |---|---|
> | `MrVictim_BP_C` | hanya memasang komponen `LockOn_B_AC` (tidak ada node crosshair/input/lock) |
> | Input lock | event `LockOn_IA` ada **di dalam** `LockOn_B_AC` |
> | Crosshair | dibuat & ditampilkan dari `LockOn_B_AC.BeginPlay` (hanya pemain lokal) |
> | Target simulasi | `TestTarget_B_A` mengimplement `LockOnTarget_B_I` |
> | `LockOn_B_A` (Actor lama) | sudah dihapus |

---

## 0. Ringkasan

Di game Souls-like, crosshair dan lock-on bekerja berdua:

- **Crosshair** = "tukang seleksi". Ia melihat ke arah kamera dan memilih actor yang sedang ditunjuk.
- **Lock-on** = "tukang kunci kamera". Begitu target dipilih, kamera berhenti bebas dan terus menghadap target.

```
pemain mengarahkan kamera
        │
        ▼
crosshair (titik tengah layar)
        │ line trace
        ▼
actor terkena? ── tidak ──► tidak ada kandidat
        │ ya
        ▼
kandidat terkunci (highlight)
        │ tekan tombol lock
        ▼
kamera mengikuti target sampai dilepas / target hilang
```

Karena game belum punya sistem musuh dan spawn, **Milestone 1 memakai target simulasi**: actor kotak sederhana yang mengimplementasikan interface yang sama dengan musuh nanti. Saat sistem musuh dibuat, musuh tinggal implement interface itu dan lock-on langsung berfungsi tanpa mengubah komponen lock-on.

---

## CARA MEMBACA DOKUMEN INI

| Label | Artinya |
|---|---|
| ✅ **KERJAKAN** | Langkah tutorial, kerjakan berurutan |
| 🔍 **CEK** | Verifikasi sebelum lanjut |
| ℹ️ **INFO** | Penjelasan saja |
| 🧩 **OPSIONAL** | Boleh dilewati |
| ⛔ **MILESTONE 2** | Belum boleh dikerjakan sekarang |

---

## 1. Konsep Dasar

### 1.1 Tiga konsep utama

| Konsep | Arti sederhana | Di sistem kita |
|---|---|---|
| **Pivot** | Titik pusat kamera | Kamera SpringArm milik `MrVictim_BP_C` |
| **Crosshair** | Penunjuk di tengah layar | `WBP_Crosshair` |
| **Lock target** | Target yang "dikunci" kamera | Variabel `LockedTarget` di `BPAC_LockOn` |

### 1.2 Kenapa crosshair memilih, bukan lock-on memilih sendiri?

Ada dua cara memilih target:

1. **Otomatis** (target terdekat / paling di depan) → mudah, tapi pemain tidak bisa memilih.
2. **Crosshair** (apa yang ditunjuk pemain) → pemain menentukan sendiri, sama seperti Elden Ring saat mengarahkan kamera lalu menekan lock.

Milestone 1 memakai cara kedua: **crosshair dulu, baru lock**. Kalau saat menekan lock tidak ada kandidat di crosshair, tidak terjadi apa-apa (bisa ditambah fallback terdekat di Milestone 2).

### 1.3 Bagaimana target dipilih? (line trace)

```
Posisi kamera ──────────────► arah kamera ──────────────► 1500 cm
        │
        └─ Line Trace By Channel (Visibility)
              └─ kena actor apa?
                   ├─ actor implements BPI_LockOnTarget? → kandidat
                   └─ bukan target / kena dinding       → tidak ada kandidat
```

Yang penting: trace dimulai dari **kamera**, bukan dari badan karakter. Crosshair ada di tengah layar, jadi arahnya = arah kamera.

### 1.4 Kenapa ada interface?

Kalau lock-on mencari target dengan `Cast To Enemy_BP`, nanti setiap jenis musuh harus ditambah cast. Dengan interface:

```
BPI_LockOnTarget
  ├─ CanBeLockedOn() → Boolean
  ├─ GetLockOnLocation() → Vector
  └─ SetFocused(Boolean)
```

Semua actor (musuh, boss, NPC, target simulasi) cukup implement interface itu. Lock-on tidak peduli actor-nya apa.

### 1.5 Target simulasi (karena belum ada musuh)

`BP_TestTarget` adalah Actor sederhana:

- Mesh kotak/silinder sebagai badan.
- Implement `BPI_LockOnTarget`.
- Bisa di-highlight saat crosshair mengarah ke dia.

Nanti saat musuh asli dibuat, musuh mengimplement interface yang sama. **Tidak ada perubahan di lock-on.**

### 1.6 Apa yang otomatis vs yang dibuat

| Kebutuhan | Otomatis? | Catatan |
|---|---|---|
| Kamera third person | ✅ | SpringArm + Camera sudah ada |
| Rotasi kamera dari mouse | ✅ | `IA_Look` |
| Gerak karakter | ✅ | `CharacterMovement` |
| Deteksi crosshair | ❌ | line trace buatan kita |
| Kunci kamera ke target | ❌ | timer + RInterp |
| Putus lock saat target hilang | ❌ | validasi tiap scan |
| Highlight target | ❌ | interface `SetFocused` |
| Target simulasi | ❌ | `BP_TestTarget` |

### 1.7 Hasil akhir Milestone 1

- Crosshair kecil di tengah layar.
- Saat crosshair mengenai target, crosshair berubah warna (mis. putih → kuning).
- Tekan tombol lock → kamera berputar halus menghadap target.
- Tekan lagi → lepas.
- Target terlalu jauh, hilang LOS (tertutup dinding), atau hancur → lock otomatis lepas.
- Bisa diuji tanpa musuh, cukup dengan 3–5 `BP_TestTarget` di level.

---

## 2. Alasan Pemilihan Node ("The Why")

| Keputusan | Kenapa dipilih | Kalau pakai alternatif |
|---|---|---|
| **Line Trace By Channel (Visibility)** | Murah, tepat, hanya 1 garis per scan | Sphere trace lebih mahal dan kurang presisi untuk crosshair |
| **Trace dari kamera** | Crosshair ada di tengah layar → pusatnya kamera | Trace dari badan karakter sering meleset saat kamera menengok |
| **Interface `BPI_LockOnTarget`** | Lock-on tidak bergantung pada class musuh | Cast ke tiap class musuh → harus diubah setiap ada musuh baru |
| **Timer scan 0,1 detik** | Project melarang `Event Tick`; 10×/detik cukup untuk crosshair | Tick: kerja tiap frame di tiap pawn (boros di i5-3470) |
| **Event Tick komponen hanya saat lock + RInterp To (pengecualian disetujui pemilik proyek)** | Kamera + proyeksi pin harus ikut tiap frame agar pin tidak getar dan kamera kembali mulus ke pin yang dikunci; tick dimatikan di `BeginPlay`, `BreakLock`, dan saat target tidak valid | Timer 0,05 s: kamera maju per 50 ms → pin terlihat patah-patah; memanggil `GetLockOnLocation` tiap update → pin bisa pindah |
| **RInterp To (Rotator)** | Interpolasi rotasi yang benar (menangani sudut), bukan Lerp biasa | Lerp pada Euler bisa berputar aneh saat melewati 180° |
| **Find Look at Rotation** | Menghitung rotasi dari kamera ke target dengan satu node | Menghitung pitch/yaw sendiri pakai atan → rumit & mudah salah |
| **Scan terus-menerus, lock hanya saat tombol** | Crosshair butuh feedback tiap saat; lock hanya saat diminta | Scan hanya saat tombol: highlight crosshair tertinggal |
| **Simpan `LockedTarget` sebagai aktor** | Bisa dicek `Is Valid`, jarak, dan LOS tiap update | Menyimpan lokasi saja: target bergerak tidak terikuti |
| **Tombol lock dicabang `Is Locked`** | Satu tombol: tekan = lock, tekan lagi = lepas | Dua tombol terpisah: tidak seperti Souls |
| **Look input diabaikan saat locked** | Mencegah mouse "berkelahi" dengan kamera lock | Mouse tetap aktif: kamera goyang saat lock |
| **Target simulasi pakai interface yang sama** | Saat musuh asli ada, tidak perlu ubah lock-on | Sistem lock-on harus ditulis ulang saat musuh masuk |

---

## 3. Alur Logika (Flow)

### 3.1 Scan crosshair (timer 0,1 s)

> ⚠️ Alur di bawah adalah **versi lama** (satu line trace lurus dari kamera). Sejak 2026-12-25 scan memakai **grid di dalam crosshair outline box** — lihat bagian 3.6.

```
ScanCrosshair
  → Get Player Camera Manager
  → Start = Get Camera Location
  → End   = Start + (Get Camera Rotation → Get Forward Vector) × TraceDistance (1500)
  → Line Trace By Channel
        TraceChannel = Visibility
        ActorsToIgnore = [self pawn]
  → Branch (ReturnValue / bHit)
      True:
        → Break Hit Result → Hit Actor
        → Branch (Hit Actor implements BPI_LockOnTarget?)
            True:
              → Call CanBeLockedOn → Branch
                  True  → Set CandidateActor = Hit Actor
                        → WBP_Crosshair → SetColor(kuning)
                  False → ClearCandidate
            False → ClearCandidate
      False → ClearCandidate

ClearCandidate
  → Branch (CandidateActor != LockedTarget)
      True → Set CandidateActor = None
           → WBP_Crosshair → SetColor(putih)
```

### 3.2 Tombol lock (input)

> ℹ️ Sejak 2026-12-25 `ToggleLock` memanggil `ScanCrosshair` **dulu**, baru membaca `self.CandidateActor` (data segar, bukan hasil scan lama).

```
IA_LockOn (Triggered)
  → Branch (Is Valid LockedTarget)
      True  → BreakLock
      False → Branch (Is Valid CandidateActor)
                True  → Set LockedTarget = CandidateActor
                      → Set LockedPinLocation = CandidatePinLocation   (pin dipatok di sini)
                      → SetCrosshairColorIfValid(putih)
                      → Set Component Tick Enabled (true)
                      → UpdateLockCamera(0.0)                          (tampilkan pin langsung)
                False → (tidak terjadi apa-apa)
```

> ℹ️ Sejak 2026-12-25 `LockedPinLocation` dipatok **sekali** saat lock (dari `CandidatePinLocation` hasil scan). Update kamera berikutnya tidak pernah mengambil pin lain dari target yang sama.

### 3.3 Update kamera saat lock (Event Tick, hanya saat lock)

> ℹ️ Sejak 2026-12-25 `UpdateLockCamera` **tidak lagi** memanggil `GetLockOnLocation`. Pin yang dikunci dipatok di `LockedPinLocation` saat lock (`ToggleLock`), lalu dipakai terus sampai lock lepas. Update berjalan per frame lewat `ReceiveTick` komponen yang hanya aktif saat lock (pengecualian `Event Tick` yang disetujui pemilik proyek; lihat 3.6 dan bagian 4).

```
ReceiveTick (DeltaSeconds)          ← hanya aktif saat lock
  → Branch (Is Valid LockedTarget)
      False → Set Component Tick Enabled (false)
      True  → UpdateLockCamera(DeltaSeconds)

UpdateLockCamera (DeltaSeconds)
  → TargetLoc = LockedPinLocation    (pin yang dipatok saat lock)
  → CamLoc    = Player Camera Manager → Get Camera Location
  → DesiredRot = Find Look at Rotation (CamLoc, TargetLoc)
  → CurrentRot = Player Controller → Get Control Rotation
  → NewRot = RInterp To (CurrentRot, DesiredRot, DeltaSeconds, LockInterpSpeed)
  → Player Controller → Set Control Rotation (NewRot)
  → ProjectWorldToScreen(TargetLoc) → SetPinTargetScreenPosition / HidePinTarget

  → Jarak = Distance (CamLoc, TargetLoc)
  → Branch (Jarak > MaxLockDistance)
      True → BreakLock
      False → (Line of sight check opsional)
```

### 3.4 Break lock

> ℹ️ Sejak 2026-12-25 `BreakLock` mematikan tick komponen (`Set Component Tick Enabled (false)`), mengosongkan `LockedTarget` dan `LockedPinLocation`, memanggil `HidePinTarget` pada `Crosshair_UI_WB`, dan mengembalikan warna bar + pin ke hitam `(0,0,0,1)`.

```
BreakLock
  → Set Component Tick Enabled (false)
  → Set LockedTarget = None
  → Set LockedPinLocation = (0, 0, 0)
  → WBP_Crosshair → HidePinTarget
  → CrosshairRef → SetCrosshairColor(hitam)
```

### 3.5 Urutan kenapa harus begitu

- Scan **sebelum** lock: kandidat harus ada sebelum tombol berguna.
- Tick kamera dinyalakan **setelah** target valid, dimatikan saat lepas atau target tidak valid: tidak ada biaya saat tidak lock.
- Pin dipatok sekali saat lock: kamera dan pin target tetap fokus ke titik yang sama walaupun mouse digeser; `GetLockOnLocation` hanya dipakai saat scan/`ToggleLock`.
- Validasi **setiap** update kamera: target bisa keluar jangkauan atau hancur.
- Crosshair di-update hanya saat kandidat berubah (bukan tiap scan) supaya widget tidak kerja berulang.

---

### 3.6 Crosshair outline box, casting, dan crosshair pin target (gaya Elden Ring, 2026-12-25)

Titik crosshair di tengah diganti **kotak outline** (4 `Image` bar tipis 2 px di `Crosshair_UI_WB`: `CrosshairBox_Top_IMG`, `CrosshairBox_Bottom_IMG`, `CrosshairBox_Left_IMG`, `CrosshairBox_Right_IMG`, anchor 0,5/0,5). Ukuran kotak diatur fungsi widget `SetCrosshairBoxSize(Width, Height)` yang dipanggil dari `ReceiveBeginPlay` dengan nilai `CrosshairBoxWidth` / `CrosshairBoxHeight` (default **120 × 120**).

```
ScanCrosshair (timer 0,1 s)
  → Baca ViewportSize + CrosshairBoxWidth/Height
  → Grid N×N titik di dalam kotak, N = max(CrosshairBoxCastGridSize, 2)  (default 15)
        titik tersebar merata dari tepi kiri-atas sampai tepi kanan-bawah kotak
        (langkah = Width/(N-1) atau Height/(N-1), jadi seluruh area outline tercakup)
  → Untuk tiap titik:
        DeprojectScreenPositionToWorld(titik) → Start, arah → End = Start + arah × TraceDistance
        LineTraceSingle (Visibility, ActorsToIgnore = [owner])
        Hit hanya diterima jika:
            komponen yang kena bertag "LockTrigger"
            actor mengimplement LockOnTarget_B_I dan CanBeLockedOn = true
        → Hit dianggap kandidat dengan skor:
            jarak 2D proyeksi layar pin (GetLockOnLocation) ke TITIK TENGAH kotak
            (VSize2D(ScreenPos - ViewportCenter))
        → Simpan yang skor terkecil (pin terdekat ke pusat kotak)
  → Jika ada kandidat: CandidateActor = aktor, CandidatePinLocation = pin
    Jika tidak ada: ClearCandidate (CandidateActor = None)

Debug outline box
  → CrosshairBoxDebugDraw = true di komponen LockOn_B_AC (Instance Editable)
  → ScanCrosshair → DrawCrosshairBoxDebug: 4 × DrawDebugLine merah (durasi 0,15 s)
    pada jarak 300 dari kamera, di sudut kotak yang sama dengan UMG

TestTarget_B_A.GetLockOnLocation
  → Pilih komponen bertag "LockPoint" yang proyeksi layarnya PALING DEKAT ke tengah viewport
    (bukan lagi skor Dot(delta, camForward)/distance)

ReceiveTick (DeltaSeconds, hanya saat lock) → UpdateLockCamera(DeltaSeconds)
  → TargetLoc = LockedPinLocation  (dipatok sekali di ToggleLock dari CandidatePinLocation;
        TIDAK ada panggilan GetLockOnLocation lagi selama lock)
  → RInterp To kamera ke pin dengan DeltaSeconds → Set Control Rotation
  → ProjectWorldToScreen(LockedPinLocation)
  → Crosshair_UI_WB.SetPinTargetScreenPosition(ScreenPos, ViewportSize)
        delta lokal = (ScreenPos - ViewportSize/2) / DPI scale (GetViewportScale)
  → Widget menampilkan CrosshairPinTarget_IMG (dulu CrosshairDot_IMG, default Hidden)
  → Jika pin off-screen / target lepas / jarak > MaxLockDistance → BreakLock → HidePinTarget

Perbaikan 2026-12-25 (pin pindah & getar):
  → Pin dipatok: sebelumnya GetLockOnLocation dipanggil tiap 0,05 s sehingga saat mouse
        digeser, pin terdekat ke tengah layar bisa berganti (mis. pin bawah → pin atas)
  → Kamera per frame: timer 0,05 s membuat kamera maju per 50 ms → pin terlihat getar.
        Sekarang ReceiveTick komponen aktif hanya saat lock (SetComponentTickEnabled true di
        ToggleLock; false di BreakLock, BeginPlay, dan ReceiveTick saat LockedTarget tidak valid)
```

Catatan perilaku:

- **Warna**: saat lock, keempat bar + pin target menjadi putih `(1,1,1,1)` lewat `SetCrosshairColor`; saat unlock kembali hitam `(0,0,0,1)`.
- **Kamera saat lock** mengarah ke pin, sehingga pin target berada tepat di tengah crosshair outline box.
- **Pin terdekat** dipilih `GetLockOnLocation` (proyeksi layar) **hanya saat scan/`ToggleLock`**: antara `Box_CamToThisLockTarget` dan `Box_CamToThisLockTarget1` dipilih yang paling dekat ke pusat kotak, lalu pin itu **dipatok** di `LockedPinLocation` sampai lock lepas. Menggeser mouse/kamera saat lock tidak memindahkan pin.
- **Pengecualian `Event Tick`**: hanya `LockOn_B_AC` yang memakai `ReceiveTick`, dan hanya berjalan saat lock (tick dimatikan lewat `Set Component Tick Enabled (false)` di `BeginPlay`; dinyalakan di `ToggleLock`, dimatikan di `BreakLock`). Isinya per frame: 1 `RInterp To` (kamera) + 1 `ProjectWorldToScreen` + 1 `SetPosition` widget. Saat tidak lock biayanya nol. Ini pengecualian yang disetujui pemilik proyek terhadap aturan "tanpa Event Tick" (AGENTS.md bagian 3.1) karena timer 0,05 s terbukti membuat pin getar.
- **Density grid**: dengan `CrosshairBoxCastGridSize = 15` dan kotak 120 px, jarak antar titik ≈ 8,6 px; 15×15 = 225 line trace per scan (10 scan/detik). Untuk low-spec turunkan `CrosshairBoxCastGridSize` (mis. 5), atau perbesar nilainya bila kotak diperbesar.
- **Cabang `else` pada loop**: cast memakai cast interface `:!pure true` agar kegagalan cast pada satu titik tidak menghentikan loop.
- **Instance di level**: `TestTarget_B_A` di `Levels/Basic` memakai Pin `Box_CamToThisLockTarget` (z ≈ actor +12,6) dan `Box_CamToThisLockTarget1` (z ≈ actor +82,6), keduanya bertag `LockPoint`. Nama pin tidak diubah.

---

## 4. Catatan Performa Low-Spec

| Keputusan | Mengapa aman untuk GT 640 / i5-3470 |
|---|---|
| Scan timer 0,1 s | 10 scan/detik; tiap scan = grid N×N (`CrosshairBoxCastGridSize`, default 15 → 225) line trace Visibility jarak `TraceDistance`. Turunkan grid bila perlu. |
| Event Tick komponen hanya saat lock (pengecualian disetujui pemilik proyek) | Per frame hanya 1 `RInterp To` + 1 `ProjectWorldToScreen` + 1 `SetPosition` widget; tick dimatikan di `BeginPlay` dan `BreakLock` → nol biaya saat tidak lock |
| Pin dipatok saat lock | Tidak ada `GetLockOnLocation` (loop komponen + proyeksi layar) tiap frame; hanya sekali saat lock |
| Crosshair widget di-update hanya saat lock | Saat tidak lock tidak ada update posisi pin; `ScanCrosshair` tetap timer 0,1 s |
| Interface, bukan cast berat | Tidak ada cast berulang tiap scan |
| Target simulasi mesh sederhana | Tidak menambah draw call berat |

Di co-op 7 pemain: tiap pemain melakukan scan-nya sendiri di mesinnya (input & kamera lokal), jadi beban jaringan tidak bertambah.

---

## 5. Langkah Praktis

### Fase A — Struktur aset

```
Content/Systems/FIKIFOW_LockOn/
├── Interfaces/
│   └── BPI_LockOnTarget
├── Components/
│   └── BPAC_LockOn
├── UI/
│   └── WBP_Crosshair
├── Test/
│   └── BP_TestTarget
└── InputActions/
    └── IA_LockOn
```

Nama mengikuti AGENTS.md: `BPI_` interface, `BPAC_` komponen, `WBP_` widget, `IA_` input action.

### Fase B — Interface `BPI_LockOnTarget`

✅ **KERJAKAN:**

1. Content Browser → `Interfaces` → klik kanan → **Blueprint → Blueprint Interface** → nama `BPI_LockOnTarget`.
2. **Functions → +** tiga kali:

| Function | Input | Output |
|---|---|---|
| `CanBeLockedOn` | — | `CanLock` (Boolean) |
| `GetLockOnLocation` | — | `Location` (Vector) |
| `SetFocused` | `bFocused` (Boolean) | — |

3. Compile & Save.

🔍 **CEK:** Interface punya tiga function dengan pin sesuai tabel.

---

### Fase C — Target simulasi `BP_TestTarget`

✅ **KERJAKAN:**

1. Content Browser → `Test` → klik kanan → **Blueprint Class** → **COMMON → Actor** → nama `BP_TestTarget`.
2. **Components → + Add → Static Mesh** → pilih `Cube` (engine content) → scale (0.6, 0.6, 1.4).
3. Tambahkan interface lewat **Class Settings** (tombol di toolbar atas) → panel **Details** →
   cari **Interfaces** → bagian **Implemented Interfaces** → **Add** → pilih `BPI_LockOnTarget`.
   ℹ️ Di UE 5.9 panel My Blueprint tidak selalu menampilkan baris **Interfaces**; jalur Class Settings
   selalu ada. Setelah ditambahkan, function interface muncul di daftar Functions/Interfaces.
4. Di My Blueprint muncul function interface. Buka `CanBeLockedOn`:

```
CanBeLockedOn
  → Set CanLock = true
```

5. Buka `GetLockOnLocation`:

```
GetLockOnLocation
  → Location = (Get Actor Location + (0, 0, 100))
```

6. Buka `SetFocused` (opsional highlight):

```
SetFocused (bFocused)
  → Static Mesh → Create Dynamic Material Instance (material contoh)
  → Set Vector Parameter Value ("Color", bFocused ? kuning : abu-abu)
```

   Kalau material belum punya parameter, cukup lewati langkah ini; crosshair sudah memberi feedback.

7. Compile & Save.
8. Taruh **3–5 instance** `BP_TestTarget` di `Levels/Basic` pada jarak berbeda.

🔍 **CEK:** Bisa menaruh beberapa target dan melihatnya di level.

---

### Fase C.1 — Trigger crosshair & multi lock point (terpasang 2026-12-22)

> ✅ **Status implementasi:** sudah diterapkan di `TestTarget_B_A` dan `LockOn_B_AC`.
> 🔍 **Diuji 1 pemain (2026-12-22):** crosshair mengenai area trigger → tekan Q → kamera lock ke `LockPoint` terdekat → tekan Q lagi → lepas. Berhasil.

**Komponen di `TestTarget_B_A`:**

| Komponen | Collision | Tag | Fungsi |
|---|---|---|---|
| `Cube` | `BlockAllDynamic` (Visibility = **Ignore**) | — | badan visual |
| `Box_CollToTriggerByCrosshair` | **Query Only**, WorldDynamic, **Visibility = Block**, Pawn = Ignore, lainnya Ignore | **`LockTrigger`** | satu-satunya area yang boleh memicu kandidat lock |
| `Box_CamToThisLockTarget` | `NoCollision` | **`LockPoint`** | titik yang dikunci kamera |
| `Box_CamToThisLockTarget1` | `NoCollision` | **`LockPoint`** | titik alternatif (mis. kepala) |

**Alur trigger di `ScanCrosshair`:**

```
Line Trace (Visibility)
  → Break Hit Result
  → Branch (hit?)
      True → Branch (HitComponent → Component Has Tag "LockTrigger")
               True  → Cast To LockOnTarget_B_I → CanBeLockedOn → ...
               False → ClearCandidate
      False → ClearCandidate
```

Artinya: walaupun crosshair mengenai badan `Cube`, lock **tidak** terjadi jika bukan area trigger.

**Pemilihan lock point di `GetLockOnLocation`:**

```
Entry
  → Set BestLoc = Get Actor Location + (0, 0, 100)     (fallback)
  → For Each Loop (Get Components by Tag (SceneComponent, "LockPoint"))
       → Cast To SceneComponent → Get World Location (P)
       → Delta = P − Camera Location
       → Score = Dot(Delta, Camera Forward) ÷ Distance(P, Camera)
       → Branch (Score > BestScore)
             True → Set BestScore = Score
                  → Set BestLoc = P
  → Completed → Return Location = BestLoc
```

`Score` adalah cosinus sudut antara arah ke titik dan arah crosshair: mendekati 1 berarti titik paling sejajar dengan crosshair. Jadi jika musuh punya banyak titik (kepala, dada, kaki), yang paling dekat dengan pandangan crosshair yang dipilih. Kalau tidak ada titik bertag `LockPoint`, dipakai fallback `actor location + (0, 0, 100)`.

ℹ️ Menambah titik lock di musuh baru cukup: tambahkan komponen `SceneComponent` (mis. Box/Socket) dengan tag **`LockPoint`**.

⚠️ **Instance yang sudah ada di level tidak otomatis mengikuti perubahan collision template.** Setelah mengubah collision di Blueprint, instance `TestTarget_B_A` yang sudah ditaruh harus di-set ulang (Details per actor) atau dihapus lalu ditaruh ulang. Ini sudah dilakukan untuk 3 instance di `Levels/Basic`.

---

### Fase D — Crosshair `WBP_Crosshair`

> ✅ **Status implementasi (2026-12-19): sudah via MCP** di aset aktual **`Crosshair_UI_WB`**
> (`FIKIFOW_Crosshair_and_LockOn`). Image bernama `CrosshairDot_IMG` diberi brush
> `WhiteSquareTexture` (8×8, FullColor, center anchor), dan fungsi
> **`SetCrosshairColor(Color)`** mengisi `Image.ColorAndOpacity`. Event Tick placeholder dihapus.

✅ **KERJAKAN:**

1. Klik kanan → **User Interface → Widget Blueprint** → dialog parent class → pilih **User Widget** → nama `WBP_Crosshair`.
2. Designer:
   - Canvas Panel → **Image** kecil di tengah (anchor center, size ±8×8).
   - Rename `Image_Dot`.
   - **Is Variable** ✅.
3. Graph → fungsi baru `SetCrosshairColor` dengan parameter `Color` (Linear Color):

```
SetCrosshairColor (Color)
  → Set Image_Dot.ColorAndOpacity (Color)
```

4. Compile & Save.

ℹ️ Warna default putih; kandidat kuning.

---

### Fase E — Komponen `BPAC_LockOn`

> ✅ **Status implementasi (2026-12-19): sudah via MCP** di aset aktual **`LockOn_B_AC`**
> (Actor Component) di `FIKIFOW_Crosshair_and_LockOn`. Isi: variabel
> `TraceDistance`, `MaxLockDistance`, `LockInterpSpeed`, `CandidateActor`, `LockedTarget`,
> `ScanTimer`, `CameraTimer`, `CrosshairRef`; `BeginPlay` memasang scan timer 0,1 s; fungsi
> `ScanCrosshair`, `ClearCandidate`, `ToggleLock`, `UpdateLockCamera`, `BreakLock`, dan
> `SetCrosshairColorIfValid`. Interface dipanggil lewat `Cast To LockOnTarget_B_I` + message.
> Compile bersih dan aset disimpan.
> ℹ️ `LockOn_B_A` (Actor kosong) sudah dihapus. Yang dipakai sekarang `LockOn_B_AC`.

✅ **KERJAKAN:**

1. Klik kanan → **Blueprint Class** → **COMMON → Actor Component** → nama `BPAC_LockOn`.
2. **Variables → +**:

| Nama | Tipe | Default |
|---|---|---|
| `CandidateActor` | Actor (Object Reference) | — |
| `LockedTarget` | Actor (Object Reference) | — |
| `TraceDistance` | Float | 1500 |
| `MaxLockDistance` | Float | 1800 |
| `LockInterpSpeed` | Float | 8 |
| `ScanTimer` | Timer Handle | — |
| `CameraTimer` | Timer Handle | — |
| `CrosshairRef` | WBP_Crosshair (Object Reference) | — |

3. **Event BeginPlay**:

```
BeginPlay
  → Set Timer by Event (ScanCrosshair, 0.1, looping = true)
  → Set ScanTimer = Return Value
  → Set Component Tick Enabled (false)      ← tick hanya dinyalakan saat lock
```

4. Fungsi `ScanCrosshair`:

```
ScanCrosshair
  → Get Player Camera Manager (Get Owning Player Pawn → Get Controller)
  → Start = Get Camera Location
  → Dir   = Get Camera Rotation → Get Forward Vector
  → End   = Start + Dir × TraceDistance
  → Line Trace By Channel
        Start, End, TraceChannel = Visibility
        ActorsToIgnore = [Get Owner]
  → Branch (ReturnValue)
      True  → Break Hit Result → HitActor
              → Branch (Does Implement Interface (HitActor, BPI_LockOnTarget))
                  True:
                    → HitActor → CanBeLockedOn (message) → Branch
                        True  → Set CandidateActor = HitActor
                              → CrosshairRef → Set Crosshair Color (kuning)
                        False → ClearCandidate
                  False → ClearCandidate
      False → ClearCandidate
```

5. Fungsi `ClearCandidate`:

```
ClearCandidate
  → Branch (CandidateActor != LockedTarget)
      True → Set CandidateActor = None
           → CrosshairRef → Set Crosshair Color (putih)
```

6. Fungsi `ToggleLock`:

```
ToggleLock
  → Branch (Is Valid LockedTarget)
      True  → BreakLock
      False → Branch (Is Valid CandidateActor)
                True  → Set LockedTarget = CandidateActor
                      → Set LockedPinLocation = CandidatePinLocation
                      → SetCrosshairColorIfValid(putih)
                      → Set Component Tick Enabled (true)
                      → UpdateLockCamera(0.0)
                False → (kosong)
```

7. Fungsi `UpdateLockCamera`:

```
ReceiveTick (DeltaSeconds)
  → Branch (Is Valid LockedTarget)
      False → Set Component Tick Enabled (false)
      True  → UpdateLockCamera(DeltaSeconds)

UpdateLockCamera (DeltaSeconds)
  → Branch (Is Valid LockedTarget)
      False → BreakLock
      True:
        → TargetLoc = LockedPinLocation   (pin yang dipatok saat lock)
        → CamLoc    = Get Player Camera Manager → Get Camera Location
        → Desired   = Find Look at Rotation (CamLoc, TargetLoc)
        → Current   = Get Player Controller → Get Control Rotation
        → NewRot    = RInterp To (Current, Desired, DeltaSeconds, LockInterpSpeed)
        → Get Player Controller → Set Control Rotation (NewRot)
        → ProjectWorldToScreen(TargetLoc) → Crosshair_UI_WB.SetPinTargetScreenPosition / HidePinTarget
        → Dist      = Vector Distance (CamLoc, TargetLoc)
        → Branch (Dist > MaxLockDistance)
            True → BreakLock
            False → (kosong)
```

8. Fungsi `BreakLock`:

```
BreakLock
  → Set Component Tick Enabled (false)
  → Set LockedTarget = None
  → Set LockedPinLocation = (0, 0, 0)
  → CrosshairRef → HidePinTarget
  → CrosshairRef → Set Crosshair Color (hitam)
```

9. Compile & Save.

ℹ️ `Does Implement Interface` dan pemanggilan interface bisa dicari dengan mengetik nama interface/fungsi di menu node.

🔍 **CEK:** Compile bersih, tidak ada pin kosong yang wajib tersambung.

---

### Fase F — Input lock

> ✅ **Status (self-contained):** event `LockOn_IA → Triggered → ToggleLock` sudah ada **di dalam
> `LockOn_B_AC`**. `MrVictim_BP_C` tidak perlu node input lock. `LockOn_IA` sudah termapping
> di `IMC_Default`.
> Langkah manual di bawah adalah versi lama (input di karakter) — simpan sebagai penjelasan.

✅ **KERJAKAN:**

1. Di folder `InputActions`: klik kanan → **Input → Input Action** → nama `IA_LockOn` → Value Type `Digital (bool)`.
2. Buka `IMC_Default` → **Mappings → +** → `IA_LockOn` → tambahkan tombol **Middle Mouse Button** (dan/atau `Q`).
3. Buka `MrVictim_BP_C` → **Components → + Add → BPAC_LockOn**.
4. Di `EventGraph`, tambahkan event `IA_LockOn` → pin **Triggered** → `Get Component by Class (BPAC_LockOn)` → `Toggle Lock`.

🔍 **CEK:** Menekan tombol lock memanggil fungsi (bisa dicek dengan `Print String` sementara).

---

### Fase G — HUD crosshair

> ✅ **Status (self-contained):** crosshair dibuat, diisi ke `CrosshairRef`, dan ditambahkan ke
> Viewport dari **`LockOn_B_AC.BeginPlay`** (hanya jika `Is Locally Controlled`).
> `MrVictim_BP_C` tidak perlu node HUD.
> Langkah manual di bawah adalah versi lama (HUD di karakter) — simpan sebagai penjelasan.

✅ **KERJAKAN:**

1. Di `MrVictim_BP_C → BeginPlay` (atau PlayerController):
   ```
   Create Widget (Class = WBP_Crosshair, Owning Player = Get Player Controller (0))
     → Add to Viewport
     → Set CrosshairRef di BPAC_LockOn
   ```
2. Alternatif: taruh `WBP_Crosshair` di dalam `WBP_PlayerHUD` co-op-mu nanti.

🔍 **CEK:** Crosshair tampil di tengah layar.

---

### Fase H — Uji simulasi (tanpa musuh)

✅ **KERJAKAN:**

1. Play (1 pemain dulu), 1280×720.
2. Arahkan kamera ke salah satu `BP_TestTarget`.
3. Tekan tombol lock.
4. Jauhkan kamera / jalan menjauh dari target.
5. Sembunyikan target di balik dinding (LOS).

🔍 **CEK:**

| Uji | Hasil yang diharapkan |
|---|---|
| Crosshair mengenai target | Crosshair berubah kuning |
| Crosshair ke dinding/kosong | Crosshair putih |
| Tekan lock saat ada kandidat | Kamera menoleh halus ke target |
| Tekan lock lagi | Kamera lepas, bebas lagi |
| Tekan lock tanpa kandidat | Tidak terjadi apa-apa |
| Target jauh > MaxLockDistance | Lock lepas otomatis |
| Target di balik dinding | Lock lepas (jika cek LOS dipasang) |
| Target dihapus saat lock | Lock lepas, tidak error |

---

## 6. Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Crosshair tidak muncul | Widget tidak `Add to Viewport` | Cek BeginPlay karakter |
| Trace tidak mengenai target | Target tidak memblok `Visibility` | Collision target: Visibility = Block |
| Trace mengenai diri sendiri | Tidak memakai `ActorsToIgnore` | Isi dengan pawn pemain |
| Crosshair selalu putih | `SetCrosshairColor` tidak dipanggil / `CrosshairRef` kosong | Set referensi saat membuat widget |
| Lock tidak bereaksi | `IA_LockOn` tidak termapping / event tidak tersambung | Cek `IMC_Default` dan pin `Triggered` |
| Kamera tidak menoleh | `UpdateLockCamera` tidak jalan | Pastikan `Set Component Tick Enabled (true)` terpanggil di `ToggleLock` dan `LockedTarget` valid; di `BeginPlay` tick memang dimatikan |
| Kamera menoleh lalu balik | Mouse Look masih aktif saat lock | Abaikan `IA_Look` saat `Is Valid LockedTarget` (opsional; kamera tetap kembali ke pin yang dipatok) |
| Pin target pindah ke pin lain saat mouse digeser | `UpdateLockCamera` memanggil `GetLockOnLocation` lagi tiap update | Pakai `LockedPinLocation` yang dipatok di `ToggleLock`; jangan query ulang saat lock |
| Pin target getar / kamera patah-patah saat lock | Update kamera memakai timer 0,05 s (20 Hz) | Pakai `ReceiveTick` komponen (`UpdateLockCamera(DeltaSeconds)`), aktif hanya saat lock |
| Kamera berputar aneh 180° | Memakai Lerp pada Euler | Pakai **RInterp To** |
| Lock tidak lepas saat jauh | Tidak ada cek jarak | Tambah `Distance > MaxLockDistance → BreakLock` |
| Lock tetap menempel meski target dihapus | Tidak cek `Is Valid` | Branch `Is Valid LockedTarget` tiap update |
| `Accessed None` di target | Interface dipanggil ke actor yang tidak mengimplement | Cek `Does Implement Interface` dulu |
| Target tidak fokus/highlight | `SetFocused` tidak memakai material parameter | Bisa dilewati; crosshair sudah cukup |
| FPS turun | Timer terlalu cepat / trace berlebihan | Biarkan scan 0,1 s; turunkan `CrosshairBoxCastGridSize` (mis. 9 atau 5); tick kamera sudah hanya aktif saat lock |

---

## 7. Checklist Definition of Done (Milestone 1)

- [x] `LockOnTarget_B_I` punya `CanBeLockedOn`, `GetLockOnLocation`, `SetFocused`.
- [x] `TestTarget_B_A` mengimplement interface dan bisa ditaruh di level.
- [x] `Crosshair_UI_WB` tampil dan bisa berubah warna (putih saat lock, hitam saat unlock).
- [x] `LockOn_B_AC` melakukan scan dengan line trace dari kamera.
- [x] Kandidat dipilih hanya jika actor mengimplement interface.
- [x] `LockOn_IA` mengunci dan melepas (sudah diuji tombol Q).
- [x] Crosshair hanya memicu kandidat jika mengenai komponen bertag `LockTrigger`.
- [x] Multi lock point: titik bertag `LockPoint` terdekat dengan crosshair yang dipilih.
- [x] Kamera mengikuti target dengan `RInterp To`.
- [x] Lock lepas saat target tidak valid / terlalu jauh.
- [x] `Event Tick` hanya ada di `LockOn_B_AC` (`ReceiveTick`) sebagai **pengecualian** yang disetujui pemilik proyek: aktif hanya saat lock (`Set Component Tick Enabled`), mati di `BeginPlay` / `BreakLock` / saat target tidak valid.
- [x] Diuji di PIE 1280×720 tanpa error di Output Log — **sudah diuji 1 pemain**: trigger crosshair, Q lock, Q unlock berhasil; uji 2 pemain & LOS belum.
- [x] Crosshair berupa kotak outline (4 bar 2 px) berukuran 120×120; ukuran bisa diatur lewat `CrosshairBoxWidth` / `CrosshairBoxHeight`.
- [x] `ScanCrosshair` melakukan casting berdasarkan area outline box (grid N×N, `CrosshairBoxCastGridSize` = 15) dan memilih pin `LockPoint` terdekat ke titik tengah kotak.
- [x] `GetLockOnLocation` `TestTarget_B_A` memilih pin `LockPoint` terdekat ke tengah layar (proyeksi layar).
- [x] `CrosshairBoxDebugDraw` (Instance Editable di komponen `LockOn_B_AC`) menampilkan kotak debug merah; terlihat di HighResShot PIE.
- [x] Crosshair pin target (`CrosshairPinTarget_IMG`) muncul di pin terdekat saat lock, tersembunyi saat unlock; posisi lokal & kompensasi DPI diverifikasi numerik di PIE (slot 502,25 / 153,15 untuk layar 1354×464, DPI 0,444).
- [x] Pin yang dikunci dipatok di `LockedPinLocation` saat `ToggleLock`: kamera diarahkan ke pin `Box_CamToThisLockTarget1` saat lock ke pin `Box_CamToThisLockTarget` tidak memindahkan pin/lock (terverifikasi PIE 2026-12-25: `LockedPinLocation` tetap (1230, -1540, 192,6), `LockedTarget` tetap `TestTarget_B_A_C_1`).
- [x] Kamera lock di-update per frame lewat `ReceiveTick` (`UpdateLockCamera(DeltaSeconds)`): setelah kamera didorong ke pin2 lalu dilepas, kamera kembali tepat ke pin1 (rotasi = `FindLookAtRotation`, pin widget `VISIBLE` di tengah slot 0,001 / 0,0); unlock → tick mati, pin `HIDDEN`, `LockedPinLocation` = (0,0,0) (terverifikasi PIE 2026-12-25).
- [ ] Verifikasi visual UMG crosshair box + pin di layar PIE belum terlihat di tangkapan layar (HighResShot tidak memuat UMG; tab viewport PIE tidak aktif saat itu) — perlu dicek manual.
- [ ] Uji ulang tombol Q asli setelah perubahan kotak/grid belum dilakukan (uji PIE memakai pemanggilan fungsi dari skrip).
- [x] Dokumentasi diperbarui jika nilai/aset berubah.

---

## 8. Catatan Perubahan

| Tanggal | Perubahan |
|---|---|
| 2026-12-19 | Dokumen dibuat: Milestone 1 (pivot crosshair + lock target dengan target simulasi), Milestone 2 ditandai belum dikerjakan. |
| 2026-12-19 | Fase D dan E dikerjakan via MCP: `Crosshair_UI_WB` (brush + `SetCrosshairColor`) dan `LockOn_B_AC` (scan timer, trace, interface, toggle lock, kamera `RInterp To`, break lock). Compile bersih, disimpan. Fase F (input) dan G (pasang HUD) belum. |
| 2026-12-21 | Menambahkan rancangan **Self-Contained Modular (`LockOn_B_AC`)** bergaya "lego": cukup pasang komponen ke `MrVictim_BP_C`. Menambahkan variabel `SphereDebugDraw` (Boolean, Instance Editable, kategori `LockOn Settings`) ke `LockOn_B_AC` via `unreal-mcp` dan compile bersih. |
| 2026-12-21 | Memperbaiki `LockOn_B_AC` agar benar-benar self-contained via `unreal-mcp`: (1) `ReceiveBeginPlay` mengecek `IsLocallyControlled`, memanggil `Actor.EnableInput`, membuat & menampilkan `Crosshair_UI_WB`, lalu menyimpannya ke `CrosshairRef`; (2) menambahkan event `LockOn_IA` (`Triggered`) → `ToggleLock` di dalam `LockOn_B_AC:EventGraph`; (3) membungkus `DrawDebugSphere` di `ScanCrosshair` dengan `Branch (SphereDebugDraw)`. Compile bersih. |
| 2026-12-21 | Memperbaiki warna crosshair & reset timer lock di `LockOn_B_AC`: `ToggleLock` menyetel crosshair **putih** `(1,1,1,1)` saat lock, `BreakLock` membersihkan timer (`K2_ClearAndInvalidateTimerHandle` + `K2_ClearTimer "UpdateLockCamera"`), mengosongkan `LockedTarget`, dan menyetel crosshair **hitam** `(0,0,0,1)` saat unlock. Menyambungkan kembali `AddMappingContext.then` → `Set BaseArmLength` di `MrVictim_BP_C`. Compile bersih. |
| 2026-12-21 | Memperbaiki re-lock dan warna crosshair di `LockOn_B_AC`: `ToggleLock` memanggil `ScanCrosshair` sebelum mengecek kandidat (kandidat selalu segar); pemanggilan set warna di `ScanCrosshair`/`ClearCandidate` dihapus sehingga warna hanya diatur lock: **putih saat lock, hitam saat unlock**; default `CrosshairDot_IMG` dibuat hitam. Compile bersih dan disimpan. |
| 2026-12-21 | Memisahkan debug sphere di `LockOn_B_AC`: `SphereDebugDraw` di-rename menjadi **`TraceDistanceSphereDebugDraw`** (bola radius `TraceDistance`, warna cyan) dan menambah **`MaxLockDistanceSphereDebugDraw`** (bola radius `MaxLockDistance`, warna oranye). Keduanya digambar di `ScanCrosshair` lewat `Sequence`. Compile bersih dan disimpan. |
| 2026-12-21 | Menyatukan kategori kedua variabel debug menjadi **`LockOn Settings`**. Sebelumnya berbeda kapitalisasi (`LockOn` / `Lock on` / `Lock On`) sehingga Details menampilkan dua header yang terlihat sama. Compile bersih dan disimpan. |
| 2026-12-22 | Dokumentasi diselaraskan dengan kondisi **self-contained**: header & peta cek cepat, status Fase F/G, catatan `LockOn_B_A` dihapus, bagian 9.2 diperbarui (chain `BeginPlay`, input `LockOn_IA` di komponen, `MrVictim_BP_C` hanya komponen), dan checklist DoD dicentang sesuai bukti. Placeholder `Event Tick` di `LockOn_B_AC` dihapus. |
| 2026-12-22 | Perombakan `TestTarget_B_A`: trigger box `Query Only` + `Visibility Block` (Pawn Ignore) bertag `LockTrigger`, `Cube` Visibility Ignore, dua `Box_CamToThisLockTarget` bertag `LockPoint` (NoCollision). `ScanCrosshair` hanya menerima hit dari komponen bertag `LockTrigger`. `GetLockOnLocation` memilih `LockPoint` dengan skor `Dot(delta, camForward) / distance` terbaik (paling sejajar crosshair) dengan fallback `actor location + (0,0,100)`. Compile bersih dan disimpan. |
| 2026-12-22 | Instance `TestTarget_B_A` di `Levels/Basic` di-set ulang (trigger `Query Only` + Visibility Block, Cube Visibility Ignore) karena instance lama masih memakai NoCollision/Block; level disimpan. Dokumentasi ditambah catatan bahwa instance tidak otomatis mengikuti template. |
| 2026-12-22 | Diuji 1 pemain: crosshair → Q lock → Q unlock berhasil; DoD uji PIE diperbarui (uji 2 pemain & LOS masih terbuka). |
| 2026-12-25 | Crosshair gaya Elden Ring di `Crosshair_UI_WB`: `CrosshairDot_IMG` → `CrosshairOutline_IMG` lalu dipecah jadi 4 bar outline (`CrosshairBox_Top_IMG`, `CrosshairBox_Bottom_IMG`, `CrosshairBox_Left_IMG`, `CrosshairBox_Right_IMG`, tebal 2 px) + pin target `CrosshairPinTarget_IMG` (default Hidden). Fungsi widget baru: `SetCrosshairBoxSize`, `SetPinTargetScreenPosition` (kompensasi DPI scale), `HidePinTarget`; `SetCrosshairColor` mencakup 4 bar + pin. |
| 2026-12-25 | `LockOn_B_AC`: variabel baru `CrosshairBoxWidth`/`CrosshairBoxHeight` (default 120), `CrosshairBoxDebugDraw` (default false), `CrosshairBoxCastGridSize` (default 15), `CandidatePinLocation`, `LockedPinLocation`. `ScanCrosshair` ditulis ulang: grid N×N di dalam outline box, line trace Visibility per titik, hit hanya tag `LockTrigger`, kandidat = pin `GetLockOnLocation` terdekat ke pusat box (jarak 2D proyeksi layar). Tambah `DrawCrosshairBoxDebug` (4 garis merah) + `ScreenToWorldAtDistance`. `ToggleLock` memanggil `ScanCrosshair` lalu membaca `self.CandidateActor`. `UpdateLockCamera` menyimpan `LockedPinLocation` dan menampilkan pin target; `BreakLock` menyembunyikannya; `ReceiveBeginPlay` memanggil `SetCrosshairBoxSize` + `HidePinTarget`. |
| 2026-12-25 | `TestTarget_B_A.GetLockOnLocation` diganti: memilih komponen bertag `LockPoint` yang proyeksi layarnya paling dekat ke tengah viewport. Compile bersih, aset disimpan. Diverifikasi di PIE via skrip: pemilihan pin bawah/atas berubah sesuai arah kamera, lock mengunci target, `LockedPinLocation` = pin, pin widget VISIBLE & berada di tengah setelah kamera konvergen, warna bar+pin putih saat lock / hitam saat unlock, pin Hidden saat unlock, ukuran & posisi 4 bar benar, DPI scaling pin cocok (502,25 / 153,15), kotak debug merah terlihat di HighResShot. Catatan: UMG crosshair box/pin tidak ikut ter-tangkut di HighResShot (perlu cek visual manual), dan uji tombol Q asli belum diulang. |
| 2026-12-25 | Memperbaiki lock-on multi pin: (1) `UpdateLockCamera` tidak lagi memanggil `GetLockOnLocation` tiap update — pin dipatok di `LockedPinLocation` saat `ToggleLock`, jadi menggeser kamera saat lock tidak memindahkan pin; (2) timer `UpdateLockCamera` 0,05 s dihapus dan diganti `ReceiveTick` komponen (pengecualian Event Tick atas izin pemilik proyek) yang hanya aktif saat lock: `SetComponentTickEnabled(true)` di `ToggleLock`, `false` di `BeginPlay`, `BreakLock`, dan `ReceiveTick` saat `LockedTarget` tidak valid; `RInterp To` memakai `DeltaSeconds` per frame. Compile bersih, aset disimpan. Diverifikasi PIE via skrip: lock ke `TestTarget_B_A_C_1` pin `Box_CamToThisLockTarget` tetap saat kamera diarahkan ke `Box_CamToThisLockTarget1`, tick tetap aktif, kamera kembali tepat ke pin1, pin di tengah, unlock → tick mati, pin Hidden, `LockedPinLocation` (0,0,0). |

---

## 9. Arsitektur Self-Contained / Modular ("Lego" Component)

**Ya, sistem ini bisa dibuat 100% self-contained** di dalam `LockOn_B_AC`, sehingga di `MrVictim_BP_C` kamu cukup **+ Add → `LockOn_B_AC`** di panel **Components** — tanpa menambah node crosshair, input, atau timer ke Event Graph karakter.

### 9.1 Pengaturan di Panel Details `LockOn_B_AC`

| Variabel | Tipe | Default | Fungsi |
|---|---|---|---|
| `MaxLockDistance` | Float | `1800` | Jangkauan maksimum saat target terkunci. Jika jarak kamera → target melebihi nilai ini, lock otomatis lepas. Bola debug mengikuti radius ini. |
| `TraceDistance` | Float | `1500` | Sejauh mana line trace crosshair mencari kandidat target. |
| `TraceDistanceSphereDebugDraw` | Boolean | `true` | Menggambar bola debug radius **`TraceDistance`** berwarna **cyan** (jangkauan deteksi crosshair). |
| `MaxLockDistanceSphereDebugDraw` | Boolean | `false` | Menggambar bola debug radius **`MaxLockDistance`** berwarna **oranye** (jangkauan lock sebelum lepas). |
| `CrosshairBoxWidth` | Float | `120` | Lebar crosshair outline box (px layar) sekaligus lebar area casting. Dipakai `SetCrosshairBoxSize` di `BeginPlay`. |
| `CrosshairBoxHeight` | Float | `120` | Tinggi crosshair outline box (px layar) sekaligus tinggi area casting. |
| `CrosshairBoxDebugDraw` | Boolean | `false` | Menampilkan **debug outline box** (4 garis merah) di layar. Aktifkan di komponen `LockOn_B_AC` pada `MrVictim_BP_C` untuk mengecek area casting. |
| `CrosshairBoxCastGridSize` | Integer | `15` | Banyak titik sampel per sumbu di dalam box (grid N×N). Minimum 2. Dengan kotak 120 px, 15 → jarak titik ≈ 8,6 px, 225 line trace per scan. |

### 9.2 Yang Dipindahkan ke Dalam `LockOn_B_AC`

1. **Inisialisasi HUD + scan (di `BeginPlay` `LockOn_B_AC`, sudah diverifikasi):**
   ```
   BeginPlay
     → Get Owner → Cast To Pawn
     → Branch Is Locally Controlled?
         True  → Get Controller → Cast To PlayerController
               → Enable Input
               → Create Widget (Crosshair_UI_WB)
               → Set CrosshairRef
               → Add to Viewport
               → Set Timer by Function Name (ScanCrosshair, 0.1, looping)
               → Set ScanTimer
               → Set Component Tick Enabled (false)
         False → (berhenti)
   ```
2. **Input lock:** event `EnhancedInputAction LockOn_IA → Triggered → ToggleLock` ada di dalam `LockOn_B_AC`.
3. **Debug Sphere dua jangkauan:**
   - Di awal `ScanCrosshair`, `Sequence` menjalankan dua cabang terpisah:
     - `Branch (TraceDistanceSphereDebugDraw)` → `True` → `Draw Debug Sphere` (Center = lokasi pemain, Radius = **`TraceDistance`**, warna **cyan**, Segments = 12, Duration = 0.15).
     - `Branch (MaxLockDistanceSphereDebugDraw)` → `True` → `Draw Debug Sphere` (Radius = **`MaxLockDistance`**, warna **oranye**).
   - Keduanya bisa dinyalakan bersamaan sehingga terlihat dua bola berbeda radius dan warna. Matikan keduanya untuk performa low-spec GT 640 / i5-3470.
4. **Pemasangan:**
   - Kedua variabel debug ada di `LockOn_B_AC` (Instance Editable, kategori `LockOn Settings`).
   - `MaxLockDistance` dan `TraceDistance` bisa diatur per-karakter dari panel Details bila diset Instance Editable.
   - Di `MrVictim_BP_C`: cukup pasang komponen `LockOn_B_AC` (sudah diverifikasi tidak ada node crosshair/input/lock di Event Graph karakter).

---

## ⛔ MILESTONE 2 — BELUM DIBUAT (PENGINGAT)

> **JANGAN dikerjakan dulu.**
>
> Milestone 2 baru dibuat **setelah**:
> 1. Milestone 1 selesai dan diuji (checklist bagian 7), **dan**
> 2. Kamu punya sistem lock target sendiri (bukan target simulasi).
>
> Saat itu tiba, kembalilah ke dokumen ini dan buat bagian Milestone 2.

Rencana kasar isi Milestone 2 (belum dikerjakan):

- Ganti target simulasi dengan musuh asli yang mengimplement `BPI_LockOnTarget`.
- Target switching (mouse kanan/kiri atau scroll) antar musuh.
- Fallback target terdekat jika crosshair tidak mengenai apa pun.
- Indikator lock-on di layar (titik/ring di atas target).
- Strafing / gerak mengelilingi target ala Souls.
- Integrasi dengan sistem combat, HP musuh, dan co-op (target per pemain).
- Tuning jarak, kecepatan interpolasi, dan pembatalan lock saat serangan tertentu.

**Ingat:** kerjakan Milestone 1 dulu sampai tuntas. Jangan lompat ke Milestone 2 sebelum sistem lock target sendiri ada.
