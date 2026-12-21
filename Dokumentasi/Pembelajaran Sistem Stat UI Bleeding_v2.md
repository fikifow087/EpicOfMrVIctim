# Pembelajaran Sistem Stat UI Bleeding (v2 — Self-Contained Component & Multiplayer)

> **Status Implementasi Asset Blueprint:** **SELESAI via Unreal MCP (2026-12-21)** pada `BPAC_Stats`, `WBP_PlayerHUD`, `MrVictim_BP_C`, dan `OnlineCoop_B_PC_From_SoulsTPS_class`. Sisa: uji PIE 1 & 2 pemain.

SKIP DAN SKROL KE MILESTONE 2 UNTUK USER GIT ELTHON.
---

## CARA MEMBACA DOKUMEN INI

| Label | Artinya |
|---|---|
| ✅ **KERJAKAN** | Langkah yang harus kamu buat di editor |
| 🔍 **CEK** | Verifikasi hasil sebelum lanjut |
| ℹ️ **INFO** | Penjelasan saja, **tidak perlu dikerjakan** |
| 🧩 **RENCANA** | Belum ada; akan dibuat nanti |
| ⚠️ **PERLU DIUBAH** | Aset/nilai yang sudah ada tapi harus diubah |
| ⛔ **JANGAN DULU** | Bagian yang sengaja ditunda |

### Peta Milestone

| Milestone | Isi | Status | Aksi sekarang |
|---|---|---|---|
| **M1** | Stat HP/Stamina/Mana + UI bleeding + multiplayer | ✅ selesai (kecuali uji PIE) | ℹ️ baca saja |
| **M2** | **Stamina regeneration** yang bisa diskalakan | 📝 baru dokumentasi | ✅ **kerjakan ini** |
| **M3** | Sambungkan stamina ke dodge/roll/sprint TPS | 📝 dokumentasi dibuat | 🔍 review dulu, implementasi nanti |

> **Kalau bingung mau mulai dari mana:** kerjakan **M2.6 Langkah Praktis** (bagian bertanda ✅), lalu cek **M2.8**.
> Semua bagian lain hanya penjelasan.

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

---

# Milestone 2 — Stamina Regeneration (bisa diatur skala-nya)

> **Untuk PR teman.** Fokus Milestone 2: stamina kembali otomatis setelah dipakai, dengan
> angka yang mudah diatur (item, buff, armor, debuff).
> **Milestone 3** (menyambung ke dodge/roll/sprint di `FIKIFOW_TPS_Soulslike`) **Jangan dikerjakan dulu cuy** —
> lihat pengingat di bagian akhir.

> ## ✅ Ringkasan yang harus kamu kerjakan
>
> Kamu **hanya** perlu mengerjakan bagian bertanda ✅. Urutannya:
>
> 1. **M2.6-A** Tambahkan 7 variabel regen di `BPAC_Stats`.
> 2. **M2.6-B** Buat helper `SetStaminaClamped`.
> 3. **M2.6-C** ⚠️ Ubah fungsi `AddStamina` (pakai helper + mulai delay regen).
> 4. **M2.6-D** Buat `EnableStaminaRegen`.
> 5. **M2.6-E** Buat `RegenStaminaTick`.
> 6. **M2.6-F** Pasang timer regen di `BeginPlay`.
> 7. **M2.6-G** (opsional) Fungsi pengatur multiplier & buff sementara.
> 8. **M2.6-H** Uji manual → lalu **M2.8** checklist.
>
> Bagian **M2.1–M2.5** hanya penjelasan (ℹ️). **M2.7** dipakai kalau ada error (🔍).

## M2.1 Konsep Dasar  ℹ️ *baca saja*

Di Souls-like, stamina bukan "isi ulang instan". Polanya:

```
stamina dipakai (roll / sprint / serangan)
        │
        ▼
  ada JEDA singkat (tidak langsung regen)
        │
        ▼
  regen berjalan perlahan sampai penuh
        │
        ├─ sedang aksi (sprint/roll) → regen berhenti sementara
        └─ item / buff → regen lebih cepat atau lebih lambat
```

