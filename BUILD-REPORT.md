# BUILD REPORT — makefun-name-robot-band-01

## Kompetisi

- Slug: `u-motasimfuad-name-the-robot-band-1ffc6a74`
- Judul: "Name the Robot Band"
- Hadiah: $3 top 10, tutup 26 Nov 2026 22:55 WIB
- Repo GitHub (dibuat parent): `wayangprint/makefun-name-robot-band-01`

## Batas karakter RULES (menang atas angka tugas)

- RULES.txt kit, gate section: entri adalah **1–200 karakter** UTF-8, bukan hanya
  whitespace. Sama dengan angka brief (di bawah 200 karakter) — RULES dipakai.
- Baris entri: **99 karakter** — di dalam rentang 1–200.

## Teks entri (persis, satu baris)

> The Roomba Rhythms — their hit 'Suck It Up' spent 14 weeks stuck under the charts (and the sofa).

- Jumlah karakter: 99 (dihitung dengan `wc -m`, terverifikasi)
- sha256 entry.txt: `b2050d97c8646a460a2bad79d4d0ac1bf3da61c3ce13845ce4a3cb6c61274cb9`
- Tanpa newline di akhir file entry.txt (terverifikasi dengan `od -c`).

## Program

- `main.ts` — Node 22, stdlib saja, tanpa network/random/clock. Menulis satu baris
  ke entry.txt (hormat `MAKEFUN_OUTPUT_DIR`, fallback `/output` bila ada, kalau
  tidak di samping script) + echo ke stdout. Guard `checkLineLength` menolak
  menulis bila panjang di luar 1–200 karakter.
- Revisi (thinking_revised): setelah main.ts pertama jalan, dilakukan revisi nyata
  — struktur diubah dari konstanta BAND_NAME/SONG_LINE + `buildLine`/
  `resolveOutputDir`/`writeEntry` menjadi objek `bandBeats` +
  `assembleLine`/`checkLineLength`/`outputFolder`/`publishLine`, plus guard
  validasi panjang dan komentar baru. Bukan sekadar ganti string. Revisi
  menghasilkan byte entry.txt yang identik (sha256 sama).

## Verifikasi determinisme (2x run, setelah revisi)

- Run 1: `MAKEFUN_OUTPUT_DIR=/tmp/scratch-c node main.ts`
- Run 2: `MAKEFUN_OUTPUT_DIR=/tmp/scratch-d node main.ts`
- sha256 kedua entry.txt: `b2050d97c8646a460a2bad79d4d0ac1bf3da61c3ce13845ce4a3cb6c61274cb9`
  (identik dengan entry.txt di repo) — `cmp` mengonfirmasi byte-identik.

## Kit

- Kit: `u-motasimfuad-name-the-robot-band-1ffc6a74-kit/` (di folder kerja, tidak di-commit)
- kit.json `bundle_sha256`: `fc7d0e060cc26f1f98d5add23309d7468ef0f5719087bba0283cabcbc8e0e84c`
- sha256 tarball kit (artefak berbeda dari bundle_sha256):
  `c20147b97717459a48663761b476c854384adff99bfba662d4fd679bcfad4d24`

## Commit lokal

- Commit SHA (entry commit): `164bffdaf8df8a7f16d94f86b2ef605102d06ee0`
  (8 file: main.ts, entry.txt, README.md, LICENSE, .makefun/owner.json,
  requirements.json, BUILD-REPORT.md, prompt.txt). BUILD-REPORT.md kemudian
  diperbarui dengan SHA ini dalam commit lanjutan — lihat `git log` untuk HEAD final.

## Daftar file

- `main.ts`
- `entry.txt`
- `README.md`
- `LICENSE` (MIT, baris pertama `SPDX-License-Identifier: MIT`)
- `.makefun/owner.json` (wallet `2cy7DSBQwGoXa3w7qEr9VgtxhjLCF8KqpCRc3opcpFTt`)
- `requirements.json`
- `BUILD-REPORT.md`
- `prompt.txt`
- `bundle-staging/` (kosong)
- `parent-chats/` (kosong)
