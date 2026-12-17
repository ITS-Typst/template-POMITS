# CONTEXT.md — template-POMITS

> Baseline context untuk AI/agent yang bekerja di folder ini. README.md ditujukan untuk manusia (cara pakai singkat); file ini ditujukan untuk AI — peta struktur, aturan edit, dan checklist tugas yang sering diminta, supaya tidak perlu menebak-nebak ulang tiap sesi.

## 1. Apa ini

Template [Typst](https://typst.app) untuk naskah publikasi ilmiah **Jurnal Teknik ITS (POMITS)** — format artikel jurnal dua kolom: ramping, satu bahasa, tanpa lembar pengesahan atau biodata penulis.

- Format mengacu ke berkas resmi `references/PUBLIKASI_TEKNIK.doc`.
- Kertas **A4**, margin kiri/kanan 1,65 cm, atas/bawah 1,78 cm, **dua kolom**, Times New Roman 10 pt.
- Compile pertama butuh koneksi internet sekali — Typst akan mengunduh paket `@preview/droplet` untuk drop cap di awal BAB 1.

## 2. ⚠️ Aturan paling penting (baca ini dulu)

1. **PDF di sini BUKAN berkas yang dikumpulkan ke jurnal.** Portal e-jurnal ITS (ejurnal.its.ac.id) menerima naskah dalam **.doc/.docx**, bukan PDF, dan Typst belum bisa ekspor ke .docx. Alur yang benar: tulis & cek layout di Typst (PDF untuk verifikasi margin/kolom/penomoran), lalu **salin ulang isi naskah ke `references/PUBLIKASI_TEKNIK.doc`** sebelum submit.
2. Karena itu, halaman pertama hasil compile otomatis diberi cap **"FORMAT PREVIEW ONLY"** (lihat baris `#place(...)` di `content/00-identitas.typ`). Jangan hapus baris itu kecuali diminta eksplisit — dan kalaupun diminta, jelaskan ke user bahwa itu hanya boleh dihapus kalau template ini sudah dikonfirmasi bisa dikumpulkan langsung dalam bentuk PDF.
3. `data.yaml` strukturnya flat dan sederhana: hanya `judul`, `penulis` (array), `afiliasi`, `email`.
4. `main.typ` mengatur nomor volume/no/tahun jurnal lewat parameter `#show: template.with(vol: "X", no: "Y", year: "TAHUN")` — ini bukan dari `data.yaml`, jadi kalau diminta ganti nomor volume/edisi, edit baris ini langsung di `main.typ`, bukan `data.yaml`.

## 3. Struktur direktori beranotasi

```
main.typ                       AUTO — orchestrator, jangan diubah (kecuali param vol/no/year)
data.yaml                      WAJIB EDIT — judul, penulis[], afiliasi, email
daftar-pustaka.bib             sumber sitasi BibTeX (gaya IEEE)

content/
  00-identitas.typ             judul, penulis, afiliasi, email; juga cap "FORMAT PREVIEW ONLY"
  01-abstrak.typ                WAJIB EDIT — abstrak & kata kunci, paragraf tunggal
  02-lampiran.typ                lampiran (opsional)
  03-ucapan-terima-kasih.typ      ucapan terima kasih (opsional)
  04-daftar-pustaka.typ            AUTO — otomatis dari daftar-pustaka.bib, gaya IEEE
  chapters/
    01-bab1.typ                    WAJIB EDIT — I. Pendahuluan
    02-bab2.typ                    WAJIB EDIT — II. Uraian Penelitian
    03-bab3.typ                    III. Petunjuk Tambahan — contoh gambar/tabel/persamaan,
                                    biasanya DIHAPUS ISINYA / diganti isi penelitian asli
    04-bab4.typ                    IV. Prinsip-prinsip Publikasi — teks panduan baku,
                                    cek dengan user apakah perlu dipertahankan atau diganti
    05-bab5.typ                    WAJIB EDIT — V. Kesimpulan/Ringkasan

template/                      AUTO — jangan diubah
  template.typ, lib.typ, header.typ, headings.typ, dropcap.typ

assets/                        gambar & aset visual, termasuk cap pengingat
references/
  PUBLIKASI_TEKNIK.doc          BERKAS AKHIR yang dikumpulkan — salin isi ke sini sebelum submit
  PUBLIKASI_TEKNIK.pdf          acuan visual format resmi
```

> Catatan: file `content/03-bab3.typ` dan `04-bab4.typ` di template asli berisi **teks instruksi/panduan** dari format resmi (bukan placeholder kosong) — jangan asumsikan itu konten penulis yang perlu diedit "seadanya"; konfirmasikan dulu ke user mana yang mau dihapus/diganti dan mana yang mau tetap jadi bagian penjelasan.

## 4. Skema `data.yaml`

```yaml
judul: "..."                      # satu string, tidak bilingual

penulis:
  - "Nama Penulis Pertama"
  - "Nama Penulis Kedua"
  # dst — array of string, bukan object

afiliasi: "..."
email: "..."                      # biasanya email penulis korespondensi
```

## 5. Konvensi penulisan konten

Berbeda dari template buku (tidak pakai `#gambar()`/`#kode-sumber()` helper kustom) — pakai sintaks Typst native:

```typst
= Judul Bab          // otomatis bernomor I., II., ... (level 1)
== Subbagian         // otomatis bernomor A., B., ... (level 2)

#heading(level: 1, numbering: none)[Lampiran]   // bagian tanpa nomor

#figure(
  image("../../assets/nama-gambar.png", width: 100%),
  caption: [Deskripsi gambar.],
) <label-gambar>

#figure(
  kind: table,
  caption: figure.caption(position: top)[Judul tabel],
  table(columns: (1fr, 1fr), table.header[*Kolom A*][*Kolom B*], [Baris 1], [Nilai 1]),
) <label-tabel>

$ J(U,V) = sum_(k=1)^N ... $ <eq:objective>   // persamaan bernomor otomatis, rata kanan

@kunci-sitasi   // sitasi, key dari daftar-pustaka.bib
```

Path gambar dihitung dari lokasi file `.typ` itu sendiri — dari `content/chapters/` diawali `../../assets/...` (beda rule dengan template buku yang pakai `#gambar()` relatif dari `template/`).

## 6. Urutan bagian naskah

Identitas (judul, penulis, afiliasi) → Abstrak & Kata Kunci → BAB I–V → Lampiran → Ucapan Terima Kasih → Daftar Pustaka.

Nomor halaman Arab berjalan terus dari 1, ditampilkan di running header bersama nama jurnal dan vol/no/tahun (diatur di `main.typ`, bukan per-halaman manual).

## 7. Alur kerja standar

1. Edit `data.yaml` — judul, penulis, afiliasi, email.
2. Isi `content/01-abstrak.typ` dan `content/chapters/01-bab1.typ` s.d. `05-bab5.typ`.
3. Compile untuk cek layout:
   ```bash
   typst compile main.typ      # → main.pdf, PRATINJAU FORMAT SAJA
   typst watch main.typ        # auto-compile tiap save
   ```
4. **Setelah layout fix**, salin ulang isi naskah final ke `references/PUBLIKASI_TEKNIK.doc` — itu yang dikumpulkan ke ejurnal.its.ac.id, bukan `main.pdf`.

## 8. Checklist tugas umum yang sering diminta ke AI

- **"Isi Bab I/II/V"** → edit `content/chapters/0N-babN.typ`.
- **"Ganti nomor volume/edisi jurnal"** → edit parameter `vol:`/`no:`/`year:` di baris `#show: template.with(...)` dalam `main.typ`, bukan `data.yaml`.
- **"Hapus teks instruksi di BAB III/IV"** → konfirmasi dulu ke user, karena teks itu bagian dari format panduan resmi (lihat catatan §3), bukan placeholder biasa.
- **"Compile ke PDF"** → `typst compile main.typ`, tapi **ingatkan user** PDF ini hanya untuk cek layout, bukan berkas submit.
- **"Siap submit ke jurnal"** → arahkan untuk menyalin isi ke `references/PUBLIKASI_TEKNIK.doc`, jangan sarankan upload `main.pdf` langsung.
- **"Tambah bab baru"** → buat `content/chapters/06-bab6.typ`, tambahkan `#include "content/chapters/06-bab6.typ"` di dalam blok `#columns(2)[...]` pada `main.typ`.

## 9. Batasan untuk AI

- Jangan hapus cap "FORMAT PREVIEW ONLY" di `content/00-identitas.typ` tanpa izin eksplisit dari user.
- Jangan ubah file bertanda `// AUTO` (termasuk seluruh `template/`) kecuali diminta eksplisit.
- Jangan sarankan atau lakukan submit/upload berkas ke sistem eksternal (ejurnal.its.ac.id) — itu di luar lingkup kerja di repo ini.
- Jangan commit/push tanpa diminta — ini repo git sendiri.
- Kalau ragu format resmi (margin, kolom, gaya sitasi), rujuk `references/PUBLIKASI_TEKNIK.doc`/`.pdf` sebagai sumber kebenaran, karena target akhirnya memang berkas Word itu, bukan PDF Typst.
