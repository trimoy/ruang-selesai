# Catatan Pendamping — Modul 1: Struktur Pasar Valas Global

> **Status:** Catatan belajar internal Lv. 1 (merangkum sub-topik `1.1–1.4` dari [01-Silabus-Bahan.md](../01-Silabus-Bahan.md)).  
> **Fokus:** Pahami konsep inti + cocokkan langsung dengan tugas Modul 1 di [02-Tugas-Praktik.md](../02-Tugas-Praktik.md).

---

## 1.1 Hakikat Pasar Spot (OTC), *Base vs. Quote*, & Beda dengan Derivatif

- **Pasar Spot FX bersifat OTC (*Over-the-Counter* / desentralisasi):** Tidak ada satu gedung bursa pusat tunggal (berbeda dengan bursa saham seperti BEI atau bursa berjangka terpusat seperti CME). Transaksi terjadi lewat jaringan elektronik global antar bank, penyedia likuiditas, pialang, dan peserta pasar.
- **Konsep *Base* vs. *Quote Currency*:** Mata uang selalu diperdagangkan berpasangan.
  - Mata uang **kiri** = ***Base Currency*** (selalu bernilai `1` unit).
  - Mata uang **kanan** = ***Quote Currency*** (berapa unit yang dibutuhkan untuk membeli `1` unit *base*).
  - **Contoh:** `EUR/USD = 1,0850` artinya **`1 EUR` setara dengan `1,0850 USD`**.
    - Saat menekan **Buy** `EUR/USD`, kamu **membeli EUR** dan sekaligus **menjual USD** (berharap EUR menguat terhadap USD).
    - Saat menekan **Sell** `EUR/USD`, kamu **menjual EUR** dan sekaligus **membeli USD**.
- **Spot vs. Derivatif (ringkas):**
  - **Spot FX:** transaksi kurs berjalan dengan penyelesaian jangka sangat pendek (umumnya T+2 di pasar antarbank).
  - **Derivatif (*CFD / futures / forwards / options / swaps*):** kontrak yang nilainya *diturunkan* dari nilai tukar acuan tanpa harus menyerahkan uang fisik. Pada platform ritel modern (seperti akun demo MT5), kamu umumnya sedang mensimulasikan kontrak selisih harga / derivatif ritel berbasis harga spot FX.

---

## 1.2 Pelaku Pasar Utama & Arti Likuiditas

Dari lapisan paling atas ke bawah (*The FX Ladder*):
1. **Bank Sentral** (mis. The Fed, ECB, Bank Indonesia, Bank of Japan): mengatur suku bunga, inflasi, dan stabilitas nilai tukar.
2. **Bank Besar / *Interbank Market***: memproses volume transaksi terbesar antar lembaga dan menyediakan kuotasi likuiditas utama.
3. **Perusahaan Multinasional & Dana Investasi (*Hedge Fund*, pengelola aset)**: menukar mata uang untuk kebutuhan bisnis global (ekspor-impor), lindung nilai (*hedging*), dan investasi.
4. **Pialang Ritel (*Broker / Liquidity Aggregator*)**: menjembatani akses trader individu ke kuotasi pasar.
5. **Trader Ritel (individu)**: porsi volume sangat kecil dibanding bank besar; kita mengikuti arus harga, bukan menggerakkannya.

- **Arti Likuiditas:** Seberapa mudah dan cepat suatu pasangan mata uang dibeli/dijual dalam jumlah besar tanpa memicu lonjakan harga drastis. **Likuiditas tinggi → *spread* biasanya lebih tipis** dan eksekusi lebih mulus; **likuiditas rendah → *spread* melebar** dan risiko *slippage* meningkat.

---

## 1.3 Kategori *Pair* & Standar Kode ISO 4217

- **ISO 4217:** Standar internasional kode mata uang **3 huruf**: 2 huruf pertama biasanya kode negara/wilayah, huruf ke-3 nama mata uang. Contoh: `USD` (AS), `EUR` (Zona Euro), `JPY` (Jepang), `GBP` (Inggris), `CHF` (Swiss), `AUD` (Australia), `CAD` (Kanada), `NZD` (Selandia Baru), `IDR` (Indonesia).
- **3 Kategori Pasangan Mata Uang:**

