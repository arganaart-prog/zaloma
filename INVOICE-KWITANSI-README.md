# Sistem Invoice & Kwitansi Terintegrasi - FLORAGATE

## 🎯 Ringkasan
Sistem keuangan admin Zaloma Florist kini dilengkapi dengan **fitur kwitansi otomatis** yang terintegrasi dengan data invoice. Setiap transaksi yang dicatat akan mendapat nomor kwitansi unik dan dapat dicetak dengan template resmi FLORAGATE.

---

## ✨ Fitur Baru

### 1. **Field Tambahan di Form Keuangan**
- ✅ No. Invoice (auto atau manual)
- ✅ Nama Pelanggan (wajib diisi)
- ✅ Metode Pembayaran (Transfer Bank / QRIS / Tunai)
- ✅ Auto-generate nomor kwitansi

### 2. **Template Kwitansi Profesional**
Sesuai dengan dokumen PDF yang diberikan:
- Header dengan branding FLORAGATE
- Logo orchid & arch (placeholder)
- Nomor kwitansi dan referensi invoice
- Detail penerima dan jumlah
- Konversi otomatis ke terbilang (Bahasa Indonesia)
- Checkbox metode pembayaran
- Area tanda tangan dan stamp digital
- Footer dengan informasi halaman

### 3. **Tombol Generate Kwitansi**
Setiap baris transaksi di tabel memiliki tombol **"Kwitansi"** yang akan:
- Membuka preview kwitansi di tab baru
- Siap untuk dicetak atau disimpan sebagai PDF
- Format A4 landscape dengan styling profesional

### 4. **Export/Import Excel dengan Data Lengkap**
Excel file kini mencakup semua field:
```
- Tanggal
- No. Invoice
- No. Kwitansi
- Pelanggan
- Produk
- Harga
- Jumlah
- Total
- Metode Pembayaran
- Catatan
```

---

## 📋 Cara Menggunakan

### **Step 1: Tambah Transaksi**
1. Buka `/admin` dan login
2. Klik tab **"Keuangan"**
3. Isi form dengan data:
   ```
   Tanggal: 28/11/2026
   No. Invoice: INV-20261128-001
   Nama Pelanggan: PT. Maju Jaya
   Produk: Bunga Papan Duka Cita 2x1.5m
   Harga: 450000
   Jumlah: 1
   Metode Pembayaran: Transfer Bank
   Catatan: Dikirim ke RS Saiful Anwar
   ```
4. Klik **"Tambah"**
5. Sistem akan auto-generate nomor kwitansi: `KWT-20261128-001`

### **Step 2: Generate Kwitansi**
1. Cari transaksi di tabel
2. Klik tombol **"📄 Kwitansi"** di kolom Aksi
3. Tab baru akan terbuka dengan preview kwitansi
4. Gunakan **Ctrl+P** (Windows) atau **Cmd+P** (Mac) untuk print
5. Pilih **"Save as PDF"** untuk menyimpan sebagai file

### **Step 3: Export Data**
1. Klik tombol **"Unduh Excel"**
2. File `zaloma-pemasukan-YYYYMMDD.xlsx` akan terdownload
3. File berisi semua transaksi dengan kolom lengkap

### **Step 4: Import Data**
1. Siapkan file Excel/CSV dengan format yang sesuai
2. Contoh: gunakan file `CONTOH-DATA-KEUANGAN.csv`
3. Klik tombol **"Impor Excel"**
4. Pilih file
5. Data akan dimuat ke sistem

---

## 🎨 Desain Kwitansi

Template mengikuti dokumen PDF resmi dengan elemen:

```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃  [LOGO]   F L O R A G A T E          KWITANSI    ┃
┃           The Gateway to            OFFICIAL      ┃
┃           Meaningful Moments        RECEIPT       ┃
┃                                                    ┃
┃           Website: xxx              NO. KWT-xxx   ┃
┃           Location: Kab. Malang     REF. INV-xxx  ┃
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫
┃                                                    ┃
┃  Telah Terima Dari : _____________________        ┃
┃  Received From                                    ┃
┃                                                    ┃
┃  Uang Sejumlah : [Lima Ratus Ribu Rupiah]        ┃
┃  Amount in Words / Terbilang                      ┃
┃                                                    ┃
┃  Untuk Pembayaran : _____________________         ┃
┃  Payment For                                      ┃
┃                                                    ┃
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫
┃  METODE PEMBAYARAN / PAYMENT METHOD               ┃
┃  ☑ Transfer Bank  ☐ QRIS  ☐ Tunai                ┃
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫
┃                                                    ┃
┃  JUMLAH NOMINAL (RP)        Kab. Malang, [Date]  ┃
┃  Rp 500.000                                       ┃
┃                              [  DIGITAL STAMP  ]  ┃
┃                              ___________________  ┃
┃                              PENERIMA/FLORAGATE   ┃
┃                                                    ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

### Warna & Font
- **Primary**: Maroon `#671e2f`
- **Accent**: Gold `#d4a574`
- **Font**: Georgia, Times New Roman (serif)
- **Background**: White dengan border gold

