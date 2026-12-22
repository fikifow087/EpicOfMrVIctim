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
5. Di tab **`I` (Inventory)** terdapat grid **5 kolom × 4 baris (20 kotak)** ukuran `160 × 160` dengan jarak antar kotak `40 px`, **sudah mendukung `Scroll Box` asli** (jika item > 20 atau deskripsi panjang, langsung bisa di-scroll).
6. **Konfigurasi Item (Stackable vs Eksklusif) di `BPAC_MainMenu → Details → Inventory Settings`:**
   - **`bDebugItemStackable = true` (Stackable):** spam tombol `X` menambah jumlah (`Quantity`) di **1 cell yang sama** sampai batas `DefaultMaxStack` (`50`), tidak memenuhi 50 cell.
   - **`bDebugItemStackable = false` (Eksklusif):** spam tombol `X` membuat **1 Cell Per Item** (mengisi cell berikutnya).
7. **Simulasi & Debug Cepat (Tombol `X`):** tekan **`X`** di keyboard untuk mensimulasikan pengambilan `Susu Waifu`:
   - Item ditambahkan ke Inventory sesuai aturan stack/eksklusif di atas.
   - Suara notifikasi diputar (`Play Sound 2D`).
   - Muncul widget notifikasi bertuliskan **`"Kamu mendapat kan Susu Waifu"`** dengan timing:
     - **Transisi IN:** `0.2` detik
     - **HOLD (diam di layar):** `2.0` detik
     - **Transisi OUT:** `2.0` detik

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
| **Keyboard Event `X` + `Play Sound 2D`** | Simulasi & debug cepat tambah item + suara tanpa perlu membuat sistem pickup/drop dulu. | Harus membuat actor pickup di level hanya untuk mengetes UI. |
| **Widget Animation (`Play Animation`) + Timer Hold `2.0` s** | Mengatur **Transisi IN (`0.2` s)**, **HOLD (`2.0` s)**, dan **Transisi OUT (`2.0` s)** secara presisi tanpa `Event Tick`. | Memakai `Delay` berantai rawan menumpuk jika tombol `X` ditekan berkali-kali. |
| **`Format Text`** | Membentuk teks dinamis `"Kamu mendapat kan {ItemName}"` dengan rapi. | Menggabung string manual dengan banyak node `Append`. |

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

### 3.4 Simulasi & Debug Cepat Tambah Item + Notifikasi (Tombol `X`)

```
Keyboard Event "X" (Pressed) di BPAC_MainMenu
  → Set bHasSusuWaifu = true
  → Jika MainMenuRef valid → MainMenuRef.UnlockSusuWaifu() (Item_SusuWaifu_BTN → Set Visibility = Visible)
  → Play Sound 2D (Sound = NotifySound_Cue/Wave)
  → Branch (Is Valid NotifyWidgetRef)
      False → Create Widget (WBP_ItemNotification) → Set NotifyWidgetRef → Add to Viewport (ZOrder = 20)
  → NotifyWidgetRef.ShowNotification(ItemName = "Susu Waifu")
      → Format Text ("Kamu mendapat kan {ItemName}") → Set Text (Notif_TXT)
      → Clear Timer (HoldTimer)
      → Play Animation (Anim_In, durasi 0.2 detik)
      → Set Timer by Function Name ("StartHoldToOut", Time = 0.2 + 2.0 = 2.2 detik, Looping = false) → HoldTimer

StartHoldToOut (setelah 0.2s IN + 2.0s HOLD)
  → Play Animation (Anim_Out, durasi 2.0 detik)
```

---

## 4. Catatan Performa Low-Spec

- **Tanpa `Event Tick`** di seluruh widget maupun komponen.
- Timer `TickNavbarAnim` (`0.02` s) **hanya hidup selama animasi berlangsung** (~0.25 detik), lalu langsung dimatikan dengan `Clear and Invalidate Timer by Handle`.
- Tekstur `T_SusuWaifu_Item_ICON512` berukuran **`512 × 512`**, sangat aman untuk VRAM **1 GB (GT 640)**.
- Panel statis memakai warna solid (`Border` / `Image` tanpa texture sample berat) dan tidak memakai efek Blur/Material translucent berlapis.

