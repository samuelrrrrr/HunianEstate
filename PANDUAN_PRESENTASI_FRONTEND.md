# Panduan Presentasi Frontend SWARA
**Student's Web for Aspiration, Reports & Activities — "One Campus, Many Voices"**

Dokumen ini disusun khusus sebagai panduan lengkap untuk mempresentasikan bagian **Frontend & UI/UX** project **SWARA** kepada dosen, termasuk penjelasan konsep dasar dengan bahasa sederhana (tanpa perlu mahir JavaScript terlebih dahulu).

---

## 1. Gambaran Besar: Apa Tugas Frontend di SWARA?

Bayangkan aplikasi web seperti sebuah **restoran**:
- **Backend** adalah **dapur & gudang** (tempat data disimpan, diproses, dan dicek keamanannya).
- **Frontend** adalah **ruang makan, pelayan, dan buku menu** (segala sesuatu yang dilihat, diklik, dan dirasakan langsung oleh mahasiswa di browser HP maupun laptop).

Secara teknis, frontend SWARA dibangun sebagai **Single Page Application (SPA)**:
- Artinya, saat pengguna berpindah dari *Home* ke *Explore*, *Messages*, *Groups*, atau *Live Room*, browser **tidak memuat ulang seluruh halaman dari nol**, melainkan hanya mengganti isi area kontennya saja sehingga terasa cepat dan mulus seperti aplikasi mobile.

---

## 2. Teknologi yang Dipakai di Frontend (Versi Bahasa Sederhana)

| Teknologi | Nama File / Versi di Project | Penjelasan Sederhana untuk Presentasi |
|---|---|---|
| **React** | `react` (`^18.3.1`) | Mesin pembuat tampilan berbasis **komponen** (potongan UI yang bisa dipakai ulang, misalnya tombol, kartu postingan, dan sidebar). |
| **TypeScript** | `.ts` / `.tsx` | JavaScript yang diberi **pengecekan tipe data** agar kesalahan penulisan data langsung ketahuan sebelum website dijalankan. |
| **Vite** | `vite` (`^6.2.3`) | Alat pembungkus (*build tool*) yang menyatukan seluruh file frontend agar ringan, cepat saat development, dan siap di-deploy. |
| **Tailwind CSS v4** | `@tailwindcss/vite` | Alat styling cepat dengan menulis class langsung di elemen (misalnya mengatur warna, jarak, border, dan tampilan responsif HP/desktop). |
| **React Router** | `react-router-dom` | Pengatur alamat URL/halaman (misalnya `/` untuk Home, `/explore` untuk Explore, `/messages` untuk pesan). |
| **Zustand** | `zustand` (`frontend/src/stores/auth.store.ts`) | Tempat penyimpanan sementara di memori browser untuk mengingat **siapa user yang sedang login** dan token aksesnya. |
| **TanStack React Query** | `@tanstack/react-query` | Pengelola pengambilan data dari server (mengurus status *loading*, *error*, dan memperbarui data otomatis). |
| **Axios** | `axios` (`frontend/src/lib/api-client.ts`) | Kurir pengirim permintaan data ke backend (REST API) sekaligus otomatis menyisipkan token login dan memperbarui token jika kedaluwarsa. |
| **Socket.IO Client** | `socket.io-client` (`frontend/src/lib/socket-client.ts`) | Jalur komunikasi **real-time** dua arah sehingga pesan DM dan notifikasi masuk seketika tanpa perlu refresh halaman. |
| **LiveKit Client** | `@livekit/components-react` | Teknologi audio real-time (WebRTC SFU) untuk fitur **Live Room** diskusi suara langsung. |
| **Lucide React** | `lucide-react` | Kumpulan ikon vektor yang rapi dan seragam di seluruh halaman. |

---

## 3. Mulai Desainnya Dari Mana dan Bagaimana?

Jika dosen bertanya: *"Bagaimana alur kalian mendesain frontend ini dari awal sampai jadi?"*, jelaskan secara berurutan melalui **4 tahap** berikut:

