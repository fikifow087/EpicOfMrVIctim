# Pembelajaran Sistem Main Menu Soulslike (Milestone 1)

> **Penugasan untuk:** **LUPIN** (pelajar baru)
> **Pembimbing / Lead Programmer:** **FIKIFOW** (pengembang sistem & pembuat panduan; pelajar sebelumnya: **ELTHON**)
> **Proyek:** *EpicOfMrVictim* · Unreal Engine 5.9 · 100% Blueprint · Target 30 FPS (GT 640 / i5-3470)
> **Folder sistem:** `Content/Systems/MainMenu_Soulslike/`
> **Status:** **DOKUMEN PANDUAN — Milestone 1** (bisa dikerjakan di proyek UE 5.9 kosong!)
> **Sifat sistem:** **100% Self-Contained** (tidak bergantung pada `MrVictim_BP_C`, `BPAC_Stats`, `IMC_Default`, atau Enhanced Input apa pun).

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

---

## 1. Konsep Dasar

Pada **Milestone 1**, kita membangun **Main Menu bergaya Souls-like** yang berdiri sendiri (*self-contained*). Artinya, kamu (LUPIN) bisa mengerjakannya bahkan di **proyek UE 5.9 kosong**. Setelah selesai, cukup *copy-paste* folder `Content/Systems/MainMenu_Soulslike/` dan kirimkan ke FIKIFOW untuk dipasang ke proyek utama.

**Hasil akhir Milestone 1 yang bisa kamu lihat saat klik Play:**
1. Tekan tombol **`Z`** di keyboard → Main Menu muncul, kursor mouse tampil, dan game menerima klik UI.
2. Tekan tombol **`Z`** lagi → Main Menu tertutup dan kontrol kembali ke game.
3. Di bagian atas (Navbar) ada 3 tombol tab: **`I`** (Inventory), **`II`** (Equipment), dan **`III`** (PlayerStats).
   - Tab yang **aktif** otomatis **melebar menjadi `160 × 80`** (2:1) secara halus (*animated*).
   - Tab yang **tidak aktif** menyusut menjadi **`80 × 80`** (kotak 1:1).
   - Menekan `II` membuat `I` menyusut jadi `80 × 80` dan `II` melebar jadi `160 × 80`, begitu seterusnya.
4. Di tab **`I` (Inventory)** terdapat grid **5 kolom × 4 baris (20 kotak)** ukuran `160 × 160` dengan jarak antar kotak `40 px`.
5. Item percobaan **`SusuWaifu_Item_ICON512.png`** berada di kotak pertama. Saat diklik, panel kanan menampilkan:
   - **Item Name:** `Susu Waifu`
   - **Item Description:** `Susu Waifu adalah air penyembuh`
   - **Viewport Icon:** gambar `Susu Waifu` ukuran `280 × 280`.

---

## 2. Alasan Pemilihan Node ("The Why")

| Keputusan | Alasan | Jika pakai alternatif |
|---|---|---|
| **Keyboard Event `Z` langsung** (tanpa `IMC_` / Enhanced Input) | Agar folder `MainMenu_Soulslike` **100% self-contained** di proyek kosong. FIKIFOW akan memindahkannya ke Enhanced Input di milestone berikutnya. | Memakai Enhanced Input di Milestone 1 akan mewajibkan aset `IMC_`/`IA_` proyek utama. |
| **`Size Box` + `Set Width Override` + `FInterp To`** | Mengubah lebar tombol navbar (`80 ↔ 160`) secara halus saat tab berpindah. | `Scale` biasa akan membuat teks/ikon di dalam tombol ikut gepeng/melar. |
| **`Set Timer by Function Name` (`0.02` s)** untuk animasi navbar | Proyek melarang `Event Tick` agar CPU low-spec (i5-3470) tetap ringan. Timer hanya aktif saat tombol sedang berubah ukuran, lalu dimatikan saat selesai. | `Event Tick` berjalan terus tiap frame walau menu sedang diam/tertutup. |
| **`Widget Switcher` + `Set Active Widget Index`** | Berpindah antar halaman tab (`0 = Inventory`, `1 = Equipment`, `2 = PlayerStats`) dalam satu widget tanpa `Create Widget` berulang kali. | Menghapus & membuat ulang widget tiap ganti tab boros memori & lambat. |
| **`Set Input Mode Game And UI`** + **`Set Show Mouse Cursor = true`** | Saat menu terbuka, pemain bisa klik tombol tab & item, sekaligus tombol **`Z`** tetap bisa menutup menu. | `Set Input Mode UI Only` bisa membuat event keyboard `Z` di Pawn/Controller tidak terpanggil saat fokus bukan di widget. |
| **`Image.SetBrushFromTexture`** | Mengganti gambar preview item di `Item_SusuWaifu_InViewport` langsung saat slot diklik. | Membuat widget preview baru tiap item diklik boros memori. |