---

## 5. Langkah Praktis (Ikuti Berurutan dari Langkah 1)

### LANGKAH 1 : Buat folder `Systems`
✅ **KERJAKAN:**
1. Buka **Content Browser** di bagian bawah Unreal Editor.
2. Pastikan kamu sedang berada di folder paling atas **`Content`** (atau **`All/Content`**).
3. Klik kanan di area kosong Content Browser → pilih **New Folder** → ketik **`Systems`** → tekan **Enter**.

### LANGKAH 2 : Buat folder `MainMenu_Soulslike`
✅ **KERJAKAN:**
1. Klik dua kali folder **`Systems`** untuk masuk ke dalamnya.
2. Klik kanan di area kosong → pilih **New Folder** → ketik **`MainMenu_Soulslike`** → tekan **Enter**.

### LANGKAH 3 : Buat subfolder di dalam `MainMenu_Soulslike`
✅ **KERJAKAN:**
1. Masuk ke dalam folder **`MainMenu_Soulslike`**.
2. Buat **4 folder** berikut dengan cara klik kanan → **New Folder**:
   - **`Components`** *(untuk `BPAC_MainMenu`)*
   - **`UI`** *(untuk `WBP_MainMenu`)*
   - **`Textures`** *(untuk gambar `SusuWaifu_Item_ICON512`)*
   - **`Demo`** *(opsional: untuk Character uji jika memakai proyek kosong)*

🔍 **CEK:** Struktur foldermu sekarang persis seperti ini:
```
Content/Systems/MainMenu_Soulslike/
├── Components/
├── Demo/
├── Textures/
└── UI/            (nanti berisi WBP_MainMenu & WBP_ItemNotification)
```
ℹ️ **INFO:** Jangan menaruh aset apa pun di luar `Content/Systems/MainMenu_Soulslike/` agar nanti mudah di-copy ke proyek utama FIKIFOW.

---

### LANGKAH 4 : Import gambar percobaan `SusuWaifu_Item_ICON512.png`
✅ **KERJAKAN:**
1. Masuk ke folder **`Textures`**.
2. Drag file **`SusuWaifu_Item_ICON512.png`** dari Windows Explorer langsung ke dalam area Content Browser.
3. Ubah namanya menjadi **`T_SusuWaifu_Item_ICON512`** (klik kanan → **Rename**).
4. Klik dua kali **`T_SusuWaifu_Item_ICON512`** → di panel **Details** sebelah kanan:
   - **Texture Group** → ubah ke **`UI`**
   - **Compression Settings** → ubah ke **`UserInterface2D (RGBA)`**
5. Klik **Save** (ikon disket di kiri atas) lalu tutup tab tekstur.

---

### LANGKAH 5 : Buat `WBP_MainMenu` dan aktifkan Grid `40 px` (seperti Affinity)
ℹ️ **INFO:** Di Affinity, FIKIFOW memakai Canvas `1920 × 1080` dengan `Grid Spacing = 40 px`. Unreal Engine 5.9 punya fitur yang sama di **UMG Designer** agar posisimu presisi.

✅ **KERJAKAN:**
1. Masuk ke folder **`UI`**.
2. Klik kanan di area kosong → **User Interface → Widget Blueprint**.
3. Pada jendela *Pick Parent Class*, klik **User Widget**.
4. Beri nama **`WBP_MainMenu`** lalu tekan **Enter**, kemudian klik dua kali untuk membukanya.
5. Di tab **Designer** (pojok kanan atas viewport), klik dropdown **Screen Size** → pilih **`1920x1080 (16:9)`** (*Desktop → 1920×1080*).
6. Di toolbar atas viewport Designer, aktifkan tombol **Grid Snapping** (ikon kotak grid) dan ubah angka **Grid Size** menjadi **`40`**.
7. Di panel **Hierarchy** (kiri), seret **`Canvas Panel`** dari panel **Palette** ke dalam `WBP_MainMenu` → klik kanan → **Rename** menjadi **`Root_Canvas`**.

