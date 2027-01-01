# MASTER SISTEM: RUANG SELESAI (v1.2)

Dokumen induk ini adalah **Sumber Kebenaran Utama** untuk ekosistem belajar **Ruang Selesai**—mulai dari alur belajar 7 tahap, struktur **3 Ruang Gemini**, pembagian peran 3 lapis, susunan 6 alat, identitas visual Ruang Dashboard, protokol anti-mandek, hingga skema YAML `v1.0`.

> *Catatan versi v1.2 (2027-01-01):* Memperbarui v1.1 dengan mengunci arsitektur **3 Ruang Gemini** (Ruang 1 Penetapan Ilmu, Ruang 2 Deep Research, Ruang 3 Kurikulum & Siklus Utama), melampirkan tautan repositori privat `trimoy/ruang-selesai` dan folder Google Drive `Ruang-Selesai-Media`, serta menandai status aktif siklus perdana **Forex Trading Lv. 1** (6 modul, **23 sub-topik**).

---

## 1. Filosofi & Prinsip Inti

**Ruang Selesai** dibangun dengan semangat anti-mandek: fokus menuntaskan satu siklus belajar sampai menghasilkan karya nyata yang siap rilis.

### Siklus Belajar & Berkarya (7 Tahap)
1. **Niat** — Tujuan, motivasi & fokus utama (termasuk penetapan ilmu resmi).
2. **Rencana** — Peta jalan, struktur silabus & **Batas 'Cukup'** (definisi selesai).
3. **Bahan** — Kumpulkan alat, referensi lintas format & sumber lab luar (via Deep Research).
4. **Eksekusi per Langkah** — Praktik & tindakan bertahap (tugas Level 1–3 + aplikasi/lab web).
5. **Jalankan sampai Akhir** — Selesaikan & uji utuh (ujian teori & praktik *zero-spoiler*).
   - *Jeda Sejenak* — Beri waktu istirahat agar pandangan lebih segar dan objektif.
   - *Catat Pelajaran (Dokumentasi)* — Rekam seluruh riwayat Langkah 1–5 secara detail.
6. **Evaluasi & Perbaiki** — Refleksi dua arah (penguasaan materi & kualitas sistem), koreksi & poles terarah.
7. **Output Hasil Karya** — Karya nyata selesai & siap rilis → *Naik Level*.

### 3 Aturan Anti-Mandek
- **Batas 'Cukup':** Hindari perfeksionisme berlebih; setiap silabus dan tugas wajib punya kriteria selesai minimal yang terukur.
- **Jeda Sejenak:** Selalu beri jeda sebelum koreksi/evaluasi agar penilaian lebih objektif.
- **Dokumentasi:** Catat apa yang berhasil, kendala, dan yang perlu diperbaiki untuk siklus berikutnya.

---

## 2. Arsitektur 3 Ruang Gemini

Untuk menjaga konteks tetap bersih dan tidak tenggelam dalam obrolan panjang, kerja di Gemini dipisahkan menjadi 3 ruang:

| Ruang | Jenis Chat | Tugas Utama | Output yang Dibawa Keluar |
| :--- | :--- | :--- | :--- |
| **Ruang 1: Pencarian & Penetapan Ilmu** | Chat biasa terpisah | Menerima topik mentah → menyimpulkan nama resmi global, nama asli + terjemahan ID, kalibrasi ukuran cakupan, label jalur (`berjenjang` / `spesial`), prasyarat (`keras` / `lunak`), dan mode siklus (`ringan` / `standar` / `penuh`) | Kartu penetapan ilmu final + blok YAML `00-Indeks.md` (templat: `01-Templates/prompt-ruang-1-penetapan-ilmu.md`) |
| **Ruang 2: Deep Research** | Tab Deep Research terpisah | Mencari, memverifikasi tautan aktif, dan memetakan bahan lintas format (web, YouTube, buku, diagram), aplikasi/lab web gratis (ramah HP), serta *benchmark* ujian resmi/terbuka | Laporan sumber terverifikasi + daftar lab web & celah bukti (templat: `01-Templates/prompt-ruang-2-deep-research.md`) |
| **Ruang 3: Kurikulum & Siklus Utama** | Chat biasa utama | Menyusun silabus & kode sub-topik, menyaring hasil Ruang 2, merancang tugas Level 1–3, merakit ujian teori–praktik (*zero-spoiler*: kunci tetap di sini), lalu mengawal jeda, arsip detail, evaluasi bareng, & Output Hasil Karya | File `.md` siap masuk ke GitHub (`ruang-selesai`) / diserahkan ke Antigravity |

---

## 3. Pembagian Peran 3 Lapis