### Tahap 1 — Menentukan Pondasi Desain (*Design System*: Warna & Tipografi)
Sebelum menggambar halaman satu per satu, kami menentukan **aturan visual dasar** terlebih dahulu agar seluruh halaman seragam:

1. **Pemilihan Font (`frontend/index.html` & `frontend/src/index.css`)**
   - Menggunakan satu keluarga font, yaitu **Plus Jakarta Sans** (ketebalan `400` sampai `800`), karena modern, bersih, mudah dibaca di layar HP maupun desktop, dan cocok untuk nuansa aplikasi mahasiswa.
2. **Pemilihan Skema Warna (`frontend/src/index.css` pada blok `@theme`)**
   - **Warna Kanvas & Permukaan (Dominan Netral):**
     - Latar belakang utama (`--color-background`): `#FAFAFA` (putih keabu-abuan lembut agar mata tidak silau).
     - Kartu & Sidebar (`--color-surface`): `#FFFFFF` (putih bersih agar konten menonjol).
     - Garis batas (`--color-border`): `#E5E7EB` (garis tipis 1px sebagai pemisah kartu yang rapi).
   - **Warna Utama / Ink:**
     - Primary (`--color-primary`): `#111111` (hitam arang untuk tombol aksi utama, tab aktif, dan teks utama sehingga kontrasnya sangat jelas).
     - Teks sekunder (`--color-text-secondary`): `#71717A` (abu-abu untuk metadata seperti `@username`, waktu posting, dan subjudul).
   - **Warna Aksen Semantik (Setiap warna punya arti jelas):**
     - **Kuning lembut (`#FEF08A` / `#FEFCE8`, teks `#713F12`)**: Identitas `UKSW`, badge notifikasi belum dibaca, banner privasi Report Center, status *In Progress / Under Review*, dan label kategori.
     - **Hijau mint (`#DCFCE7`, teks `#166534`)**: Menandakan hal aktif/sukses seperti status *Live Room* yang sedang berlangsung, status *Bergabung* di komunitas, status *Resolved* pada laporan, dan status *Online*.
     - **Merah lembut (`#FEE2E2`, teks `#DC2626`)**: Aksi berbahaya atau keluar seperti tombol *Keluar Room*, *Keluar Akun*, *Blokir*, dan ikon suka (*like*).

### Tahap 2 — Membuat Komponen Dasar (*UI Primitives*)
Daripada membuat tombol atau kartu berulang-ulang di setiap halaman, kami membuat komponen dasar di folder `frontend/src/components/ui/`:
- `Button.tsx`: Mengatur variasi tombol (`primary`, `secondary`, `outline`, `ghost`, `danger`) dan ukuran (`sm`, `md`, `lg`).
- `Card.tsx`: Wadah kartu seragam (`rounded-2xl`, border tipis, background putih).
- `Badge.tsx`: Label status kecil/pill (`default`, `secondary`, `success`, `warning`, `danger`, `dark`).
- `Avatar.tsx`: Menampilkan foto profil user, atau otomatis menampilkan inisial huruf nama jika user belum mengunggah foto.

> **Keuntungan desain seperti ini:** Jika ingin mengganti bentuk tombol atau warna badge di seluruh website, cukup ubah 1 file di `components/ui/`, maka semua halaman otomatis ikut berubah.

### Tahap 3 — Membangun Kerangka Tata Letak (*Layout Shell & Responsiveness*)
Setelah komponen dasar siap, kami menyusun kerangka halaman di `frontend/src/components/layout/`:

- **Di Layar Laptop/Desktop (`>= 1024px`):**
  - `LeftSidebar.tsx`: Menu navigasi utama di sisi kiri yang selalu menempel (`sticky`), berisi logo **SWARA UKSW**, daftar menu (*Home, Explore, Messages, Live Room, Groups, Report Center, Information, Notifications, Profile, Settings*, plus *Admin* khusus moderator/admin), dan tombol utama `+ Buat Post`.
  - **Area Konten Utama (`<Outlet />`)**: Berisi halaman yang sedang dibuka.
  - `RightPanel.tsx`: Panel kanan khusus saat membuka **Beranda** (`/`) atau detail postingan (`/posts/:id`), menampilkan *Live Room Aktif*, *Komunitas Populer*, dan disclaimer bahwa SWARA adalah platform independen mahasiswa. Untuk halaman yang butuh ruang lebar (*Messages, Explore, Live Room, Groups, Report Center*), panel kanan disembunyikan otomatis agar tampilan tidak sempit.