Analoginya seperti ember bocor:

- Ember = `Stamina` (kapasitas = `MaxStamina`).
- Keran = `StaminaRegenRate` (berapa banyak per detik).
- Putaran keran = `StaminaRegenMultiplier` (item buff/debuff).
- Jeda sebelum keran dibuka lagi = `StaminaRegenDelay`.

Hasil akhir Milestone 2:

- Stamina kembali otomatis setelah `StaminaRegenDelay`.
- Kecepatan regen bisa diubah tanpa mengubah kode: cukup ubah nilai di Details atau panggil fungsi.
- Bisa dijeda saat aksi (disiapkan untuk Milestone 3).
- HUD (bar + bleeding) otomatis ikut karena `Stamina` adalah `RepNotify` dan memanggil dispatcher.

## M2.2 Rumus  ℹ️ *baca saja*

```
setiap 0,1 detik (hanya di server):
  jika regen aktif:
      Stamina = Clamp(
          Stamina + StaminaRegenRate × StaminaRegenMultiplier × 0,1,
          0, MaxStamina)
```

Nilai default yang dipakai:

| Variabel | Default | Arti |
|---|---|---|
| `StaminaRegenRate` | `20.0` | poin stamina per detik (skala dasar) |
| `StaminaRegenMultiplier` | `1.0` | pengali dari item/buff (0,5 = lambat, 2 = cepat) |
| `StaminaRegenDelay` | `1.0` | jeda (detik) sebelum regen mulai setelah stamina dipakai |

Contoh dengan `Rate = 20` dan `Delay = 1`:

| Kejadian | Multiplier | Waktu sampai penuh |
|---|---|---|
| Pakai 30 stamina | 1,0 | 1 detik jeda + 1,5 detik regen = **2,5 detik** |
| Pakai 30 stamina | 0,5 (debuff) | 1 detik + 3 detik = **4 detik** |
| Pakai 30 stamina | 2,0 (item) | 1 detik + 0,75 detik = **1,75 detik** |

## M2.3 Alasan Pemilihan Node ("The Why")  ℹ️ *baca saja*

| Keputusan | Kenapa | Kalau pakai alternatif |
|---|---|---|
| **Timer 0,1 detik** untuk regen | Cukup halus, sangat murah, sesuai aturan tanpa `Event Tick` | Tick: kerja tiap frame di tiap mesin |
| **Regen hanya di server** (`Switch Has Authority`) | Server pemegang kebenaran stamina | Client menambah stamina sendiri → desync/curang |
| **`Stamina` tetap `RepNotify`** | Client menerima nilai baru dan HUD update lewat `OnRep_Stamina` | Tanpa replikasi: bar client tidak bergerak |
| **Helper `SetStaminaClamped`** | Satu tempat untuk set + clamp + broadcast | Set tersebar: lupa broadcast → HUD telat |
| **`StaminaRegenMultiplier` terpisah dari `Rate`** | Nilai dasar tetap; item hanya mengubah pengali lalu reset ke 1 | Mengubah `Rate` langsung: susah dikembalikan |
| **Delay memakai Timer** | Tidak perlu menghitung waktu manual | Cek `Now - LastSpend` tiap tick: lebih ribet |
| **`bRegenPaused`** | Milestone 3 bisa menjeda saat sprint/roll | Tanpa flag: harus ubah graph lagi nanti |
| **Fungsi setter** (`SetStaminaRegenMultiplier`) | Item/buff cukup memanggil fungsi, tidak menyentuh variabel langsung | Set variabel dari luar: aturan validasi tersebar |

## M2.4 Alur Logika (Flow)  ℹ️ *baca saja*