🔍 **CEK:** Layar kerja Designer sekarang berukuran `1920 × 1080` dengan grid snap `40 px` dan `Root_Canvas` sebagai root.

---

### LANGKAH 6 : Pasang Background, Frame Navbar, dan Widget Switcher
✅ **KERJAKAN:** Di panel **Palette**, seret 3 widget berikut ke dalam **`Root_Canvas`** secara berurutan (dari atas ke bawah). Untuk setiap widget, pastikan di panel **Details → Slot (Canvas Panel Slot)** Anchor = **Top Left `(0, 0)`**, Alignment = **`(0, 0)`**, lalu ketik angka **Position X, Position Y, Size X, Size Y** berikut:

| Urutan | Nama Widget | Tipe Widget | Position X | Position Y | Size X (W) | Size Y (H) | Warna |
|---|---|---|---|---|---|---|---|
| 1 | `Background` | `Image` | `0` | `0` | `1920` | `1080` | Hitam `#000000` |
| 2 | `Inventory_NavbarTablet_BOX` | `Border` | `80` | `80` | `1760` | `920` | Merah `#FF0000` |
| 3 | `MainMenu_Switcher` | `Widget Switcher` | `80` | `160` | `1760` | `840` | *(centang **Is Variable** ✅)* |

---

### LANGKAH 7 : Buat Navbar Atas (`I`, `II`, `III`) yang bisa Expand
ℹ️ **INFO:** Kita membungkus setiap tombol dengan **`Size Box`** di dalam **`Horizontal Box`**. Jadi saat `TAB2_BTN` melebar menjadi `160`, **`TAB3_BTN` otomatis bergeser ke kanan** tanpa menumpuk!

✅ **KERJAKAN:**
1. Seret **`Horizontal Box`** ke dalam **`Root_Canvas`** → rename menjadi **`Navbar_HorizontalBox`**.
   - Atur **Position X = `80`**, **Position Y = `80`**, **Size X = `1760`**, **Size Y = `80`**.
2. Ke dalam **`Navbar_HorizontalBox`**, masukkan **3 `Size Box`** berurutan:
   - **`TAB1_BTN_SizeBox`** → centang **Is Variable** ✅ → **Width Override = `160`**, **Height Override = `80`**.
   - **`TAB2_BTN_SizeBox`** → centang **Is Variable** ✅ → **Width Override = `80`**, **Height Override = `80`**.
   - **`TAB3_BTN_SizeBox`** → centang **Is Variable** ✅ → **Width Override = `80`**, **Height Override = `80`**.
3. Ke dalam masing-masing `Size Box`, masukkan **`Button`** lalu di dalam `Button` masukkan **`Text`**:
   - Di `TAB1_BTN_SizeBox`: Button **`TAB1_BTN`** (Is Variable ✅, warna `#FFFFFF`) → Text **`Inventory_BTN_ICON`** (isi teks **`"I"`**, warna hitam `#000000`).
   - Di `TAB2_BTN_SizeBox`: Button **`TAB2_BTN`** (Is Variable ✅, warna `#B0B0B0`) → Text **`Equipment_BTN_ICON`** (isi teks **`"II"`**, warna hitam `#000000`).
   - Di `TAB3_BTN_SizeBox`: Button **`TAB3_BTN`** (Is Variable ✅, warna `#B0B0B0`) → Text **`PlayerStats_BTN_ICON`** (isi teks **`"III"`**, warna hitam `#000000`).

*(⛔ **JANGAN DULU:** Nanti di milestone berikutnya, teks `"I"`, `"II"`, `"III"` akan diganti icon image custom.)*

---