| Kategori | Ciri Utama | Contoh Pair | Karakteristik bagi Pemula Lv. 1 |
| :--- | :--- | :--- | :--- |
| **Major** | Melibatkan `USD` + 1 mata uang utama dunia | `EUR/USD`, `USD/JPY`, `GBP/USD`, `USD/CHF` | Likuiditas paling tinggi, *spread* paling kecil, paling ideal untuk latihan demo |
| **Minor / Cross** | Mata uang utama **tanpa `USD`** | `EUR/GBP`, `EUR/JPY`, `GBP/JPY` | Tetap likuid, tetapi *spread* umumnya sedikit lebih lebar dari *major* |
| **Exotic** | 1 mata uang utama + 1 mata uang negara berkembang / kurang likuid | `USD/TRY`, `USD/ZAR`, `USD/IDR` | *Spread* sangat lebar, rawan lonjakan tajam; **hindari dulu di tahap pemula** |

---

## 1.4 Sesi Perdagangan Global, *Overlap*, & *DST* (Konversi WIB / GMT+7)

Pasar valas buka **24 jam sehari, 5 hari kerja** (Senin pagi WIB sampai Sabtu dini hari WIB) karena berputar mengikuti jam kerja pusat keuangan dunia.

> **Catatan *Daylight Saving Time* (DST):** Indonesia (WIB = `UTC+7`) **tidak** memakai DST, sedangkan Australia (Sydney), Inggris (London), dan AS (New York) mengubah jam musim panas/dingin. Oleh sebab itu jam buka/tutup dalam WIB bergeser **1 jam**.

| Sesi Pasar | Jam Lokal Kota | Jam WIB (Standar / Musim Dingin Utara, ±Nov–Mar) | Jam WIB (DST / Musim Panas Utara, ±Mar–Nov) | Karakteristik |
| :--- | :--- | :--- | :--- | :--- |
| **Sydney** | 08.00–17.00 AEDT/AEST | ~04.00–13.00 WIB *(AEDT)* | ~05.00–14.00 WIB *(AEST)* | Pembuka pekan Senin, volatilitas relatif tenang |
| **Tokyo (Asia)** | 09.00–18.00 JST | ~07.00–16.00 WIB *(tanpa DST)* | ~07.00–16.00 WIB | Aktif untuk `JPY`, `AUD`, `NZD` |
| **London (Eropa)** | 08.00–16.30 GMT/BST | ~15.00–00.00 WIB *(GMT)* | ~14.00–23.00 WIB *(BST)* | Volume besar; banyak pergerakan awal harian `EUR`, `GBP`, `CHF` |
| **New York (AS)** | 08.00–17.00 EST/EDT | ~20.00–05.00 WIB *(EST)* | ~19.00–04.00 WIB *(EDT)* | Aktif untuk `USD` & rilis berita besar AS (mis. NFP, FOMC) |

*(Catatan: tanggal transisi DST Eropa dan AS selisih 1–3 minggu di Maret & Oktober/November. Selalu verifikasi jam rilis aktual di [Investing.com WIB](https://id.investing.com/economic-calendar).)*

- ***Overlap* Paling Ramai (Likuiditas Tertinggi):**
  - **London – New York:** ±**20.00–00.00 WIB** (musim dingin Utara) / ±**19.00–23.00 WIB** (musim panas Utara) — periode `12:00–16:00 UTC` dengan volume paling tebal dan *spread* umumnya paling kompetitif, tetapi juga saat rilis berita besar AS muncul.
  - **Tokyo – London:** singkat sekitar **14.00–16.00 WIB** (transisi Asia → Eropa).

---

## Ringkasan Tugas Modul 1 (Cek Cepat Menuju Batas 'Cukup')

Gunakan catatan di atas untuk menuntaskan baris **Modul 1** di [02-Tugas-Praktik.md](../02-Tugas-Praktik.md):
- [ ] **Lv. 1:** Tulis 3–5 kalimat dengan bahasa sendiri mengenai beda pasar spot OTC dengan bursa terpusat + sebutkan 4 sesi utama.
- [ ] **Lv. 2:** Verifikasi jam aktif & *overlap* London–New York dalam WIB (sekarang bulan **Januari** = musim dingin Utara: ±**20.00–00.00 WIB**).
- [ ] **Lv. 3:** Pilih 1 `Major` (mis. `EUR/USD`), 1 `Minor/Cross` (mis. `EUR/JPY`), dan 1 `Exotic` (mis. `USD/IDR`) → tuliskan mana *base*, mana *quote*, dan kapan jam likuiditas tertingginya.

**Referensi Primer Modul 1:** [SeputarForex](https://seputarforex.com/artikel/forex/pengantar-forex) · [BabyPips: What Is Forex](https://www.babypips.com/learn/forex/what-is-forex) · [Investopedia: Spot Market](https://www.investopedia.com/terms/s/spotmarket.asp) · [ISO 4217](https://committee.iso.org/files/live/sites/tc68/files/article_source/iso-tc-68-sc-8-sg-6_n28_v0.6.pdf)