---

## 🔧 Fungsi Teknis

### Auto-Generate Nomor Kwitansi
```javascript
const kwitansiNo = `KWT-${date.replace(/-/g, '')}-${String(count).padStart(3, '0')}`;
// Contoh: KWT-20261128-001
```

### Konversi Terbilang
```javascript
function terbilang(450000)
// Output: "Empat Ratus Lima Puluh Ribu Rupiah"
```

### Format Tanggal Indonesia
```javascript
formatTanggalIndonesia('2026-11-28')
// Output: "28 November 2026"
```

### Format Rupiah
```javascript
formatRupiah(450000)
// Output: "Rp 450.000"
```

---

## 📊 Struktur Data

### Object Transaksi
```javascript
{
  id: "uuid-v4",
  date: "2026-11-28",
  invoiceNo: "INV-20261128-001",
  kwitansiNo: "KWT-20261128-001",
  customer: "PT. Maju Jaya",
  product: "Bunga Papan Duka Cita",
  amount: 450000,
  qty: 1,
  paymentMethod: "Transfer Bank",
  note: "Dikirim ke RS"
}
```

### Storage
Data disimpan di **localStorage** dengan key: `zaloma_finance_records`

---

## 🧪 Testing

### Manual Testing
1. Tambah beberapa transaksi dengan data berbeda
2. Test semua metode pembayaran (Transfer, QRIS, Tunai)
3. Test dengan jumlah besar (jutaan) untuk cek terbilang
4. Test generate kwitansi untuk setiap transaksi
5. Test print/save PDF dari browser
6. Test export ke Excel
7. Test import dari Excel

### File Testing
Gunakan `CONTOH-DATA-KEUANGAN.csv` untuk import testing:
- 10 transaksi sample
- Berbagai tipe produk
- Berbagai metode pembayaran
- Range harga dari 180k - 2.08jt

---

## 🎯 Checklist Implementasi

✅ **Form Input**
- [x] Field No. Invoice
- [x] Field Nama Pelanggan
- [x] Field Metode Pembayaran
- [x] Auto-generate nomor kwitansi

✅ **Tabel Display**
- [x] Kolom No. Invoice
- [x] Kolom Pelanggan
- [x] Kolom Metode Pembayaran
- [x] Tombol Generate Kwitansi
- [x] Tombol Hapus

✅ **Template Kwitansi**
- [x] Layout sesuai PDF reference
- [x] Header dengan branding
- [x] Detail penerima
- [x] Konversi terbilang
- [x] Checkbox metode pembayaran
- [x] Total amount box
- [x] Area tanda tangan
- [x] Footer info

✅ **Fungsi Generate**
- [x] Open new window
- [x] Auto print prompt
- [x] Format A4 ready
- [x] CSS styling professional

✅ **Excel Integration**
- [x] Export dengan kolom lengkap
- [x] Import support field baru
- [x] Auto-generate jika field kosong
- [x] Validasi data

✅ **Dokumentasi**
- [x] KWITANSI-GUIDE.md
- [x] INVOICE-KWITANSI-README.md
- [x] CONTOH-DATA-KEUANGAN.csv

---

## 🚀 Next Steps (Opsional)

### Enhancement Ideas:
1. **Digital Signature**: Integrasi dengan e-signature API
2. **Email Kwitansi**: Auto-send kwitansi ke email pelanggan
3. **WhatsApp Integration**: Send kwitansi via WhatsApp Business API
4. **QR Code**: Tambah QR code untuk verifikasi kwitansi
5. **Logo Upload**: Admin bisa upload logo custom
6. **Template Variants**: Multiple template untuk berbagai keperluan
7. **Watermark**: Tambah watermark "PAID" atau "LUNAS"
8. **Multi-Currency**: Support USD/EUR selain Rupiah

---

## 📞 Support

Jika ada pertanyaan atau butuh customization:

**FLORAGATE by Zaloma Florist**
- Website: tokobungamurahmalang.web.id
- Location: Kab. Malang, Indonesia
- Admin Panel: `/admin`

---

## 📝 Changelog

### v1.0.0 - 28 November 2026
- ✨ Initial release sistem kwitansi
- ✨ Integrasi dengan invoice
- ✨ Template kwitansi sesuai desain FLORAGATE
- ✨ Auto-generate nomor kwitansi
- ✨ Konversi terbilang otomatis
- ✨ Export/Import Excel dengan field lengkap
- 📚 Dokumentasi lengkap

---

**"The Gateway to Meaningful Moments"** 🌸
