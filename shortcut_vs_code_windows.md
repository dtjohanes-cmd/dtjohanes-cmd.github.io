# Matriks Shortcut VS Code (Windows)

Daftar referensi cepat kombinasi tombol bawaan VS Code untuk Windows.  
*Catatan:* Untuk shortcut dua tahap (seperti `Ctrl + K` lalu `V`), tekan kombinasi pertama, lepas kedua tombolnya, lalu tekan tombol kedua.

---

## 1. Terminal Terintegrasi

Berguna untuk menjalankan `mkdocs serve`, `git`, dan perintah Conda tanpa meninggalkan editor:

| Shortcut | Fungsi |
| :--- | :--- |
| `` Ctrl + ` `` *(tombol kiri angka `1`)* | Menampilkan atau menyembunyikan panel terminal |
| `` Ctrl + Shift + ` `` | Membuka sesi terminal **baru** |
| `Ctrl + Shift + 5` | Membagi terminal (*split*) berdampingan—praktis untuk `mkdocs serve` dan `git` |
| `Ctrl + J` | Menyembunyikan atau membuka panel bawah (tempat Terminal berada) |
| `Ctrl + PageUp` / `Ctrl + PageDown` | Berpindah antar tab terminal yang sedang terbuka |
| `Ctrl + C` | Menghentikan proses berjalan (misalnya server `mkdocs serve`) bila tidak ada teks yang diblok, atau menyalin teks bila ada teks yang diseleksi |
| `Ctrl + F` | Mencari kata atau pesan *error* di dalam output terminal |
| `Ctrl + ↑` / `Ctrl + ↓` | Melompat ke perintah sebelumnya atau berikutnya (*shell integration*) |
| `Ctrl + Shift + C` | Membuka terminal eksternal di luar VS Code |
| `` Ctrl + Shift + Alt + ` `` | Membuka terminal di jendela VS Code baru |

> **Cara menutup (menghapus) sesi terminal:**  
> Secara bawaan, VS Code hanya memiliki shortcut untuk *menyembunyikan* panel terminal. Untuk menutup sesi aktif:
> - Ketik `exit` lalu tekan `Enter`
> - Klik ikon **tempat sampah** di kanan panel terminal
> - Atau buat shortcut kustom: tekan `Ctrl + K` lalu `Ctrl + S`, cari `workbench.action.terminal.kill`, klik dua kali, lalu tentukan kombinasi tombol pilihan Anda.

---

## 2. Navigasi File, Panel & Git

Mengurangi kebutuhan klik di *sidebar* saat mengelola banyak file proyek:

| Shortcut | Fungsi |
| :--- | :--- |
| `Ctrl + Shift + P` *(atau `F1`)* | Membuka **Command Palette** untuk menjalankan perintah apa saja lewat ketikan |
| `Ctrl + P` | Mencari dan langsung membuka file berdasarkan nama (misalnya `mkdocs.yml`) |
| `Ctrl + B` | Menampilkan atau menyembunyikan *sidebar* kiri |
| `Ctrl + Shift + E` | Fokus ke panel **Explorer** (daftar folder dan file) |
| `Ctrl + Shift + G` | Membuka panel **Source Control (Git)** untuk melihat perubahan dan *commit* |
| `Ctrl + Shift + F` | Mencari teks di **seluruh file** proyek sekaligus |
| `Ctrl + Tab` | Berpindah cepat antar tab file yang terakhir dibuka |
| `Ctrl + W` | Menutup tab editor aktif |
| `Ctrl + Shift + T` | Membuka kembali tab yang baru tidak sengaja tertutup |
| `Ctrl + \` | Membagi layar editor menjadi dua (*split editor*) |
| `Ctrl + K` lalu `Ctrl + S` | Membuka pengaturan **Keyboard Shortcuts** |
| `Ctrl + ,` | Membuka **Settings** VS Code |

---

## 3. Edit Teks & Kode Cepat

Membantu saat merapikan halaman Markdown, file YAML, maupun skrip Python:

| Shortcut | Fungsi |
| :--- | :--- |
| `Ctrl + S` | Menyimpan file aktif |
| `Ctrl + K` lalu `S` | Menyimpan **semua** file yang sedang diubah |
| `Alt + ↑` / `Alt + ↓` | Memindahkan baris (atau blok terpilih) ke atas atau ke bawah |
| `Shift + Alt + ↑` / `Shift + Alt + ↓` | Menduplikasi baris ke atas atau ke bawah |
| `Ctrl + Shift + K` | Menghapus satu baris langsung tanpa harus membloknya |
| `Ctrl + /` | Memberi atau menghapus komentar (*comment/uncomment*) pada baris |
| `Ctrl + D` | Memilih kemunculan kata yang sama berikutnya satu per satu (*multi-cursor*) |
| `Ctrl + Shift + L` | Memilih **semua** kemunculan kata yang sama dalam satu file |
| `Alt + Click` | Menaruh beberapa kursor di posisi berbeda sekaligus |
| `Alt + Z` | Mengaktifkan atau mematikan *word wrap* agar paragraf panjang tidak memanjang ke samping |

---

## 4. Khusus Markdown & Jupyter Notebook

Praktis untuk mengedit dokumentasi portofolio `.md` dan menjalankan analisis Python di file `.ipynb`:

| Konteks | Shortcut | Fungsi |
| :--- | :--- | :--- |
| **Markdown** | `Ctrl + Shift + V` | Berpindah antara kode Markdown dan tampilan *preview* di tab yang sama |
| **Markdown** | `Ctrl + K` lalu `V` | Membuka *preview* Markdown berdampingan di sisi kanan (*live update*) |
| **Jupyter** | `Ctrl + Enter` | Menjalankan sel aktif (fokus tetap di sel tersebut) |
| **Jupyter** | `Shift + Enter` | Menjalankan sel aktif dan berpindah ke sel baru di bawahnya |
| **Jupyter** | `Alt + Enter` | Menjalankan sel aktif dan menyisipkan sel baru di bawahnya |
| **Jupyter** | `Esc` / `Enter` | Masuk ke *Command Mode* (`Esc`) atau *Edit Mode* (`Enter`) |
| **Jupyter** *(Command Mode)* | `A` / `B` | Menambah sel baru di atas (`A`) atau di bawah (`B`) |
| **Jupyter** *(Command Mode)* | `D` dua kali (`dd`) | Menghapus sel yang sedang dipilih |
| **Jupyter** *(Command Mode)* | `Alt + ↑` / `Alt + ↓` | Memindahkan posisi sel ke atas atau ke bawah |

---

## Rekomendasi 5 Shortcut Utama untuk Pemula

Jika baru mulai membiasakan diri, cukup hafalkan lima kombinasi ini terlebih dahulu:

- [ ] `` Ctrl + ` `` — Buka/tutup terminal
- [ ] `Ctrl + Shift + P` — Buka Command Palette (semua perintah)
- [ ] `Ctrl + P` — Cari dan buka file secara cepat
- [ ] `Ctrl + B` — Sembunyikan/tampilkan sidebar untuk memperluas area kerja
- [ ] `Ctrl + K` lalu `V` — Buka *live preview* Markdown berdampingan