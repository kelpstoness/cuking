# Bilik Kucing – Cat Cafe & Eatery

**Capstone Project Asah 2026** · Tim **A26-CS044** · Dicoding dengan dukungan GoTo

Proyek pengembangan website sentralisasi Bilik Kucing membantu pengunjung merencanakan kunjungan ke kafe dan menemukan kucing yang sesuai dengan kondisi rumah mereka. Calon adopter dapat membandingkan profil kucing, mengikuti kuis kecocokan, lalu memantau pengajuan adopsi. Pengelola menggunakan panel admin untuk meninjau pengajuan, mengatur reservasi, dan menindaklanjuti ulasan.

[**Buka website**](https://bilikkucing.com/) · [Lihat katalog kucing](https://bilikkucing.com/adopsi) · [Coba kuis kecocokan](https://bilikkucing.com/kuis) · [Reservasi meja](https://bilikkucing.com/reservasi) · [Lihat dasbor ulasan](https://dashboard-cuking.vercel.app/)

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur utama](#fitur-utama)
- [Alur adopsi](#alur-adopsi)
- [Repositori dan teknologi](#repositori-dan-teknologi)
- [Arsitektur sistem](#arsitektur-sistem)
- [Layanan AI dan analisis data](#layanan-ai-dan-analisis-data)
- [Menjalankan proyek secara lokal](#menjalankan-proyek-secara-lokal)
- [Pengujian dan privasi](#pengujian-dan-privasi)
- [Tim pengembang](#tim-pengembang)

## Latar belakang

Sebelumnya, pengunjung mencari informasi kafe melalui media sosial dan WhatsApp. Pengelola menerima pengajuan adopsi melalui Google Form, lalu membandingkan jawaban setiap pendaftar dengan kebutuhan masing-masing kucing secara manual.

[Analisis tim Data Science](https://github.com/kelpstoness/cuking-ds#analisis-data-adopsi-dan-pencocokan) menunjukkan bahwa **65% dari 220 pendaftar unik** belum memiliki kucing saat mendaftar. Bagi calon adopter, mengetahui usia dan jenis kelamin kucing saja belum cukup. Mereka juga perlu mempertimbangkan kebutuhan bermain, waktu yang akan dihabiskan kucing sendirian, serta keberadaan anak atau kucing lain di rumah.

Tim mengembangkan platform ini bersama pengelola Bilik Kucing agar pengunjung dapat memahami alasan di balik setiap rekomendasi dan pengelola dapat meninjau pengajuan beserta riwayatnya. **Pengelola tetap mengambil keputusan adopsi** setelah meninjau formulir dan melakukan wawancara.

## Fitur utama

| Pengguna | Yang dapat dilakukan |
| --- | --- |
| Pengunjung kafe | Melihat [menu, promo, dan harga tiket Catroom](https://bilikkucing.com/menu#htm), memesan meja tanpa harus membuat akun, lalu [mengecek status reservasi](https://bilikkucing.com/reservasi/cek) dengan kode pemesanan. |
| Calon adopter | Mencari kucing berdasarkan usia, jenis kelamin, status, atau shelter. Setelah masuk, pengguna dapat mengisi kuis, memberi ulasan atas hasilnya, mengajukan adopsi, dan melihat riwayat di [halaman akun](https://bilikkucing.com/akun). |
| Pengunjung yang membutuhkan informasi | Bertanya melalui **Tanya kafe**, membaca [artikel edukasi](https://bilikkucing.com/artikel), serta melihat profil dan informasi donasi langsung ke [mitra shelter](https://bilikkucing.com/tentang#shelter). |
| Pengelola | Menggunakan [panel admin](https://bilikkucing.com/admin) untuk mengelola katalog dan konten, menjadwalkan wawancara, mengonfirmasi reservasi, meninjau ulasan, serta memantau koneksi WhatsApp. |

## Alur adopsi

1. **Pilih cara mencari kucing.** Calon adopter bisa langsung memilih kucing berstatus `Tersedia` di katalog atau menjawab 10 pertanyaan tentang hunian, pengalaman merawat kucing, rutinitas, dan preferensi.
2. **Bandingkan hasil kuis.** Jika mengikuti kuis, calon adopter melihat hingga tiga kucing dengan skor tertinggi beserta alasan kecocokannya. Pengguna dapat memberi satu ulasan untuk setiap sesi kuis.
3. **Ajukan adopsi.** Pengguna mengisi formulir komitmen dan dapat mengusulkan waktu wawancara. Sistem menerbitkan kode tiket dan memberi tahu tim adopsi melalui WhatsApp. Setiap akun hanya dapat memiliki **satu tiket aktif**.
4. **Ikuti proses wawancara.** Pengelola meninjau kesiapan calon adopter dan memeriksa jawaban yang ditandai sistem. Saat kedua pihak menyepakati jadwal, status kucing berubah menjadi `Dalam proses`. Setelah wawancara, pengelola mencatat keputusan dan pengguna dapat memantau statusnya melalui akun.

## Repositori dan teknologi

Kode proyek tersebar di lima repositori. Buka tautan pada kolom pertama untuk melihat panduan instalasi, konfigurasi, dan dokumentasi teknis setiap komponen.

| Repositori | Tanggung jawab | Teknologi utama |
| --- | --- | --- |
| [`cuking-fe`](https://github.com/kelpstoness/cuking-fe) | Website publik dan panel admin | React 19, TypeScript, Vite 7, Tailwind CSS 4, TanStack Query |
| [`cuking-be`](https://github.com/kelpstoness/cuking-be) | REST API, autentikasi, data operasional, aturan adopsi, dan antrean notifikasi | Node.js, Express.js, PostgreSQL 16, Knex.js, Redis 7, BullMQ |
| [`cuking-wa`](https://github.com/kelpstoness/cuking-wa) | Pengiriman notifikasi dan pengelolaan sesi WhatsApp | Node.js, Express.js, Baileys, Docker |
| [`cuking-ai`](https://github.com/kelpstoness/cuking-ai) | Rekomendasi kucing, chatbot, dan sentimen ulasan rekomendasi | Python, FastAPI, XGBoost, scikit-learn, RoBERTa, Supabase, OpenAI, Gemini |
| [`cuking-ds`](https://github.com/kelpstoness/cuking-ds) | Analisis data adopsi, sentimen ulasan kafe, dan dasbor Google Maps | Python, IndoBERT, FastAPI, HTML, CSS, JavaScript |

## Arsitektur sistem

```mermaid
flowchart TD
    Web["Website dan panel admin"] -->|/api/v1| API["Backend Express"]
    Web -->|/api/chat| Proxy["Reverse proxy"]
    Proxy -->|/chat| Chat["Chatbot RAG"]
    API -->|Pembaruan konten| Chat
    API -->|Profil dan katalog| Rec["Rekomendasi kucing"]
    API -->|Ulasan hasil kuis| Form["RoBERTa"]
    API -->|Ulasan kafe| Cafe["IndoBERT"]
    API --> DB[("PostgreSQL")]
    API --> Queue["Redis dan BullMQ"]
    Queue -->|Notifikasi| WA["Layanan WhatsApp"]
    WA --> Team["Pengelola dan tim adopsi"]
    Rec --> Cats[("Katalog di Supabase")]
    Chat --> Docs[("Dokumen di pgvector")]
```

Backend Express menjadi sumber utama data operasional. Perubahan katalog dan informasi usaha memicu *webhook* agar layanan rekomendasi dan chatbot dapat memperbarui data masing-masing. Cloudinary menyimpan gambar, sedangkan Nodemailer mengirim kode verifikasi dan pemberitahuan reservasi melalui email.

Layanan WhatsApp menggunakan Baileys untuk terhubung ke WhatsApp Web. Layanan ini berjalan terpisah agar sesi tetap tersimpan saat backend dimulai ulang. Tiga peristiwa memicu notifikasi ke pengelola atau tim adopsi, yaitu **pengajuan adopsi baru**, **reservasi baru**, dan **ulasan kafe negatif**. Admin mengelola sesi melalui backend di menu **Pengaturan Situs**.

## Layanan AI dan analisis data

### Rekomendasi kucing

XGBoost memperkirakan skor kecocokan pada skala 0–1 untuk setiap kucing yang tersedia. Model mempelajari skor acuan dari kemiripan kosinus antara profil calon adopter dan kucing, dikurangi penalti atas kondisi yang tidak sesuai. Tim menggunakan Optuna untuk memilih parameter model.

Gemini menjelaskan kecocokan tiga kandidat teratas setelah XGBoost menentukan peringkat. Jika Gemini gagal merespons, layanan menggunakan templat penjelasan. Jika layanan rekomendasi tidak tersedia, backend dapat menghitung skor secara lokal dengan aturan kemiripan dan penalti.

### Chatbot Tanya kafe

Pengunjung dapat bertanya, misalnya, “Apa saja syarat mengadopsi kucing?” Sistem mengubah teks menjadi fitur TF-IDF. Model Logistic Regression lalu mengarahkan pencarian ke kategori **Panduan Adopsi**. Tiga kategori lainnya adalah **Aturan Kafe**, **Event**, serta **FAQ & Umum**.

Chatbot menggunakan *retrieval-augmented generation* (RAG) untuk mencari dokumen relevan di Supabase dengan pgvector. OpenAI menyusun jawaban berdasarkan informasi tersebut, dengan Gemini sebagai cadangan. Layanan juga membedakan pertanyaan di luar cakupan dari pertanyaan yang belum memiliki cukup rujukan.

### Dua jenis ulasan

| Aspek | Ulasan hasil rekomendasi | Ulasan pengalaman di kafe |
| --- | --- | --- |
| Contoh komentar | “Kucing yang muncul terlalu aktif untuk saya.” | “Stafnya ramah dan ruangannya bersih.” |
| Rute aplikasi | `POST /api/v1/adoptions/reviews` | `POST /api/v1/feedbacks` |
| Model | Indonesian RoBERTa dari `cuking-ai` | IndoBERT dari `cuking-ds` |
| Hasil model | Positif, netral, atau negatif. Skor −1 hingga 1, padanan 0–100, tingkat keyakinan, dan penanda `needs_review`. | Positif atau negatif beserta tingkat keyakinan kelas terpilih. |
| Konfigurasi backend | `MODEL_REVIEW_SENTIMENT_BASE_URL` dan header `X-Sentiment-Key` | `SENTIMENT_BASE_URL` dan header `X-API-Key` |
| Dokumentasi API | [Swagger Sentimen Analisis Form](https://artixz20-fundtest.hf.space/docs) | [Swagger Sentimen Analisis Customer Review](https://artixz20-fundraise.hf.space/docs) |

Kedua layanan menerima `POST /predict` dengan isi JSON `{"text":"komentar pengguna"}`. Jika layanan gagal merespons atau ulasan kafe tidak memiliki komentar, backend menggunakan rating. Dalam kondisi ini, rating 1–2 menghasilkan label negatif, 3 netral, dan 4–5 positif. Label netral pada ulasan kafe juga dapat berasal dari koreksi manual admin.

### Dasbor ulasan dan analisis adopsi

[Dasbor Data Science](https://dashboard-cuking.vercel.app/) menampilkan hasil ekspor **303 ulasan Google Maps Bilik Kucing Depok** dengan rating rata-rata **4,68 dari 5**. Dari 210 ulasan berteks, model mengelompokkan 187 sebagai positif dan 23 sebagai negatif. Sebanyak 93 ulasan tanpa teks tetap masuk dalam perhitungan rating.

Dasbor ini menggunakan berkas data statis. Pembaruan ulasan di Google Maps atau di website tidak otomatis mengubah isinya. Untuk memantau ulasan yang masuk melalui website, pengelola menggunakan [panel ulasan admin](https://bilikkucing.com/admin/ulasan).

Untuk analisis adopsi, tim memeriksa 223 pasangan pendaftar dan kucing. Sebanyak 59,1% pendaftar mencari kucing yang manja. Temuan ini menggambarkan preferensi kelompok pendaftar tersebut.

### Hasil evaluasi

| Komponen | Data evaluasi | Hasil dan maknanya |
| --- | --- | --- |
| Rekomendasi | 20 profil calon adopter × 72 kucing, total 1.440 pasangan uji | MAE 0,0194, RMSE 0,0313, R² 0,9850. Rata-rata **83,33%** kucing dalam tiga rekomendasi teratas juga masuk tiga besar menurut skor acuan. |
| Klasifikasi maksud pertanyaan | 2.000 pertanyaan sintetis | Akurasi dan macro-F1 masing-masing 1,0000 untuk empat kategori. Evaluasi ini hanya mengukur pemilihan kategori. |
| Cakupan chatbot | 10 pertanyaan di luar topik | Chatbot menolak seluruh 10 pertanyaan dan mengarahkan pengguna kembali ke informasi Bilik Kucing. |
| Sentimen hasil rekomendasi | 1.006 komentar sintetis | Akurasi dan macro-F1 masing-masing 1,0000. Tim masih perlu menguji komentar pengguna nyata dengan label dari manusia. |
| Sentimen kafe | Data validasi internal dari `train_id_en.csv` | Akurasi 0,9479 dan macro-F1 0,8728. Ulasan Google Maps Bilik Kucing belum memiliki label manual untuk mengukur kinerja pada data tersebut. |

Eksperimen rekomendasi mencakup profil sintetis. Tim memisahkan calon adopter antara data latih dan data uji, tetapi memakai katalog kucing yang sama. **Keberhasilan adopsi di dunia nyata masih perlu diukur secara terpisah.**

Rincian eksperimen tersedia di [dokumentasi Gen AI](https://github.com/kelpstoness/cuking-ai#ringkasan-evaluasi) dan [dokumentasi Data Science](https://github.com/kelpstoness/cuking-ds#ringkasan-evaluasi-dan-batasan).

## Menjalankan proyek secara lokal

Gunakan Git Bash atau terminal Bash. Untuk mencoba antarmuka, siapkan Git, Node.js yang kompatibel dengan Vite 7, dan npm. Untuk menjalankan backend dengan PostgreSQL dan Redis, siapkan juga Docker Compose.

### 1. Coba antarmuka dengan data contoh

```bash
git clone https://github.com/kelpstoness/cuking-fe.git
cd cuking-fe
npm install
cp .env.example .env.local
npm run dev
```

Pastikan `VITE_API_MODE=mock` di `.env.local`. Buka [localhost:5173](http://localhost:5173) dan coba katalog atau reservasi. Mode ini menyimpan data contoh di `localStorage` tanpa memerlukan backend. Akun uji tersedia di [panduan frontend](https://github.com/kelpstoness/cuking-fe#akun-bawaan-mode-mock).

### 2. Jalankan backend untuk mode live

Buka terminal kedua dari direktori induk `cuking-fe`.

```bash
git clone https://github.com/kelpstoness/cuking-be.git
cd cuking-be
cp .env.example .env
```

Isi `.env` sesuai [panduan backend](https://github.com/kelpstoness/cuking-be#5-instalasi--konfigurasi-environment). Gunakan database pengembangan, buat nilai terpisah untuk `JWT_SECRET` dan `JWT_REFRESH_SECRET`, lalu atur `CORS_ORIGIN` dan `FRONTEND_URL` ke `http://localhost:5173`.

```bash
docker compose up -d --build
docker compose exec app npm run migrate:latest
```

Untuk database lokal baru yang masih kosong, isi data contoh dengan `docker compose exec app npm run seed:run`. Periksa [status backend](http://localhost:5000/api/v1/health) dan pastikan PostgreSQL serta Redis terhubung.

Di `cuking-fe/.env.local`, ubah dua variabel berikut, lalu jalankan ulang `npm run dev` dari folder `cuking-fe`.

```dotenv
VITE_API_MODE=live
VITE_API_URL=http://localhost:5000/api/v1
```

Sebagai pemeriksaan awal, buka [katalog lokal](http://localhost:5173/adopsi). Bandingkan data yang tampil dengan respons [API katalog](http://localhost:5000/api/v1/cats).

### 3. Hubungkan layanan sesuai fitur yang ingin diuji

| Fitur | Konfigurasi |
| --- | --- |
| Rekomendasi | Arahkan `AI_RECOMMENDATION_URL` ke `/recommendations` dan `AI_CAT_WEBHOOK_URL` ke `/events` pada [layanan rekomendasi](https://krzpztrk-rekomendasi-kucing.hf.space/docs). Sinkronkan katalog sebelum menguji kuis. |
| Chatbot | Siapkan proxy dari `/api/chat` ke `/chat` pada [layanan chatbot](https://rag.bilikkucing.com/docs). Arahkan `RAG_WEBHOOK_URL` ke `/events` pada layanan yang sama dan aktifkan `VITE_CHATBOT_ENABLED=true` pada frontend. |
| Sentimen | Atur alamat dasar, nama header, dan kunci setiap model pada backend sesuai [tabel dua jenis ulasan](#dua-jenis-ulasan). Backend menambahkan `/predict` ke alamat dasar. |
| WhatsApp | Ikuti [panduan layanan WhatsApp](https://github.com/kelpstoness/cuking-wa). Atur `WA_WEBHOOK_URL` ke alamat `/webhook/events` yang dapat dijangkau backend. Samakan `WA_WEBHOOK_SECRET` pada kedua layanan, lalu tautkan akun melalui QR di panel admin. |
| Dasbor ulasan | Atur `VITE_DS_DASHBOARD_URL` jika ingin menampilkan tautan dasbor di panel admin. Dasbor juga dapat berjalan sendiri dengan perintah di bawah. |

### 4. Jalankan dasbor Data Science secara mandiri

Dari direktori induk proyek, gunakan Python 3 untuk menjalankan server statis.

```bash
git clone https://github.com/kelpstoness/cuking-ds.git
cd cuking-ds/Dashboard
python -m http.server 8000 --bind 127.0.0.1
```

Buka [127.0.0.1:8000](http://127.0.0.1:8000). Dasbor membaca `reviews-data.js` sehingga dapat berjalan tanpa memuat model atau menyalakan API prediksi.

## Pengujian dan privasi

| Komponen | Cara memeriksa |
| --- | --- |
| Frontend | Jalankan `npm run typecheck`, `npm run lint`, dan `npm run build` di `cuking-fe`. |
| Backend | Jalankan `npm test` setelah memasang dependensi Node.js di `cuking-be`. Dokumentasi mencatat 253 pengujian dalam 29 rangkaian uji. Koleksi Postman tersedia di `postman/exports/`. |
| WhatsApp | Jalankan `npm test` di `cuking-wa` setelah memasang dependensi. Sebanyak 14 pengujian menggunakan simulasi koneksi WhatsApp. |
| Gen AI | Gunakan [tiga koleksi Postman](https://github.com/kelpstoness/cuking-ai#kontrak-api-dan-koleksi-postman) yang mencakup 63 permintaan. Pengujian dengan simulasi memeriksa kontrak API. Notebook memuat evaluasi model. |
| Data Science | Periksa konsistensi jumlah ulasan, rating, dan label sentimen dengan data ekspor. Buka notebook di `Model/` dan `Data Analisis/` untuk menelusuri eksperimen. |

Simpan kunci API, token, dan kredensial WhatsApp di sisi server. Hindari menyimpan rahasia di variabel `VITE_*`, Git, atau koleksi Postman bersama. Gunakan nomor uji melalui `WA_DEBUG_OVERRIDE_TO` saat mencoba notifikasi. Samarkan identitas pendaftar sebelum membagikan hasil analisis atau tangkapan layar panel admin.

## Tim pengembang

Tim **A26-CS044** mengembangkan proyek ini bersama pengelola **Bilik Kucing – Cat Cafe & Eatery** dalam program Asah 2026.

| Nama | Peran |
| --- | --- |
| Azra Hudaya | AI Full-Stack Developer |
| Muhamad Danendra Prawiraamijoyo | AI Full-Stack Developer |
| Zahwa Annisa Hendajani | Data Science Specialist |
| Adam Kevin | Data Science Specialist |
| Yazid Hilmi Allamsyah | Next-Gen AI Engineer |
| Aldi Kurnia Fadillah | Next-Gen AI Engineer |