### LANGKAH 8 : Desain Isi Tab 1 (`TAB1_Inventory`)
✅ **KERJAKAN:**
1. Seret **`Canvas Panel`** ke dalam **`MainMenu_Switcher`** → rename menjadi **`TAB1_Inventory`**.
2. Di dalam **`TAB1_Inventory`**, masukkan widget berikut (semua Anchor = Top Left `(0, 0)`, Alignment = `(0, 0)`):

| Nama Widget | Tipe Widget | Lokal X | Lokal Y | Size X (W) | Size Y (H) | Keterangan |
|---|---|---|---|---|---|---|
| `Inventory_Content_BOX` | `Border` | `0` | `0` | `1760` | `840` | Warna `#800000` (marun gelap) |
| `Inventory_ItemAbouts_BOX` | `Border` | `1120` | `40` | `600` | `760` | Warna `#FFFFFF` (putih) |
| `Inventory_ItemDesc_BOX` | `Border` | `1120` | `320` | `600` | `480` | Warna `#00FF00` (hijau terang) |
| `Inventory_Viewport_BOX` | `Border` | `1440` | `40` | `280` | `280` | Warna `#00FFFF` (cyan) |
| `Item_SusuWaifu_InViewport` | `Image` | `1440` | `40` | `280` | `280` | Brush = `T_SusuWaifu_Item_ICON512`, **Is Variable** ✅ |
| `ItemName_Label_TXT` | `Text` | `1134` | `54` | `186` | `27` | Teks: `"Item Name :"` |
| `ItemName_Value_TXT` | `Text` | `1135` | `93` | `173` | `27` | Teks: `"Susu Waifu"`, **Is Variable** ✅ |
| `ItemDesc_Label_TXT` | `Text` | `1134` | `333` | `273` | `36` | Teks: `"Item Description :"` |
| `ItemDesc_Value_TXT` | `Text` | `1135` | `374` | `518` | `35` | Teks: `"Susu Waifu adalah air penyembuh"`, **Is Variable** ✅, **Auto Wrap Text** ✅ *(masukkan ke dalam **`Inventory_Desc_ScrollBox`**)* |
| `Inventory_Desc_ScrollBox` | `Scroll Box` | `1135` | `374` | `580` | `400` | Membungkus `ItemDesc_Value_TXT` agar deskripsi panjang bisa di-scroll (gaya scrollbar di **Details → Style**) |
| `Inventory_Grid_ScrollBox` | `Scroll Box` | `40` | `40` | `1120` | `760` | Membungkus `Inventory_Grid_UniformGrid` (5 kolom) agar jika item > 20 (> 4 baris) otomatis bisa di-scroll! |

3. **Buat 20 Kotak Grid (`GridCell1` sampai `GridCell20`):**
   - Setiap kotak bertipe **`Border`**, ukuran **`160 × 160`**, warna abu-abu `#B0B0B0`.
   - Karena UMG melarang nama yang sama, beri nama **`GridCell1`** sampai **`GridCell20`** (kiri→kanan, atas→bawah) dengan posisi lokal:

| Baris | Kolom 1 (`X=40`) | Kolom 2 (`X=240`) | Kolom 3 (`X=440`) | Kolom 4 (`X=640`) | Kolom 5 (`X=840`) |
|---|---|---|---|---|---|
| Baris 1 (`Y=40`) | `GridCell1` *(isi Susu Waifu)* | `GridCell2` | `GridCell3` | `GridCell4` | `GridCell5` |
| Baris 2 (`Y=240`) | `GridCell6` | `GridCell7` | `GridCell8` | `GridCell9` | `GridCell10` |
| Baris 3 (`Y=440`) | `GridCell11` | `GridCell12` | `GridCell13` | `GridCell14` | `GridCell15` |
| Baris 4 (`Y=640`) | `GridCell16` | `GridCell17` | `GridCell18` | `GridCell19` | `GridCell20` |

