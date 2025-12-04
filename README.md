# 🚕 Technova – Layanan Transportasi (Program Python CLI)

Program ini adalah **sistem layanan transportasi berbasis Python (Command Line Interface)** yang dibuat sebagai **tugas UAS / Projek Akhir**.
Aplikasi ini memungkinkan **admin dan user** untuk mengelola data sopir, melakukan pemesanan transportasi, dan mengelola pesanan.

---

## 📌 Fitur Utama

### 👨‍💼 Mode Admin

Admin harus login terlebih dahulu (bisa login atau membuat akun baru). Setelah berhasil login, admin dapat:

1. Menampilkan semua data sopir
2. Menambahkan sopir baru
3. Mengubah data sopir (nama, jenis kendaraan, plat, status)
4. Menghapus sopir
5. Melakukan pemesanan transport
6. Mencari sopir berdasarkan jenis kendaraan
7. Melihat statistik jumlah kendaraan
8. Melihat daftar pesanan
9. Update pesanan (jarak atau harga)
10. Menyelesaikan pesanan (mengubah status sopir jadi tersedia kembali)
11. Keluar dari program

---

### 👤 Mode User

User tidak perlu login, namun hanya bisa:

1. Menampilkan data sopir
2. Melakukan pemesanan transport
3. Mencari sopir berdasarkan jenis kendaraan
4. Melihat statistik jumlah kendaraan
5. Melihat daftar pesanan
6. Update pesanan (hanya jarak)
7. Menyelesaikan pesanan
8. Menampilkan struk bukti pemesanan
9. Keluar dari program

---

## 🗂️ Struktur Data yang Digunakan

Program menggunakan struktur **dictionary** (kamus) di Python:

### `daftar_sopir`

Menyimpan data semua sopir:

```python
{
  "Nama": ["Jenis Kendaraan", "Plat Nomor", "Status"]
}
```

### `pesanan`

Menyimpan data pemesanan aktif

### `struk`

Menyimpan data struk pemesanan

### `akun`

Menyimpan akun admin (username & password)

---

## 💰 Perhitungan Harga

Harga dihitung berdasarkan jarak dan jenis kendaraan:

| Kendaraan | Tarif per KM |
| --------- | ------------ |
| Mobil     | Rp10.000/km  |
| Motor     | Rp5.000/km   |

Contoh:

* 5 km dengan mobil → `5 x 10.000 = Rp50.000`
* 5 km dengan motor → `5 x 5.000 = Rp25.000`

---

## ▶️ Cara Menjalankan Program

1. Pastikan Python sudah terinstall (minimal Python 3.x)
2. Download / clone repository ini
3. Jalankan file utama:

```bash
python uas.py
```

4. Pilih login sebagai:

   * `admin`
   * `user`

---

## 🔐 Akun Admin Default

```
Username: admin
Password: admin123
```

Atau bisa membuat akun baru langsung dari program.

---

## 🧪 Contoh Alur Pemesanan

1. Login sebagai user / admin
2. Pilih menu **Pesan transport**
3. Pilih sopir yang tersedia
4. Masukkan jarak (km)
5. Masukkan nama pemesan
6. Sistem menghitung harga otomatis
7. Pesanan disimpan & struk bisa ditampilkan

---

## ✍️ Nama File Utama

```
uas.py
```

---

## 👨‍🎓 Tujuan Program

* Memenuhi tugas UAS / Projek Akhir
* Melatih penggunaan:

  * Dictionary
  * Fungsi
  * Perulangan
  * Percabangan
  * Validasi input
  * Logika bisnis sederhana