---

## 3. Alur Logika (Flow)

### 3.1 Toggle Buka / Tutup Menu (Tombol `Z`)

```
Keyboard Event "Z" (Pressed)
  → Branch (bIsMenuOpen)
      False (menu sedang tertutup):
        → Branch (Is Valid MainMenuRef)
            False → Create Widget (WBP_MainMenu) → Set MainMenuRef
        → MainMenuRef → Add to Viewport (ZOrder = 10)
        → Set Input Mode Game And UI (PlayerController, InWidgetToFocus = MainMenuRef)
        → Set Show Mouse Cursor = true
        → Set bIsMenuOpen = true
      True (menu sedang terbuka):
        → MainMenuRef → Remove from Parent
        → Set Input Mode Game Only (PlayerController)
        → Set Show Mouse Cursor = false
        → Set bIsMenuOpen = false
```

*Mengapa urutannya begitu?* `Create Widget` hanya dilakukan sekali (lalu disimpan di `MainMenuRef`). Saat menu ditutup, cukup `Remove from Parent` supaya tidak membocorkan memori atau membuat widget ganda.

### 3.2 Animasi Expand Navbar Button (`I` / `II` / `III`)

```
On Clicked (TAB1_BTN / TAB2_BTN / TAB3_BTN)
  → SelectTab(NewIndex: Integer)   // 0, 1, atau 2
      → Set ActiveTabIndex = NewIndex
      → MainMenu_Switcher → Set Active Widget Index (NewIndex)
      → Set TargetWidth_Tab1 = (NewIndex == 0 ? 160.0 : 80.0)
      → Set TargetWidth_Tab2 = (NewIndex == 1 ? 160.0 : 80.0)
      → Set TargetWidth_Tab3 = (NewIndex == 2 ? 160.0 : 80.0)
      → Set Timer by Function Name (FunctionName = "TickNavbarAnim", Time = 0.02, Looping = true)
          → Simpan ke NavbarAnimTimer

TickNavbarAnim (dijalankan timer 0.02 s)
  → Cur1 = FInterp To (Cur1, TargetWidth_Tab1, 0.02, 14.0)
  → Cur2 = FInterp To (Cur2, TargetWidth_Tab2, 0.02, 14.0)
  → Cur3 = FInterp To (Cur3, TargetWidth_Tab3, 0.02, 14.0)
  → TAB1_BTN_SizeBox → Set Width Override (Cur1)
  → TAB2_BTN_SizeBox → Set Width Override (Cur2)
  → TAB3_BTN_SizeBox → Set Width Override (Cur3)
  → Branch (semua selisih |Cur - Target| < 0.5?)
      True:
        → Set tepat ke 160 / 80 (snap bersih!)
        → Clear and Invalidate Timer by Handle (NavbarAnimTimer)
```

### 3.3 Klik Item Percobaan (`Susu Waifu`)

