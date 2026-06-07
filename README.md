# Desa Kepayang Frontend Admin

> Dashboard admin berbasis web untuk sistem informasi Desa Kepayang, dibangun menggunakan Next.js 15 dengan App Router, TypeScript, dan Tailwind CSS v4.

---

## Tentang Proyek

DesaKepayangFrondendAdmin adalah antarmuka admin untuk website resmi Desa Kepayang. Aplikasi ini memungkinkan admin desa mengelola seluruh konten website secara mudah — mulai dari berita, data penduduk, hingga sambutan kepala desa — melalui dashboard yang responsif dan modern.

Proyek ini terhubung langsung ke [DesaKepayangBackend](https://github.com/ElImam21/DesaKepayangBackend) melalui REST API, dengan dukungan tampilan gambar dari **Cloudinary** dan backend yang di-deploy di **Railway**.

---

## Fitur & Halaman

| Halaman | Deskripsi |
|---|---|
| **Login** | Autentikasi admin dengan JWT |
| **Dashboard** | Ringkasan dan navigasi utama |
| **Sambutan Kepala Desa** | Kelola teks sambutan dari kepala desa |
| **Berita** | CRUD berita dan pengumuman desa |
| **Visi & Misi** | Kelola visi dan misi desa |
| **Struktur Desa** | Data struktur organisasi perangkat desa |
| **RT/RW** | Data wilayah RT dan RW |
| **Data Penduduk** | Manajemen data kependudukan |
| **Info Desa** | Informasi umum desa |
| **Komentar** | Moderasi komentar dari masyarakat |

---

## Tech Stack

| Teknologi | Versi | Fungsi |
|---|---|---|
| [Next.js](https://nextjs.org) | 15.4.5 | Framework React dengan App Router |
| [React](https://react.dev) | 19.1.0 | Library UI |
| [TypeScript](https://typescriptlang.org) | ^5 | Type safety |
| [Tailwind CSS](https://tailwindcss.com) | ^4 | Styling utility-first |
| [Headless UI](https://headlessui.com) | ^2.2.7 | Komponen UI aksesibel |
| [Heroicons](https://heroicons.com) | ^2.2.0 | Ikon SVG |
| [Cloudinary](https://cloudinary.com) | — | Penyajian gambar/media |
| [Turbopack](https://turbo.build/pack) | (bawaan Next.js) | Bundler cepat untuk development |

---

## Struktur Proyek

```
desa-kepayang-frontend-admin/
├── public/           # Aset statis (favicon, gambar publik)
├── src/
│   └── app/          # App Router Next.js
│       ├── layout.tsx        # Root layout
│       ├── page.tsx          # Halaman utama / redirect
│       ├── login/            # Halaman login admin
│       ├── dashboard/        # Dashboard utama
│       ├── berita/           # Manajemen berita
│       ├── sambutan/         # Sambutan kepala desa
│       ├── visi-misi/        # Visi dan misi
│       ├── struktur/         # Struktur organisasi desa
│       ├── rtrw/             # Data RT/RW
│       ├── penduduk/         # Data penduduk
│       ├── info-desa/        # Info umum desa
│       └── komentar/         # Moderasi komentar
├── .gitignore
├── eslint.config.mjs
├── next.config.ts    # Konfigurasi Next.js (remote images, dll)
├── postcss.config.mjs
├── tsconfig.json
└── package.json
```

---

## Konfigurasi Image

Aplikasi ini dikonfigurasi untuk menerima gambar dari dua sumber eksternal:

```ts
// next.config.ts
remotePatterns: [
  {
    protocol: 'https',
    hostname: 'desakepayangbackend-production.up.railway.app',
  },
  {
    protocol: 'https',
    hostname: 'res.cloudinary.com',
  },
]
```

---

## Environment Variables

Buat file `.env.local` di root project:

```env
# URL Backend API
NEXT_PUBLIC_API_URL=https://desakepayangbackend-production.up.railway.app
```

> Sesuaikan URL jika backend dijalankan secara lokal (misal: `http://localhost:8080`).

---

## Memulai (Development)

### Prasyarat

- Node.js >= 18
- npm / yarn / pnpm
- Backend API berjalan (lokal atau Railway)

### Instalasi

```bash
# Clone repository
git clone https://github.com/ElImam21/DesaKepayangFrondendAdmin.git
cd DesaKepayangFrondendAdmin

# Install dependencies
npm install

# Buat file environment
cp .env.example .env.local
```

### Menjalankan Server Development

```bash
npm run dev
```

Server akan berjalan di [http://localhost:3000](http://localhost:3000) dengan Turbopack aktif secara otomatis.

### Build Production

```bash
npm run build
npm run start
```

> Mode production mengaktifkan `removeConsole` — semua `console.log` akan dihapus otomatis dari output build.

---

## Koneksi ke Backend

Proyek ini adalah frontend dari ekosistem Desa Kepayang. Pastikan backend API sudah berjalan sebelum menjalankan dashboard ini.

| Komponen | Repository |
|---|---|
| **Backend API** | [DesaKepayangBackend](https://github.com/ElImam21/DesaKepayangBackend) |
| **Frontend Admin** | Repo ini |

---

## Deployment

Sebagai aplikasi Next.js, proyek ini dapat di-deploy ke berbagai platform:

- **Vercel** — platform resmi Next.js, paling mudah dan gratis untuk proyek kecil
- **Railway** — support Node.js, cocok dipakai bersama backend
- **Netlify** — alternatif Vercel dengan fitur serupa
- **Docker** — containerize untuk deploy ke VPS atau cloud manapun

---

## Lisensi

Private — Hak cipta © 2026 Hakimi Junior. Semua hak dilindungi.
