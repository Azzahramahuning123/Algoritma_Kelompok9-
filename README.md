# 🏥 Sistem Nomor Rekam Medis Otomatis

> **Kelompok 9**
> Topik: **Kombinasi Array + Kondisional (+1 fitur ekstra)**

Program sederhana untuk mengelola nomor rekam medis (RM) pasien. Program mengecek apakah pasien sudah pernah berobat, lalu menampilkan nomor RM lama atau membuat nomor RM baru secara otomatis.

---

## 👥 Anggota Kelompok

| No | NIM       | Nama                              |
|----|-----------|-----------------------------------|
| 1  | 202507013 | Cyndi Aurellia Valianti           |
| 2  | 202507020 | Ganeza Putri Hapsari              |
| 3  | 202507010 | Azzahra Mahuning Arifani Salim    |
| 4  | 202507051 | Zahra Carmanita Triyasa           |
| 5  | 202507026 | Keyzha Azzahra Salsabilla Putri   |

---

## 📋 Deskripsi Tugas

**Judul:** Sistem Nomor Rekam Medis Otomatis
**Topik:** Kombinasi Array + Kondisional (+1 fitur ekstra)

### Yang harus dibuat

1. Simpan array berisi nomor RM yang sudah ada (isi 5 data awal).
2. Saat pasien baru datang, cek apakah pasien sudah pernah berobat (cari nama di array).
3. Jika sudah terdaftar: tampilkan nomor RM lama.
4. Jika belum: generate nomor RM baru otomatis (format `RM-XXXX`, increment dari nomor terakhir), simpan ke array.
5. **[EKSTRA]** Tampilkan seluruh database RM yang terdaftar di akhir program.

### Output Program

- Status pasien (baru/lama)
- Nomor RM
- Database akhir

---

## ⚙️ Alur Program

```
Mulai
  │
  ▼
Siapkan array data awal (5 pasien + nomor RM)
  │
  ▼
Input nama pasien
  │
  ▼
Cari nama di array
  ├── Ditemukan ──► Status: PASIEN LAMA ──► Tampilkan nomor RM lama
  │
  └── Tidak ditemukan ──► Status: PASIEN BARU
                            │
                            ▼
                    Generate RM-XXXX baru (increment dari nomor terakhir)
                            │
                            ▼
                    Simpan ke array
  │
  ▼
Tampilkan seluruh database RM
  │
  ▼
Selesai
```

---

## 🖥️ Contoh Output

```
Nama pasien : Budi Santoso
Status      : Pasien BARU
Nomor RM    : RM-0006

=== DATABASE REKAM MEDIS ===
RM-0001 | ...
RM-0002 | ...
RM-0003 | ...
RM-0004 | ...
RM-0005 | ...
RM-0006 | Budi Santoso
```

> Sesuaikan contoh output di atas dengan hasil program yang sebenarnya.

---

## 🚀 Cara Menjalankan

```bash
# 1. Clone repository
git clone https://github.com/<username>/<nama-repository>.git

# 2. Masuk ke folder project
cd <nama-repository>

# 3. Jalankan program
# (sesuaikan dengan bahasa pemrograman yang digunakan)
```

---

## 📁 Struktur Repository

```
.
├── README.md
└── <file-program>
```

---

## 📝 Lisensi

Project ini dibuat untuk keperluan tugas perkuliahan oleh **Kelompok 9**.
