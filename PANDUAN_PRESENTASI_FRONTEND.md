# Panduan Lengkap Presentasi Frontend Project SWARA

> **Judul Project:** SWARA (*Student's Web for Aspiration, Reports & Activities*) — *"One Campus, Many Voices."*  
> **Target Pembaca:** Presenter bagian **Frontend** (disusun ramah pemula, mulai dari dasar JavaScript/React sampai integrasi Backend, Socket.IO, MinIO, dan LiveKit).

---

## Daftar Isi

1. [Gambaran Besar Project SWARA](#1-gambaran-besar-project-swara)
2. [Bekal Wajib dari Nol: Basic JS, TypeScript, & React untuk Pemula](#2-bekal-wajib-dari-nol-basic-js-typescript--react-untuk-pemula)
3. [Start Desainnya Dari Mana & Bagaimana?](#3-start-desainnya-dari-mana--bagaimana)
4. [Bagaimana Frontend Menampilkan Hasil Backend & Mengelola State](#4-bagaimana-frontend-menampilkan-hasil-backend--mengelola-state)
5. [Sistem Upload Media (MinIO / S3 Presigned URL)](#5-sistem-upload-media-minio--s3-presigned-url)
6. [Komunikasi Real-Time dengan Socket.IO (Chat, Notifikasi, Status Online)](#6-komunikasi-real-time-dengan-socketio-chat-notifikasi-status-online)
7. [Bedah Lengkap Bagian LiveKit (Live Audio Room)](#7-bedah-lengkap-bagian-livekit-live-audio-room)
8. [Role & Hak Akses (RBAC) di Tampilan Frontend](#8-role--hak-akses-rbac-di-tampilan-frontend)
9. [Peta Lengkap Halaman Frontend & Koneksi ke Backend](#9-peta-lengkap-halaman-frontend--koneksi-ke-backend)
10. [Panduan Presentasi Besok & Simulasi Tanya-Jawab Dosen](#10-panduan-presentasi-besok--simulasi-tanya-jawab-dosen)

---

## 1. Gambaran Besar Project SWARA

### Apa itu SWARA?
**SWARA** adalah platform komunitas digital independen untuk mahasiswa UKSW yang menggabungkan **6 kebutuhan utama mahasiswa** dalam satu aplikasi web:
1. **Social Feed** (berbagi postingan teks/foto/video, like, komentar bertingkat, repost, simpan postingan).
2. **Direct Message (DM)** (chat pribadi 1-lawan-1 secara real-time, status terbaca, sedang mengetik, status online).
3. **Live Room** (ruang diskusi suara/audio langsung mirip Twitter Spaces / Clubhouse menggunakan **LiveKit WebRTC**).
4. **Groups / Community** (komunitas minat mahasiswa, publik atau privat dengan persetujuan admin grup).
5. **Report Center** (saluran pelaporan privat masalah kampus lengkap dengan bukti lampiran & pelacakan status).
6. **UKSW Information + Notification Center + Admin/Moderation Dashboard**.

### Arsitektur Keseluruhan (Frontend ↔ Backend ↔ Infrastruktur)

Secara arsitektur, project SWARA dipisah menjadi **2 aplikasi utama** dan **3 layanan pendukung (Docker)**:

```text
+-----------------------------------------------------------------------+
|                         BROWSER USER (FRONTEND)                       |
|  React 18 + TypeScript + Tailwind CSS v4 + Vite                       |
|  - React Router (pindah halaman tanpa reload)                         |
|  - Zustand (menyimpan sesi login/token di memori)                     |
|  - TanStack Query (mengambil, menyimpan cache, & refresh data API)    |
|  - Axios (kurir HTTP ke REST API backend)                             |
|  - Socket.IO Client (jalur pesan & notifikasi real-time)              |
|  - LiveKit Client React (jalur audio WebRTC langsung)                 |
+---------+--------------------+---------------------+------------------+
          |                    |                     |
          | HTTP/REST JSON     | WebSocket           | WebRTC Audio
          | (/api/v1/*)        | (Socket.IO)         | + Presigned PUT
          v                    v                     |
+-----------------------------------------+          |
|       BACKEND (Node.js + Express)       |          |
|  Pola: Modular Monolith (8 modul)       |          |
|  - Auth & Users, Feed, Messaging,       |          |
|    Community, Live Room, Report,        |          |
|    Information, Notification            |          |
+----+----------------+-------------------+          |
     |                |                              |
     v                v                              v
+----------+   +--------------+             +------------------+
|PostgreSQL|   |   MinIO      | <-----------+  (Upload file    |
| (Prisma) |   | (S3 Storage) |             |   langsung ke S3)|
+----------+   +--------------+             +------------------+
                      ^
                      | (Room & Token Management via livekit-server-sdk)
               +------+-------+
               |LiveKit Server| <==== Audio Stream ====> Browser User Lain
               | (WebRTC SFU) |
               +--------------+
```

**Kalimat kunci untuk dosen:**
> *"Frontend SWARA dibangun sebagai **Single Page Application (SPA)** menggunakan **React + TypeScript + Vite**. Frontend tidak berhubungan langsung dengan database PostgreSQL; seluruh data diambil dan dikirim melalui **REST API `/api/v1`** (Axios + TanStack Query), interaksi chat & notifikasi berjalan real-time melalui **Socket.IO**, upload file langsung ke **MinIO** memakai *Presigned URL*, dan komunikasi suara langsung pada fitur Live Room ditangani oleh **LiveKit (WebRTC SFU)**."*

---

## 2. Bekal Wajib dari Nol: Basic JS, TypeScript, & React untuk Pemula

Bagian ini khusus disiapkan agar kamu paham membaca dan menjelaskan kode di folder `frontend/src/` tanpa bingung istilah JavaScript.

### A. HTML, CSS, JavaScript, TypeScript, & JSX (`.tsx`)
Bayangkan membangun sebuah rumah:
- **HTML** = kerangka/struktur bangunan (tembok, pintu, jendela). Di SWARA hanya ada 1 file HTML utama: `frontend/index.html` yang berisi `<div id="root"></div>`. Seluruh tampilan web nantinya disuntikkan ke dalam `div#root` ini oleh React.
- **CSS / Tailwind CSS** = cat, warna, ukuran, jarak, tata letak. Alih-alih menulis file CSS terpisah yang panjang, SWARA memakai **Tailwind CSS v4** (menulis aturan gaya langsung di `className`, contoh: `bg-surface rounded-2xl p-5` artinya latar putih, sudut membulat besar, padding dalam 20px).
- **JavaScript (JS)** = listrik & otak interaktif rumah (kalau tombol diklik apa yang terjadi, bagaimana mengambil data dari server).
- **TypeScript (`.ts`)** = versi JavaScript yang lebih aman karena punya **aturan tipe data**. Misalnya: kalau data postingan wajib punya `id` (teks) dan `likesCount` (angka), TypeScript langsung memberi peringatan error sebelum aplikasi dijalankan jika kita salah mengetik nama properti.
- **TSX (`.tsx`)** = TypeScript + JSX. **JSX** memungkinkan kita menulis tag mirip HTML (seperti `<Button>`, `<div>`, `<h1>`) langsung di dalam fungsi JavaScript/TypeScript. Semua komponen UI React berekstensi `.tsx`.

### B. 8 Konsep Dasar JavaScript/TypeScript yang Sering Muncul di Kodingan SWARA

#### 1. `import` dan `export` (Meminjam & Membagikan Kode Antar File)
File kode di frontend dipecah kecil-kecil supaya rapi.
- `export function Button(...)` → file `Button.tsx` mengizinkan file lain memakai komponen `Button`.
- `import { Button } from '../../components/ui/Button'` → file halaman meminjam `Button` untuk ditampilkan.

#### 2. Variabel (`const` vs `let`)
- `const` = kotak penyimpanan nilai yang **tidak diganti ulang** isinya (paling sering dipakai di project ini). Contoh: `const API_BASE_URL = ...`
- `let` = kotak penyimpanan nilai yang **boleh diubah** isinya nanti. Contoh di `api-client.ts`: `let refreshPromise: Promise<string | null> | null = null;`.

#### 3. Object `{ ... }` dan Array `[ ... ]`
- **Object** = satu paket data berpasangan kunci-nilai. Contoh data user di `auth.store.ts`:
  ```ts
  { id: '123', username: 'andika.fti', fullName: 'Andika', role: 'STUDENT' }
  ```
- **Array** = daftar berurutan. Contoh daftar menu di `LeftSidebar.tsx`:
  ```ts
  const NAV_ITEMS = [ { to: '/', label: 'Home' }, { to: '/explore', label: 'Explore' }, ... ];
  ```
- Untuk menampilkan semua isi array menjadi tampilan UI, React memakai `.map(...)`, misalnya:
  `posts.map((post) => <PostCard key={post.id} post={post} />)` → artinya *"Untuk setiap item `post` di dalam daftar `posts`, buatkan satu kartu `PostCard`."*

#### 4. `interface` dan `type` (Cetakan / Kontrak Bentuk Data TypeScript)
TypeScript tidak ikut berjalan di browser; ia hanya bertugas memeriksa saat proses coding/build.
Contoh di `frontend/src/features/feed/feed.api.ts`:
```ts
export interface PostItem {
  id: string;
  content: string;
  likesCount: number;
  isLikedByMe: boolean;
}
```
Artinya: *"Setiap data postingan yang datang dari backend dijamin punya `id` berupa teks, `content` berupa teks, `likesCount` berupa angka, dan `isLikedByMe` berupa benar/salah (`boolean`)."*

#### 5. Function & Arrow Function `() => {}`
Cara membuat fungsi di JS modern:
- Cara klasik: `function LoginPage() { ... }`
- Cara ringkas (*arrow function*): `const onNotification = () => { ... }`

#### 6. `async` / `await` dan `Promise` (Menunggu Jawaban dari Backend)
Mengambil data dari server backend lewat internet butuh waktu (tidak instan). JavaScript tidak boleh membekukan layar selama menunggu server membalas.
- Fungsi yang butuh waktu menunggu diberi tanda `async`.
- Kata `await` artinya: *"Tunggu dulu sampai server selesai membalas, baru lanjut ke baris berikutnya."*
- Hasil sementara sebelum balasan datang disebut `Promise`.
Contoh nyata di `auth.api.ts`:
```ts
async login(payload: LoginPayload): Promise<AuthResponse> {
  const res = await apiClient.post<{ data: AuthResponse }>('/auth/login', payload);
  return res.data.data;
}
```

#### 7. JSON (Bahasa Pertukaran Data Frontend ↔ Backend)
Saat frontend dan backend berkomunikasi lewat REST API, data dikirim dalam format teks terstruktur bernama **JSON** (JavaScript Object Notation), misalnya:
```json
{
  "data": {
    "accessToken": "eyJhbGci...",
    "user": { "username": "andika", "role": "STUDENT" }
  }
}
```
Axios otomatis mengubah teks JSON dari backend menjadi Object JavaScript siap pakai di `res.data`.

#### 8. Konsep Inti React: Component, Props, `useState`, & `useEffect`
- **Component:** Potongan tampilan mandiri yang bisa dipakai ulang (contoh: `PostCard`, `Avatar`, `Button`).
- **Props:** Data yang dikirim dari komponen induk ke komponen anak. Contoh: `<Avatar name={user.fullName} size="md" />` (`name` dan `size` adalah props).
- **State (`useState`):** Memori lokal di dalam satu komponen yang kalau berubah nilainya, tampilan layar otomatis digambar ulang (*re-render*). Contoh di `LoginPage.tsx`: `const [identifier, setIdentifier] = useState('')` menyimpan ketikan email/username user.
- **Effect (`useEffect`):** Kode yang dijalankan otomatis saat komponen baru muncul atau saat nilai tertentu berubah. Contoh di `AppProviders` (`providers.tsx`): saat aplikasi baru dibuka, `useEffect` otomatis mengecek sesi login; saat `accessToken` ada, `useEffect` otomatis menghubungkan Socket.IO.

---

## 3. Start Desainnya Dari Mana & Bagaimana?

Kalau dosen bertanya: **"Bagaimana tim frontend memulai perancangan desain antarmuka (UI/UX) project ini?"**, urutannya jelas dan sistematis dari lapisan paling dasar ke paling atas:

### Langkah 1: Konsep & Prinsip UI/UX (`README.md` & `docs/design/ui-ux-guidelines.md`)
Konsep utama SWARA adalah **"Simple. Elegant. Intuitive."** dengan inspirasi dari media sosial modern berbasis teks/diskusi seperti **Threads**:
- **Minimalist & Whitespace Lega:** Fokus pada keterbacaan tulisan dan diskusi mahasiswa, bukan penuh warna mencolok.
- **Consistency:** Tombol, kartu, avatar, dan badge punya bentuk seragam di seluruh halaman.
- **Clarity & Privacy First:** Fitur sensitif seperti **Report Center** diberi penanda privasi eksplisit (banner gembok bahwa laporan hanya bisa dilihat pelapor dan `SUPER_ADMIN`).
- **Responsive Design:** Nyaman dipakai di layar laptop/desktop maupun HP mahasiswa.

### Langkah 2: Menentukan Design Tokens (Warna & Tipografi)
Ada catatan teknis penting yang bagus untuk dijelaskan saat presentasi:
- Pada tahap dokumen perencanaan awal (`README.md` & `docs/design/ui-ux-guidelines.md`), palet warna direncanakan memakai *Deep Navy* (`#172554`) dan *Soft Blue* (`#DBEAFE`).
- Pada saat implementasi final frontend di `frontend/src/index.css` dan `frontend/index.html`, tim menyempurnakan tampilan menjadi gaya **Editorial Minimalis High-Contrast** agar lebih modern, bersih, dan nyaman dibaca lama:
  - **Tipografi:** Google Font **`Plus Jakarta Sans`** (dimuat di `frontend/index.html` baris 9–12, lalu didaftarkan ke `--font-sans` dan `--font-heading` di `frontend/src/index.css`).
  - **Warna Utama & Latar (`frontend/src/index.css`):**
    - `--color-primary`: `#111111` (Hitam pekat — tombol utama, aksen aktif)
    - `--color-secondary`: `#F4F4F5` (Abu sangat muda — tombol sekunder & menu aktif)
    - `--color-background`: `#FAFAFA` (Off-white — latar belakang halaman)
    - `--color-surface`: `#FFFFFF` (Putih bersih — kartu post, sidebar, modal)
    - `--color-text-primary`: `#111111` dan `--color-text-secondary`: `#71717A`
    - `--color-border`: `#E5E7EB` (Garis pemisah halus)
  - **Warna Aksen Semantik (hanya dipakai saat bermakna):**
    - Kuning lembut (`#FEF08A` / teks `#713F12`): badge notifikasi, status menunggu/review, room privat.
    - Hijau mint (`#DCFCE7` / teks `#166534`): indikator **Live Room aktif**, status laporan **Resolved**, status publik.
    - Merah lembut (`#FEE2E2` / teks `#DC2626`): pesan error, tombol berbahaya (`danger` / Keluar / Hapus / Kick).

### Langkah 3: Membangun Komponen UI Primitif (`frontend/src/components/ui/`)
Sebelum membuat halaman-halaman besar, dibuat dulu "batu bata" dasar yang dipakai di semua fitur agar tampilan konsisten:
1. **`Card.tsx`**: Wadah kotak putih (`bg-surface rounded-2xl border border-border p-5`).
2. **`Button.tsx`**: Tombol seragam dengan 5 variasi (`primary`, `secondary`, `outline`, `ghost`, `danger`) dan 3 ukuran (`sm`, `md`, `lg`), lengkap dengan efek hover dan state `disabled`.
3. **`Badge.tsx`**: Label status kecil (`default`, `secondary`, `success`, `warning`, `danger`, `dark`).
4. **`Avatar.tsx`**: Foto profil bulat (`xs`, `sm`, `md`, `lg`). Pintarnya, jika user belum punya `avatarUrl`, komponen otomatis mengambil **2 huruf inisial nama** (contoh: *"Andika Pratama"* → `AP`).

### Langkah 4: Merancang Kerangka Layout Responsif (`frontend/src/components/layout/AppShell.tsx`)
Semua halaman setelah login dibungkus oleh `AppShell.tsx`. Tata letaknya beradaptasi otomatis antara Desktop dan Mobile:

```text
+-------------------------------------------------------------------------+
| DESKTOP (lebar >= 1024px / lg, max-width 1380px terpusat)               |
+---------------+-----------------------------------+---------------------+
| LeftSidebar   | Main Content (<Outlet />)         | RightPanel          |
| (w-60 / 240px)| - max-w-2xl jika ada RightPanel   | (w-80 / 320px)      |
| sticky        | - max-w-5xl di halaman lain       | muncul hanya di     |
|               |                                   | '/' & '/posts/:id'  |
| - Logo SWARA  | - Feed / Explore / Chat /         |                     |
| - 10 Menu Nav |   Live Room / Groups / Reports /  | - Live Room Aktif   |
| - Menu Admin  |   Information / Profile / Admin   | - Komunitas Populer |
|   (jika role) |                                   |   (+ tombol Gabung) |
| - Tombol      |                                   | - Disclaimer UKSW   |
|   "Buat Post" |                                   |                     |
+---------------+-----------------------------------+---------------------+

+---------------------------------------------------+
| MOBILE / TABLET (< 1024px)                        |
+---------------------------------------------------+
| Sticky Header: Logo SWARA + Admin/DM/Notif/Setting|
+---------------------------------------------------+
| Main Content (1 kolom penuh, padding bawah 24)    |
+---------------------------------------------------+
| MobileBottomNav (fixed di bawah, h-16):           |
| Home | Explore | Live | Groups | Reports          |
+---------------------------------------------------+
```

Detail cerdas di layout ini:
- **`LeftSidebar.tsx`** langsung terhubung ke backend menggunakan React Query untuk menampilkan:
  - **Badge jumlah pesan belum dibaca** di menu `Messages`.
  - **Badge kuning jumlah notifikasi belum dibaca** di menu `Notifications`.
  - **Titik hijau berkedip/solid (`#16A34A`)** di menu `Live Room` jika sedang ada room yang live (polling tiap 30 detik).
- **`RightPanel.tsx`** hanya muncul pada layar `xl` ke atas dan khusus pada halaman beranda (`/` dan `/posts/:id`) agar halaman yang butuh ruang lebar (seperti chat 2 kolom `MessagesPage`, grid peserta `LiveRoomSessionPage`, atau tabel `AdminDashboardPage`) punya lebar maksimal `max-w-5xl`.

### Langkah 5: Routing & Penjaga Halaman (`router.tsx` & `AuthGuards.tsx`)
Entry point aplikasi dimulai berurutan:
1. `frontend/src/main.tsx` → memasang `<App />` ke `<div id="root">`.
2. `frontend/src/App.tsx` → membungkus `<RouterProvider router={router} />` di dalam `<AppProviders>`.
3. `frontend/src/app/router.tsx` → membagi seluruh rute menjadi 2 kelompok:
   - **`GuestRoute`** (khusus yang belum login): `/login`, `/register`. Jika sudah login, otomatis dilempar ke `/`.
   - **`ProtectedRoute`** (wajib login): membungkus `<AppShell />` beserta seluruh rute fitur (`/`, `/posts/:id`, `/explore`, `/messages`, `/live-room`, `/live-room/:id`, `/groups`, `/groups/:slug`, `/reports`, `/reports/:id`, `/information`, `/information/:slug`, `/notifications`, `/profile`, `/settings`, `/users/:username`, `/admin`). Jika belum login, otomatis diarahkan ke `/login`.

---

## 4. Bagaimana Frontend Menampilkan Hasil Backend & Mengelola State

Ini adalah bagian inti yang menghubungkan pekerjaan Frontend dan Backend. Ada **4 mekanisme utama** di folder `frontend/src/`:

### 4.1. Pemisahan State: Client State (`Zustand`) vs Server State (`TanStack Query`)
Frontend SWARA sengaja tidak mencampur semua data dalam satu tempat:
1. **Client State (`frontend/src/stores/auth.store.ts` memakai Zustand):**
   Hanya menyimpan status sesi user saat ini di memori browser (RAM):
   - `accessToken`: token JWT pendek untuk izin request API.
   - `user`: data ringkas user (`id`, `username`, `fullName`, `role`, `avatarUrl`).
   - `isBootstrapping`: penanda apakah aplikasi masih mengecek sesi awal saat web pertama kali di-refresh.
   > **Keamanan Penting:** `accessToken` **tidak disimpan di `localStorage`** agar tidak bisa dicuri oleh script berbahaya (proteksi XSS). Lalu bagaimana kalau halaman di-refresh (`F5`)? Jawabannya ada di mekanisme *Refresh Token Cookie* di bawah.

2. **Server State (`frontend/src/app/query-client.ts` memakai TanStack Query):**
   Semua data dari backend (daftar post, komentar, daftar grup, daftar room, laporan, artikel, notifikasi, chat) dikelola oleh **TanStack Query** (`staleTime: 30_000` = data dianggap segar selama 30 detik, `retry: 1`, `refetchOnWindowFocus: false`).
   Keuntungannya saat dijelaskan ke dosen:
   - **Caching otomatis:** Pindah dari Home ke Explore lalu balik ke Home terasa instan karena data tersimpan di cache.
   - **Loading & Error State rapi:** Tiap halaman punya `isLoading` (menampilkan *skeleton abu-abu berkedip* `animate-pulse`, bukan layar putih kosong) dan `isError` (menampilkan tombol *Coba Lagi*).
   - **Auto-refresh terarah:** Setelah user melakukan aksi (seperti klik *Like*, kirim post, buat room), cukup memanggil `queryClient.invalidateQueries(...)` maka daftar data di layar otomatis mengambil versi terbaru dari backend.

### 4.2. Kurir HTTP & Auto-Refresh Token (`frontend/src/lib/api-client.ts`)
Semua request REST API menuju ke `VITE_API_BASE_URL` (default: `http://localhost:4000/api/v1`) dengan `withCredentials: true` (wajib agar cookie HttpOnly ikut terkirim ke backend).

Di dalam `api-client.ts` terdapat **2 Axios Interceptor** (penjaga pintu keluar-masuk request):
1. **Request Interceptor (Sebelum request berangkat ke backend):**
   Mengambil `accessToken` dari `useAuthStore` dan otomatis menempelkannya ke header:
   `Authorization: Bearer <accessToken>`.
2. **Response Interceptor (Saat balasan dari backend datang):**
   Jika backend membalas status **`401 Unauthorized`** (artinya `accessToken` habis masa berlakunya) pada rute non-auth:
   - Frontend memanggil `refreshAccessTokenOnce()` yang menembak `POST /api/v1/auth/refresh` (menggunakan `HttpOnly` refresh token cookie).
   - Variabel `refreshPromise` memastikan jika ada 5 API dipanggil bersamaan saat token expired, request refresh **hanya dikirim 1 kali saja** (mencegah *race condition*).
   - Jika refresh berhasil, `accessToken` baru disimpan di Zustand dan request awal yang sempat gagal otomatis **diulang kembali (`_retry = true`)** tanpa user sadar atau terlempar ke halaman login!
   - Saat web pertama kali dibuka/di-refresh, `AppProviders` (`frontend/src/app/providers.tsx`) juga langsung menjalankan `refreshAccessTokenOnce()` selama `isBootstrapping === true`.

### 4.3. Pola Lapisan API Per Fitur (`*.api.ts`)
Agar kode tampilan UI (`.tsx`) tidak berantakan oleh URL endpoint, setiap fitur punya file `*.api.ts` sendiri (contoh: `feed.api.ts`, `groups.api.ts`, `reports.api.ts`, `live-room.api.ts`, `messages.api.ts`, `information.api.ts`, `notifications.api.ts`, `profile.api.ts`, `admin.api.ts`).

**Contoh alur nyata menampilkan Feed dari Backend (`HomeFeedPage.tsx` ↔ `feed.api.ts` ↔ Backend `feed` module):**
1. Di `HomeFeedPage.tsx`, `useInfiniteQuery` memanggil `feedApi.getPosts({ cursor: pageParam, limit: 20 })`.
2. `feed.api.ts` mengirim `GET http://localhost:4000/api/v1/posts?limit=20`.
3. Backend Express memvalidasi token (`authenticate`), mengambil postingan dari PostgreSQL lewat Prisma (lengkap dengan info `author`, `group`, `repostOf`, `media`, `isLikedByMe`, `isSavedByMe`), lalu membalas JSON dengan format `{ data: PostItem[], meta: { nextCursor, hasMore } }`.
4. `HomeFeedPage.tsx` memetakan (`map`) array `posts` menjadi komponen `<PostCard key={post.id} post={post} />`.
5. Saat user menekan tombol "Muat Lebih Banyak" (atau scroll pagination), `nextCursor` dipakai untuk mengambil halaman postingan berikutnya secara efisien (*cursor-based pagination*).
6. Saat user menekan tombol **Like** di `PostCard.tsx`, `likeMutation` mengirim `POST /api/v1/posts/:id/like`, lalu memanggil `invalidateQueries({ queryKey: ['posts'] })` sehingga angka like dan ikon hati langsung diperbarui dari server.

---

## 5. Sistem Upload Media (MinIO / S3 Presigned URL)

File foto, video, avatar, lampiran DM, dan bukti laporan **tidak dikirim melalui server Express**, karena file berukuran besar (hingga 50 MB untuk video post) akan membebani server backend.

Frontend menggunakan alur **2 Langkah Direct-to-Storage** yang ada di `frontend/src/lib/media.api.ts` (`uploadFileToStorage`):

```text
[Browser / Frontend]          [Backend Express]           [MinIO S3 Storage]
        |                             |                           |
        | 1. POST /media/presigned-url|                           |
        |   {purpose, mimeType, size} |                           |
        +---------------------------->|                           |
        |                             | Cek validasi MIME & size  |
        |   2. Balas {uploadUrl,      | Minta URL sementara ke S3 |
        |      fileKey, publicUrl}    |                           |
        |<----------------------------+                           |
        |                                                         |
        | 3. HTTP PUT langsung file biner ke uploadUrl            |
        +-------------------------------------------------------->|
        |                                                         |
        | 4. Simpan metadata (publicUrl / fileKey) ke POST /posts |
        |    atau POST /reports                                   |
        +---------------------------->|                           |
```

**Detail penting per jenis upload (`backend/src/shared/storage/media.routes.ts`):**
- `AVATAR` & `ARTICLE`: maks 5 MB (JPEG, PNG, WebP) → menggunakan `publicUrl`.
- `POST`: maks 50 MB (JPEG, PNG, WebP, MP4, WebM) → dipakai di `PostComposer.tsx` (maksimal 4 media per post).
- `DM`: maks 25 MB (Gambar, Video MP4, PDF) → dipakai di `MessagesPage.tsx`.
- `REPORT_EVIDENCE`: maks 10 MB (Gambar, Video MP4, PDF) → dipakai di `ReportsPage.tsx` (maksimal 5 file).
  > **Perhatikan bedanya:** Untuk `POST`, frontend menyimpan `publicUrl` agar bisa dilihat semua mahasiswa. Untuk `REPORT_EVIDENCE`, frontend hanya mengirim `fileKey` yang bersifat **privat**; nanti saat pelapor atau `SUPER_ADMIN` membuka `ReportDetailPage`, barulah backend menerbitkan `signedUrl` sementara agar bukti rahasia tidak bisa diakses sembarang orang lewat link publik!

---

## 6. Komunikasi Real-Time dengan Socket.IO (Chat, Notifikasi, Status Online)

Berbeda dengan REST API (di mana frontend harus bertanya dulu baru dijawab), **Socket.IO** membuka jalur dua arah (*WebSocket*) sehingga backend bisa langsung "mendorong" (*push*) pembaruan ke browser kapan saja.

### A. Siklus Koneksi Global (`frontend/src/lib/socket-client.ts` & `frontend/src/app/providers.tsx`)
1. Saat user berhasil login (atau refresh sesi) dan `accessToken` tersedia di Zustand, `AppProviders` memanggil `connectSocket(accessToken)`.
2. `socket-client.ts` menghubungkan diri ke `VITE_SOCKET_URL` (default `http://localhost:4000`) dengan membawa token di `auth: { token: accessToken }`.
3. Di sisi backend (`backend/src/shared/socket/socket-server.ts`), middleware Socket.IO memverifikasi JWT tersebut. Jika valid, backend otomatis memasukkan socket user ke ruang pribadinya (`user:<userId>`) dan mencatat status online via `presenceTracker`.
4. `AppProviders` mendengarkan **3 event global**:
   - `notification:new` → me-refresh query `['notifications']` (angka badge kuning di sidebar langsung bertambah!).
   - `dm:new` → me-refresh query `['conversations']` (angka badge pesan di sidebar & daftar chat langsung naik!).
   - `presence:update` → me-refresh status online/offline lawan bicara di daftar percakapan.
5. Saat user logout (`accessToken` jadi `null`), `AppProviders` memanggil `disconnectSocket()`.

### B. Alur Real-Time di Halaman Direct Message (`frontend/src/features/messages/MessagesPage.tsx`)
Ketika user memilih sebuah percakapan (`selectedId`):
1. Frontend mengirim `socket.emit('conversation:join', { conversationId })` agar masuk ke ruang chat spesifik (`conversation:<id>` di backend `messaging.socket.ts`), sekaligus mengirim `dm:read` dan `messagesApi.markAsRead` untuk menandai pesan sudah dibaca.
2. Saat mengetik pesan, frontend mengirim `dm:typing` (`isTyping: true/false`) sehingga muncul indikator *"sedang mengetik..."* di layar lawan bicara.
3. Saat mengirim pesan, frontend mengirim `socket.emit('dm:send', { conversationId, content, mediaUrl, mediaType, tempId }, ackCallback)`.
4. Backend menyimpan pesan ke PostgreSQL, lalu memancarkan `dm:new` ke kedua peserta. Ketika penerima membuka chat, `dm:read` dipancarkan balik sehingga ikon centang pesan pengirim berubah (terkirim → terbaca).

---

## 7. Bedah Lengkap Bagian LiveKit (Live Audio Room)

Ini adalah salah satu bagian teknis paling menarik untuk dipresentasikan ke dosen.

### Kenapa Pakai LiveKit, Bukan Socket.IO Biasa?
Socket.IO dirancang untuk pesan teks/JSON ringan, bukan streaming suara latensi rendah untuk banyak peserta sekaligus. **LiveKit** adalah server **WebRTC SFU (*Selective Forwarding Unit*)**:
- Setiap pembicara mengirim 1 aliran suara ke LiveKit Server.
- LiveKit Server meneruskan suara tersebut ke puluhan pendengar secara efisien dan real-time (latensi sangat rendah), lengkap dengan deteksi siapa yang sedang berbicara (*Active Speaker Detection*) dan kontrol izin mikrofon dari server.

### 3 Komponen yang Bekerja Bersama di Fitur Live Room
1. **Frontend (`frontend/src/features/live-room/`):**
   - `LiveRoomsPage.tsx` (halaman daftar room & buat room)
   - `LiveRoomSessionPage.tsx` (halaman di dalam ruang audio)
   - `live-room.api.ts` (API client REST ke backend)
   - Library: `@livekit/components-react` & `livekit-client`
2. **Backend (`backend/src/config/livekit.ts` & `backend/src/modules/live-room/`):**
   - Menyimpan metadata room & daftar peserta di PostgreSQL.
   - Berkomunikasi dengan LiveKit Server memakai `livekit-server-sdk` (`RoomServiceClient`, `AccessToken`, `WebhookReceiver`).
3. **LiveKit Server (`docker-compose.yml`):**
   - Container Docker `livekit/livekit-server` berjalan pada port `7880` (WebSocket/HTTP signaling), `7881`, dan `7882/udp` (media audio WebRTC).

### Alur Lengkap LiveKit dari Awal Sampai Sesi Berakhir

#### Tahap 1: Melihat Daftar & Membuat / Masuk Room (`LiveRoomsPage.tsx`)
- Halaman mengambil daftar room aktif melalui `GET /api/v1/live-rooms` dengan `refetchInterval: 10_000` (otomatis refresh tiap 10 detik).
- User bisa klik **"Buat Room"**:
  - Mengisi judul, deskripsi opsional, dan visibilitas: `PUBLIC` atau `PRIVATE` (wajib mengisi `accessCode` min. 4 karakter).
  - Frontend memanggil `POST /api/v1/live-rooms`.
  - Di backend (`liveRoomService.createRoom`), kode akses di-hash dengan `bcrypt`, lalu backend memanggil `roomService.createRoom(...)` ke server LiveKit, menyimpan room ke PostgreSQL, dan mencetak **LiveKit JWT Token** (`mintLiveKitToken`) dengan hak `canPublish: true` dan `isAdmin: true`.
  - Backend membalas `{ room, livekit: { url, token } }`.
  - Frontend langsung mengarahkan user ke `/live-room/:id` sambil membawa data sesi (`navigate(..., { state: { session: data } })`).
- Jika user lain ingin bergabung ke room **Privat**, muncul modal input kode akses (atau lewat form *quick code* di kanan atas) yang memanggil `POST /api/v1/live-rooms/:id/join` dengan `{ accessCode }`. Jika benar, backend mencetak token LiveKit sesuai role-nya.

#### Tahap 2: Koneksi Audio WebRTC di Halaman Sesi (`LiveRoomSessionPage.tsx`)
Begitu masuk `/live-room/:id`:
1. **Membuka Koneksi ke LiveKit Server:**
   Frontend merender komponen `<LiveKitRoom>` dari `@livekit/components-react`:
   ```tsx
   <LiveKitRoom
     serverUrl={session.livekit.url}   // contoh: ws://localhost:7880
     token={session.livekit.token}     // JWT khusus LiveKit dari backend
     connect={true}
     audio={isHost}                    // Host langsung menyalakan audio saat masuk
     video={false}                     // SWARA fokus audio-only
     onDisconnected={() => void detailQuery.refetch()}
   >
     <RoomAudioRenderer />
     ...
   </LiveKitRoom>
   ```
   - `<LiveKitRoom>` otomatis menegosiasikan koneksi WebRTC dengan LiveKit Server.
   - `<RoomAudioRenderer />` otomatis memutar suara dari semua peserta yang mikrofonnya aktif tanpa perlu membuat tag `<audio>` manual satu per satu.

2. **Kontrol Mikrofon Sendiri (`RoomHeaderActions`):**
   - Menggunakan hook `useLocalParticipant()` dari `@livekit/components-react`.
   - Jika role user adalah `HOST` atau `SPEAKER` (`canSpeak === true`), tombol **"Aktifkan Mic" / "Bisukan Mic"** memanggil `localParticipant.setMicrophoneEnabled(!isMicrophoneEnabled)` untuk meminta izin mic browser dan mengirim/menghentikan stream audio ke LiveKit.
   - Jika role user adalah `LISTENER`, tombol mic diganti menjadi badge **"Mode Pendengar"**.

3. **Menggabungkan Data Database + Status Audio Real-Time (`ParticipantsGrid`):**
   Bagian ini sangat cerdas karena menggabungkan **2 sumber data sekaligus**:
   - **Sumber 1 — PostgreSQL (via `detailQuery` polling tiap 5 detik):** Memberi data profil lengkap (`fullName`, `avatarUrl`), `role` (`HOST`, `SPEAKER`, `LISTENER`), dan status `isMuted` di database.
   - **Sumber 2 — LiveKit Real-Time (via hook `useParticipants()`):** Memberi kondisi audio detik itu juga (`lk.isSpeaking` dan `lk.isMicrophoneEnabled`).
   - Keduanya dicocokkan menggunakan `userId` (`part.userId` === `lk.identity`).
   - **Efek visualnya di UI:** Ketika seseorang sedang berbicara (`isSpeaking === true`), kotak kartunya berubah berborder gelap dengan latar kuning lembut (`bg-[#FEFCE8]/60`) dan avatar-nya mendapat cincin hijau (`ring-2 ring-[#16A34A]`).

4. **Moderasi oleh Host (Mute, Promote/Demote, Kick, End Session):**
   Jika `isHost === true` (pembuat room atau `SUPER_ADMIN`), pada kartu peserta lain muncul 3 tombol kontrol:
   - **Mute (`VolumeX`)**: memanggil `PATCH /live-rooms/:id/participants/:userId` (`action: 'mute'`). Backend memerintahkan LiveKit SFU memutus track audio peserta (`mutePublishedTrack`) dan memperbarui database.
   - **Naik/Turunkan Role (`ArrowUpCircle`)**: memanggil action `'promoteToSpeaker'` atau `'demoteToListener'`. Backend mengubah izin LiveKit SFU (`roomService.updateParticipant` → `canPublish: true/false`) secara langsung tanpa peserta harus keluar-masuk room!
   - **Keluarkan (`UserMinus`)**: memanggil action `'kick'`. Backend memutus koneksi peserta dari LiveKit SFU (`removeParticipant`) dan menandai `leftAt` di database.
   - **Akhiri Sesi**: tombol **"Akhiri Sesi"** memanggil `POST /live-rooms/:id/end`, backend menghapus room dari LiveKit (`deleteRoom`), mengubah status di database menjadi `'ENDED'`, lalu UI otomatis menampilkan layar *"Sesi Live Room Telah Berakhir"*.

5. **Sinkronisasi Balik via Webhook (`backend/src/app.ts` & `live-room.service.ts`):**
   Jika koneksi peserta terputus tiba-tiba (tutup tab browser) atau room otomatis tutup di LiveKit, LiveKit Server mengirim webhook ke `POST /api/v1/live-rooms/webhook` (`room_finished` / `participant_left`), sehingga database PostgreSQL tetap sinkron dengan kondisi di LiveKit Server.

---

## 8. Role & Hak Akses (RBAC) di Tampilan Frontend

SWARA menerapkan **3 Global Role** (`STUDENT`, `MODERATOR`, `SUPER_ADMIN` di `auth.store.ts`) + **1 Scoped Role per grup** (`GROUP_ADMIN` di `groups.api.ts`). Di frontend, tampilan menyesuaikan otomatis (prinsip *Least Privilege*):

| Role | Yang Terlihat & Bisa Dilakukan di Frontend |
|---|---|
| **`STUDENT`** | Akses seluruh fitur sosial (Feed, Explore, Messages, Live Room, Groups, Information, Notifications, Profile, Settings), plus mengirim & memantau **laporannya sendiri** di Report Center. Tidak melihat menu `Admin`. |
| **`GROUP_ADMIN`** *(per grup)* | Di dalam `GroupDetailPage.tsx` milik grup yang dikelolanya: bisa menyetujui/menolak permintaan gabung grup privat, mempromosikan/mendemosikan/memblokir anggota grup. |
| **`MODERATOR`** | Melihat menu **`Admin`** di `LeftSidebar` & header mobile. Di `AdminDashboardPage.tsx`, hanya berhak membuka tab **Moderasi Konten** (meninjau laporan penyalahgunaan post/komentar/user dan menghapus konten melanggar). **Tidak bisa** melihat antrean Report Center privat. |
| **`SUPER_ADMIN`** | Akses penuh di `AdminDashboardPage.tsx` (tab Moderasi Konten, Antrean Report Center, Manajemen Artikel Informasi Kampus, dan Manajemen User/Role) serta tab antrean laporan di `ReportsPage.tsx`. |

> **Catatan Keamanan:** Menyembunyikan menu di frontend hanyalah untuk kenyamanan UX. Keamanan sesungguhnya tetap dijaga oleh middleware `authenticate` dan `authorize` di Backend Express.

---

## 9. Peta Lengkap Halaman Frontend & Koneksi ke Backend

Berikut peta lengkap dari `frontend/src/app/router.tsx` dan `frontend/src/features/`:

| Rute URL | File Halaman Frontend | API Client (`frontend`) | Endpoint Backend (`/api/v1/...`) | Fitur Utama yang Ditampilkan |
|---|---|---|---|---|
| `/login`, `/register` | `LoginPage.tsx`, `RegisterPage.tsx` | `auth.api.ts` | `/auth/login`, `/auth/register`, `/auth/refresh`, `/auth/logout` | Masuk pakai email/username atau daftar akun mahasiswa (opsional NIM & fakultas). |
| `/` | `HomeFeedPage.tsx`, `PostComposer.tsx`, `PostCard.tsx` | `feed.api.ts`, `groups.api.ts`, `media.api.ts` | `/posts`, `/posts/:id/like`, `/posts/:id/save`, `/media/presigned-url` | Tab *Untuk Anda* & *Mengikuti* (berdasarkan grup yang diikuti), buat post + maks 4 foto/video, like, repost, simpan, lapor konten. |
| `/posts/:id` | `PostDetailPage.tsx` | `feed.api.ts` | `/posts/:id`, `/posts/:id/comments`, `/comments/:id` | Detail postingan beserta komentar dan balasan komentar bertingkat (*nested replies*). |
| `/explore` | `ExplorePage.tsx` | `apiClient` langsung + `information.api.ts` | `/explore?q=...&type=...` | Pencarian terpadu lintas *Semua*, *Topik (Posts)*, *Komunitas*, *Pengguna*, dan *Artikel*, plus topik trending. |
| `/messages` | `MessagesPage.tsx` | `messages.api.ts`, `profile.api.ts`, `media.api.ts` + **Socket.IO** | `/conversations`, `/conversations/:id/messages`, `/users/search` | Daftar percakapan, chat 1:1 real-time, lampiran media, typing indicator, read receipt, blokir & lapor user. |
| `/live-room`, `/live-room/:id` | `LiveRoomsPage.tsx`, `LiveRoomSessionPage.tsx` | `live-room.api.ts` + **LiveKit WebRTC** | `/live-rooms`, `/live-rooms/:id/join`, `/live-rooms/:id/participants/:userId`, `/live-rooms/:id/end` | Daftar ruang audio publik/privat, buat room, masuk dengan kode akses, audio real-time WebRTC, kontrol mic & moderasi host. |
| `/groups`, `/groups/:slug` | `GroupsPage.tsx`, `GroupDetailPage.tsx` | `groups.api.ts` | `/groups`, `/groups/:slug`, `/groups/:id/join`, `/groups/:id/posts`, `/groups/:id/members` | Direktori komunitas minat, buat grup baru, gabung grup publik/privat, feed khusus grup, manajemen anggota oleh `GROUP_ADMIN`. |
| `/reports`, `/reports/:id` | `ReportsPage.tsx`, `ReportDetailPage.tsx` | `reports.api.ts`, `media.api.ts` | `/reports`, `/reports/me`, `/reports/:id`, `/reports/:id/status` | Form laporan privat (6 kategori + maks 5 bukti lampiran via `fileKey`), lacak progres (`Submitted` → `Under Review` → `In Progress` → `Resolved`) + riwayat log status. |
| `/information`, `/information/:slug` | `InformationPage.tsx`, `ArticleDetailPage.tsx` | `information.api.ts` | `/articles`, `/articles/:slug` | Portal seminar, kompetisi, pengumuman & agenda kampus lengkap dengan kategori, tanggal acara, dan sumber penyelenggara. |
| `/notifications` | `NotificationsPage.tsx` | `notifications.api.ts` + **Socket.IO** | `/notifications`, `/notifications/:id/read`, `/notifications/read-all` | Pusat notifikasi aktivitas (like, komentar, balasan, DM, info kampus, update laporan) + tandai sudah dibaca. |
| `/profile`, `/users/:username`, `/settings` | `ProfilePage.tsx`, `SettingsPage.tsx` | `profile.api.ts`, `feed.api.ts` | `/users/me`, `/users/:username`, `/users/me/saved-posts`, `/users/me/privacy`, `/users/me/blocks` | Profil mahasiswa, riwayat post, post tersimpan, edit profil/avatar, pengaturan privasi (status aktivitas & DM non-grup), daftar user diblokir. |
| `/admin` | `AdminDashboardPage.tsx` | `admin.api.ts`, `reports.api.ts`, `information.api.ts` | `/moderation/content-reports`, `/reports`, `/articles`, `/admin/users` | Panel khusus `MODERATOR` & `SUPER_ADMIN` sesuai hak akses masing-masing. |

---

## 10. Panduan Presentasi Besok & Simulasi Tanya-Jawab Dosen

### A. Susunan Alur Bicara Presentasi (5–7 Menit untuk Bagian Frontend)

1. **Pembukaan (30 detik):**
   *"Selamat pagi Bapak/Ibu Dosen. Saya akan menjelaskan bagian **Frontend** dari platform **SWARA**. Secara arsitektur, frontend kami dibangun sebagai **Single Page Application (SPA)** menggunakan **React, TypeScript, Tailwind CSS v4, dan Vite**."*
2. **Mulai dari Desain & Layout (1 menit):**
   *"Dalam merancang antarmuka, kami memegang prinsip **Simple, Elegant, Intuitive** yang terinspirasi dari media sosial diskusi modern seperti Threads. Di `index.css`, kami mendefinisikan design tokens menggunakan font `Plus Jakarta Sans`, latar netral `#FAFAFA`, kartu putih `#FFFFFF`, warna utama `#111111`, serta warna aksen semantik—kuning untuk notifikasi, hijau untuk status Live dan selesai, serta merah untuk peringatan. Komponen dasar seperti `Button`, `Card`, `Badge`, dan `Avatar` dibuat reusable di folder `components/ui`, lalu dibungkus dalam `AppShell` yang responsif: 3 kolom di desktop (Sidebar kiri, Konten utama, Panel kanan) dan 1 kolom dengan bottom navigation di mobile."*
3. **Menampilkan Data Backend & Keamanan Sesi (1.5 menit):**
   *"Frontend tidak mengakses database langsung, melainkan berkomunikasi ke Backend Express melalui REST API `/api/v1` menggunakan **Axios** dan **TanStack Query**. Untuk keamanan, **Access Token** disimpan di memori menggunakan **Zustand** (bukan di `localStorage` untuk menghindari risiko pencurian token/XSS), sementara **Refresh Token** disimpan dalam **HttpOnly Cookie**. Di `api-client.ts`, kami memasang Axios Interceptor: jika suatu saat token kedaluwarsa (`401`), frontend otomatis meminta token baru ke `/auth/refresh` lalu mengulang request-nya tanpa memaksa user login ulang. Untuk upload foto, video, dan bukti laporan, frontend memakai mekanisme **Presigned URL** agar file diunggah langsung ke **MinIO** tanpa membebani server backend."*
4. **Fitur Real-Time: Socket.IO & LiveKit (2 menit):**
   *"Untuk interaksi real-time, ada dua teknologi berbeda sesuai kebutuhannya:*
   - *Pertama, **Socket.IO** di `AppProviders` dan `MessagesPage` menangani Direct Message 1-lawan-1, indikator mengetik, tanda pesan terbaca, status online, dan pembaruan badge notifikasi secara langsung.*
   - *Kedua, untuk **Live Room** (ruang diskusi audio), kami menggunakan **LiveKit (WebRTC SFU)**. Ketika mahasiswa membuat atau masuk room, backend terlebih dahulu memverifikasi izin (termasuk kode akses terenkripsi untuk room privat) dan mencetak **LiveKit JWT Token**. Di frontend, `LiveRoomSessionPage` membungkus ruangan dengan komponen `<LiveKitRoom>` dan `<RoomAudioRenderer />` untuk memutar suara secara real-time, lalu menggabungkan data peserta dari PostgreSQL dengan status berbicara (`isSpeaking`) dari LiveKit sehingga muncul indikator ring hijau saat seseorang berbicara, serta memberi tombol moderasi langsung bagi Host (mute, jadikan speaker/listener, kick, dan akhiri sesi)."*
5. **Penutup / Transisi ke Demo (30 detik):**
   *"Seluruh tampilan juga menerapkan penyesuaian hak akses berbasis role—mulai dari Mahasiswa biasa, Admin Grup, Moderator konten, hingga Super Admin di Report Center dan Admin Dashboard. Mari kita lihat langsung alurnya pada demo aplikasi."*

---

### B. Checklist Demo Singkat (Jika Diminta Live Demo)
Pastikan urutan layanan menyala: Docker (`postgres`, `minio`, `livekit`) → Backend (`npm run dev` di port `4000`) → Frontend (`npm run dev` di port `5173`):
1. Tunjukkan halaman **Login** → masuk sebagai Mahasiswa (`STUDENT`).
2. Tunjukkan **Home Feed** (3 kolom desktop + `RightPanel` aktif) → buat post teks/gambar → tunjukkan post langsung muncul, coba klik Like & Buka Komentar.
3. Tunjukkan **Direct Message** (buka 2 browser/incognito jika memungkinkan) → kirim pesan dan lihat pesan + badge notifikasi muncul real-time tanpa refresh.
4. Tunjukkan **Live Room** → buat Room Publik/Privat → nyalakan mic → tunjukkan indikator suara & kontrol Host.
5. Tunjukkan **Report Center** → buat laporan dengan lampiran bukti → login sebagai `SUPER_ADMIN` untuk menunjukkan perbedaan menu `Admin` dan hak akses melihat antrean laporan privat.

---

### C. Bank Pertanyaan Dosen & Jawaban Siap Pakai

**1. "Kenapa pakai React + TypeScript, bukan HTML/JS biasa?"**
> *"Karena SWARA punya banyak halaman interaktif yang datanya terus berubah secara real-time (feed, chat, notifikasi, live audio). React membuat UI lebih mudah dikelola lewat komponen yang bisa dipakai ulang dan hanya memperbarui bagian layar yang datanya berubah tanpa reload halaman. Sementara TypeScript memastikan bentuk data antara API backend dan tampilan frontend selalu cocok sejak tahap penulisan kode, sehingga meminimalkan bug."*

**2. "Apa bedanya Zustand dan TanStack Query di project kalian?"**
> *"Keduanya punya tugas yang berbeda. **Zustand** (`auth.store.ts`) menyimpan state klien yang sifatnya lokal dan ringan, yaitu sesi login user (`accessToken` dan profil ringkas). Sedangkan **TanStack Query** mengelola data yang berasal dari server/backend (feed, komentar, pesan, notifikasi, daftar room), lengkap dengan fitur caching, status loading skeleton, error handling, dan auto-refresh (`invalidateQueries`)."*

**3. "Kenapa Access Token tidak disimpan di `localStorage`?"**
> *"Karena `localStorage` bisa dibaca oleh script JavaScript jika terjadi serangan XSS. Di SWARA, `accessToken` hanya disimpan di memori RAM lewat Zustand, sementara `refreshToken` disimpan di cookie berbendera `HttpOnly` yang dikelola backend. Jika halaman di-refresh, `AppProviders` otomatis memanggil `/auth/refresh` dengan cookie tersebut untuk mendapatkan `accessToken` baru secara aman."*

**4. "Bagaimana cara frontend menampilkan gambar atau mengunggah file bukti laporan?"**
> *"Frontend memakai alur **Presigned URL** di `media.api.ts`. Pertama, frontend meminta izin upload ke backend (`POST /api/v1/media/presigned-url`). Setelah backend memvalidasi tipe dan ukuran file, frontend mengunggah file langsung ke server object storage **MinIO** memakai `PUT`. Khusus bukti laporan di Report Center, file disimpan privat hanya dengan `fileKey`, lalu backend hanya memberikan `signedUrl` sementara kepada pelapor atau `SUPER_ADMIN` yang berhak."*

**5. "Kenapa untuk Live Room tidak pakai Socket.IO sekalian seperti fitur Chat?"**
> *"Socket.IO bekerja di atas protokol TCP/WebSocket yang cocok untuk teks, notifikasi, dan sinyal chat. Untuk audio real-time multi-peserta, dibutuhkan WebRTC berbasis UDP/SFU agar suara tidak patah-patah dan latensinya sangat rendah. Karena itu kami memakai **LiveKit**, sedangkan Socket.IO tetap dipakai untuk Direct Message, status mengetik, status online, dan notifikasi."*

**6. "Di LiveKit, bagaimana frontend tahu siapa yang boleh bicara dan siapa yang hanya mendengar?"**
> *"Saat user join room lewat REST API backend, backend mencetak **LiveKit JWT Token** dengan izin `canPublish: true` untuk Host/Speaker atau `false` untuk Listener, sekaligus menyimpannya di PostgreSQL. Di `LiveRoomSessionPage.tsx`, UI mengecek role peserta untuk menampilkan tombol Mic atau badge 'Mode Pendengar', sementara LiveKit Server ikut menegakkan izin tersebut di level media WebRTC. Jika Host mempromosikan Listener menjadi Speaker, backend memperbarui izin langsung ke LiveKit SFU sehingga peserta bisa langsung menyalakan mikrofon tanpa keluar dari room."*

**7. "Bagaimana cara memastikan tampilan tetap rapi di HP dan Laptop?"**
> *"Di `AppShell.tsx`, kami memakai breakpoint responsif Tailwind CSS. Di layar desktop (`lg` ke atas), navigasi berada di `LeftSidebar` dan halaman Home mendapat `RightPanel`. Di layar mobile/tablet (`< 1024px`), sidebar kiri disembunyikan dan digantikan oleh header ringkas di atas serta `MobileBottomNav` yang menempel di bawah layar dengan area sentuh minimal 44px agar nyaman ditekan jari."*

---

*Semoga presentasi besok berjalan lancar dan sukses! Kamu sudah memegang peta lengkap mulai dari dasar JS sampai arsitektur frontend SWARA secara utuh.*