4. **Isi `GridCell1` dengan Item Percobaan (untuk Simulasi Debug `X`):**
   - Di dalam `GridCell1`, seret **`Button`** → rename **`Item_SusuWaifu_BTN`** (Is Variable ✅).
   - Di panel **Details → Behavior → Visibility**, set awal ke **`Collapsed`** *(supaya awalnya kosong sebelum tombol `X` ditekan untuk mengambil item)*.
   - Di dalam `Item_SusuWaifu_BTN`, seret **`Image`** → rename **`Item_SusuWaifu_InCell`** → set Brush Image ke **`T_SusuWaifu_Item_ICON512`**.

---

### LANGKAH 9 : Buat Placeholder Showcase Tab 2 & Tab 3 (Teks di Tengah)
✅ **KERJAKAN:**
1. Seret **`Canvas Panel`** ke dalam **`MainMenu_Switcher`** → rename **`TAB2_Equipment`**.
   - Masukkan **`Border`** (Size `1760 × 840`, warna marun gelap `#800000`, Position `(0, 0)`).
   - Masukkan **`Text`** di dalam `TAB2_Equipment` → atur **Anchor = Center `(0.5, 0.5)`**, **Alignment = `(0.5, 0.5)`**, **Position X = `0`, Position Y = `0`**, **Justification = Center**, **Size To Content** ✅ → isi teks: **`"INI menu untuk Equipment"`**.
2. Seret **`Canvas Panel`** ke dalam **`MainMenu_Switcher`** → rename **`TAB3_PlayerStats`**.
   - Masukkan **`Border`** (Size `1760 × 840`, warna marun gelap `#800000`, Position `(0, 0)`).
   - Masukkan **`Text`** di dalam `TAB3_PlayerStats` → atur **Anchor = Center `(0.5, 0.5)`**, **Alignment = `(0.5, 0.5)`**, **Position X = `0`, Position Y = `0`**, **Justification = Center**, **Size To Content** ✅ → isi teks: **`"INI menu untuk Tab III (Showcase)"`**.

🔍 **CEK:** Di dalam `MainMenu_Switcher` sekarang ada 3 anak berurutan: `TAB1_Inventory` (index 0), `TAB2_Equipment` (index 1), `TAB3_PlayerStats` (index 2). Saat tombol `II` atau `III` diklik di Playtest, teks showcase muncul tepat di tengah layar menu.

---

### LANGKAH 10 : Buat Variabel & Logika Graph di `WBP_MainMenu`
✅ **KERJAKAN:** Pindah ke tab **Graph** (pojok kanan atas `WBP_MainMenu`), lalu buat variabel berikut di panel **My Blueprint → Variables (+)**:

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

1. Buat **Function** baru bernama **`SelectTab`** (tambah Input `NewIndex` bertipe **Integer**) mengikuti alur **Bagian 3.2**:
   - `MainMenu_Switcher` → **`Set Active Widget Index`** (`NewIndex`).
   - Set `TargetWidth_Tab1/2/3` (`160.0` jika tab cocok dengan `NewIndex`, selain itu `80.0`).
   - Panggil **`Set Timer by Function Name`** (`Function Name = "TickNavbarAnim"`, `Time = 0.02`, `Looping = true`) → simpan ke **`NavbarAnimTimer`**.
2. Buat **Function** baru bernama **`TickNavbarAnim`** mengikuti alur **Bagian 3.2**:
   - Hitung `CurrentWidth_Tab1/2/3` dengan **`FInterp To`** (`Delta Time = 0.02`, `Interp Speed = 14.0`).
   - Panggil **`SizeBox → Set Width Override`** pada `TAB1_BTN_SizeBox`, `TAB2_BTN_SizeBox`, `TAB3_BTN_SizeBox`.
   - Jika selisih ketiganya `< 0.5` dari target → set tepat ke target → panggil **`Clear and Invalidate Timer by Handle (NavbarAnimTimer)`**.