```
On Clicked (Item_SusuWaifu_BTN)
  → Set Text (ItemName_Value_TXT) = "Susu Waifu"
  → Set Text (ItemDesc_Value_TXT) = "Susu Waifu adalah air penyembuh"
  → Item_SusuWaifu_InViewport → Set Brush from Texture (T_SusuWaifu_Item_ICON512, bMatchSize = false)
```

---

## 4. Catatan Performa Low-Spec

- **Tanpa `Event Tick`** di seluruh widget maupun komponen.
- Timer `TickNavbarAnim` (`0.02` s) **hanya hidup selama animasi berlangsung** (~0.25 detik), lalu langsung dimatikan dengan `Clear and Invalidate Timer by Handle`.
- Tekstur `T_SusuWaifu_Item_ICON512` berukuran **`512 × 512`**, sangat aman untuk VRAM **1 GB (GT 640)**.
- Panel statis memakai warna solid (`Border` / `Image` tanpa texture sample berat) dan tidak memakai efek Blur/Material translucent berlapis.

---

## 5. Langkah Praktis & Nilai Default (Akurat Sesuai Grid Affinity `40 px`)

### 5.1 Padanan Grid & Snap to Grid Affinity di Unreal Engine 5.9

ℹ️ **INFO:** Di Affinity, FIKIFOW memakai:
- Canvas: **`1920 × 1080`**
- `Grid and Snapping Axis`: **Mode = Basic**, **Spacing = `40 px`**, **Divisions = `1`**

Unreal Engine 5.9 **punya fitur yang sama** di **UMG Designer** agar posisimu presisi:

✅ **KERJAKAN** setiap kali membuka `WBP_MainMenu` di tab **Designer**:
1. Di pojok kanan atas viewport Designer, klik dropdown **Screen Size** (default biasanya *Fill Screen*) → pilih **`1920x1080 (16:9)`** (*Desktop → 1920×1080*).
2. Di toolbar atas Designer, aktifkan tombol **Grid Snapping** (ikon grid) dan atur nilai **Grid Size** menjadi **`40`** (sama persis dengan `Spacing: 40 px` di Affinity!).
3. Untuk presisi **0 piksel meleset**, selalu verifikasi/ketik angka **Position X, Position Y, Size X, Size Y** di panel **Details → Slot (Canvas Panel Slot)** mengikuti tabel koordinat di bawah ini.

---

### 5.2 Struktur Folder Aset (Self-Contained)

✅ **KERJAKAN:** Buat struktur folder berikut di **Content Browser**:

```
Content/Systems/MainMenu_Soulslike/
├── Components/
│   └── BPAC_MainMenu            (Actor Component — trigger tombol Z & buka/tutup HUD)
├── UI/
│   └── WBP_MainMenu             (Widget Blueprint — seluruh layout Main Menu)
├── Textures/
│   └── T_SusuWaifu_Item_ICON512 (import dari SusuWaifu_Item_ICON512.png)
└── Demo/                        (OPSIONAL: Character kosong khusus uji di proyek kosong)
```

ℹ️ **INFO:** Jangan menaruh aset apa pun di luar `Content/Systems/MainMenu_Soulslike/` agar nanti mudah di-copy ke proyek utama FIKIFOW.

---

### 5.3 Import Item Percobaan

✅ **KERJAKAN:**
1. Drag file `SusuWaifu_Item_ICON512.png` ke `Content/Systems/MainMenu_Soulslike/Textures/`.
2. Ubah namanya menjadi **`T_SusuWaifu_Item_ICON512`**.
3. Klik dua kali teksturnya → pastikan **Texture Group** = **`UI`**, **Compression Settings** = **`UserInterface2D (RGBA)`**, lalu **Save**.

---

### 5.4 Hirarki & Koordinat Eksak `WBP_MainMenu` (Hasil Ekstraksi `Main_Menu_ALL.psd`)

