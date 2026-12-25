# threads-affiliate — konteks untuk Claude

Repo ini mengelola konten akun Threads milik Intan: 2 akun yang mempromosikan produk lewat **Shopee Affiliate** (1 akun Shopee Affiliate untuk keduanya), plus 1 akun soft selling produk digital Intan sendiri (Lynk, bukan affiliate).

| Akun | Threads | Folder | Niche |
|---|---|---|---|
| Syar'i | @kianay.aqila | `accounts/syari/` | Fashion syar'i: gamis, abaya, khimar, kaos kaki, inner, outfit syar'i |
| Anak | @kenzi.abqori | `accounts/anak/` | Fashion anak, mainan, buku anak, perlengkapan bayi & balita |
| Digital | @maulidyahintan | `accounts/digital/` | Soft selling produk digital di lynk.id/maulidyahintan (coding, AI, karier frontend). Aturan: `accounts/digital/README.md` |

Ketiga akun tersambung ke Buffer (paket Free, 3/3 channel, timezone Jakarta). Akun digital mengikuti aturannya sendiri di `accounts/digital/README.md`; aturan affiliate/Shopee di bawah tidak berlaku untuknya. Paket Free: maks 10 posting terjadwal per channel.

## Aturan main (wajib)
- **Hanya posting di akun sendiri.** Tidak ada komen massal/otomatis berisi link di postingan orang lain. Itu spam, melanggar aturan Threads & Shopee Affiliate, dan bikin akun di-ban.
- Membalas pertanyaan orang ("rekomendasi gamis dong") boleh, tapi **manual oleh Intan**, satu per satu, dan harus benar-benar menjawab.
- Volume wajar: maks 5 posting/hari untuk akun anak dan 3 posting/hari untuk akun syar'i (diputuskan Intan 16 Des 2026; dievaluasi setelah 2 minggu). Akun baru: minggu pertama lebih banyak konten tanpa link (pemanasan).
- Rasio konten: ±60% konten bermanfaat/obrolan, ±40% konten produk berlink.
- Jujur: jangan klaim sudah memakai produk kalau belum. Pakai "lagi aku incar", "reviewnya bagus", "terjual 10rb+".
- Cantumkan penanda affiliate di bio (mis. "link = affiliate, komisi kecil buat aku 🙏").
- Batas Threads: 500 karakter/posting, maks 5 link/posting.

## Gaya bahasa
Semua posting mengikuti `prompts/gaya-bahasa.md` dan `prompts/strategi-v4.md` (aturan posting produk, Tag link, prioritas produk). Cerita orang pertama ("aku pakai…") hanya dari `accounts/<akun>/pengalaman.md`.

## Alur mingguan
1. Baca `accounts/<akun>/brand.md`, `products.csv`, `performance.csv`.
2. Riset produk di Shopee lewat Chrome (Intan sudah login): cek rating ≥4.8, terjual tinggi, harga, ulasan. Untuk link affiliate, buat di dashboard Shopee Affiliate (affiliate.shopee.co.id) → custom link.
3. Tambah produk baru ke `products.csv` (status `baru`). Jangan pakai produk yang sudah `diposting` dalam 30 hari terakhir.
4. Tulis batch posting pakai template di `prompts/` → simpan `accounts/<akun>/output/YYYY-Www.csv`.
5. Jalankan `node scripts/validate.mjs accounts/<akun>/output/YYYY-Www.csv`.
6. Update status produk jadi `terjadwal`, commit, kirim ringkasan ke Intan.

## Format output (Buffer Bulk Upload)
Kolom wajib (sesuai template Buffer): `text,image_url,tags,posting_time`. Tags harus sudah ada di Buffer, jadi biarkan kosong. Waktu `YYYY-MM-DD HH:MM` (WIB, sesuaikan timezone channel di Buffer).
- 1 file CSV = 1 channel Buffer (upload terpisah per akun).
- Tanpa baris kosong. Image URL harus URL publik langsung ke file gambar, atau kosongkan dan tambahkan gambar di Buffer.
- **Link affiliate selalu di balasan, bukan di posting utama.** Posting produk = utas 2 bagian lewat composer Buffer (bukan bulk upload): bagian 1 = **foto** + teks santai tanpa link ("link di balasan ya 👇"), bagian 2 berisi link. Sumber & syarat foto: `prompts/gaya-bahasa.md` (Update v3) dan `accounts/<akun>/foto/README.md`. Paket Free: hanya 1 posting berutas terjadwal per channel, jadi posting produk hanya dijadwalkan untuk hari yang sama. Salinan disimpan di `output/YYYY-MM-DD-produk.md`.
- Bulk upload (CSV) hanya untuk konten tanpa link.
- Jangan pernah tulis placeholder (mis. `{LINK}`) di output. Posting yang belum lengkap tidak boleh masuk CSV.

## Jadwal posting default (WIB)
3 posting/hari per akun (mulai 13 Nov 2026):
- Syar'i: 13:30, 16:30, 19:30
- Anak: 14:00, 17:00, 20:00 → mulai 17 Des 2026: 11:30, 14:00, 15:30, 17:00, 20:00 (5 posting/hari)
(Digeser 19 Nov sesuai jam aktif penonton di Insights: Sen 13–16, Sel 16–19, Min 19–22 WIB.)
Semua posting pakai Topic tag (lihat prompts/gaya-bahasa.md), jadi dijadwalkan lewat composer Buffer, bukan bulk upload.
Mulai 18 Nov (pemanasan diakhiri lebih awal atas permintaan Intan): 2 konten tanpa link + 1 posting produk (di jam malam).
Mulai 17 Des 2026 akun anak: 4 konten tanpa link + 1 posting produk (20:00). Akun syar'i tetap 2 + 1.