3. Di **Event Graph**:
   - **`Event Construct`** → panggil **`SelectTab(0)`**.
   - **`On Clicked (TAB1_BTN)`** → **`SelectTab(0)`**; **`On Clicked (TAB2_BTN)`** → **`SelectTab(1)`**; **`On Clicked (TAB3_BTN)`** → **`SelectTab(2)`**.
   - **`On Clicked (Item_SusuWaifu_BTN)`** → set teks `ItemName_Value_TXT = "Susu Waifu"`, `ItemDesc_Value_TXT = "Susu Waifu adalah air penyembuh"`, dan `Item_SusuWaifu_InViewport → Set Brush from Texture (T_SusuWaifu_Item_ICON512)`.
4. Klik **Compile** dan **Save**.
5. *(Untuk sinkronisasi debug `X`)*: Buat Function **`UnlockSusuWaifu`** di `WBP_MainMenu` → ambil `Item_SusuWaifu_BTN` → **`Set Visibility`** = **`Visible`**.

---

### LANGKAH 11 : Buat Komponen `BPAC_MainMenu` (Trigger Tombol `Z`)
✅ **KERJAKAN:**
1. Masuk ke folder `Content/Systems/MainMenu_Soulslike/Components/`.
2. Klik kanan → **Blueprint Class** → pilih **Actor Component** → beri nama **`BPAC_MainMenu`** → buka.
3. Buat 2 variabel:
   - **`MainMenuRef`** (`WBP_MainMenu` Object Reference)
   - **`bIsMenuOpen`** (`Boolean`, default `false`)
4. Di **`Event BeginPlay`**:
   - `Get Owner` → `Cast To Pawn` → cek **`Is Locally Controlled`**.
   - `Get Controller` → `Cast To PlayerController` → panggil **`Enable Input`** pada `Get Owner` agar komponen bisa menerima tombol keyboard secara mandiri.
5. Klik kanan di **Event Graph** → cari **`Input → Keyboard Events → Z`** (**jangan** pakai IMC/Enhanced Input) → hubungkan pin **`Pressed`** sesuai alur **Bagian 3.1**:
   - Jika `bIsMenuOpen == false`: `Create Widget (WBP_MainMenu)` (bila belum valid) → `Add to Viewport` → **`Set Input Mode Game And UI`** → **`Set Show Mouse Cursor = true`** → `Set bIsMenuOpen = true`.
   - Jika `bIsMenuOpen == true`: `MainMenuRef → Remove from Parent` → **`Set Input Mode Game Only`** → **`Set Show Mouse Cursor = false`** → `Set bIsMenuOpen = false`.
6. Klik **Compile** dan **Save**.

---

### LANGKAH 12 : Buat Widget Notifikasi `WBP_ItemNotification` (IN `0.2s`, HOLD `2.0s`, OUT `2.0s`)
✅ **KERJAKAN:**
1. Masuk ke folder `Content/Systems/MainMenu_Soulslike/UI/` → klik kanan → **User Interface → Widget Blueprint** → pilih **User Widget** → beri nama **`WBP_ItemNotification`** → buka.
2. Di tab **Designer**:
   - Tambahkan **`Canvas Panel`** → di dalamnya seret **`Border`** bernama **`Notif_BOX`** (atur posisi di bagian bawah-tengah layar, mis. Anchor Bottom Center, Size `520 × 70`, warna hitam semi-transparan `#000000` Alpha `0.8`).
   - Di dalam `Notif_BOX`, masukkan **`Text`** bernama **`Notif_TXT`** (centang **Is Variable** ✅, teks awal `"Kamu mendapat kan Susu Waifu"`, warna putih, rata tengah).
   - Set **`Notif_BOX` → Render Opacity = `0.0`** sebagai kondisi awal sebelum animasi masuk.
3. Di tab **Animations** (kiri bawah Designer), buat **2 animasi**:
   - Klik **+ Animation** → beri nama **`Anim_In`**:
     - Tambahkan Track **`Notif_BOX` → Render Opacity**.
     - Keyframe di `0.00 s` = **`0.0`**, Keyframe di **`0.20 s`** = **`1.0`**. *(Transisi IN = `0.2` detik)*
   - Klik **+ Animation** → beri nama **`Anim_Out`**:
     - Tambahkan Track **`Notif_BOX` → Render Opacity**.
     - Keyframe di `0.00 s` = **`1.0`**, Keyframe di **`2.00 s`** = **`0.0`**. *(Transisi OUT = `2.0` detik)*
