# Bening Abadi Transport — Website Statis (Hugo)

Repository website statis Bening Abadi Transport (sewa mobil, sewa motor,
penginapan, dan paket wisata di Yogyakarta), dibangun dengan Hugo dan tema
timer-hugo. Situs ini terpisah dari website utama
beningabaditransport.com dan di-deploy ke Netlify.

## Menjalankan lokal

Butuh Hugo (versi extended). Dari root repository:

```bash
hugo server
```

Lalu buka http://localhost:1313/

Build produksi:

```bash
hugo --minify --gc
```

Hasil build masuk ke folder `public/` dan tidak di-commit ke git.

## Struktur

- `config.toml` — judul situs, menu, banner, CTA, syarat & ketentuan
- `content/` — halaman dan artikel blog (Markdown)
- `data/` — data layanan: mobil, motor, penginapan, kontak (YAML)
- `static/` — gambar dan file statis
- `themes/timer-hugo/` — tema dan layout
- `netlify.toml` — konfigurasi deploy Netlify

## Cara mengubah isi

1. Buat branch baru dari `master`.
2. Ubah file di `content/`, `data/`, atau `config.toml`.
3. Buat pull request dan tinjau perubahannya sebelum merge.
4. Setelah merge ke `master`, Netlify men-deploy otomatis.

Catatan: harga, nomor WhatsApp, dan jam operasional di repository ini
adalah data lama dan menunggu koreksi pemilik sebelum dianggap final.