| Pelaku | Peran Resmi | Tanggung Jawab Utama | Batasan |
| :--- | :--- | :--- | :--- |
| **Gemini (Google Pro)** | Otak & Ide | Penetapan nama resmi/cakupan/label ilmu, silabus, kurasi bahan + lab web luar, rancangan tugas & Batas 'Cukup', draf struktur visual Canva, soal ujian (*zero-spoiler*: kunci tetap di obrolan Gemini), materi penjelas, dan evaluasi dua arah | Tidak mengelola folder lokal/GitHub langsung dan tidak menilai praktik fisik tanpa laporan |
| **Antigravity** | Operator Sistem & Aplikasi | Mengelola struktur folder & file `.md`/`.canvas` di repo GitHub `ruang-selesai`, mengurus commit/push, merapikan arsip detail, membuat templat kerja di Google Drive/Sheets, serta memperbarui aplikasi terhubung jika izin/integrasi aktif | Tidak mengubah arah kurikulum sendiri dan **tidak boleh menerima/menyimpan kunci jawaban sebelum ujian selesai** |
| **Kamu (Pilot & Pembelajar)** | Akses, Keputusan & Praktik Nyata | Menentukan topik, login/izin keamanan, unduh/unggah manual bila perlu, menjalankan praktik di lab/dunia nyata, mengerjakan ujian, jeda refleksi, dan keputusan rilis/naik level | Desain ide di Gemini; penataan teknis file & repo di Antigravity |

---

## 4. Susunan 6 Alat (Anti-Bentrok)

| Alat | Status Akun | Fungsi Utama | Yang Tidak Ditaruh di Sini |
| :--- | :--- | :--- | :--- |
| **Gemini** | Google Pro | Kurikulum (3 ruang), kurasi bahan/lab luar, soal ujian, evaluasi, draf desain | Arsip permanen satu tempat |
| **GitHub** | Free (Private Repo: `trimoy/ruang-selesai`) | Sumber kebenaran teks (`.md`, `.canvas`), riwayat versi permanen (`commit`) | File video, audio, desain mentah, PDF besar |
| **Google Drive** | Google (`Ruang-Selesai-Media`) | Gudang file berat & media (PDF, tangkapan layar grafik, rekaman praktik, ekspor Canva, Google Sheets jurnal) | Catatan teks harian yang sering direvisi |
| **Notion** | Free *(Terhubung ✓)* | Papan kendali visual di HP (`Ruang Selesai`: database tipis `Indeks Ilmu` + `Papan Tahap 1–7` + `Daftar Parkir Topik`) | Salinan utuh silabus & arsip panjang |
| **Canva** | Pro *(Terhubung ✓)* | Studio visual (folder `Ruang Selesai`: banner utama, cover unik tiap ilmu, mind map/diagram) & Output Hasil Karya siap rilis | Silabus teks, checklist tugas, arsip kronologis |
| **Antigravity** | Aktif (Cloud / Laptop) | Operator repo GitHub, perapi file handoff, pencatat riwayat, pengelola Drive/Sheets, Notion indeks tipis, & Canva | Mengubah kurikulum sendiri / membocorkan kunci ujian |

**Aturan Teknis Kritis:** Jangan pernah menaruh folder repo Git lokal (`.git/`) di dalam folder sinkronisasi otomatis Google Drive agar tidak bentrok. Pisahkan teks (**GitHub**) dan media berat (**Drive**), lalu hubungkan dengan tautan.

**Urutan Keputusan Lab (Hemat Tenaga):** *Pakai Ulang (Tautan Terpandu)* → *Sematkan* → *Bangun Sendiri (hanya bila tidak ada alat gratis matang di luar)*.

---

## 5. Identitas & Desain Ruang Dashboard Utama: Ruang Selesai

### A. Identitas Visual (Minimalis Tenang)
- **Nama Resmi:** Ruang Selesai
- **Motto:** *"Belajar seperlunya, tuntaskan sampai jadi karya."*
- **Palet Warna Utama:**
  - Latar Utama (*Putih Gading*): `#F9F8F4`
  - Aksen Utama (*Hijau Sage*): `#6B8E78` (penanda progres, status selesai, tombol utama)
  - Teks Utama (*Hitam Arang Lembut*): `#2C2E2B`
  - Garis/Kartu Pendukung (*Abu Hangat*): `#E6E4DD`
- **Tipografi:** Sans-serif bersih (`Inter` / `Plus Jakarta Sans`), banyak ruang napas (*whitespace*).

