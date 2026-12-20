# Panduan Sistem Kwitansi FLORAGATE

## Overview
Sistem kwitansi terintegrasi dengan invoice di Admin Panel Zaloma Florist. Setiap transaksi keuangan yang dicatat akan otomatis mendapatkan nomor kwitansi dan bisa dicetak dengan format resmi FLORAGATE.

## Fitur Utama

### 1. **Input Data Transaksi**
Ketika menambah transaksi keuangan, Anda perlu mengisi:
- **Tanggal**: Tanggal transaksi
- **No. Invoice**: Nomor invoice (format: INV-YYYYMMDD-XXX)
- **Nama Pelanggan**: Nama pembeli/penerima
- **Produk**: Nama produk yang dibeli
- **Harga**: Harga per unit
- **Jumlah**: Quantity produk
- **Metode Pembayaran**: Transfer Bank, QRIS, atau Tunai
- **Catatan** (opsional): Informasi tambahan

### 2. **Auto-Generate Nomor Kwitansi**
Sistem akan otomatis membuat nomor kwitansi dengan format:
```
KWT-YYYYMMDD-XXX
```
Contoh: `KWT-20261128-001`

### 3. **Template Kwitansi**
Kwitansi mengikuti desain resmi FLORAGATE dengan elemen:
- **Header**: Logo, nama brand, dan informasi kontak
- **Nomor Referensi**: No. Kwitansi dan No. Invoice
- **Detail Penerima**: Nama pelanggan
- **Jumlah Terbilang**: Konversi otomatis angka ke kata (Indonesia)
- **Detail Pembayaran**: Deskripsi produk dan catatan
- **Metode Pembayaran**: Checkbox untuk Transfer Bank, QRIS, atau Tunai
- **Total Amount**: Jumlah dalam format Rupiah
- **Tanda Tangan**: Area untuk stamp digital dan tanda tangan

### 4. **Fitur Cetak/Simpan PDF**
- Klik tombol **"Kwitansi"** di baris transaksi
- Kwitansi akan terbuka di jendela baru
- Gunakan fungsi Print browser untuk:
  - Cetak langsung ke printer
  - Simpan sebagai PDF (pilih "Save as PDF" di destination)

## Cara Penggunaan

### Menambah Transaksi Baru
1. Buka Admin Panel → Tab **Keuangan**
2. Isi form transaksi dengan lengkap
3. Klik tombol **Tambah**
4. Data akan tersimpan di tabel dengan nomor kwitansi otomatis

### Generate Kwitansi
1. Cari transaksi di tabel keuangan
2. Klik tombol **Kwitansi** (ikon dokumen) di kolom Aksi
3. Jendela baru akan terbuka dengan preview kwitansi
4. Klik Print atau Save as PDF di browser

### Export ke Excel
1. Klik tombol **Unduh Excel**
2. File Excel akan berisi semua kolom termasuk:
   - No. Invoice
   - No. Kwitansi
   - Data pelanggan
   - Detail produk
   - Metode pembayaran

### Import dari Excel
1. Siapkan file Excel dengan kolom:
   - Tanggal
   - No. Invoice
   - No. Kwitansi (opsional, akan auto-generate jika kosong)
   - Pelanggan
   - Produk
   - Harga
   - Jumlah
   - Metode Pembayaran
   - Catatan
2. Klik **Impor Excel**
3. Pilih file
4. Data akan dimuat ke sistem

## Format Kwitansi

### Layout Utama
```
┌─────────────────────────────────────────────────────┐
│  LOGO     FLORAGATE              KWITANSI           │
│           The Gateway to         OFFICIAL RECEIPT   │
│           Meaningful Moments                        │
│                                  NO. KWT-xxx        │
│           Website: xxx           REF. INV-xxx       │
│           Location: Kab. Malang                     │
├─────────────────────────────────────────────────────┤
│  Telah Terima Dari  : [Nama Pelanggan]             │
│  Received From                                      │
│                                                     │
│  Uang Sejumlah      : [Jumlah Terbilang] Rupiah    │
│  Amount in Words                                    │
│                                                     │
│  Untuk Pembayaran   : [Detail Produk]              │
│  Payment For                                        │
├─────────────────────────────────────────────────────┤
│  METODE PEMBAYARAN / PAYMENT METHOD                 │
│  ☐ Transfer Bank  ☐ QRIS  ☐ Tunai                  │
├─────────────────────────────────────────────────────┤
│  JUMLAH NOMINAL (RP)        Kab. Malang, [Tanggal] │
│  Rp [Nominal]                                       │
│                              [STAMP]                │
│                              PENERIMA / FLORAGATE   │
└─────────────────────────────────────────────────────┘
```

### Styling & Branding
- **Warna Utama**: Maroon (#671e2f) dan Gold (#d4a574)
- **Font**: Georgia, Times New Roman (serif)
- **Logo Area**: Placeholder untuk orchid & arch logo
- **Stamp Area**: Placeholder untuk digital stamp
- **Layout**: A4 Portrait (210mm width)

## Fungsi Terbilang

Sistem mengkonversi angka ke kata dalam Bahasa Indonesia:
- `450000` → "Empat Ratus Lima Puluh Ribu Rupiah"
- `1500000` → "Satu Juta Lima Ratus Ribu Rupiah"
- `2750000` → "Dua Juta Tujuh Ratus Lima Puluh Ribu Rupiah"

## Tips & Best Practices

1. **Nomor Invoice**: Gunakan format konsisten (INV-YYYYMMDD-XXX)
2. **Nama Pelanggan**: Tulis nama lengkap atau nama perusahaan
3. **Detail Produk**: Sertakan spesifikasi jika perlu (ukuran, jenis bunga)
4. **Catatan**: Gunakan untuk info tambahan (nama penerima bunga, lokasi pengiriman, dll)
5. **Simpan PDF**: Selalu simpan kwitansi sebagai backup digital
6. **Backup Excel**: Export data secara berkala untuk backup

## Troubleshooting

### Kwitansi tidak terbuka
- Periksa popup blocker di browser
- Izinkan popup dari domain admin panel

### Format tanggal salah saat import Excel
- Pastikan kolom tanggal berformat: YYYY-MM-DD atau DD/MM/YYYY
- Excel akan otomatis mengkonversi format tanggal

### Terbilang tidak muncul
- Refresh halaman
- Periksa console browser untuk error
- Pastikan jumlah adalah angka valid

### Print tidak sesuai
- Gunakan browser Chrome/Edge untuk hasil terbaik
- Set margin ke "Default" atau "Minimum"
- Pastikan orientation: Portrait
- Scale: 100%

## Customization

### Mengganti Logo
Edit file `admin/index.astro`, bagian fungsi `generateKwitansi`:
```html
<div class="logo-box">
  <img src="/path/to/logo.png" alt="Logo" />
</div>
```

### Mengganti Warna Brand
Edit CSS di fungsi `generateKwitansi`:
```css
.brand-name { color: #671e2f; } /* Maroon */
border: 2px solid #d4a574; /* Gold */
```

### Menambah Field Custom
1. Tambah input field di form
2. Update fungsi submit untuk simpan data
3. Update template HTML kwitansi
4. Update Excel export/import

## Support
Untuk pertanyaan lebih lanjut atau customization, hubungi:
- **Website**: tokobungamurahmalang.web.id
- **Admin Panel**: /admin/

---

**FLORAGATE** — The Gateway to Meaningful Moments  
Zaloma Florist • Kab. Malang, Indonesia