ℹ️ **INFO — Aturan Penamaan Unik Unreal Engine:**
Di Affinity/PSD, beberapa layer bisa tidak bernama atau punya nama yang sama (seperti 20 kotak grid). Di Unreal Engine UMG, **setiap widget wajib punya nama unik**. Oleh karena itu, nama asli dari PSD dipertahankan persis, dan layer duplikat/tanpa nama diberi akhiran angka berurutan (`1`, `2`, `3`, ...).

✅ **KERJAKAN:** Buat **Widget Blueprint** baru → parent **`User Widget`** → nama **`WBP_MainMenu`**.
Pasang **Root** berupa **`Canvas Panel`** bernama `Root_Canvas`, lalu susun widget sesuai urutan & koordinat **persis** berikut (Anchor = **Top Left `(0, 0)`**, Alignment = **`(0, 0)`** untuk semua panel utama):

#### A. Frame & Background Utama (Canvas `1920 × 1080`)

| Urutan (bawah→atas) | Nama Widget (UMG) | Tipe Widget | X | Y | W | H | Warna Referensi |
|---|---|---|---|---|---|---|---|
| 1 | `Background` | `Image` / `Border` | `0` | `0` | `1920` | `1080` | Hitam `#000000` (atau semi-transparan di PIE) |
| 2 | `Inventory_NavbarTablet_BOX` | `Border` | `80` | `80` | `1760` | `920` | Merah `#FF0000` (frame navbar atas) |
| 3 | `MainMenu_Switcher` | `Widget Switcher` | `80` | `160` | `1760` | `840` | *(menampung `TAB1_Inventory`, `TAB2_Equipment`, `TAB3_PlayerStats`)* |

#### B. Navbar Atas — Tombol `I`, `II`, `III` (Animated Expand)

> ℹ️ **INFO:** Bungkus setiap tombol dengan **`Size Box`** di dalam **`Horizontal Box`** (`Navbar_HorizontalBox`, X=`80`, Y=`80`, W=`1760`, H=`80`). Dengan `Horizontal Box`, ketika `TAB2_BTN` melebar jadi `160`, **`TAB3_BTN` otomatis bergeser ke kanan** dengan rapi tanpa overlap!

| Tab Index | Wrapper `Size Box` | Button | Teks Sementara (`⛔` nanti diganti icon custom) | Lebar Aktif | Lebar Tidak Aktif | Tinggi |
|---|---|---|---|---|---|---|
| `0` | `TAB1_BTN_SizeBox` | `TAB1_BTN` | `Inventory_BTN_ICON` = `"I"` | **`160`** | **`80`** | **`80`** |
| `1` | `TAB2_BTN_SizeBox` | `TAB2_BTN` | `Equipment_BTN_ICON` = `"II"` | **`160`** | **`80`** | **`80`** |
| `2` | `TAB3_BTN_SizeBox` | `TAB3_BTN` | `PlayerStats_BTN_ICON` = `"III"` | **`160`** | **`80`** | **`80`** |

*(Posisi awal di PSD saat Tab 1 aktif: `Inventory_BTN_BOX` X=80 Y=80 W=160 H=80; `Equipment_BTN_BOX` X=240 Y=80 W=80 H=80; `PlayerStats_BTN_BOX` X=320 Y=80 W=80 H=80.)*

- Warna tombol aktif (seperti Tab `I` di screenshot): **Putih `#FFFFFF`**, teks `#000000`.
- Warna tombol tidak aktif (`II`, `III`): **Abu-abu terang `#B0B0B0`**, teks `#000000`.
- ✅ **CEK:** Centang **Is Variable** pada `TAB1_BTN_SizeBox`, `TAB2_BTN_SizeBox`, `TAB3_BTN_SizeBox`, `TAB1_BTN`, `TAB2_BTN`, `TAB3_BTN`, dan `MainMenu_Switcher`.