```
BeginPlay (server)
  → Set bCanRegenStamina = true
  → Set bRegenPaused = false
  → Set Timer by Function Name ("RegenStaminaTick", 0.1, looping)
  → Set StaminaRegenTimer = return value

AddStamina (Amount)
  → SetStaminaClamped(Stamina + Amount)
  → Branch (Amount < 0)?          <- stamina dipakai
      True → Set bCanRegenStamina = false
           → Clear and Invalidate Timer (StaminaRegenDelayTimer)
           → Set Timer by Function Name ("EnableStaminaRegen", StaminaRegenDelay, non-loop)
           → Set StaminaRegenDelayTimer = return value

EnableStaminaRegen
  → Set bCanRegenStamina = true

RegenStaminaTick (tiap 0.1 s)
  → Switch Has Authority
      Authority:
        → Branch (bCanRegenStamina AND NOT bRegenPaused AND Stamina < MaxStamina)
            True → SetStaminaClamped(
                       Stamina + StaminaRegenRate × StaminaRegenMultiplier × 0.1)
            False → (kosong)

SetStaminaClamped (NewValue)
  → Set Stamina = Clamp(NewValue, 0, MaxStamina)
  → Call OnStaminaChanged (Stamina, MaxStamina)
```

## M2.5 Catatan Performa Low-Spec  ℹ️ *baca saja*

- Timer 0,1 detik hanya berjalan di server → 10 perhitungan matematika sederhana per detik.
- Tidak ada `Event Tick`.
- HUD hanya update saat nilai berubah (`RepNotify` + dispatcher).
- Tidak ada line trace / alokasi array di loop regen.
- Aman untuk i5-3470 / GT 640.

## M2.6 Langkah Praktis  ✅ *kerjakan bagian ini*

### A. ✅ Variabel baru di `BPAC_Stats`

Buka `BPAC_Stats` → **Variables → +**:

| Nama | Tipe | Default | Instance Editable | Catatan |
|---|---|---|---|---|
| `StaminaRegenRate` | Float | `20.0` | ✅ | skala dasar regen |
| `StaminaRegenMultiplier` | Float | `1.0` | ✅ | pengali item/buff |
| `StaminaRegenDelay` | Float | `1.0` | ✅ | jeda setelah memakai stamina |
| `bCanRegenStamina` | Boolean | `true` | ❌ | state internal |
| `bRegenPaused` | Boolean | `false` | ❌ | untuk Milestone 3 |
| `StaminaRegenTimer` | Timer Handle | — | ❌ | timer loop regen |
| `StaminaRegenDelayTimer` | Timer Handle | — | ❌ | timer jeda |

Beri komentar: *"Regen tuning — ubah di sini untuk item/buff"*.

### B. ✅ Helper `SetStaminaClamped(NewValue)`

Buat fungsi `SetStaminaClamped` dengan parameter `NewValue` (Float):

```
SetStaminaClamped (NewValue)
  → Set Stamina = Clamp(NewValue, 0, MaxStamina)
  → Call OnStaminaChanged (Stamina, MaxStamina)
```

> Kenapa perlu? Di server `Set Stamina` **tidak** memanggil `OnRep_Stamina`, jadi HUD server tidak akan update kalau kita tidak memanggil dispatcher sendiri. Fungsi ini menjadi satu-satunya pintu perubahan stamina.

### C. ⚠️ Ubah `AddStamina`

```
AddStamina (Amount)
  → SetStaminaClamped(Stamina + Amount)
  → Branch (Amount < 0)
      True → Set bCanRegenStamina = false
           → Clear and Invalidate Timer by Handle (StaminaRegenDelayTimer)
           → Set Timer by Function Name ("EnableStaminaRegen", StaminaRegenDelay, looping=false)
           → Set StaminaRegenDelayTimer = Return Value
      False → (kosong)
```

### D. ✅ Fungsi `EnableStaminaRegen`

```
EnableStaminaRegen
  → Set bCanRegenStamina = true
```

### E. ✅ Fungsi `RegenStaminaTick`

```
RegenStaminaTick
  → Switch Has Authority
      Authority:
        → Branch (bCanRegenStamina AND NOT bRegenPaused AND Stamina < MaxStamina)
            True → SetStaminaClamped(
                       Stamina + StaminaRegenRate × StaminaRegenMultiplier × 0.1)
            False → (kosong)
```

### F. ✅ `BeginPlay`

Di `BPAC_Stats.BeginPlay` (setelah inisialisasi stat):

