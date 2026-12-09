# study-case1
OjekKita Performance Analysis
# OjekKita Operational, Revenue & Customer Satisfaction Analysis

Analisis *end-to-end* terhadap kinerja operasional, pendapatan, dan kepuasan pelanggan pada layanan transportasi *on demand* **OjekKita** selama periode Oktober 2025 (1.580 transaksi).

> **Catatan Dataset:** Dataset yang digunakan merupakan data simulasi (*simulated operational dataset*) untuk keperluan studi kasus dan portofolio analisis data.

---

## Dashboard Preview

![OjekKita Performance Dashboard](image.png)

🔗 **Interactive Dashboard:** [Buka Dashboard di Tableau Public](https://public.tableau.com/views/StudyCase1_17967209860300/Dashboard1)

---

## Pertanyaan Bisnis (Business Questions)
1. **Performa Pendapatan & Layanan:** Area penjemputan mana yang menyumbang volume order dan total pendapatan tertinggi, serta bagaimana pengaruh rute jarak jauh terhadap nilai transaksi?
2. **Pola Permintaan Berdasarkan Waktu:** Kapan jam sibuk (*peak hours*) dan lonjakan permintaan terjadi, serta bagaimana preferensi metode pembayaran pengguna?
3. **Dampak Cuaca terhadap Operasional:** Bagaimana perbedaan kondisi cuaca (*Cerah* vs *Hujan*) memengaruhi tarif rata-rata, waktu tunggu *driver*, dan pemberian *tip*?
4. **Faktor Penentu Kepuasan Pelanggan:** Sejauh mana lama waktu tunggu penjemputan dan durasi perjalanan memengaruhi penurunan *rating* pelanggan?

---

## Ringkasan Temuan Utama (Key Insights)
* **Kontribusi Rute Jarak Jauh:** Kampus UGM menyumbang pendapatan tertinggi (Rp 10,28 juta dari 488 order), disusul Bandara YIA (Rp 8,21 juta hanya dari 127 order) yang didorong rata-rata jarak tempuh 21,08 km dengan tarif rata-rata Rp 64.307.
* **Pola Jam Sibuk & Metode Pembayaran:** Permintaan memuncak pada pukul 08.00–09.00, 13.00, dan 19.00–20.00 serta akhir pekan, dengan **E-Wallet** mendominasi sekitar 60% transaksi.
* **Paradoks Cuaca Hujan:** Meskipun tarif rata-rata naik saat hujan (dari Rp 22.765 menjadi Rp 27.159), waktu tunggu *driver* melonjak 63% (menjadi 10,08 menit) yang memicu penurunan rata-rata *rating* dari 4,65 ke 3,97 serta penurunan konversi *tip* dari 17,79% menjadi 3,72%.
* **Waktu Tunggu sebagai Pemicu Utama Ketidakpuasan:** Waktu tunggu memiliki korelasi negatif kuat terhadap *rating* ($r = -0.665$), sedangkan durasi perjalanan hampir tidak berpengaruh ($r = -0.050$). Pelanggan dengan *rating* 5 rata-rata menunggu 5,28 menit, sementara *rating* 2 menunggu hingga 19,18 menit.

---

## Rekomendasi Bisnis
* **Insentif Dinamis Jam Sibuk & Cuaca Hujan:** Memberikan skema insentif berbasis wilayah pada pukul 18.30–20.30 serta saat cuaca hujan di titik padat (*Kampus UGM, Malioboro, Jalan Kaliurang*) untuk menekan waktu tunggu di bawah 7 menit.
* **Program Mitra Prioritas Bandara YIA:** Menyediakan titik *standby* khusus di area Bandara YIA guna menjaga ketersediaan armada pada segmen transaksi bernilai tinggi.

---

## Struktur Repositori & Tools
* `Study_Case_Mandiri.ipynb` — Proses *Data Cleaning*, *Feature Engineering*, *Exploratory Data Analysis (EDA)*, dan uji korelasi menggunakan **Python (Pandas, NumPy, Matplotlib, Seaborn)**.
* `order_ojekkita_oktober2025.csv` — Dataset mentah transaksi Oktober 2025.
* `ojekkita_cleaned_for_dashboard.csv` — Dataset hasil pembersihan untuk visualisasi di **Tableau Public**.
