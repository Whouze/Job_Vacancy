# Job Vacancy Bot (n8n + Telegram)

Workflow n8n yang mencari lowongan kerja lewat chat Telegram, lalu menilai kecocokannya dengan CV kamu menggunakan Gemini. Hasilnya dikirim kembali ke Telegram dalam bentuk 5 lowongan terbaik, lengkap dengan skor dan alasan.

## Cara Kerja

1. Kamu mengirim pesan ke bot Telegram, misalnya `backend engineer jakarta`.
2. Gemini membersihkan pesan menjadi kata kunci pencarian (perbaiki typo, buang kata tidak penting). Jika posisi tidak disebut, posisi diambil dari CV.
3. Kata kunci dipecah per lokasi, lalu dicari lewat SerpAPI di dua sumber secara paralel:
   - **Google Jobs** (`engine=google_jobs`)
   - **Google Web** (`engine=google`) untuk postingan lowongan di Google Forms, LinkedIn Posts, dan Instagram. Halaman agregator seperti "1.000 lowongan di Jakarta" otomatis dibuang.
4. Hasil dari kedua sumber disamakan formatnya, digabung, dan duplikatnya dihapus. Maksimal 15 lowongan diteruskan ke penilaian.
5. Gemini menilai tiap lowongan terhadap CV (skor 0-100, skill cocok, skill kurang, alasan).
6. Lowongan dengan skor di bawah 50 dibuang, sisanya diurutkan dari skor tertinggi, dan 5 teratas dikirim ke Telegram.

```
Telegram Trigger
  -> Set CV
  -> Bersih-bersoh Query (Gemini)
  -> Code in Python1 (pecah per lokasi)
      |-> HTTP Request (Google)      -> Rapikan Data -> Buang Agregator -> Samakan Field (Google)      -|
      |-> HTTP Request (Google Jobs) -> Split Out    -> Samakan Field (Google Jobs)                    -|
                                                                                                         v
  Merge -> Remove Duplicates -> Limit1 (15) -> Nilai Kecocokan (Gemini) -> Gabung Hasil
  -> Filter (skor >= 50) -> Sort -> Limit (5) -> Code in Python -> Send a text message (Telegram)
```

## Kebutuhan

- Instance n8n (cloud atau self-hosted). Untuk self-hosted, Telegram Trigger membutuhkan URL webhook HTTPS yang bisa diakses publik.
- Bot Telegram dan token-nya dari [@BotFather](https://t.me/BotFather).
- API key Google Gemini dari [Google AI Studio](https://aistudio.google.com/).
- API key SerpAPI dari [serpapi.com](https://serpapi.com/). Paket gratis punya kuota terbatas, dan satu pesan Telegram memakai 2 pencarian untuk setiap lokasi.

## Setup

1. **Import workflow.** Di n8n pilih menu workflow, lalu Import from File, dan pilih `Job Vacancy.json`.
2. **Telegram.** Buat credential Telegram API dengan token dari BotFather. Pilih credential itu di node `Telegram Trigger` dan `Send a text message`.
3. **Gemini.** Buat credential Google Gemini (PaLM) API. Pilih di tiga node model: `Google Gemini Chat Model1` dan `Google Gemini Chat Model2`.
4. **SerpAPI.** Di node `HTTP Request (Google)` dan `HTTP Request (Google Jobs)`, isi value parameter `api_key` dengan key SerpAPI kamu. Cara yang lebih aman: hapus parameter `api_key` dari daftar query, lalu gunakan Authentication, Generic Credential Type, Query Auth (name: `api_key`) supaya key tersimpan sebagai credential terenkripsi dan tidak ikut ter-export.
5. **Isi CV.** Buka node `Set CV` dan isi field `cv_text` dengan CV kamu dalam bentuk teks. Disarankan memuat target posisi, preferensi lokasi, ringkasan, skill, pengalaman, pendidikan, dan proyek. Baris pertama CV dipakai sebagai target posisi saat pesanmu tidak menyebut posisi.
6. **Sesuaikan aturan penilaian (opsional).** Di node `Nilai Kecocokan`, ubah bagian aturan, misalnya level (junior atau senior) dan lokasi yang dianggap cocok.
7. **Aktifkan workflow**, lalu kirim pesan ke bot kamu.

## Contoh Penggunaan

| Pesan ke bot | Perilaku |
|---|---|
| `backend developer jakarta` | Mencari posisi backend developer di Jakarta |
| `python intern remote` | Mencari magang Python dengan preferensi remote |
| `cari kerja` | Posisi diambil dari target posisi di CV |

Contoh balasan:

```
1. Backend Engineer - PT Contoh
Lokasi: Jakarta
Skor: 85/100
Skill backend Python cocok dan level sesuai untuk junior.
Sumber: Google Jobs
Lamar: https://...
```

## Pengaturan yang Bisa Diubah

| Yang diubah | Node | Keterangan |
|---|---|---|
| Ambang skor minimal | `Filter` | Default 50 |
| Jumlah hasil dikirim | `Limit` | Default 5 |
| Jumlah lowongan yang dinilai | `Limit1` | Default 15. Makin besar, makin banyak token Gemini terpakai |
| Model pembersih query | `Google Gemini Chat Model1` | Default `gemini-2.5-flash` |
| Model penilai | `Google Gemini Chat Model2` | Default `gemini-3.1-flash-lite` |
| Sumber pencarian web | `HTTP Request (Google)` | Daftar `site:` di parameter `q` |
| Filter halaman agregator | `Buang Agregator` | Regex pada kondisi filter |

## Catatan

- Node `Code in Python1` mengharapkan keluaran pembersih query berformat `posisi | lokasi1, lokasi2`. Jika tidak ada tanda `|`, seluruh teks dianggap posisi dan lokasi diisi `Indonesia`. Jika ingin mencari di beberapa kota sekaligus, tambahkan instruksi format ini ke prompt di node `Bersih-bersoh Query`.
- Pesan Telegram dibatasi 4.000 karakter. Jika lebih, teks dipotong.
- Hasil dari Google Web (Forms, LinkedIn Posts, Instagram) hanya berisi cuplikan pendek, sehingga penilaiannya kurang akurat dibanding hasil Google Jobs.
- Jangan commit file export workflow yang berisi API key atau isi CV pribadi. Periksa dulu sebelum membagikannya.

## Keamanan

File ini sengaja tidak memuat credential. Semua kunci (Telegram, Gemini, SerpAPI) dan isi CV harus diisi sendiri setelah import. Jika kamu pernah menempelkan key langsung ke node, revoke key lama dan buat yang baru.