```
BeginPlay
  → Set bCanRegenStamina = true
  → Set bRegenPaused = false
  → Set Timer by Function Name ("RegenStaminaTick", 0.1, looping=true)
  → Set StaminaRegenTimer = Return Value
```

### G. 🧩 (opsional) Fungsi pengatur skala (dipanggil item/buff nanti)

```
SetStaminaRegenMultiplier (NewMultiplier)
  → Set StaminaRegenMultiplier = Clamp(NewMultiplier, 0, 10)
```

Opsional, untuk buff sementara:

```
ApplyTemporaryRegenModifier (Multiplier, Duration)
  → Set SavedMultiplier = StaminaRegenMultiplier
  → SetStaminaRegenMultiplier(Multiplier)
  → Set Timer by Function Name ("RestoreRegenMultiplier", Duration, looping=false)

RestoreRegenMultiplier
  → SetStaminaRegenMultiplier(SavedMultiplier)
```

Opsional untuk Milestone 3:

```
SetRegenPaused (bPaused)
  → Set bRegenPaused = bPaused
```

### H. 🔍 Uji manual

1. Play (standalone dulu).
2. Tekan **K** (stamina −10) beberapa kali. Bar instan turun, bar bleeding menyusul.
3. Diamkan ±1 detik → stamina mulai naik sampai penuh.
4. Ubah `StaminaRegenMultiplier` menjadi `0.5` (Details komponen saat PIE atau default) → regen terasa lebih lambat.
5. Ubah menjadi `2.0` → regen jauh lebih cepat.
6. Ubah `StaminaRegenDelay` menjadi `3.0` → jeda sebelum regen makin lama.
7. Ubah `StaminaRegenRate` menjadi `50` → isi penuh lebih cepat.

🔍 **CEK:** Bar stamina naik halus; HUD ikut; tidak ada `Event Tick`; stamina tidak melewati Max.

## M2.7 Troubleshooting  🔍 *pakai kalau ada error*

| Gejala | Penyebab | Solusi |
|---|---|---|
| Stamina tidak regen | `bCanRegenStamina` false terus | Pastikan `EnableStaminaRegen` terpanggil setelah delay |
| Regen tidak jalan sama sekali | Timer tidak dipasang | Cek `BeginPlay → Set Timer (RegenStaminaTick)` |
| Bar HUD tidak naik padahal nilai naik | `SetStaminaClamped` tidak memanggil dispatcher | Panggil `OnStaminaChanged` setelah set |
| Client tidak melihat regen | Nilai tidak `RepNotify` | Set `Stamina` = RepNotify |
| Regen terlalu cepat/lambat | `Rate`/`Multiplier` | Atur di Details |
| Regen jalan saat roll/sprint | `bRegenPaused` belum dipakai | Milestone 3 akan mengaturnya |
| Stamina jadi desync 2 pemain | Regen dijalankan di client | Bungkus dengan `Switch Has Authority` |

## M2.8 Checklist Definition of Done (Milestone 2)  🔍 *cek di akhir*

- [ ] `StaminaRegenRate`, `StaminaRegenMultiplier`, `StaminaRegenDelay` ada dan Instance Editable.
- [ ] Regen berjalan lewat timer 0,1 s, **bukan** `Event Tick`.
- [ ] Regen hanya di server (`Switch Has Authority`).
- [ ] Regenerasi berhenti sebentar setelah stamina dipakai (delay).
- [ ] Bar HUD ikut naik (RepNotify + dispatcher).
- [ ] Skala bisa diubah tanpa mengubah graph (Details atau `SetStaminaRegenMultiplier`).
- [ ] Stamina tidak pernah < 0 atau > Max.
- [ ] `bRegenPaused` tersedia untuk Milestone 3.
- [ ] Diuji di PIE 1 pemain (dan 2 pemain jika sudah ada HUD co-op).

---

---

# Milestone 3 — Stamina Terhubung ke Dodge, Roll, dan Sprint (FIKIFOW TPS)

> **Milik pemilik proyek (bukan PR teman).** Prasyarat: **Milestone 2 selesai** (regen stamina).
> Status: 📝 **DOKUMENTASI** — belum diimplementasikan.

