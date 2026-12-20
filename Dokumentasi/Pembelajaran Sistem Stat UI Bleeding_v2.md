# Pembelajaran Sistem Stat UI Bleeding (v2 — Self-Contained Component & Multiplayer)

> **Status Implementasi Asset Blueprint:** **SELESAI via Unreal MCP (2026-12-21)** pada `BPAC_Stats`, `WBP_PlayerHUD`, `MrVictim_BP_C`, dan `OnlineCoop_B_PC_From_SoulsTPS_class`. Sisa: uji PIE 1 & 2 pemain.

## 1. Konsep Dasar

Pada **v2**, seluruh sistem Stat & HUD Bleeding dirombak agar **100% terisolasi (self-contained)** di dalam komponen **`BPAC_Stats`**. Tujuannya agar:
- **`MrVictim_BP_C` (sistem TPS)** tetap bersih — cukup **tambahkan komponen `BPAC_Stats`** saja tanpa menumpuk node HUD, dispatcher, atau input debug di Event Graph karakter.
- **Mendukung Multiplayer (`FIKIFOW_OnlineCoop_SoulsLike`)** — setiap pemain memiliki instance `BPAC_Stats` masing-masing dengan nilai stat yang **server-authoritative** dan direplikasi otomatis lewat `RepNotify`, serta HUD **hanya** dibuat untuk pemain lokal (*owning client*).

Hasil akhir yang bisa dilihat:
- Begitu `MrVictim_BP_C` di-spawn di PIE (1 pemain maupun 2 pemain Host + Client), HUD HP (merah), Stamina (hijau), dan Mana (biru) otomatis muncul hanya di layar pemain lokal masing-masing.
- Saat stat berkurang, bar instan langsung turun dan bar bleeding yang lebih gelap menyusul setelah jeda.
- Saat stat pulih, kedua lapisan langsung mengikuti nilai baru.

## 2. Alasan Pemilihan Node ("The Why")

- **`Component Replicates = true` + variabel `RepNotify` (`Health`, `Stamina`, `Mana`):**
  Menjadikan **Server** sebagai satu-satunya sumber kebenaran (*single source of truth*). Saat server mengubah nilai stat, Unreal otomatis mengirim nilai baru ke client dan memanggil fungsi `OnRep_Health`, `OnRep_Stamina`, atau `OnRep_Mana` di client. Jika hanya pakai variabel biasa tanpa replikasi, stat di client tidak akan pernah berubah saat diuji di multiplayer.
- **Custom Event `Run on Server` (`SRV_AddHealth`, `SRV_AddStamina`, `SRV_AddMana`):**
  Input debug berasal dari client/pemain lokal. Dengan mengirim permintaan perubahan lewat RPC `Run on Server (Reliable)`, perubahan stat tetap aman secara arsitektur `FIKIFOW_OnlineCoop_SoulsLike` (tidak desync antara Host dan Client).
- **`IsLocallyControlled` sebelum membuat `WBP_PlayerHUD`:**
  Di multiplayer, setiap pemain juga memiliki *simulated proxy* karakter pemain lain di dunianya. Tanpa cek `IsLocallyControlled`, HUD milik pemain lain akan ikut ter-spawn dan menumpuk di layar kita.
- **`Set Timer by Function Name` (`TickBleed`) + `FInterp To` di `WBP_StatBar`:**
  Tidak memakai `Event Tick`. Hanya bar yang sedang mengejar nilai target yang menyalakan timer (`0.03` detik), lalu timer dihentikan otomatis saat jarak ke target `< 0.005`.
- **`Enable Input` pada `Owner` (hanya untuk `IMC_StatDebug`):**
  Agar input debug tetap terpisah dari sistem TPS `MrVictim_BP_C` dan tidak mengganggu `Move_IA`, `Look_IA`, `Jump_IA`, `Dodge_IA`, `Sprint_IA`, `Walk_IA`, maupun `BPAC_LockOn`.

## 3. Alur Logika (Flow)