### B. 5 Zona Wajib Dashboard
1. **Header Identitas & Kompas Aktif** — Nama, motto, dan 1 fokus siklus aktif hari ini.
2. **Peta Siklus Aktif (Kanban / Status 1–7)** — Tahap aktif, Batas 'Cukup', mode siklus (`ringan` / `standar` / `penuh`), tautan cepat ke GitHub/Drive/Sheets/Canva.
3. **Peta Relasi & Prasyarat Ilmu** — Penanda `terbuka` vs `bersyarat` (`prasyaratKeras` vs `prasyaratLunak`), serta `berjenjang` vs `spesial`.
4. **Daftar Parkir Topik** — Antrean rasa penasaran baru agar fokus siklus aktif tidak pecah.
5. **Rak Riwayat & Galeri Karya (Tahap 7)** — Rekam jejak siklus berstatus `selesai`, tautan ke arsip evaluasi, dan galeri output Canva Pro.

### C. Prinsip "Kulit Bebas, Kerangka Bersama"
- **Unik per Ilmu:** Setiap ilmu punya cover, palet aksen, dan nuansa tata letak sendiri (di Obsidian/Canvas, Notion cover, atau halaman web nanti).
- **Seragam di Data:** Setiap halaman ilmu wajib memiliki blok **YAML Properties `v1.0`** yang seragam agar Dashboard dapat membaca progres secara konsisten.

---

## 6. Protokol Status, Mode Siklus & Zero-Spoiler

### Mode Siklus
- `ringan` — 3–7 hari (wawasan umum / uji coba cepat)
- `standar` — 2–4 minggu (ilmu terapan/teknis utama + lab luar)
- `penuh` — multi-level jangka panjang (dipecah dalam subfolder `lv1/`, `lv2/`, `lv3/`)

### Status Resmi (Anti-Proyek Zombie)
- `aktif` | `parkir` | `dijeda` | `turun-cakupan` | `selesai` | `arsip-batal`

### Aturan Zero-Spoiler Ujian
- **Tahap 5 (sebelum ujian):** Hanya `03-Ujian-Soal.md` (pertanyaan, skenario praktik, timer, aturan open/closed-book) yang boleh masuk ke GitHub. **Kunci jawaban & rubrik wajib ditahan di obrolan Gemini Ruang 3.**
- **Tahap 6 (setelah jawaban disetor + Jeda Sejenak):** Baru pembahasan, kunci jawaban, dan evaluasi dua arah digabungkan ke `04-Arsip-Evaluasi.md`.

### Aturan Verifikasi Sumber & Hak Cipta
- Setiap sumber belajar diberi status: `Terverifikasi aktif`, `Perlu cek manual`, `Fisik/Berbayar`, atau `Catatan internal`.
- Simpan hanya tautan, ringkasan orisinal, dan soal buatan sendiri—bukan salinan buku/PDF berhak cipta atau bank soal berbayar.

---

## 7. Standar Skema Data Ilmu (YAML `v1.0`)

```yaml
---
schemaVersion: "1.0"
namaResmi: "Official Discipline Name"
namaAsli: "Original Language Name"
bahasaAsli: "en"
terjemahanId: "Nama Bahasa Indonesia"
jalur: "berjenjang"        # berjenjang | spesial
levelAktif: 1
akses: "terbuka"           # terbuka | bersyarat
prasyaratKeras: []
prasyaratLunak: []
modeSiklus: "standar"      # ringan | standar | penuh
status: "aktif"            # aktif | parkir | dijeda | turun-cakupan | selesai | arsip-batal
tahapAktif: 1
batasCukup: "Definisi selesai minimal yang terukur"
tema:
  aksen: "#6B8E78"
  gaya: "minimalis-tenang"
updatedAt: "2027-01-01"
---
```

---

## 8. Peta Folder Repositori (`ruang-selesai`)

```text
ruang-selesai/
├── README.md
├── MASTER-SISTEM.md
├── PANDUAN-VAULT.md
├── .gitignore
├── 00-Dashboard/
│   ├── Dashboard-Utama.md
│   ├── Peta-Ilmu.canvas
│   └── Daftar-Parkir.md
├── 01-Templates/
│   ├── tpl-ilmu-indeks.md
│   ├── tpl-arsip-evaluasi.md
│   ├── prompt-ruang-1-penetapan-ilmu.md
│   └── prompt-ruang-2-deep-research.md
└── 02-Ilmu/
    └── forex-trading/
        ├── 00-Indeks.md
        ├── 01-Silabus-Bahan.md
        ├── 02-Tugas-Praktik.md
        └── Peta-Visual.canvas
```
*(Saat naik ke Lv. 2 nanti, arsip Lv. 1 dan level baru dipisahkan rapi dalam subfolder `lv1/`, `lv2/` di dalam folder ilmu yang sama.)*