> ## ✅ Ringkasan yang harus dikerjakan (setelah M2)
>
> 1. **M3.6-A** Tambah variabel biaya (`RollStaminaCost`, `SprintStaminaPerSecond`, `JumpStaminaCost`, `ChainRollCostMultiplier`).
> 2. **M3.6-B** Buat `TryConsumeStamina(Amount)` → Boolean di `BPAC_Stats`.
> 3. **M3.6-C** ⚠️ Potong stamina di `SRV_RequestRoll` sebelum roll/chain.
> 4. **M3.6-D** ⚠️ Sprint: RPC server + drain timer + stop saat habis.
> 5. **M3.6-E** ⚠️ Pause regen selama roll/sprint (`bRegenPaused`).
> 6. **M3.6-F** ⏳ Regen delay setelah aksi berakhir.
> 7. **M3.6-G** (opsional) Feedback UI saat stamina kurang.
> 8. **M3.6-H** 🔍 Uji matriks → **M3.8** checklist.

## M3.1 Konsep Dasar  ℹ️ *baca saja*

Di Souls-like, stamina adalah "harga" setiap aksi:

```
stamina dipakai
  ├─ roll / dodge      → biaya tetap per roll
  ├─ chain roll        → biaya lagi (bisa diskon)
  ├─ sprint            → biaya per detik selama berjalan cepat
  └─ lompat (opsional) → biaya tetap
```

Aturannya:
- Aksi **ditolak** kalau stamina kurang.
- **Regen berhenti** selama aksi (roll/sprint), baru mulai lagi setelah aksi selesai + delay.
- Server yang memotong stamina; client hanya mengirim niat.

Hasil akhir:
- Roll keempat dari stamina 100 tidak bisa lagi (kalau biaya 25).
- Sprint otomatis berhenti saat stamina habis.
- Stamina kembali setelah berhenti bergerak cepat.

## M3.2 Rumus & Nilai Awal  ℹ️ *baca saja*

| Aksi | Variabel | Default |
|---|---|---|
| Roll / dodge | `RollStaminaCost` | `25` |
| Chain roll | `RollStaminaCost × ChainRollCostMultiplier` | `1.0` (penuh) |
| Sprint | `SprintStaminaPerSecond` | `12` |
| Lompat | `JumpStaminaCost` | `10` |

Contoh dengan stamina 100:

| Aksi | Perhitungan | Hasil |
|---|---|---|
| 4× roll | 4 × 25 | habis di roll ke-4 |
| Sprint | 12/detik | ±8 detik |
| Sprint + 1 roll | 12 × 4 + 25 | mix |

> Angka ini **contoh awal**; tuning setelah terasa di PIE.

## M3.3 Alasan Pemilihan Node ("The Why")  ℹ️ *baca saja*

| Keputusan | Kenapa | Kalau pakai alternatif |
|---|---|---|
| **Potong stamina saat roll DIMULAI** (server) | Mencegah spam; server sudah memvalidasi roll | Potong saat selesai: pemain bisa spam karena belum terpotong |
| **`TryConsumeStamina` mengembalikan Boolean** | Satu fungsi dipakai roll, sprint, lompat | Cek `Stamina >= Cost` tersebar di banyak graph |
| **Biaya di `BPAC_Stats`**, bukan di karakter | Semua aturan stamina di satu tempat (lego) | Tersebar di `MrVictim_BP_C` |
| **`bRegenPaused`** | Regen otomatis berhenti saat aksi | Tanpa flag: mustahil menghentikan timer regen M2 |
| **Drain sprint lewat timer 0,1 s** | Tanpa `Event Tick`; konsisten M2 | Tick: boros dan melanggar aturan proyek |
| **Server RPC untuk sprint** | Client hanya niat; server memotong stamina | Client memotong sendiri: desync/curang |
| **Data-driven (variabel/DT)** | Mudah diubah untuk item/armor | Hardcode: tiap tuning harus buka graph |

## M3.4 Alur Logika (Flow)  ℹ️ *baca saja*