1. **Inisialisasi (`BPAC_Stats.BeginPlay`):**
   - Pin putih → `Switch Has Authority` → cabang **Authority**: isi `Health = MaxHealth`, `Stamina = MaxStamina`, `Mana = MaxMana` (memicu `OnRep_*` di server & client).
   - Cabang paralel (semua mesin) → panggil fungsi **`EnsureStatHUD`**:
     - `Get Owner` → `Cast To Pawn` → cek **`Is Locally Controlled`**.
     - Jika `false` → berhenti (jangan buat HUD untuk karakter pemain lain).
     - Jika `true` → cek `Is Valid (StatHUDRef)`:
       - Bila belum valid: `Create Widget (WBP_PlayerHUD)` → set `StatsRef = Self` → simpan ke `StatHUDRef` → `Add to Viewport`.
       - Bila `IMC_StatDebug` belum dipasang: ambil `Get Controller` → `Cast To PlayerController` → `Enhanced Input Local Player Subsystem` → `Add Mapping Context (IMC_StatDebug, Priority = 1)`.
   - *Catatan multiplayer:* jika pada `BeginPlay` referensi `Controller` belum siap (karena timing possession), jadwalkan ulang `EnsureStatHUD` satu kali dengan `Set Timer by Function Name` (`0.1` detik, non-looping) sampai `Get Controller` valid.
2. **Perubahan Stat (Server-Authoritative):**
   - Input debug (mis. `J/K/L` untuk −10, `I/O/P` atau `U` untuk +10) memanggil `SRV_AddHealth` / `SRV_AddStamina` / `SRV_AddMana` di server.
   - Server menjalankan `Clamp (Float)` dari `0` sampai `Max*`, lalu `Set` variabel `RepNotify` tersebut.
3. **Sinkronisasi ke HUD (`OnRep_*` → Event Dispatcher):**
   - `OnRep_Health` memanggil `Call OnHealthChanged (Health, MaxHealth)`.
   - `OnRep_Stamina` memanggil `Call OnStaminaChanged (Stamina, MaxStamina)`.
   - `OnRep_Mana` memanggil `Call OnManaChanged (Mana, MaxMana)`.
   - `WBP_PlayerHUD` yang sudah mengikat ketiga dispatcher pada `Construct` langsung meneruskan nilai ke `WBP_StatBar.UpdateValue`.
4. **Animasi Bleeding (`WBP_StatBar`):**
   - `UpdateBleedForChange` membandingkan nilai baru dengan nilai instan sebelumnya.
   - Jika turun → menjadwalkan `TickBleed` setelah `BleedDelay = 0.35`.
   - Jika naik → membatalkan timer dan menyamakan `ProgressBar_Bleed` ke nilai baru.
   - Di `TickBleed`, `FInterp To` (`BleedSpeed = 6.0`) mengejar target. Saat selisih `< 0.005`, kedua bar disamakan dan timer dihapus.

## 4. Catatan Performa Low-Spec

- **Tanpa `Event Tick`** di `BPAC_Stats`, `WBP_PlayerHUD`, maupun `WBP_StatBar`.
- Pembaruan teks & bar bersifat **event-driven** (hanya jalan saat `OnRep_*` atau timer bleeding aktif).
- Timer bleeding hanya aktif saat bar sedang turun, dengan interval `0.03` detik.
- Tidak mengaktifkan fitur renderer terlarang (Lumen, Nanite, VSM, dll.). Aman untuk target i5-3470 / GT 640 (1280×720, ≥30 FPS).

## 5. Langkah Praktis & Nilai Default (Manual di Unreal Editor)

### A. Aset yang dipakai (sudah ada di repo)

| Aset | Path | Peran |
|---|---|---|
| `BPAC_Stats` | `Content/Systems/StatSystem_PR/Components/BPAC_Stats` | Komponen utama (stat + replikasi + buat HUD + pasang `IMC_StatDebug`) |
| `WBP_PlayerHUD` | `Content/Systems/StatSystem_PR/UI/WBP_PlayerHUD` | Container HUD 3 bar (HP merah, Stamina hijau, Mana biru) |
| `WBP_StatBar` | `Content/Systems/StatSystem_PR/UI/WBP_StatBar` | Bar dua lapis (`ProgressBar_Bleed`, `ProgressBar_Instant`, `Text_Value`) |
| `IMC_StatDebug` | `Content/Systems/StatSystem_PR/Input/IMC_StatDebug` | Mapping context debug prioritas `1` |
| `IA_DebugHealth` / `IA_DebugStamina` / `IA_DebugMana` | `Content/Systems/StatSystem_PR/Input/` | Input action debug Axis1D (+10 / −10) |
| `MrVictim_BP_C` | `Content/Systems/FIKIFOW_TPS_Soulslike/KarakterLokal/MrVictim_BP_C` | **Hanya** ditambah komponen `BPAC_Stats` (tanpa ubah graph TPS) |