- **Di Layar HP / Tablet (`< 1024px`):**
  - `LeftSidebar` disembunyikan agar layar HP tidak sesak.
  - Diganti dengan **Header Atas** di `AppShell.tsx` (logo + pintasan Messages, Notifications, Settings) dan **Navigasi Bawah (`MobileBottomNav.tsx`)** berisi 5 menu utama (*Home, Explore, Live, Groups, Reports*) agar mudah dijangkau ibu jari.

### Tahap 4 — Prinsip Teori UI/UX yang Diterapkan
Jika dosen bertanya dasar teori UI/UX-nya, sebutkan 5 poin ini:
1. **Visual Hierarchy (Hierarki Visual):** Judul halaman besar & tebal (`24px`), subjudul/metadata lebih kecil dan abu-abu, serta kartu konten dibedakan dengan latar `#FAFAFA` vs `#FFFFFF` sehingga pengguna langsung tahu mana informasi utama.
2. **Fitts's Law (Kemudahan Klik & Sentuh):** Tombol dan menu dibuat dengan tinggi minimal `36px–44px` (`h-9` sampai `h-11`), dan di HP navigasi utama diletakkan di bagian bawah (`MobileBottomNav`) agar mudah dijangkau jari.
3. **Hick's Law (Mengurangi Beban Pilihan):** Filter di setiap halaman dibatasi menggunakan *segmented tabs* yang ringkas (misalnya `Untuk Anda | Mengikuti`, `Semua | Interaksi | Laporan | Kampus`), sementara form pembuatan grup atau Live Room ditaruh di dalam modal agar layar utama tetap bersih.
4. **Consistency & Affordance (Konsistensi & Kejelasan Fungsi):** Bentuk sudut (`rounded-2xl` untuk kartu, `rounded-xl` untuk input/tombol), gaya tab aktif (pill hitam `#111111`), dan arti warna selalu sama di semua halaman.
5. **Feedback (Umpan Balik Sistem):** Saat data sedang dimuat tampil animasi skeleton (`animate-pulse`), saat ada pesan baru muncul badge angka, dan saat menyimpan perubahan atau terjadi error langsung tampil notifikasi pesan yang jelas.

---

## 4. Alur Jalan Aplikasi dari Awal Dibuka (Step-by-Step)

Agar kamu paham urutan hidupnya website saat dibuka di browser (tanpa harus hafal kode JavaScript):

1. **`frontend/index.html`**
   - File pertama yang dibuka browser. Isinya hanya kerangka HTML kosong dengan `<div id="root"></div>` dan link pemanggil font *Plus Jakarta Sans*.
2. **`frontend/src/main.tsx`**
   - Mengisi `<div id="root">` dengan komponen utama `<App />` dan memuat `index.css`.
3. **`frontend/src/App.tsx` & `frontend/src/app/providers.tsx`**
   - Membungkus aplikasi dengan `AppProviders` yang bertugas:
     - Mengecek apakah user masih punya sesi login aktif (`refreshAccessTokenOnce()`).
     - Menghubungkan **Socket.IO** otomatis saat user sudah login agar notifikasi dan pesan baru masuk secara real-time.
     - Menyediakan **React Query** untuk mengelola data dari backend.
4. **`frontend/src/app/router.tsx` & `AuthGuards.tsx`**
   - Memeriksa halaman mana yang boleh dibuka:
     - Jika **belum login** (`GuestRoute`): diarahkan ke `/login` atau `/register`.
     - Jika **sudah login** (`ProtectedRoute`): masuk ke kerangka `AppShell` dan membuka halaman sesuai URL.

---

## 5. Daftar Halaman & Fitur di Frontend (`frontend/src/features/`)