```
IA_Dodge (client)
  → SRV_RequestRoll (server)                       <- sudah ada
       ├─ TryConsumeStamina(RollCost)
       │     ├─ false → return (roll batal)
       │     └─ true  → Set bRegenPaused = true
       │                → StartRoll / TryChainRoll
       │                → (saat roll selesai) bRegenPaused = false
       │                → mulai regen delay (M2)

IA_Sprint (client, hold)
  → SRV_SetSprint(true/false) (server)
       ├─ true  → cukup stamina?
       │            ├─ ya  → Set bSprinting = true
       │            │        → Set bRegenPaused = true
       │            │        → Set Timer (DrainSprint, 0.1, looping)
       │            └─ tidak → tolak (sprint batal)
       └─ false → Set bSprinting = false
                    → Clear Timer drain
                    → Set bRegenPaused = false
                    → mulai regen delay (M2)

DrainSprint (tiap 0.1 s, server)
  → TryConsumeStamina(SprintStaminaPerSecond × 0.1)
       ├─ true  → (lanjut)
       └─ false → hentikan sprint (sama seperti SRV_SetSprint(false))
```

## M3.5 Catatan Performa Low-Spec  ℹ️ *baca saja*

- Drain sprint hanya berjalan saat sprint: 10 operasi matematika sederhana/detik.
- Tanpa `Event Tick`.
- Satu fungsi `TryConsumeStamina` dipakai ulang → graph kecil.
- Tidak ada trace/array di loop drain.

## M3.6 Langkah Praktis  ✅ *kerjakan*

### A. ✅ Variabel biaya di `BPAC_Stats`

| Nama | Tipe | Default | Instance Editable |
|---|---|---|---|
| `RollStaminaCost` | Float | `25.0` | ✅ |
| `ChainRollCostMultiplier` | Float | `1.0` | ✅ |
| `SprintStaminaPerSecond` | Float | `12.0` | ✅ |
| `JumpStaminaCost` | Float | `10.0` | ✅ |

ℹ️ Untuk proyek final, pindahkan angka ini ke **Data Table/Data Asset** sesuai AGENTS.md. Untuk PR, variabel cukup.

### B. ✅ Fungsi `TryConsumeStamina(Amount)` → Boolean

Buat fungsi di `BPAC_Stats` dengan parameter `Amount` (Float) dan output `bSuccess` (Boolean):

```
TryConsumeStamina (Amount)
  → Switch Has Authority
      Authority:
        → Branch (Stamina >= Amount)
            True:
              → SetStaminaClamped(Stamina - Amount)
              → Set bCanRegenStamina = false
              → Clear and Invalidate Timer (StaminaRegenDelayTimer)
              → Set Timer by Function Name ("EnableStaminaRegen", StaminaRegenDelay, non-loop)
              → Set StaminaRegenDelayTimer
              → Return (bSuccess = true)
            False:
              → Return (bSuccess = false)
      Remote:
        → Return (bSuccess = false)
```

> Kenapa return false di remote? Client tidak boleh mengubah stamina; keputusan ada di server.

### C. ⚠️ Potong stamina di roll (`SRV_RequestRoll`)

Di `MrVictim_BP_C`, event `SRV_RequestRoll` (server):

```
SRV_RequestRoll (bMoving)
  → Branch IsRolling?
      False → TryConsumeStamina(RollStaminaCost)
                ├─ true  → StartRoll
                └─ false → (batal)
      True  → Branch bCanChain?
                True  → TryConsumeStamina(RollStaminaCost × ChainRollCostMultiplier)
                          ├─ true  → TryChainRoll
                          └─ false → (batal)
                False → Set bRollQueued = true
```

ℹ️ Buffer `bRollQueued` tetap boleh diisi; nanti saat chain terjadi, biaya dipotong lagi.

### D. ⚠️ Sprint server-authoritative

1. Buat `SRV_SetSprint(bWantSprint)` di `MrVictim_BP_C` → **Run on Server**, Reliable.
2. Variabel `bSprinting` (Replicated) di karakter.
3. Di server:
   ```
   SRV_SetSprint (bWantSprint)
     → Branch bWantSprint?
         True → TryConsumeStamina(SprintStaminaPerSecond × 0.1)
                  ├─ true  → Set bSprinting = true
                  │          → Set bRegenPaused = true
                  │          → Set Timer (DrainSprint, 0.1, looping)
                  └─ false → (tolak)
         False → Set bSprinting = false
               → Clear Timer (DrainSprint)
               → Set bRegenPaused = false
               → mulai regen delay
   ```