#### C. Isi Tab 0 — `TAB1_Inventory` (Canvas Panel di dalam `MainMenu_Switcher`, lokal `0, 0`, ukuran `1760 × 840`)

> ℹ️ **INFO:** Karena `TAB1_Inventory` berada di dalam `MainMenu_Switcher` yang dimulai di `(80, 160)`, maka **koordinat lokal** = koordinat PSD dikurangi `(80, 160)`. Kedua versi dicantumkan di bawah agar tidak bingung!

| Nama Widget (UMG) | Tipe Widget | PSD (X, Y) | Lokal (X, Y) | W | H | Warna Referensi |
|---|---|---|---|---|---|---|
| `Inventory_Content_BOX` | `Border` | `(80, 160)` | `(0, 0)` | `1760` | `840` | Merah marun gelap `#800000` |
| `Inventory_ItemAbouts_BOX` | `Border` | `(1200, 200)` | `(1120, 40)` | `600` | `760` | Putih `#FFFFFF` |
| `Inventory_ItemDesc_BOX` | `Border` | `(1200, 480)` | `(1120, 320)` | `600` | `480` | Hijau terang `#00FF00` |
| `Inventory_Viewport_BOX` | `Border` | `(1520, 200)` | `(1440, 40)` | `280` | `280` | Cyan `#00FFFF` |
| `Item_SusuWaifu_InViewport` | `Image` | `(1520, 200)` | `(1440, 40)` | `280` | `280` | Tekstur `T_SusuWaifu_Item_ICON512` (Is Variable ✅) |
| `ItemName_Label_TXT` | `Text` | `(1214, 214)` | `(1134, 54)` | `186` | `27` | `"Item Name :"` |
| `ItemName_Value_TXT` | `Text` | `(1215, 253)` | `(1135, 93)` | `173` | `27` | `"Susu Waifu"` (Is Variable ✅) |
| `ItemDesc_Label_TXT` | `Text` | `(1214, 493)` | `(1134, 333)` | `273` | `36` | `"Item Description :"` |
| `ItemDesc_Value_TXT` | `Text` | `(1215, 534)` | `(1135, 374)` | `518` | `35` | `"Susu Waifu adalah air penyembuh"` (Is Variable ✅, Auto Wrap Text ✅) |
| `Inventory_ItemDesc_Scroll1` | `Border` (track) | `(1774, 490)` | `(1694, 330)` | `12` | `460` | Track scrollbar deskripsi (bisa diganti `Scroll Box` asli) |
| `Inventory_ItemDesc_Scroll2` | `Border` (thumb) | `(1775, 493)` | `(1695, 333)` | `10` | `43` | Thumb scrollbar deskripsi |
| `Inventory_GridCell_Scroll1` | `Border` (track) | `(1120, 200)` | `(1040, 40)` | `40` | `760` | Track scrollbar grid (bisa diganti `Scroll Box` asli) |
| `Inventory_GridCell_Scroll2` | `Border` (thumb) | `(1125, 205)` | `(1045, 45)` | `30` | `70` | Thumb scrollbar grid |

#### D. 20 Kotak `Inventory_GridCell` (5 Kolom × 4 Baris, `160 × 160`, Spacing `40 px`)

Gunakan penamaan unik **`GridCell1`** sampai **`GridCell20`** (kiri→kanan, atas→bawah) di dalam folder/panel `Inventory_GridCell`:

| Baris | Kolom 1 (PSD X=`120` / Lokal X=`40`) | Kolom 2 (`320` / `240`) | Kolom 3 (`520` / `440`) | Kolom 4 (`720` / `640`) | Kolom 5 (`920` / `840`) |
|---|---|---|---|---|---|
| Baris 1 (PSD Y=`200` / Lokal Y=`40`) | `GridCell1` *(isi `Item_SusuWaifu_InCell`)* | `GridCell2` | `GridCell3` | `GridCell4` | `GridCell5` |
| Baris 2 (PSD Y=`400` / Lokal Y=`240`) | `GridCell6` | `GridCell7` | `GridCell8` | `GridCell9` | `GridCell10` |
| Baris 3 (PSD Y=`600` / Lokal Y=`440`) | `GridCell11` | `GridCell12` | `GridCell13` | `GridCell14` | `GridCell15` |
| Baris 4 (PSD Y=`800` / Lokal Y=`640`) | `GridCell16` | `GridCell17` | `GridCell18` | `GridCell19` | `GridCell20` |

