# Wingko Ops App - Bootstrap

Tahap awal aplikasi Next.js telah disiapkan secara manual karena akses ke npm registry
membutuhkan autentikasi tambahan (error proxy 403). Struktur dasar berikut sudah tersedia:

- Next.js (App Router) dengan TypeScript
- Tailwind CSS
- Konfigurasi ESLint & Prettier
- Daftar dependencies awal (Prisma, NextAuth, TanStack Table, React Hook Form, Zod, Testing stack)

## Langkah Menjalankan (setelah akses registry tersedia)

1. **Instal dependency**

   ```bash
   pnpm install
   ```

   > Catatan: Pada lingkungan saat ini, perintah di atas gagal karena proxy 403
   > (`Proxy response (403) !== 200 when HTTP Tunneling`). Pastikan environment memiliki
   > akses ke registry npm sebelum menjalankannya.

2. **Konfigurasi environment**

   Salin `.env.example` menjadi `.env` dan isi nilai yang sesuai.

3. **Jalankan mode pengembangan**

   ```bash
   pnpm dev
   ```

4. **Lint & Testing**

   ```bash
   pnpm lint
   pnpm test
   pnpm test:ui
   ```

## Struktur Direktori

```text
wingko-app/
├── next.config.ts
├── package.json
├── postcss.config.js
├── tailwind.config.ts
├── tsconfig.json
├── src/
│   └── app/
│       ├── globals.css
│       ├── layout.tsx
│       └── page.tsx
└── public/
```

Tahap selanjutnya: integrasi Prisma schema, NextAuth, modul layanan, dan halaman laporan.
