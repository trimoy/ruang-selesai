# Template Prompt — Gemini Ruang 2 (Deep Research)

Salin blok di bawah saat menjalankan riset sumber di tab Deep Research terpisah untuk topik baru:

```text
Lakukan riset mendalam (Deep Research) untuk mengumpulkan, memverifikasi, dan memetakan sumber belajar terbaik untuk silabus berikut:
**Topik:** [Nama Resmi Global & Level]
**Konteks pembelajar:** [Belajar dari nol / latar belakang, perangkat utama HP/laptop, fokus praktik/simulasi]
**Preferensi bahasa:** Utamakan sumber Bahasa Indonesia yang kredibel; boleh campur Bahasa Inggris jika sumber tersebut jauh lebih kuat atau standar industri global.

## Daftar Silabus yang Harus Dicocokkan (Kode 1.1 – X.Y)
- **Modul 1 — ...**
  - 1.1 ...
  - 1.2 ...

## Kriteria Kurasi & Output yang Diminta
1. **Lintas format:** Artikel/panduan web kredibel, video YouTube edukasi terpercaya (kanal & topik/menit), 1–2 buku klasik (judul, penulis, bab relevan), serta gambar/diagram referensi bila ada.
2. **Alat praktik / lab web gratis (ramah HP jika relevan):** Simulator, sandbox, aplikasi latihan, kalkulator, atau templat gratis.
3. **Verifikasi & batasan:** Pastikan setiap tautan aktif dan relevan. Tandai secara jujur celah bukti bila tidak ada tautan terverifikasi (jangan mengarang URL atau timestamp). Maksimal 1–2 sumber **Utama** dan 1 sumber **Pendukung** per sub-topik.
4. **Format hasil akhir:** Tabel Pemetaan:
   `Kode Sub-topik | Jenis Sumber | Judul, Penulis/Kanal & Tautan Aktif | Bagian Spesifik (Bab/Menit/Subjudul) | Bahasa (ID/EN) | Prioritas (Utama/Pendukung)`
   Akhiri dengan tabel terpisah **Aplikasi & Lab Web Gratis** dan ringkasan **Celah Bukti & Rumus/Konsep Kunci**.
```