4. `DrainSprint`:
   ```
   DrainSprint
     → TryConsumeStamina(SprintStaminaPerSecond × 0.1)
         ├─ true  → (lanjut)
         └─ false → SRV_SetSprint(false)
   ```
5. Di sisi client, event `IA_Sprint` (hold) memanggil `SRV_SetSprint(true)` saat **Started** dan `SRV_SetSprint(false)` saat **Completed**. Kecepatan jalan (`MaxWalkSpeed`) tetap diatur seperti sekarang, atau pindahkan ke `OnRep_bSprinting` di server agar konsisten.

⚠️ Kalau sprint-mu sekarang diatur lokal di client, bagian ini yang paling perlu dirapikan: pastikan **pemotongan stamina** dan **penghentian sprint** diputuskan server.

### E. ⚠️ Pause regen

- Set `bRegenPaused = true` di awal roll (`StartRoll`) dan saat sprint aktif.
- Set `bRegenPaused = false` di `FinishRoll` (akhir roll) dan saat sprint berhenti.
- `RegenStaminaTick` (M2) sudah mengecek `NOT bRegenPaused`, jadi regen otomatis berhenti.

### F. ✅ Regen delay setelah aksi

Setelah roll/sprint selesai:

```
Set bRegenPaused = false
→ Set bCanRegenStamina = false
→ Clear and Invalidate Timer (StaminaRegenDelayTimer)
→ Set Timer by Function Name ("EnableStaminaRegen", StaminaRegenDelay, non-loop)
```

Supaya regen tidak langsung penuh setelah roll.

### G. 🧩 Feedback UI (opsional)

- Saat `TryConsumeStamina` gagal: kedipkan bar stamina (mis. set warna merah 0,1 detik lalu kembali).
- Bisa lewat dispatcher baru `OnStaminaInsufficient` → `WBP_PlayerHUD` → `WBP_StatBar`.

### H. 🔍 Uji matriks

| Uji | Harapan |
|---|---|
| Roll 4× dari 100 | roll ke-4 gagal (atau pas habis) dan bar kosong |
| Roll saat stamina < biaya | roll **tidak terjadi** |
| Chain roll | stamina terpotong lagi (atau diskon jika multiplier < 1) |
| Sprint menahan tombol | stamina turun terus; saat habis sprint berhenti otomatis |
| Berhenti sprint | stamina regen setelah delay |
| Roll lalu diam | regen setelah delay |
| 2 pemain | stamina tiap pemain terpisah; host & client melihat nilai sama |
| Set `SprintStaminaPerSecond = 0` | sprint tidak menghabiskan stamina (untuk uji) |
| Set `RollStaminaCost = 0` | roll tanpa batas (untuk uji) |

## M3.7 Troubleshooting  🔍 *pakai kalau ada error*

| Gejala | Penyebab | Solusi |
|---|---|---|
| Roll tidak pernah terpotong | `TryConsumeStamina` tidak dipanggil di server | Panggil di `SRV_RequestRoll` |
| Roll tetap bisa saat stamina 0 | Pemotongan di client / tidak cek hasil | Cek `bSuccess` sebelum `StartRoll` |
| Stamina client beda dengan host | Nilai diubah di client | `TryConsumeStamina` hanya di server |
| Sprint tidak berhenti saat habis | `DrainSprint` tidak cek hasil | `false → SRV_SetSprint(false)` |
| Regen tidak kembali setelah sprint | `bRegenPaused` tidak di-reset | Set false saat sprint/roll selesai |
| Stamina turun dobel saat chain | Biaya dipotong di dua tempat | Potong sekali per roll |
| Sprint drain terlalu cepat | Lupa × 0.1 (per 0,1 s) | `PerSecond × 0.1` |
| Bar tidak update | `SetStaminaClamped` tidak broadcast | Panggil dispatcher setelah set |