- Ukuran setiap `GridCell1`–`GridCell20`: **`160 × 160`**, warna abu-abu `#B0B0B0`.
- Di dalam `GridCell1`, taruh **`Button`** bernama `Item_SusuWaifu_BTN` yang berisi **`Image`** bernama **`Item_SusuWaifu_InCell`** (ukuran **`160 × 160`**, tekstur **`T_SusuWaifu_Item_ICON512`**).
- *Tips rapi:* kamu juga bisa memakai **`Uniform Grid Panel`** dengan **Slot Padding = `(20, 20, 20, 20)`** — tapi memakai koordinat `Canvas Panel` di atas lebih cocok jika ingin 100% mengikuti snap grid Affinity.

#### E. Isi Tab 1 & Tab 2 (Placeholder Milestone 1)

- **`TAB2_Equipment`** (index `1` di `MainMenu_Switcher`): `Canvas Panel` kosong dengan satu `Border` warna gelap dan teks sementara `"TAB 2 — EQUIPMENT (Milestone berikutnya)"`.
- **`TAB3_PlayerStats`** (index `2` di `MainMenu_Switcher`): `Canvas Panel` kosong dengan satu `Border` warna gelap dan teks sementara `"TAB 3 — PLAYER STATS (Milestone berikutnya)"`.

---

### 5.5 Variabel & Graph `WBP_MainMenu`

✅ **KERJAKAN:** Di tab **Graph** `WBP_MainMenu`, buat variabel berikut:

| Nama Variabel | Tipe | Default | Fungsi |
|---|---|---|---|
| `ActiveTabIndex` | Integer | `0` | Tab yang sedang dipilih (`0`, `1`, `2`) |
| `TargetWidth_Tab1` | Float | `160.0` | Target lebar `TAB1_BTN_SizeBox` |
| `TargetWidth_Tab2` | Float | `80.0` | Target lebar `TAB2_BTN_SizeBox` |
| `TargetWidth_Tab3` | Float | `80.0` | Target lebar `TAB3_BTN_SizeBox` |
| `CurrentWidth_Tab1` | Float | `160.0` | Lebar animasi saat ini Tab 1 |
| `CurrentWidth_Tab2` | Float | `80.0` | Lebar animasi saat ini Tab 2 |
| `CurrentWidth_Tab3` | Float | `80.0` | Lebar animasi saat ini Tab 3 |
| `NavbarAnimTimer` | Timer Handle | — | Handle timer `TickNavbarAnim` |

1. Buat fungsi **`SelectTab`** (Input: `NewIndex` Integer) sesuai alur **Bagian 3.2**.
   - Panggil `MainMenu_Switcher → Set Active Widget Index (NewIndex)`.
   - Gunakan `Select` node untuk mengatur `TargetWidth_Tab1/2/3` (`160.0` jika cocok dengan `NewIndex`, else `80.0`).
   - Mulai timer **`Set Timer by Function Name`** (`Function Name = "TickNavbarAnim"`, `Time = 0.02`, `Looping = true`), simpan return value ke **`NavbarAnimTimer`**.
2. Buat fungsi **`TickNavbarAnim`** sesuai alur **Bagian 3.2**:
   - Gunakan **`FInterp To`** (`Delta Time = 0.02`, `Interp Speed = 14.0`).
   - Terapkan dengan **`SizeBox → Set Width Override`**.
   - Jika ketiga tab sudah `< 0.5` dari target, set tepat ke nilai target lalu panggil **`Clear and Invalidate Timer by Handle (NavbarAnimTimer)`**.