1. **Auth (`/login`, `/register`)** — `features/auth/`: Halaman masuk dan pendaftaran akun mahasiswa UKSW.
2. **Home Feed (`/`, `/posts/:id`)** — `features/feed/`: Beranda untuk membuat postingan (teks, hingga 4 foto/video), filter *Untuk Anda* & *Mengikuti*, interaksi like, komentar berbalas, repost, simpan (bookmark), dan laporkan konten.
3. **Explore (`/explore`)** — `features/explore/`: Pencarian terpadu (Postingan/Topik, Komunitas, Pengguna, Artikel) dilengkapi *Topik Hangat Minggu Ini* dan *Sorotan Kegiatan & Diskusi*.
4. **Messages (`/messages`)** — `features/messages/`: Chat pribadi 1-on-1 real-time via Socket.IO, indikator online & sedang mengetik, status pesan terbaca, lampiran file, laporkan, dan blokir pengguna.
5. **Live Room (`/live-room`, `/live-room/:id`)** — `features/live-room/`: Ruang diskusi audio langsung berbasis LiveKit SFU. Mendukung room **Publik** dan **Privat (Kode Akses)**, manajemen pembicara/pendengar oleh host, serta kontrol mikrofon.
6. **Groups (`/groups`, `/groups/:slug`)** — `features/groups/`: Daftar komunitas mahasiswa (grid 3 kolom), filter kategori & grup diikuti, pembuatan komunitas publik/privat, manajemen anggota grup, serta feed diskusi khusus anggota grup.
7. **Report Center (`/reports`, `/reports/:id`)** — `features/reports/`: Kanal pelaporan privat kendala kampus beserta lampiran bukti dan pelacakan status (`Submitted` → `Under Review` → `In Progress` → `Resolved`). Hanya bisa dilihat oleh pelapor dan Super Admin.
8. **UKSW Information (`/information`, `/information/:slug`)** — `features/information/`: Pusat informasi seminar, kompetisi, dan kegiatan ormawa yang dikelola oleh Super Admin.
9. **Notifications (`/notifications`)** — `features/notifications/`: Daftar notifikasi real-time dengan filter (*Semua, Interaksi, Laporan, Kampus*) dan tombol *Tandai semua dibaca*.
10. **Profile & Settings (`/profile`, `/users/:username`, `/settings`)** — `features/profile/`: Halaman profil, ganti foto avatar, edit bio, daftar postingan tersimpan, pengaturan privasi DM, daftar user yang diblokir, serta tombol keluar akun.
11. **Admin Dashboard (`/admin`)** — `features/admin/`: Panel khusus *Moderator* (moderasi laporan konten) dan *Super Admin* (moderasi konten, antrian Report Center, manajemen artikel informasi, serta manajemen peran/status user).

---

## 6. Struktur Folder Frontend (Peta Lokasi File)

```text
frontend/
├── index.html                  # Kerangka HTML & load font Plus Jakarta Sans
├── package.json                # Daftar library frontend (React, Tailwind, Axios, dll)
└── src/
    ├── main.tsx                # Titik awal aplikasi masuk ke browser
    ├── App.tsx                 # Penggabung Providers dan Router
    ├── index.css               # Pusat token warna, font, dan styling dasar Tailwind
    ├── app/
    │   ├── providers.tsx       # Pengatur sesi login awal & koneksi Socket.IO
    │   ├── query-client.ts     # Konfigurasi React Query
    │   └── router.tsx          # Daftar seluruh alamat URL halaman
    ├── components/
    │   ├── layout/             # Kerangka tampilan (AppShell, LeftSidebar, RightPanel, MobileBottomNav)
    │   └── ui/                 # Komponen dasar (Button, Card, Badge, Avatar)
    ├── features/               # Seluruh halaman & logika per fitur (auth, feed, explore, dll)
    ├── lib/                    # Penghubung teknis ke luar (api-client.ts, socket-client.ts, media.api.ts)
    └── stores/
        └── auth.store.ts       # Penyimpan status user yang sedang login (Zustand)
```

---

## 7. Contoh Script Presentasi Singkat (3–4 Menit)

Kamu bisa membaca atau memparafrasekan alur bicara ini di depan dosen:

> *"Selamat pagi/siang Bapak/Ibu Dosen. Di project SWARA ini, saya bertanggung jawab di bagian Frontend dan UI/UX. SWARA sendiri adalah platform komunitas mahasiswa UKSW yang menggabungkan social feed, pesan pribadi, ruang audio Live Room, grup komunitas, pusat informasi kampus, dan pelaporan privat dalam satu website.*
>
> *Untuk memulai desain frontend, kami tidak langsung membuat halaman satu per satu, melainkan menyusun **Design System** terlebih dahulu di `index.css` dan `components/ui`. Kami memilih font **Plus Jakarta Sans** supaya modern dan nyaman dibaca, lalu menerapkan palet warna netral (`#FAFAFA` dan `#FFFFFF`) dengan warna utama `#111111` agar fokus pengguna langsung tertuju ke konten.*
>
> *Kami juga menerapkan aksen warna berbasis makna: **kuning lembut** untuk identitas UKSW dan status dalam proses, **hijau mint** untuk status aktif seperti Live Room atau laporan selesai, dan **merah lembut** untuk aksi keluar atau peringatan.*
>
> *Dari sisi arsitektur tampilan, kami membangun **AppShell** yang responsif. Di layar desktop tampil navigasi samping kiri, area konten utama, serta panel kanan di halaman Beranda. Sedangkan di layar HP, sidebar otomatis berubah menjadi header ringkas dan navigasi bawah (`MobileBottomNav`) sesuai prinsip **Fitts's Law** agar mudah dijangkau jari.*
>
> *Secara teknis frontend, aplikasi ini dibangun dengan **React + TypeScript** dan **Tailwind CSS** sebagai Single Page Application menggunakan **React Router**. Untuk komunikasi ke backend, kami memisahkan layer API di masing-masing folder fitur menggunakan **Axios** dan **TanStack React Query**, serta memakai **Socket.IO** untuk pesan dan notifikasi real-time dan **LiveKit** untuk fitur audio Live Room. Sekian penjelasan bagian frontend dari saya, terima kasih."*

---

## 8. Antisipasi Pertanyaan Dosen & Cara Menjawabnya

1. **Tanya:** *"Kenapa pakai React + Tailwind, bukan HTML/CSS biasa?"*
   - **Jawab:** *"Karena SWARA punya banyak fitur interaktif seperti feed, chat real-time, dan audio room. Dengan React, tampilan dibagi menjadi komponen kecil yang bisa dipakai ulang seperti `PostCard` dan `Button`. Dengan Tailwind, desain konsisten dan responsif (HP maupun desktop) bisa dibuat jauh lebih cepat."*

2. **Tanya:** *"Bagaimana tampilan frontend ini menyesuaikan layar HP dan laptop?"*
   - **Jawab:** *"Kami menggunakan breakpoint responsif di `AppShell.tsx`. Di layar besar (`lg`/`xl`) tampil sidebar kiri dan panel kanan, sedangkan di layar kecil sidebar disembunyikan dan diganti dengan header atas serta navigasi bawah (`MobileBottomNav`), lalu grid kartu menyesuaikan dari 3 kolom menjadi 2 atau 1 kolom."*

3. **Tanya:** *"Bagaimana cara frontend berkomunikasi dengan backend?"*
   - **Jawab:** *"Melalui file `api-client.ts` menggunakan Axios yang otomatis menyisipkan token login user ke setiap permintaan data, dan `socket-client.ts` untuk jalur real-time pesan dan notifikasi. Jadi jika user belum login, `AuthGuards.tsx` otomatis mengarahkan ke halaman Login."*

4. **Tanya:** *"Apa perbedaan halaman Report Center dengan fitur lapor postingan?"*
   - **Jawab:** *"Lapor postingan di `PostCard` masuk ke antrian moderasi konten sosial (`AdminDashboardPage`) untuk ditinjau Moderator. Sedangkan `Report Center` adalah kanal laporan privat masalah kampus (seperti fasilitas atau keamanan) yang hanya bisa diakses pelapor dan Super Admin."*