### B. Perubahan di `BPAC_Stats`

1. Buka `BPAC_Stats` → **Class Defaults** → centang **`Component Replicates`**.
2. Ubah variabel **`Health`**, **`Stamina`**, **`Mana`** (default `100.0`):
   - **Replication** → pilih **`RepNotify`**.
   - Unreal otomatis membuat fungsi `OnRep_Health`, `OnRep_Stamina`, `OnRep_Mana`.
   - Di dalam masing-masing `OnRep_*`, panggil:
     - `Call OnHealthChanged` (`Health`, `MaxHealth`)
     - `Call OnStaminaChanged` (`Stamina`, `MaxStamina`)
     - `Call OnManaChanged` (`Mana`, `MaxMana`)
3. Tambahkan 3 **Custom Event** untuk mutasi server-authoritative:
   - `SRV_AddHealth(Delta: Float)` → **Replicates: Run on Server**, centang **Reliable**.
   - `SRV_AddStamina(Delta: Float)` → **Replicates: Run on Server**, centang **Reliable**.
   - `SRV_AddMana(Delta: Float)` → **Replicates: Run on Server**, centang **Reliable**.
   - Isi masing-masing: panggil fungsi `AddHealth` / `AddStamina` / `AddMana` yang sudah ada.
4. Tambahkan variabel **`StatHUDRef`** (tipe `WBP_PlayerHUD` Object Reference, tidak direplikasi).
5. Buat fungsi **`EnsureStatHUD`**:
   - Cek `Get Owner` → `Cast To Pawn` → `Is Locally Controlled`.
   - Jika `Get Controller` belum valid, jadwalkan `Set Timer by Function Name ("EnsureStatHUD", 0.1, Looping=false)` lalu return.
   - Jika `StatHUDRef` belum valid: `Create Widget (WBP_PlayerHUD)` → `Set StatsRef = Self` → `Set StatHUDRef` → `Add to Viewport`.
   - Daftarkan `IMC_StatDebug` (priority `1`) ke `EnhancedInputLocalPlayerSubsystem` milik `PlayerController` tersebut.
6. Di **`BPAC_Stats.BeginPlay`**:
   - `Switch Has Authority` → **Authority**: set `Health = MaxHealth`, `Stamina = MaxStamina`, `Mana = MaxMana`.
   - Lanjutkan memanggil **`EnsureStatHUD`**.
7. **Input Debug (opsional):** panggil `SRV_AddHealth` / `SRV_AddStamina` / `SRV_AddMana` saat `IA_DebugHealth` / `IA_DebugStamina` / `IA_DebugMana` dipicu (pastikan hanya diproses bila `Is Locally Controlled`).

### C. Pemasangan di `MrVictim_BP_C`

1. Pastikan `MrVictim_BP_C` sudah bersih (berasal dari `HEAD` branch `PivotSys_LockTargetSys`, di mana `Move_IA`, `Look_IA`, `Jump_IA`, `Dodge_IA`, `Sprint_IA`, `Walk_IA` masih utuh).
2. Buka `MrVictim_BP_C` → panel **Components** → klik **+ Add** → pilih **`BPAC_Stats`**.
3. **Compile** dan **Save**. **Tidak perlu** menambah node apa pun ke Event Graph `MrVictim_BP_C`.

## 6. Troubleshooting