4. Pindah ke tab **Graph**:
   - Buat variabel **`HoldTimer`** (`Timer Handle`).
   - Buat Function **`ShowNotification`** (Input: `ItemName` bertipe **Text**):
     - Panggil **`Format Text`** dengan Format = **`Kamu mendapat kan {ItemName}`** → hubungkan ke `Notif_TXT → SetText`.
     - Panggil **`Clear and Invalidate Timer by Handle (HoldTimer)`** (mencegah timer lama menumpuk jika `X` ditekan cepat).
     - Panggil **`Play Animation`** (`In Animation = Anim_In`).
     - Panggil **`Set Timer by Function Name`** (`Function Name = "StartHoldToOut"`, `Time = 2.2`, `Looping = false`) → simpan ke **`HoldTimer`**. *(Total `0.2s` IN + `2.0s` HOLD = `2.2` detik sebelum OUT)*
   - Buat Function **`StartHoldToOut`**:
     - Panggil **`Play Animation`** (`In Animation = Anim_Out`).
5. Klik **Compile** dan **Save**.

---

### LANGKAH 13 : Tambahkan Simulasi & Debug Cepat Tombol `X` di `BPAC_MainMenu`
✅ **KERJAKAN:**
1. Buka kembali **`BPAC_MainMenu`**.
2. Tambahkan variabel baru di `BPAC_MainMenu`:
   - **`NotifyWidgetRef`** (`WBP_ItemNotification` Object Reference)
   - **`InventorySlots`** (`Array` of `S_InventorySlot` — buat Struct `S_InventorySlot` di folder `Data/` berisi `ItemID` Name, `ItemName` Text, `Description` Text, `Icon` Texture2D, `bIsStackable` Boolean, `MaxStack` Integer, `Quantity` Integer)
   - **`bDebugItemStackable`** (`Boolean`, default **`true`**, **Instance Editable** ✅, Category = **`Inventory Settings`**)
   - **`DefaultMaxStack`** (`Integer`, default **`50`**, **Instance Editable** ✅, Category = **`Inventory Settings`**)
   - **`NotifySound`** (`Sound Base` Object Reference, **Instance Editable** ✅ — pilih suara dari Engine/Starter Content atau Sound Cue apa saja)
3. Di **Event Graph**, klik kanan → cari **`Input → Keyboard Events → X`** (**tanpa** IMC/Enhanced Input).
4. Dari pin **`Pressed`**:
   - Set **`bHasSusuWaifu = true`**.
   - Cek `Is Valid (MainMenuRef)` → jika `true`, panggil **`MainMenuRef → UnlockSusuWaifu`**.
   - Panggil **`Play Sound 2D`** (`Sound = NotifySound`).
   - Cek `Is Valid (NotifyWidgetRef)` → jika `false`, **`Create Widget (WBP_ItemNotification)`** → simpan ke `NotifyWidgetRef` → **`Add to Viewport (ZOrder = 20)`**.
   - Panggil **`NotifyWidgetRef → ShowNotification`** (`ItemName = "Susu Waifu"`).
5. *(Tambahan di tombol `Z` saat membuka menu)*: setelah `Add to Viewport` `MainMenuRef`, cek `Branch (bHasSusuWaifu)` → jika `true`, panggil **`MainMenuRef → UnlockSusuWaifu`** agar item tetap muncul meskipun `X` ditekan sebelum menu dibuka.
6. Klik **Compile** dan **Save**.

---

