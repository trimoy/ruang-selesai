# Panduan Vault & Aturan Kerja (Antigravity + Obsidian)

Baca file ini terlebih dahulu di setiap sesi baru sebelum mengubah struktur atau file di repositori **`ruang-selesai`**.

## Aturan Wajib
1. **Lindungi folder `.obsidian/`:** Jangan pernah mengubah, menghapus, atau memodifikasi isi folder `.obsidian/` jika repositori ini kelak dibuka sebagai vault di Obsidian Desktop.
2. **Jaga kompatibilitas Markdown & Obsidian:** Pertahankan tautan internal `[[nama-file]]` atau tautan relatif Markdown yang valid, serta blok **YAML Properties `v1.0`** di bagian paling atas setiap `00-Indeks.md`.
3. **Zero-Spoiler Ujian:** Jangan pernah menulis atau menyimpan kunci jawaban dan rubrik penilaian ujian ke dalam repositori ini sebelum pengguna mengonfirmasi bahwa ujian sudah selesai dikerjakan dan **Jeda Sejenak** sudah dilalui.
4. **Pisahkan GitHub & Google Drive:** Jangan pernah melakukan `git clone` di dalam folder sinkronisasi otomatis Google Drive. File berat (PDF, gambar besar, rekaman praktik, ekspor Canva, Google Sheets) disimpan di Drive folder **`Ruang-Selesai-Media`** dan cukup ditautkan dari Markdown di sini.
5. **Hormati Batas Peran:** Perubahan kurikulum, penambahan topik baru, dan rubrik evaluasi berasal dari keputusan pengguna & Gemini (Ruang 1–3). Antigravity merapikan struktur, mencatat riwayat (`git commit`), memperbarui indeks Dashboard, dan menjaga validitas tautan.
6. **Jejak Jujur & Hak Cipta:** Tandai dengan jelas sumber yang belum terverifikasi atau catatan internal pelengkap celah. Jangan menyimpan salinan buku/PDF bajakan atau bank soal tertutup.

## Alur Commit Singkat
- Gunakan pesan commit ringkas dan jelas dalam Bahasa Indonesia atau Inggris, misalnya:
  - `init: bangun kerangka Ruang Selesai dan siklus Forex Lv. 1`
  - `forex(t4): perbarui progres modul 1-2 dan tautan jurnal`
  - `forex(t5): tambah 03-Ujian-Soal.md (zero-spoiler)`
  - `forex(t6): tambah arsip evaluasi setelah jeda sejenak`
  - `forex(t7): kunci output karya dan ubah status selesai`