## M3.8 Checklist Definition of Done (Milestone 3)  🔍 *cek di akhir*

- [ ] Variabel biaya roll/sprint/jump ada dan bisa diatur.
- [ ] `TryConsumeStamina` ada, server-only, mengembalikan Boolean.
- [ ] Roll dan chain memotong stamina di server dan batal jika kurang.
- [ ] Sprint memakai RPC server dan drain timer 0,1 s.
- [ ] Sprint berhenti otomatis saat stamina habis.
- [ ] `bRegenPaused` aktif selama roll/sprint dan lepas setelahnya.
- [ ] Regen delay berjalan setelah aksi.
- [ ] Tidak ada `Event Tick` baru.
- [ ] Uji 2 pemain: stamina tiap pemain terpisah dan tersinkron.
- [ ] Dokumentasi diperbarui setelah nilai tuning berubah.

> ℹ️ Setelah M3 lulus, baru masuk ke Milestone 4 (combat) yang juga memakai stamina untuk serangan.

## Catatan Perubahan

- 2026-12-21 — Membuat dokumentasi `v2` setelah investigasi error `EnhancedInputAction None` akibat `MrVictim_BP_C.uasset` tertimpa saat cherry-pick. Merancang ulang arsitektur agar `BPAC_Stats` bersifat *self-contained* (HUD + `IMC_StatDebug` + `RepNotify` + `Run on Server` RPC untuk `FIKIFOW_OnlineCoop_SoulsLike`) sehingga `MrVictim_BP_C` hanya perlu memasang komponennya saja.
- 2026-12-21 — Implementasi via Unreal MCP: `BPAC_Stats` dibuat `Component Replicates`, `Health`/`Stamina`/`Mana` → `RepNotify` dengan `OnRep_*` memanggil dispatcher, ditambah `SRV_AddHealth`/`SRV_AddStamina`/`SRV_AddMana` (`Run on Server`, Reliable), `StatHUDRef`, dan `EnsureStatHUD` (guard `Is Locally Controlled`, create `WBP_PlayerHUD` + set `StatsRef`, `Add to Viewport`, daftarkan `IMC_StatDebug` prioritas 1, retry timer 0,1 s bila controller belum siap). `MrVictim_BP_C` hanya ditambah komponen `BPAC_Stats`. Debug U/O/P/J/K/L dipasang di `OnlineCoop_B_PC_From_SoulsTPS_class` (memanggil `SRV_Add*`) karena `IMC_StatDebug` masih kosong. Semua compile bersih dan disimpan.
- 2026-12-21 — Menambahkan **Milestone 2 (Stamina Regeneration)** ke dokumen: konsep ember bocor, rumus regen, contoh skala, alasan node, alur timer/delay/multiplier, catatan performa, langkah praktis variabel + fungsi (`SetStaminaClamped`, `RegenStaminaTick`, `EnableStaminaRegen`, `SetStaminaRegenMultiplier`, opsional buff sementara & `bRegenPaused`), uji manual, troubleshooting, dan checklist DoD. Ditambahkan juga pengingat **Milestone 3** (dodge/roll/sprint di FIKIFOW TPS) yang belum dikerjakan.
- 2026-12-21 — Menambahkan **CARA MEMBACA DOKUMEN INI** (legend ✅/🔍/ℹ️/🧩/⚠️/⛔) dan **Peta Milestone** (M1 selesai, M2 dikerjakan, M3 ditunda) agar jelas bagian mana yang harus dikerjakan. Menambahkan ringkasan TODO di awal Milestone 2 dan menandai setiap bagian (ℹ️ baca saja, ✅ kerjakan, ⚠️ ubah, 🔍 cek) termasuk sub-langkah A–H.
- 2026-12-22 — Menulis **Milestone 3** (stamina ke dodge/roll/sprint): biaya aksi, `TryConsumeStamina`, potong stamina di `SRV_RequestRoll`, sprint server-authoritative + drain timer, pause regen, delay, feedback opsional, matriks uji, troubleshooting, dan DoD. Status M3 di peta milestone diperbarui; implementasi belum dikerjakan.