### LANGKAH 14 : Pasang ke Character & Uji Play
✅ **KERJAKAN:**
1. Buka Character uji di proyekmu (mis. `BP_ThirdPersonCharacter` atau Character kosong di `Demo/`).
2. Di panel **Components** (kiri atas) → klik **+ Add** → ketik **`BPAC_MainMenu`** → pilih.
3. Klik **Compile** dan **Save**.
4. Klik **Play**:
   - Tekan **`X`** → dengar suara notifikasi, lihat teks **`"Kamu mendapat kan Susu Waifu"`** muncul dalam `0.2s`, bertahan `2.0s`, lalu memudar keluar `2.0s`.
   - Tekan **`Z`** → Main Menu terbuka, cek `GridCell1` sekarang berisi **Susu Waifu**.
   - Klik **`II`**, **`III`**, **`I`** → cek animasi navbar.
   - Klik gambar **Susu Waifu** di `GridCell1` → cek nama, deskripsi, dan gambar viewport di kanan berubah sesuai.
   - Tekan **`Z`** lagi → Main Menu tertutup, kamera kembali normal.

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
| Tekan `X` notifikasi tidak muncul / tidak ada suara | `NotifySound` belum diisi atau `Anim_In` tidak mengubah `Render Opacity` dari `0` ke `1`. | Isi variabel `NotifySound` di `BPAC_MainMenu` dan pastikan keyframe `Anim_In` (`0.0s = 0.0`, `0.2s = 1.0`) serta `HoldTimer = 2.2s`. |

---

## 7. Checklist Definition of Done (Milestone 1)

- [ ] Seluruh aset berada di dalam `Content/Systems/MainMenu_Soulslike/` (100% self-contained, tanpa dependensi ke proyek utama).
- [ ] `T_SusuWaifu_Item_ICON512` ter-import dengan Texture Group `UI`.
- [ ] Semua nama widget di `WBP_MainMenu` unik (tidak ada nama duplikat).
- [ ] Posisi & ukuran semua panel sesuai tabel koordinat `Main_Menu_ALL.psd` (canvas `1920×1080`, grid `40 px`).
- [ ] Menekan **`Z`** membuka dan menutup Main Menu tanpa IMC/Enhanced Input.
- [ ] Animasi Navbar `I / II / III` melebar ke `160×80` saat aktif dan menyusut ke `80×80` saat tidak aktif (pakai timer + `FInterp To`, **tanpa `Event Tick`**).
- [ ] Klik `Item_SusuWaifu_BTN` di `GridCell1` menampilkan nama, deskripsi, dan gambar `Susu Waifu` di panel kanan.
- [ ] Menekan **`X`** memutar suara (`Play Sound 2D`), memunculkan `Susu Waifu` di `GridCell1`, dan menampilkan `WBP_ItemNotification` (`"Kamu mendapat kan Susu Waifu"`) dengan timing **IN `0.2s` → HOLD `2.0s` → OUT `2.0s`**.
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
- 2026-12-22 (Revisi) — Menambahkan sistem simulasi & debug cepat tombol **`X`** (`WBP_ItemNotification` dengan transisi IN `0.2s`, HOLD `2.0s`, OUT `2.0s`, `GameplayStatics.PlaySound2D`, `FormatText`, dan `UnlockSusuWaifu` di `WBP_MainMenu`). Nama node diverifikasi via `unreal-mcp`.
- 2026-12-22 (Revisi 2) — Memperjelas `LANGKAH 9` untuk showcase Tab 2 (`"INI menu untuk Equipment"`) dan Tab 3 (`"INI menu untuk Tab III (Showcase)"`) tepat di tengah panel (`Anchor Center (0.5, 0.5)`, `Alignment (0.5, 0.5)`).
- 2026-12-22 (Revisi 3) — Menambahkan dukungan **`Scroll Box`** asli sejak awal untuk Grid Inventory (`Inventory_Grid_ScrollBox` saat item > 20 / > 4 baris) dan Deskripsi Item (`Inventory_Desc_ScrollBox`), serta konfigurasi item **Stackable vs Eksklusif (`bDebugItemStackable`, `DefaultMaxStack = 50`)** di kategori `Inventory Settings` pada `BPAC_MainMenu` menggunakan Struct `S_InventorySlot`.