| Gejala | Penyebab Umum | Solusi |
|---|---|---|
| `EnhancedInputActionEvent references invalid 'null' action` pada `MrVictim_BP_C` | `MrVictim_BP_C.uasset` tertimpa oleh versi branch lain sehingga `Move_IA`/`Look_IA`/dll menjadi `None`. | Jangan menimpa `MrVictim_BP_C.uasset` saat cherry-pick; cukup restore ke `HEAD` lalu tambahkan komponen `BPAC_Stats` saja. |
| HUD muncul dobel atau milik pemain lain ikut tampil | Tidak ada pengecekan `IsLocallyControlled` sebelum `Add to Viewport`. | Pastikan `EnsureStatHUD` hanya membuat widget jika `Owner Pawn -> Is Locally Controlled` bernilai `true`. |
| Di PIE 2 pemain, stat di Client tidak berubah | `Component Replicates` mati atau variabel tidak diset `RepNotify`. | Centang `Component Replicates` di Class Defaults `BPAC_Stats`, dan set `Health`/`Stamina`/`Mana` ke `RepNotify`. |
| Client tidak bisa mengubah stat dengan tombol debug | Fungsi `Add*` dipanggil langsung di client tanpa RPC. | Panggil lewat `SRV_AddHealth` / `SRV_AddStamina` / `SRV_AddMana` (`Run on Server`, `Reliable`). |
| Kamera / movement TPS terganggu saat HUD muncul | `WBP_PlayerHUD` mengambil fokus keyboard atau hit test mouse. | Pastikan root widget dan child di `WBP_PlayerHUD` bersifat non-focusable / `Not Hit-Testable`. |

## 7. Checklist Definition of Done

- [x] Dokumentasi v2 dibuat di `Dokumentasi/Pembelajaran Sistem Stat UI Bleeding_v2.md` lengkap 7 bagian.
- [x] `BPAC_Stats` di-set `Component Replicates = true` dan `Health`/`Stamina`/`Mana` memakai `RepNotify` + `OnRep_*`.
- [x] `SRV_AddHealth`, `SRV_AddStamina`, `SRV_AddMana` (`Run on Server`, `Reliable`) dibuat di `BPAC_Stats`.
- [x] `EnsureStatHUD` dipindahkan ke dalam `BPAC_Stats` dengan guard `Is Locally Controlled`.
- [x] `MrVictim_BP_C` hanya memiliki komponen `BPAC_Stats` tanpa tambahan node HUD di Event Graph.
- [x] Compile bersih tanpa error `EnhancedInputAction None`.
- [ ] Uji PIE 1 pemain & 2 pemain (Host + Client) di 1280×720 (`FIKIFOW_OnlineCoop_SoulsLike`).

ℹ️ **Input debug:** karena `IMC_StatDebug` masih kosong (0 mapping), tombol **U/O/P (+10)** dan
**J/K/L (−10)** dipasang sebagai event keyboard di `OnlineCoop_B_PC_From_SoulsTPS_class` yang
memanggil `SRV_Add*` milik `BPAC_Stats`. Jalur `IA_Debug* + IMC_StatDebug` bisa dipakai nanti
setelah mapping diisi.

## Catatan Perubahan

- 2026-12-21 — Membuat dokumentasi `v2` setelah investigasi error `EnhancedInputAction None` akibat `MrVictim_BP_C.uasset` tertimpa saat cherry-pick. Merancang ulang arsitektur agar `BPAC_Stats` bersifat *self-contained* (HUD + `IMC_StatDebug` + `RepNotify` + `Run on Server` RPC untuk `FIKIFOW_OnlineCoop_SoulsLike`) sehingga `MrVictim_BP_C` hanya perlu memasang komponennya saja.
- 2026-12-21 — Implementasi via Unreal MCP: `BPAC_Stats` dibuat `Component Replicates`, `Health`/`Stamina`/`Mana` → `RepNotify` dengan `OnRep_*` memanggil dispatcher, ditambah `SRV_AddHealth`/`SRV_AddStamina`/`SRV_AddMana` (`Run on Server`, Reliable), `StatHUDRef`, dan `EnsureStatHUD` (guard `Is Locally Controlled`, create `WBP_PlayerHUD` + set `StatsRef`, `Add to Viewport`, daftarkan `IMC_StatDebug` prioritas 1, retry timer 0,1 s bila controller belum siap). `MrVictim_BP_C` hanya ditambah komponen `BPAC_Stats`. Debug U/O/P/J/K/L dipasang di `OnlineCoop_B_PC_From_SoulsTPS_class` (memanggil `SRV_Add*`) karena `IMC_StatDebug` masih kosong. Semua compile bersih dan disimpan.
