# Sertifikat / Undangan Massal — Agent Skill

> **English:** Bulk certificate & invitation generator for AI agents: fill names from CSV into a PNG template — one PNG per person + one print-ready PDF. Instructions are in Bahasa Indonesia. Works with any AI agent that loads `SKILL.md` skill folders (Claude Code, OpenCode, and others). MIT licensed.

Skill untuk agen AI (format `SKILL.md`). Bagian dari koleksi skill **[JekDev](https://github.com/jekdev-id/JekDev)**.

## Gunanya

Skill agen AI isi nama otomatis ke template sertifikat/undangan PNG dari CSV, hasil PNG per orang + 1 PDF.

## Fitur

- Isi nama dari CSV ke template PNG
- Opsional baris kedua (mis. instansi)
- Nama panjang otomatis mengecil agar pas
- 1 PNG per orang + SEMUA_SERTIFIKAT.pdf
- Posisi, ukuran, warna, font bisa diatur

## Contoh pakai

Minta ke agen kamu, misalnya:

> Pakai template.png dan peserta.csv ini, isi nama di tengah (sekitar 52% dari atas), warna biru tua, lalu buat PDF gabungannya.

Perintah yang dijalankan agen (dari dalam folder skill):

```sh
python scripts/sertifikat_massal.py template.png peserta.csv hasil/ --kolom Nama --y 0.52 --ukuran 0.06 --warna 1F3A5F
```

Detail lengkap ada di [`SKILL.md`](SKILL.md).

## Cara pasang

Nama folder sebaiknya sama dengan nama skill (`jasa_sertifikat_massal`).

**Claude Code**

```sh
git clone https://github.com/jekdev-id/sertifikat-massal-skill.git ~/.claude/skills/jasa_sertifikat_massal
```

Untuk satu proyek saja: clone ke `.claude/skills/jasa_sertifikat_massal` di folder proyek.

**OpenCode / agen lain**

Clone atau salin folder ini ke folder skill yang dibaca agen kamu (mis. `~/.config/opencode/skills/jasa_sertifikat_massal/`, atau folder skill di pengaturan agen), lalu mulai ulang agen.

## Dependensi

- Pillow

```sh
pip install Pillow
```

## Struktur

```
jasa_sertifikat_massal/
├── LICENSE
├── README.md
├── SKILL.md
├── scripts/sertifikat_massal.py
```

## Catatan

- Ini alat bantu: selalu periksa hasilnya sebelum dipakai atau dikirim.
- Tidak memakai layanan online/API berbayar.

## Lisensi

MIT — lihat [LICENSE](LICENSE). © 2026 JekDev.

Skill lain dari JekDev: https://github.com/jekdev-id/JekDev