3. Hubungkan **`On Clicked`** dari `TAB1_BTN` → `SelectTab(0)`, `TAB2_BTN` → `SelectTab(1)`, `TAB3_BTN` → `SelectTab(2)`.
4. Hubungkan **`On Clicked`** dari `Item_SusuWaifu_BTN` → update `ItemName_Value_TXT`, `ItemDesc_Value_TXT`, dan `Item_SusuWaifu_InViewport → Set Brush from Texture (T_SusuWaifu_Item_ICON512)`.
5. Di **`Event Construct`**, panggil `SelectTab(0)` agar saat menu pertama dibuka, Tab `I` langsung `160 × 80` dan Tab `II`/`III` langsung `80 × 80`.

---

### 5.6 Komponen `BPAC_MainMenu` (Self-Contained Trigger Tombol `Z`)

✅ **KERJAKAN:**
1. Di `Content/Systems/MainMenu_Soulslike/Components/`, buat **Blueprint Class → Actor Component** bernama **`BPAC_MainMenu`**.
2. Buat variabel:
   - `MainMenuRef` (`WBP_MainMenu` Object Reference)
   - `bIsMenuOpen` (`Boolean`, default `false`)
3. Di **`Event BeginPlay`**:
   - `Get Owner` → `Cast To Pawn` → cek **`Is Locally Controlled`**.
   - `Get Controller` → `Cast To PlayerController` → panggil **`Enable Input`** pada `Get Owner` agar komponen bisa menerima event keyboard secara mandiri.
4. Tambahkan node keyboard langsung **`Input → Keyboard Events → Z`** (**tanpa IMC / Enhanced Input**):
   - Hubungkan pin **`Pressed`** sesuai alur **Bagian 3.1**:
     - Buka menu: `Create Widget (WBP_MainMenu)` (jika belum valid) → `Add to Viewport` → **`Set Input Mode Game And UI`** → **`Set Show Mouse Cursor = true`**.
     - Tutup menu: `Remove from Parent` → **`Set Input Mode Game Only`** → **`Set Show Mouse Cursor = false`**.
5. **Compile & Save** kedua aset (`WBP_MainMenu` dan `BPAC_MainMenu`).

---

### 5.7 Cara Uji di Proyek Kosong

✅ **KERJAKAN:**
1. Pasang komponen **`BPAC_MainMenu`** ke Character uji di proyekmu (mis. `BP_ThirdPersonCharacter` atau Character kosong di `Demo/`).
2. Klik **Play** (`1280 × 720` atau `1920 × 1080`).
3. Tekan **`Z`** → Main Menu muncul, mouse terlihat.
4. Klik tab **`II`**, lalu **`III`**, lalu **`I`** → perhatikan animasi tombol aktif melebar ke `160 × 80` dan tombol lain menyusut ke `80 × 80`.
5. Klik gambar **Susu Waifu** di `GridCell1` → cek nama, deskripsi, dan gambar viewport di kanan berubah sesuai.
6. Tekan **`Z`** lagi → Main Menu tertutup, kamera kembali normal.

---

## 6. Troubleshooting

