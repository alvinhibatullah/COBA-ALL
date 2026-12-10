# Latihan Dasar HTML & CSS (`Coba 1` – `Coba 10`)

Kumpulan **10 latihan bertahap HTML & CSS dasar** yang membangun halaman profil mahasiswa secara inkremental — mulai dari dokumen teks polos dengan tag `<body>` hingga halaman biodata tertata dengan *internal CSS*, tabel bergaris rapi, bingkai foto profil melingkar, serta deretan tombol tautan eksternal berbentuk bulat.

### Materi yang Dipelajari
- **Struktur dasar dokumen HTML:** penggunaan `<!DOCTYPE html>`, `<head>`, `<title>`, dan `<body>`.
- **Format teks & heading:** pindah baris (`<br>`), cetak tebal (`<b>`), miring (`<i>`), garis bawah (`<u>`), serta hierarki heading `<h1>` hingga `<h5>`.
- **Tabel biodata:** pembuatan baris (`<tr>`), sel data (`<td>`), header (`<th>`), atribut `border`, dan penggabungan kolom (`colspan="3"`).
- **Hyperlink & media:** menambahkan tautan (`<a>`) ke GitHub, Telkom University, dan tautan lainnya serta elemen gambar (`<img>`).
- **Styling internal CSS (`Coba 10`):** tipografi, `border-collapse`, `border-radius: 50%`, `object-fit: cover`, perataan tengah, dan efek `:hover` pada tombol tautan.

---

## Daftar Latihan

| # | Path File | Fokus Latihan |
| :-: | :--- | :--- |
| 1 | `Coba1.html/Coba1.html` | Menampilkan teks nama sederhana di dalam `<body>` |
| 2 | `Coba2.html/Coba 2.html` | Menambahkan `<head>` dan judul tab `<title>` |
| 3 | `Coba3.html/Coba 3.html` | Menampilkan biodata mahasiswa polos di dalam `<body>` |
| 4 | `Coba4.html/Coba 4.html` | Menambahkan pemisah baris `<br>` serta format `<b>`, `<i>`, dan `<u>` |
| 5 | `Coba5.html/Coba 5.html` | Menerapkan hierarki heading `<h1>` – `<h5>` pada biodata |
| 6 | `Coba6.html/Coba 6.html` | Menyusun biodata ke dalam elemen tabel (`<table>`, `<tr>`, `<td>`) |
| 7 | `Coba7.html/Coba 7.html` | Menggabungkan heading biodata dengan tabel bergaris (`border="1"`) |
| 8 | `Coba8.html/Coba 8.html` | Menambahkan baris bawah tabel menggunakan `<th colspan="3">` |
| 9 | `Coba9.html/Coba 9.html` | Menambahkan tautan `<a>` menuju GitHub dan Telkom University di dalam tabel |
| 10 | `Coba10.html/Coba 10.html` | Halaman **Profil Mahasiswa** lengkap dengan *internal CSS*, foto profil bulat, & tombol ikon tautan |

---

## Struktur Folder

```text
.
├── Coba1.html/Coba1.html        # Teks dasar body
├── Coba2.html/Coba 2.html       # Penambahan title di head
├── Coba3.html/Coba 3.html       # Biodata polos
├── Coba4.html/Coba 4.html       # Format teks (br, b, i, u)
├── Coba5.html/Coba 5.html       # Heading h1–h5
├── Coba6.html/Coba 6.html       # Tabel biodata dasar
├── Coba7.html/Coba 7.html       # Tabel dengan border
├── Coba8.html/Coba 8.html       # Tabel dengan colspan
├── Coba9.html/Coba 9.html       # Hyperlink di dalam tabel
├── Coba10.html/Coba 10.html     # Profil mahasiswa ber-CSS
└── README.md
```

---

## Cara Menjalankan di Lokal

Seluruh file menggunakan HTML dan CSS murni tanpa dependensi atau *build step*.

1. **Clone repositori:**
   ```bash
   git clone https://github.com/alvinhibatullah/COBA-ALL.git
   cd COBA-ALL
   ```
2. **Buka langsung di browser:** klik dua kali salah satu file `.html` (misalnya `Coba10.html/Coba 10.html`), atau jalankan server lokal Python:
   ```bash
   python -m http.server 8000
   ```
   Lalu buka `http://localhost:8000` di browser untuk menjelajahi tiap folder latihan.

### Catatan
- Pada `Coba10.html/Coba 10.html`, atribut `src` gambar foto profil masih merujuk ke path lokal Windows sehingga tidak otomatis tampil di perangkat lain; ganti dengan file gambar lokal di folder proyek agar foto muncul.
