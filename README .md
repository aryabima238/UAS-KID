# UAS Keamanan dan Integritas Data — Kelompok 10

Repositori proyek UAS mata kuliah **Keamanan dan Integritas Data**. Proyek ini mendemonstrasikan hashing, enkripsi terautentikasi, tanda tangan digital, verifikasi dokumen, dan pengemasan dokumen secara aman menggunakan data sintetis.

## Identitas kelompok

- **Kelompok:** 10
- **Anggota kelompok:**
  - TODO — M. Haekal Fallah Ar-rahma / 25031554061
  - TODO — Muhammad Refi Setyawan / 25031554159
  - TODO — Arya Bima Nugraha / 25031554238

> Lengkapi nama dan NIM anggota sebelum repositori dipublikasikan.

## Ruang lingkup

Notebook mengimplementasikan:

| Bagian | Materi |
|---|---|
| A | SHA-256 dan avalanche effect |
| B | Enkripsi dan dekripsi AES-GCM |
| C | Tanda tangan digital Ed25519 |
| D | Verifikator tanda tangan dan simulasi serangan |
| E | Paket dokumen sign-then-encrypt dengan metadata |
| F | Ringkasan lima skenario dan self-check |
| G | Ekspor kunci publik Ed25519 untuk GitHub |
| H | Pengiriman laporan melalui OpenPGP/Kleopatra (manual) |
| I | Challenge blockchain dan ML-DSA (tidak wajib) |

## Teknologi

- Python 3.10+
- `hashlib`
- `cryptography`
- `dilithium-py` (khusus Challenge 3)
- Google Colab
- Kleopatra / OpenPGP

## Struktur repositori

```text
uas-kid-kelompok-10/
├── README.md
├── .gitignore
├── UAS_KID_Notebook_Kelompok_10_Final.ipynb
├── kunci/
│   ├── kunci_publik_Kelompok_10.pem
│   └── kunci_publik_openpgp_Kelompok_10.asc   # ditambahkan setelah ekspor Kleopatra
├── data_uji/
│   ├── surat.txt
│   ├── surat.txt.sig
│   ├── surat.txt.sha256
│   ├── nilai.csv
│   ├── nilai.csv.sig
│   ├── nilai.csv.sha256
│   ├── transkrip.pdf
│   ├── transkrip.pdf.sig
│   └── transkrip.pdf.sha256
└── docs/
    └── diagram_alur.png                       # opsional
```

File data uji, tanda tangan, hash, dan kunci publik perlu ditambahkan ke folder yang sesuai setelah dikirim dan diperiksa. File kunci publik OpenPGP belum disertakan pada paket ini.

## Fingerprint kunci publik

Fingerprint berikut dicantumkan untuk membedakan dua sistem kunci yang digunakan dalam proyek.

### Ed25519 — dari output tersimpan notebook

```text
98b408acf566e26f5713a7afcfec6d71c49f2263f4d32d9d962e4a46113f81eb
```

Fingerprint ini dihitung sebagai SHA-256 dari raw public key Ed25519 pada output notebook yang diberikan. Jika notebook dijalankan ulang dan pasangan kunci dibuat ulang, perbarui fingerprint ini serta file public key yang diunggah agar berasal dari Final Run yang sama dengan tanda tangan.

### OpenPGP — data yang diberikan kelompok

```text
724FF1DF3A25444C6387DE3FA6FF2626971982F5
```

Fingerprint OpenPGP ini dicatat dari informasi yang diberikan kelompok. Cocokkan kembali dengan detail sertifikat Kleopatra dan file `kunci_publik_openpgp_Kelompok_10.asc` sebelum repositori difinalisasi.

## Ringkasan hasil pengujian pada output notebook

Angka berikut diambil dari output yang tersimpan pada notebook yang diserahkan. Jalankan ulang notebook dari runtime Colab yang bersih sebelum menyatakan hasil sebagai Final Run.

| Pengujian | Hasil pada output tersimpan |
|---|---|
| File uji | 3 file: TXT, CSV, PDF |
| SHA-256 | 3 hash berhasil dihitung |
| Avalanche effect | 131 dari 256 bit berubah (51,2%) |
| AES-GCM | 3 file berhasil didekripsi kembali identik |
| Overhead AES-GCM | 28 byte per file (nonce 12 byte + tag 16 byte) |
| Ed25519 | 3 tanda tangan, masing-masing 64 byte |
| Verifikasi dokumen asli | 3 dari 3 valid |
| Uji ketahanan verifikator | 7 dari 7 sesuai ekspektasi |
| Paket dokumen normal | 3 dari 3 sah dan isi identik |
| Matriks uji paket | 9 dari 9 sesuai ekspektasi |
| Uji metadata dan kunci AES | 5 dari 5 sesuai ekspektasi |
| Self-check | `SEMUA PEMERIKSAAN LULUS` |

### Challenge

- **Blockchain:** demonstrasi perubahan dokumen dan manipulasi rantai; rantai hash tanpa autentikasi eksternal dapat dihitung ulang sehingga kembali konsisten.
- **ML-DSA-65:** output notebook menunjukkan verifikasi tanda tangan berhasil dan pesan yang diubah ditolak. Hasil waktu benchmark bergantung pada implementasi `dilithium-py` Python murni dan tidak boleh digeneralisasi sebagai perbandingan performa algoritma pada implementasi produksi.

## Cara menjalankan notebook

1. Buka `UAS_KID_Notebook_Kelompok_10_Final.ipynb` menggunakan Google Colab.
2. Gunakan runtime bersih.
3. Jalankan seluruh cell dari awal sampai akhir.
4. Siapkan dan unggah `transkrip.pdf` sintetis saat diminta jika belum tersedia.
5. Masukkan passphrase kunci privat secara langsung pada prompt `getpass`.
6. Pastikan self-check menampilkan `SEMUA PEMERIKSAAN LULUS`.
7. Unduh kunci publik Ed25519 dari Bagian G dan simpan di folder `kunci/`.
8. Tambahkan tanda tangan `.sig` dan file hash `.sha256` yang dihasilkan dari run yang sama.

## Pengiriman laporan

Laporan final dikirim melalui email menggunakan Kleopatra:

- **Penerima:** sabrinaamelialevi@unesa.ac.id
- **Subjek:** `UAS_KID_Kelompok_10`
- **Enkripsi:** kunci publik dosen
- **Tanda tangan:** kunci privat OpenPGP Kelompok 10

Pastikan fingerprint kunci publik dosen cocok dengan fingerprint resmi yang diberikan dosen sebelum mengenkripsi laporan.

## Kebijakan keamanan

**Jangan pernah mengunggah:**

- Kunci privat Ed25519 (`kunci_privat.pem`).
- Kunci privat / secret key OpenPGP.
- Passphrase atau password kunci.
- Kunci AES.
- File sementara terenkripsi (`.enc`, `.pkg`, `.gpg`, `.pgp`).
- Laporan plaintext yang belum dienkripsi.

Repositori hanya boleh memuat kunci publik. File `.pem` dan `.asc` publik tetap diperbolehkan; karena itu `.gitignore` tidak mengabaikan seluruh ekstensi tersebut.

## Penggunaan AI

TODO — Cantumkan bantuan AI sesuai aturan dosen dan kontribusi aktual kelompok, jika diwajibkan.