| Gejala | Penyebab Umum | Solusi |
|---|---|---|
| Menekan `Z` tidak terjadi apa-apa | `Enable Input` belum dipanggil di `BPAC_MainMenu.BeginPlay`, atau `Z` terpotong karena `Set Input Mode UI Only`. | Pastikan `Enable Input (Owner, PlayerController)` dipanggil di `BeginPlay` dan gunakan **`Set Input Mode Game And UI`** (bukan `UI Only`). |
| Tombol `II`/`III` tidak bergeser saat `I` melebar | Tombol diletakkan di `Canvas Panel` langsung, bukan `Horizontal Box`. | Taruh `TAB1_BTN_SizeBox`, `TAB2_BTN_SizeBox`, `TAB3_BTN_SizeBox` di dalam **`Horizontal Box`**. |
| Ukuran tombol tidak berubah saat diklik | `Set Width Override` tidak dipanggil atau `Size Box` belum dicentang `Is Variable`. | Cek `Is Variable` pada ketiga `Size Box` dan pastikan timer `TickNavbarAnim` benar-benar dipanggil (nama fungsi harus persis `"TickNavbarAnim"`). |
| Teks `"I"`, `"II"`, `"III"` melar/gepeng | Animasi memakai `Render Transform Scale` bukan `Size Box`. | Gunakan **`SizeBox.SetWidthOverride`**. |
| Gambar `Susu Waifu` tidak tampil / blur | Texture Group belum `UI` atau belum `Set Brush from Texture`. | Set `Texture Group = UI` & `Compression = UserInterface2D (RGBA)` di `T_SusuWaifu_Item_ICON512`. |
| Layout tidak sejajar dengan Affinity | Screen Size Designer bukan `1920×1080` atau grid snap bukan `40`. | Set Screen Size ke **`1920x1080`** dan Grid Size ke **`40` px**, lalu cek angka `X, Y, W, H` di Panel Details. |

---

## 7. Checklist Definition of Done (Milestone 1)

- [ ] Seluruh aset berada di dalam `Content/Systems/MainMenu_Soulslike/` (100% self-contained, tanpa dependensi ke proyek utama).
- [ ] `T_SusuWaifu_Item_ICON512` ter-import dengan Texture Group `UI`.
- [ ] Semua nama widget di `WBP_MainMenu` unik (tidak ada nama duplikat).
- [ ] Posisi & ukuran semua panel sesuai tabel koordinat `Main_Menu_ALL.psd` (canvas `1920×1080`, grid `40 px`).
- [ ] Menekan **`Z`** membuka dan menutup Main Menu tanpa IMC/Enhanced Input.
- [ ] Animasi Navbar `I / II / III` melebar ke `160×80` saat aktif dan menyusut ke `80×80` saat tidak aktif (pakai timer + `FInterp To`, **tanpa `Event Tick`**).
- [ ] Klik `Item_SusuWaifu_BTN` di `GridCell1` menampilkan nama, deskripsi, dan gambar `Susu Waifu` di panel kanan.
- [ ] Compile bersih (`0 error, 0 warning`) dan diuji di PIE (`1280×720`).

---

## ⛔ JANGAN DULU — Rencana Milestone Berikutnya

- Mengganti teks navbar `"I"`, `"II"`, `"III"` dengan **icon image custom**.
- Mengganti trigger keyboard **`Z`** ke **Enhanced Input (`IMC_` + `IA_`)** oleh FIKIFOW.
- Isi sistem **Tab 2 (`TAB2_Equipment`)** dan **Tab 3 (`TAB3_PlayerStats`)**.
- Menghubungkan Inventory ke **Data Table / struct item dinamis** dan **BPAC_Stats**.
- Scrollbar interaktif penuh (`Scroll Box` dinamis saat item > 20).

---

## Catatan Perubahan

- 2026-12-22 — Membuat dokumentasi panduan **Milestone 1** sistem `MainMenu_Soulslike` untuk **LUPIN** (gaya `Pembelajaran Sistem Stat UI Bleeding_v2.md`). Koordinat, ukuran, dan penamaan layer diekstrak langsung dari `Main_Menu_ALL.psd` (`1920 × 1080`, grid `40 px`). Nama node UE 5.9 (`SetInputMode_GameAndUIEx`, `SetInputMode_GameOnly`, `bShowMouseCursor`, `WidgetSwitcher.SetActiveWidgetIndex`, `SizeBox.SetWidthOverride`, `Image.SetBrushFromTexture`, `FInterpTo`, `K2_SetTimer`) diverifikasi langsung via `unreal-mcp`.
