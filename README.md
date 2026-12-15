# CHAILLUBOT

Situs informasi yang mengenalkan alat AI untuk pelajar dan guru dengan bahasa yang santai. Isinya membahas tiga alat: ChatGPT, Suno AI dan QuillBot, mulai dari apa itu, paket harganya, cara memakainya, sampai siapa yang cocok memakainya.

**Demo:** [chaillubot.vercel.app](https://chaillubot.vercel.app)

![Tampilan beranda CHAILLUBOT](docs/screenshot.jpg)

## Halaman

| File | Isi |
| --- | --- |
| `index.html` | Beranda dengan carousel tren AI dan kartu tiap alat |
| `konten_chatGPT.html` | Penjelasan ChatGPT |
| `konten_suno.html` | Penjelasan Suno AI |
| `konten_quillbot.html` | Penjelasan QuillBot |
| `search.html` | Pencarian isi semua halaman, langsung di browser |
| `tentang_kami.html` | Tentang tim pembuat |

Info paket dan harga di situs ditulis pada 2024, jadi bisa sudah berubah.

## Teknologi

HTML, CSS dan JavaScript murni tanpa framework. Ikon dari Font Awesome dan font dari Google Fonts.

## Menjalankan di komputer

Tidak perlu build. Buka `index.html` langsung di browser, atau jalankan server statis sederhana dari folder ini:

```bash
npx serve .
```

## Struktur folder

```
css/            gaya per bagian (header, carousel, kartu, footer, responsive)
Assets/js/      menu, carousel, pencarian, tombol kembali ke atas, halaman Tentang Kami
Assets/img/     gambar konten (format webp)
Assets/logo/    logo ChatGPT, Suno AI, QuillBot dan CHAILLUBOT
```
