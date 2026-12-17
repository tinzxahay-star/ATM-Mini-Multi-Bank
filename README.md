# ATM Mini Multi-Bank

> Aplikasi simulasi mesin ATM berbasis web dengan Flask dan SQLite — lima bank dalam satu terminal (BRI, BCA, Mandiri, BNI, BSI), multi-kartu, transfer antar-kartu secara langsung, dan notifikasi transfer masuk secara *real-time* antar-perangkat satu jaringan.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/) [![Flask](https://img.shields.io/badge/Flask-3.0%2B-green.svg)](https://flask.palletsprojects.com/) [![SQLite](https://img.shields.io/badge/SQLite-bank.db-lightgrey.svg)](#struktur-data) ![Status](https://img.shields.io/badge/Status-Simulasi%20Aktif-brightgreen.svg)

## Daftar Isi

### Mulai Cepat

| Kebutuhan | Bagian |
| --- | --- |
| Pasang aplikasi lalu jalankan | [Panduan Instalasi](#panduan-instalasi) |
| Buka dari HP / jaringan lain (bukan Wi-Fi sama) | [Akses dari Jaringan Lain](#akses-dari-jaringan-lain-cloudflare-tunnel) |
| Coba login tanpa daftar | [Kartu Demo & Kredensial](#kartu-demo--kredensial) |
| Pahami semua menu ATM | [Fitur yang Sudah Berjalan](#fitur-yang-sudah-berjalan) |
| Lihat semua endpoint API | [Referensi API](#referensi-api) |
| Cek bukti pengujian | [Hasil Pengujian](#hasil-pengujian) |

### Seluruh Bagian

| No | Bagian | Isi |
| --- | --- | --- |
| 1 | [Latar Belakang](#latar-belakang) | Mengapa simulasi ATM multi-bank ini dibuat |
| 2 | [Status Implementasi](#status-implementasi) | Kondisi proyek saat ini dan batasannya |
| 3 | [Fitur yang Sudah Berjalan](#fitur-yang-sudah-berjalan) | Semua view: pilih bank s.d. struk digital |
| 4 | [Arsitektur Sistem](#arsitektur-sistem) | Diagram browser, Flask, session, dan SQLite |
| 5 | [Struktur Data](#struktur-data) | Skema `accounts`, `transactions`, `notifications` |
| 6 | [Alur Program Utama](#alur-program-utama) | Siklus pilih bank → login → menu → transaksi |
| 7 | [Alur Detail](#alur-detail) | Alur login/blokir, register, transfer, sesi 5 menit |
| 8 | [Referensi API](#referensi-api) | 18 endpoint JSON + 1 halaman utama |
| 9 | [Referensi Fungsi](#referensi-fungsi) | Fungsi inti di `web.py` |
| 10 | [Struktur Direktori](#struktur-direktori) | Peta berkas proyek |
| 11 | [Kartu Demo & Kredensial](#kartu-demo--kredensial) | 7 kartu *seed* dan PIN default |
| 12 | [Panduan Instalasi](#panduan-instalasi) | Prasyarat, venv, jalankan, akses LAN |
| 13 | [Akses dari Jaringan Lain](#akses-dari-jaringan-lain-cloudflare-tunnel) | Cloudflare Tunnel, ganti nama link, Vercel vs Render |
| 14 | [Preview](#preview) | Daftar tampilan yang dapat dibuka |
| 15 | [Hasil Pengujian](#hasil-pengujian) | Smoke test 12/12 lulus |
| 16 | [Roadmap](#roadmap) | Rencana perbaikan berikutnya |
| 17 | [Lisensi](#lisensi) | Status lisensi proyek |

[Kembali ke Daftar Isi](#daftar-isi)

---

## Latar Belakang

Simulasi perbankan yang hanya berjalan untuk satu bank dan satu kartu terasa jauh dari perilaku ATM asli. Empat kendala yang dijawab proyek ini:

- **Satu terminal, banyak bank.** ATM nyata melayani banyak penerbit kartu. Di sini pengguna memilih BRI, BCA, Mandiri, BNI, atau BSI dulu — tema warna, logo, nomor terminal, dan panjang nomor kartu (10/13/15 digit) ikut bank terpilih.

- **Banyak kartu dalam satu basis data.** Semua nasabah tersimpan terpusat di `bank.db`, sehingga kartu yang dibuat satu pengguna bisa menerima transfer dari pengguna lain di jaringan yang sama.

- **Transfer harus benar-benar memindahkan saldo.** Transfer sesama bank dan bank lain mengkredit rekening penerima di database yang sama dan mengirim notifikasi; penerima melihat saldo dan mutasinya berubah tanpa *refresh* (polling 4 detik).

- **Keamanan dasar ala ATM.** PIN 6 digit, kartu terblokir setelah 3 kali PIN salah, buka blokir dengan PIN Admin, dan sesi otomatis keluar setelah 5 menit tidak digunakan.

[Kembali ke Daftar Isi](#daftar-isi)

---

## Status Implementasi

| Komponen | Teknologi | Status |
| --- | --- | --- |
| Backend | Flask (`web.py`, satu berkas ±1.300 baris) | Berjalan |
| Frontend | HTML + CSS + JavaScript vanilla, satu halaman (`templates/index.html`) | Berjalan |
| Penyimpanan | SQLite `bank.db` (migriasi otomatis dari `atm_data.db` bila `bank.db` belum ada) | Berjalan |
| Sesi | Cookie session Flask + *idle timeout* 5 menit | Berjalan |
| Multi-perangkat | Server `0.0.0.0:5000`, dapat diakses lewat IP LAN | Berjalan |
| Akses internet dari jaringan lain | Cloudflare Tunnel *quick tunnel* (`https://*.trycloudflare.com`) ke `127.0.0.1:5000` | Berjalan (sementara, host harus nyala) |
| Test suite di repo | Belum ada berkas pengujian otomatis | Belum dimulai |

### Batasan yang Perlu Diketahui

1. **Ini simulasi, bukan layanan perbankan nyata.** Tidak ada uang asli, tidak ada enkripsi setingkat bank, dan nama bank dipakai sebagai tema simulasi.

2. **PIN tersimpan apa adanya (*plaintext*)** di kolom `accounts.pin`. SIMULASI ini ditujukan untuk pendidikan, bukan sistem nyata. Lihat [Roadmap](#roadmap).

3. **Kunci sesi bawaan untuk pengembangan.** `app.secret_key` mengambil env `ATM_SECRET_KEY`, dengan *fallback* tetap bila env kosong. Wajib diganti sebelum dipakai di luar mesin sendiri.

4. **Mode debug mati secara bawaan.** `web.py` hanya menyalakannya bila env `FLASK_DEBUG=1`. Jangan aktifkan debug saat dipaparkan ke publik; gunakan gunicorn untuk deployment.

5. **Login kartu yang belum terdaftar berperilaku khusus.** Bila nomor kartu valid panjangnya dan belum ada di database, `POST /api/login` membuat akun baru otomatis dengan PIN default `123456` dan saldo awal Rp 1.000.000. Pendaftaran resmi tetap tersedia lewat `/api/register`.

6. **`atm_data.db` adalah berkas lama (legacy).** Bila `bank.db` belum ada, isinya disalin menjadi `bank.db` dan dimigrasi (kolom `bank_code`, `failed_attempts`, `is_blocked` ditambahkan bila belum ada).

[Kembali ke Daftar Isi](#daftar-isi)

---

## Fitur yang Sudah Berjalan

| View | Nama | Yang Benar-Benar Dilakukan |
| --- | --- | --- |
| `bank-select` | Pilih Bank | 5 tombol bank (BRI, BCA, Mandiri, BNI, BSI) yang mengubah tema layar, logo, dan format nomor kartu; bank tersimpan di session (`POST /api/bank`) |
| `welcome` | Login | Input nomor kartu + PIN 6 digit lewat keypad layar atau keyboard; pratinjau kartu fisik berubah mengikuti digit yang diketik; status percobaan/blokir tampil dari `/api/card-status` |
| `register` | Daftar / Buat Kartu Baru | Nama, bank penerbit, nomor kartu sendiri (sesuai digit bank) atau acak otomatis, PIN + konfirmasi; saldo awal Rp 1.000.000; panel hasil berisi detail kartu untuk disalin |
| `menu` | Menu Utama | Cek saldo, tarik tunai, setor tunai, transfer, mutasi, ganti PIN, keluar; banner notifikasi transfer masuk + 5 transaksi terbaru; salin nomor kartu; sembunyi/tampil saldo |
| `balance` | Cek Saldo | Saldo terkini, waktu cek (WIB), status rekening aktif, tombol lihat struk saldo |
| `withdraw` | Tarik Tunai | Nominal cepat Rp 50.000–Rp 1.000.000 atau nominal bebas; ditolak bila melebihi saldo (`INSUFFICIENT_BALANCE`) |
| `deposit` | Setor Tunai | Input nominal bebas + chip cepat (+Rp 50.000 s.d. +Rp 1.000.000), langsung menambah saldo |
| `transfer` | Transfer Dana (3 langkah) | Langkah 1 pilih jenis → 2 isi detail → 3 konfirmasi + PIN. Jenis: `sesama` (gratis), `bank_lain` (admin Rp 6.500), `ewallet` (admin Rp 1.000), `luar_negeri` (admin Rp 50.000, SWIFT + konversi kurs). Minimal Rp 10.000 |
| `mutations` | Mutasi Rekening | Seluruh riwayat transaksi kartu: tanggal, jenis, jumlah bertanda +/−, saldo akhir, nomor referensi |
| `pin` | Ganti PIN | PIN lama + PIN baru + konfirmasi; PIN baru harus berbeda dari PIN lama |
| `receipt` | Struk Digital | Struk thermal berisi tanggal/jam, terminal, ref, kartu termasking, jenis, nominal, biaya admin, saldo akhir; dapat dicetak (hanya struk yang tercetak) |
| `goodbye` | Sesi Berakhir | Animasi kartu keluar; versi berbeda untuk logout manual dan logout otomatis 5 menit |

Fitur pendukung di semua view: jam real-time WIB, efek suara tombol/transaksi via Web Audio API (dapat dimatikan), tombol **GANTI BANK** kapan saja, indikator slot kartu & printer struk, dan pengingat sesi `MM:SS` yang berubah menjadi peringatan saat tersisa ≤ 30 detik.

### Aturan Bisnis yang Dijaga Kode

| Aturan | Nilai / Perilaku |
| --- | --- |
| Panjang nomor kartu per bank | BRI 15, BCA 10, Mandiri 13, BNI 10, BSI 10 digit (prefix: BRI `0021`, BCA `5289`, Mandiri `1320`, BNI `0194`, BSI `7110`) |
| PIN | Tepat 6 digit angka |
| Saldo awal kartu baru | Rp 1.000.000 |
| Batas nominal per transaksi tunai | Maksimum Rp 100.000.000 (`parse_positive_amount`) |
| Minimal transfer | Rp 10.000, ditambah biaya admin sesuai jenis |
| Percobaan PIN salah | 3 kali → `is_blocked = 1`; buka blokir lewat PIN Admin `999999` |
| Idle sesi | 5 menit tanpa aktivitas → logout otomatis (server + client) |
| Saldo tidak pernah negatif | Transaksi debit yang melebihi saldo ditolak sebelum saldo diubah |

[Kembali ke Daftar Isi](#daftar-isi)

---

## Arsitektur Sistem

```mermaid
flowchart LR
    subgraph Client["Browser (SPA — templates/index.html)"]
        UI["View: pilih bank, login,<br/>register, menu, transfer,<br/>mutasi, PIN, struk"]
        JS["static/js/app.js<br/>state, polling notifikasi 4 dtk,<br/>idle monitor, Web Audio"]
        CSS["static/css/style.css<br/>tema per bank via data-bank"]
    end

    subgraph Server["Flask — web.py"]
        PAGE["GET /"]
        API["18 route /api/*"]
        AUTH["login_required +<br/>idle check 5 menit"]
        TX["execute_balance_tx<br/>api_transfer (atomik)"]
    end

    subgraph DB["SQLite — bank.db (WAL, foreign_keys ON)"]
        ACC[("accounts")]
        TRX[("transactions")]
        NOTIF[("notifications")]
    end

    UI --> JS
    JS -->|"fetch JSON + cookie session"| API
    PAGE --> UI
    API --> AUTH
    AUTH --> TX
    TX --> ACC
    TX --> TRX
    TX -.->|"transfer antar-kartu"| NOTIF
```

| Lapisan | Berkas | Tanggung Jawab |
| --- | --- | --- |
| Halaman | `templates/index.html` | Satu halaman berisi semua view ATM; pergantian view dilakukan JavaScript |
| Gaya | `static/css/style.css` | Kerangka mesin ATM, kartu fisik realistis, tema per bank (`data-bank`), gaya cetak struk |
| Interaksi | `static/js/app.js` | Konfigurasi 5 bank, state sesi, keypad, polling `/api/notifications` tiap 4 detik, monitor idle, suara |
| API & logika | `web.py` | Semua route, validasi, transaksi saldo, blokir kartu, struk, seeding kartu demo |
| Data | `bank.db` | Tabel `accounts`, `transactions`, `notifications` |

[Kembali ke Daftar Isi](#daftar-isi)

---

## Struktur Data

### Tabel `accounts` — satu baris per kartu

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `card_number` | `TEXT` PK | Nomor kartu bersih (tanpa spasi), panjang sesuai bank penerbit |
| `pin` | `TEXT` NOT NULL | PIN 6 digit (plaintext — batas simulasi, lihat Roadmap) |
| `balance` | `INTEGER` NOT NULL | Saldo Rupiah terkini, tidak pernah negatif |
| `holder_name` | `TEXT` NOT NULL | Nama pemilik (huruf kapital) |
| `bank_code` | `TEXT` NOT NULL DEFAULT `'BCA'` | `BRI` / `BCA` / `MANDIRI` / `BNI` / `BSI` |
| `created_at` | `TEXT` NOT NULL | Waktu pembuatan format `dd/mm/yyyy HH:MM:SS` WIB |
| `failed_attempts` | `INTEGER` NOT NULL DEFAULT `0` | Jumlah PIN salah berturut-turut (direset saat login berhasil) |
| `is_blocked` | `INTEGER` NOT NULL DEFAULT `0` | `1` bila `failed_attempts` mencapai 3 |

### Tabel `transactions` — satu baris per mutasi

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | `INTEGER` PK AUTOINCREMENT | Urutan mutasi (terbaru = id terbesar) |
| `ref_no` | `TEXT` NOT NULL | Mis. `BCA26121510090387` — kode bank + tanggal-jam WIB + 2 byte hex acak |
| `card_number` | `TEXT` FK → `accounts` | Kartu pemilik mutasi |
| `tx_type` | `TEXT` NOT NULL | `Tarik Tunai`, `Setor Tunai`, `Transfer Sesama Bank`, `Pembukaan Kartu Baru`, dll. |
| `amount` | `INTEGER` NOT NULL | Nominal Rupiah (untuk transfer: nominal + biaya admin) |
| `direction` | `TEXT` NOT NULL | `credit` (masuk) atau `debit` (keluar) |
| `target_account` | `TEXT` DEFAULT `''` | Keterangan tujuan, mis. `8820192837 (ANDI PRATAMA)` |
| `balance_after` | `INTEGER` NOT NULL | Saldo sesudah transaksi |
| `created_at` | `TEXT` NOT NULL | Format `dd/mm/yyyy HH:MM:SS` WIB |

### Tabel `notifications` — transfer masuk antar-kartu

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | `INTEGER` PK AUTOINCREMENT | Urutan notifikasi |
| `card_number` | `TEXT` FK → `accounts` | Penerima notifikasi |
| `sender_card` | `TEXT` NOT NULL | Nomor kartu pengirim |
| `sender_name` | `TEXT` NOT NULL | Nama pengirim (untuk pesan) |
| `amount` | `INTEGER` NOT NULL | Nominal yang diterima |
| `message` | `TEXT` NOT NULL | Mis. `Kamu menerima transfer Rp 100.000 dari ...` |
| `is_read` | `INTEGER` DEFAULT `0` | `1` setelah ditandai dibaca |
| `created_at` | `TEXT` NOT NULL | Format WIB yang sama |

### Konstanta Penting di `web.py`

| Konstanta | Isi |
| --- | --- |
| `DEFAULT_PIN` / `ADMIN_UNBLOCK_PIN` | `123456` / `999999` |
| `INITIAL_BALANCE` | `1_000_000` |
| `MAX_PIN_ATTEMPTS` | `3` |
| `SESSION_IDLE_TIMEOUT_SECONDS` | `5 * 60` |
| `TRANSFER_ADMIN_FEES` | `sesama: 0`, `bank_lain: 6_500`, `ewallet: 1_000`, `luar_negeri: 50_000` |
| `EXCHANGE_RATES` | Kurs tetap 10 mata uang (USD 15.800 s.d. KRW 12) untuk transfer luar negeri |
| `BANKS` | Metadata per bank: nama hukum, terminal ID (`ATM-BRI-0412` dst.), lokasi |

[Kembali ke Daftar Isi](#daftar-isi)

---

## Alur Program Utama

```mermaid
flowchart LR
    A(["Buka /"]) --> B["Pilih bank<br/>POST /api/bank"]
    B --> C["Login: kartu + PIN 6 digit"]
    C --> D{"Kartu terblokir?"}
    D -->|"Ya"| E["Buka blokir<br/>PIN Admin 999999"]
    E --> C
    D -->|"Tidak"| F{"PIN benar?"}
    F -->|"Salah (ke-3)"| G["Kartu terblokir"]
    G --> E
    F -->|"Benar"| H["Menu utama<br/>polling notifikasi 4 dtk"]
    H --> I["Transaksi:<br/>saldo, tarik, setor, transfer, mutasi, ganti PIN"]
    I --> J["Struk digital"]
    J --> H
    H -.->|"idle 5 menit"| K(["Logout otomatis"])
    H -->|"Keluar"| L(["GET /api/logout → goodbye"])
```

[Kembali ke Daftar Isi](#daftar-isi)

---

## Alur Detail

### Login, Salah PIN 3 Kali, dan Blokir

```mermaid
flowchart TD
    A([Masukkan nomor kartu]) --> B["GET /api/card-status<br/>tampilkan percobaan / blokir"]
    B --> C["POST /api/login kartu + PIN"]
    C --> D{"PIN cocok?"}
    D -->|"Ya"| E["failed_attempts = 0<br/>session dibuat, timer 5 menit jalan"]
    D -->|"Tidak, ke-1/2"| F["failed_attempts + 1<br/>pesan Percobaan N dari 3"]
    D -->|"Tidak, ke-3"| G["is_blocked = 1<br/>Kartu Anda Terblokir, Silahkan Hubungi Bank"]
    G --> H["POST /api/unblock<br/>PIN Admin 999999"]
    H --> I["is_blocked = 0, failed_attempts = 0"]
    F --> C
    I --> C
```

### Transfer Terkonfirmasi PIN (termasuk kredit ke penerima)

```mermaid
flowchart TD
    A([Pilih jenis transfer]) --> B["Isi tujuan + nominal"]
    B --> C["Lookup nama penerima<br/>POST /api/transfer-lookup"]
    C --> D["Konfirmasi: nominal + biaya admin<br/>+ PIN 6 digit"]
    D --> E["POST /api/transfer"]
    E --> F{"PIN benar<br/>dan saldo ≥ nominal + admin?"}
    F -->|"Tidak"| G["Ditolak 401 / 400<br/>saldo tidak berubah"]
    F -->|"Ya, sesama/bank lain"| H["Debit pengirim<br/>Kredit penerima + mutasi Transfer Masuk<br/>+ baris notifications"]
    F -->|"Ya, e-wallet/luar negeri"| I["Debit pengirim<br/>tanpa kredit database<br/>nama tujuan diturunkan deterministik"]
    H --> J["Struk: ref, admin fee,<br/>konversi kurs bila luar negeri"]
    I --> J
```

### Sesi Idle 5 Menit

Aktivitas nyata pengguna (klik, ketik, sentuh) mereset timer di client dan, paling lambat tiap 30 detik, di server lewat `POST /api/session/ping`. Polling notifikasi latar belakang **tidak** mereset timer server. Lewat 5 menit, server menjawab `SESSION_TIMEOUT` dan client menampilkan view *goodbye* versi otomatis lalu mengeluarkan kartu.

[Kembali ke Daftar Isi](#daftar-isi)

---

## Referensi API

Basis: semua respons JSON berbentuk `{"ok": bool, "message": str, ...}`. Route bertanda 🔒 membutuhkan sesi login aktif dan belum idle-expired.

| Method & Path | Fungsi | Catatan |
| --- | --- | --- |
| `GET /` | Halaman utama SPA | Render `templates/index.html` |
| `POST /api/bank` | Simpan bank terpilih di session | Validasi terhadap 5 kode bank |
| `GET /api/session` | Status sesi + data akun + mutasi + notifikasi belum dibaca | Sekaligus memulihkan sesi setelah *refresh* |
| `POST /api/session/ping` 🔒 | Perpanjang timer idle server | Dipanggil client maks. tiap 30 detik saat aktif |
| `GET /api/card-status?card_number=` | `exists`, `is_blocked`, `failed_attempts` | Untuk banner percobaan di layar login |
| `POST /api/unblock` | Buka blokir dengan PIN Admin `999999` | Mereset `failed_attempts` dan `is_blocked` |
| `POST /api/register` | Buat kartu baru (201) | Saldo awal Rp 1.000.000 + mutasi `Pembukaan Kartu Baru`; nomor kartu dari input atau otomatis per bank |
| `POST /api/login` | Autentikasi kartu + PIN | Kartu valid yang belum terdaftar dibuat otomatis (lihat Batasan #5) |
| `GET /api/balance` 🔒 | Saldo terkini + struk `INFORMASI SALDO` | |
| `POST /api/withdraw` 🔒 | Tarik tunai | `{amount}`; `400 INSUFFICIENT_BALANCE` bila kurang |
| `POST /api/deposit` 🔒 | Setor tunai | `{amount}` |
| `GET /api/transfer-info` 🔒 | Biaya admin, kurs, daftar bank/e-wallet/negara tujuan | |
| `POST /api/transfer-lookup` 🔒 | Nama penerima dari `bank.db` (sesama/bank lain) | `404 CARD_NOT_FOUND` bila kartu tujuan tidak ada |
| `POST /api/transfer` 🔒 | Eksekusi transfer 4 jenis | Konfirmasi PIN di server; transfer antar-kartu mengkredit penerima + membuat notifikasi |
| `GET /api/notifications` 🔒 | Saldo + mutasi + notifikasi (belum & terakhir dibaca) | Dipakai polling client tiap 4 detik |
| `POST /api/notifications/read` 🔒 | Tandai notifikasi dibaca | Per `id` atau semua bila `id` kosong |
| `GET /api/mutations` 🔒 | Seluruh mutasi kartu + saldo | |
| `POST /api/change-pin` 🔒 | Ganti PIN | `{old_pin, new_pin, confirm_pin}` |
| `POST /api/logout` | Keluarkan kartu | Bank terpilih tetap dipertahankan di session |

[Kembali ke Daftar Isi](#daftar-isi)

---

## Referensi Fungsi

Fungsi inti di `web.py` (selain route handler di tabel API):

| Fungsi | Kegunaan |
| --- | --- |
| `get_db()` | Context manager koneksi SQLite: WAL, foreign key ON, commit/rollback otomatis |
| `init_db()` | Buat tabel (dan migrasi kolom lama), migrasikan `atm_data.db` bila perlu, *seed* 7 kartu demo |
| `login_required` | Decorator route terproteksi: cek sesi + idle 5 menit; mengecualikan polling notifikasi dari reset timer |
| `execute_balance_tx(...)` | Jalur tunggal tarik/setor: cek saldo → update → insert mutasi → bangun struk, dalam satu transaksi |
| `build_receipt(...)` | Payload struk seragam (ref, kartu termasking, terminal, nama hukum bank) untuk semua transaksi |
| `parse_positive_amount(raw)` | Validasi nominal: angka bulat positif, maksimum Rp 100.000.000 |
| `generate_unique_card_number(conn, bank)` | Nomor kartu acak unik sesuai prefix & panjang bank (maks. 100 percobaan) |
| `derive_target_name(...)` | Nama penerima deterministik untuk tujuan e-wallet/luar negeri |
| `mask_card` / `format_card_spaced` / `format_rupiah` | Tampilan nomor kartu dan Rupiah (`Rp 1.000.000`) |
| `now_wib_str()` / `generate_ref_no(bank)` | Timestamp WIB untuk struk/mutasi dan nomor referensi transaksi |

Di frontend, `static/js/app.js` memusatkan konfigurasi bank pada `BANK_CONFIGS` (logo, digit kartu, kartu demo, jaringan, call center) dan menghidupkan semua view lewat satu objek `state`.

[Kembali ke Daftar Isi](#daftar-isi)

---

## Struktur Direktori

```
.
├── web.py                  # Backend Flask: API, logika transaksi, init_db, seed kartu demo
├── requirements.txt        # flask>=3.0.0, gunicorn
├── render.yaml             # Blueprint deploy Render (1 worker, gunicorn)
├── Procfile                # Start command untuk platform berbasis Procfile (Railway, Fly.io, dll.)
├── bank.db                 # Database utama (dibuat otomatis saat pertama kali jalan)
├── atm_data.db             # Database lama (legacy) — hanya sumber migrasi ke bank.db
├── templates/
│   └── index.html          # Satu halaman: semua view ATM
├── static/
│   ├── css/
│   │   └── style.css       # Tema per bank, kartu fisik, struk, cetak
│   └── js/
│       └── app.js          # State, keypad, polling, idle monitor, suara Web Audio
└── README.md               # Dokumentasi ini
```

[Kembali ke Daftar Isi](#daftar-isi)

---

## Kartu Demo & Kredensial

Kartu berikut dibuat otomatis oleh `init_db()` bila belum ada di `bank.db`. Semua ber-PIN default **`123456`** dan saldo awal **Rp 1.000.000**.

| Bank | Nomor Kartu | Pemilik |
| --- | --- | --- |
| BRI | `002101001234501` | NASABAH DEMO BRI |
| BCA | `5289102938` | NASABAH DEMO BCA |
| Mandiri | `1320012345678` | NASABAH DEMO MANDIRI |
| BNI | `0194567890` | NASABAH DEMO BNI |
| BSI | `7110234567` | NASABAH DEMO BSI |
| BCA | `8820192837` | ANDI PRATAMA *(target transfer contoh)* |
| BCA | `5289102938475610` | NASABAH PRIORITAS (16 digit) |

- **PIN Admin buka blokir:** `999999` — dipakai tombol *Hubungi Admin / Buka Blokir* di layar login.
- Tombol **Isi Kartu Demo** di layar login mengisi nomor kartu sesuai bank yang dipilih.

[Kembali ke Daftar Isi](#daftar-isi)

---

## Panduan Instalasi

### Prasyarat

| Kebutuhan | Versi | Catatan |
| --- | --- | --- |
| Python | **3.10 atau lebih baru** | Wajib — kode memakai anotasi `tuple[int \| None, ...]` |
| Browser | Modern (Chrome/Edge/Firefox) | JavaScript wajib aktif |
| Git | Opsional | Hanya untuk clone |

### Langkah 1: Ambil Kode dan Siapkan Environment

```bash
git clone <url-repo-anda>
cd <folder-proyek>
```

Windows (PowerShell):

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install -r requirements.txt
```

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

### Langkah 2: Jalankan Server

```bash
py web.py        # Windows
python3 web.py   # Linux/macOS
```

Server mencetak alamat lokal dan LAN, misalnya:

```
ATM Mini Multi-User Server berjalan di: http://127.0.0.1:5000 dan http://192.168.1.10:5000
```

Perangkat lain di Wi-Fi yang sama (HP, laptop teman) dapat membuka alamat `http://<IP-LAN>:5000` dan bertransaksi/transfer antar-kartu langsung. Saat pertama kali jalan, `bank.db` dibuat dan 7 kartu demo di-*seed* otomatis (lihat [Kartu Demo](#kartu-demo--kredensial)).

### Langkah 3: Konfigurasi Produksi (Opsional)

- Ganti kunci sesi lewat environment variable `ATM_SECRET_KEY`.
- Di Linux/macOS, jalankan dengan gunicorn:

```bash
gunicorn -w 1 -b 0.0.0.0:5000 web:app
```

Satu worker disarankan karena database SQLite lokal dan sesi cookie satu proses cukup untuk skala simulasi/LAN.

### Deploy ke Render (gratis)

GitHub hanya menyimpan kode — backend Flask tidak bisa di-host di GitHub Pages. Untuk menayangkan web ini secara publik:

1. Buat akun di [render.com](https://render.com), lalu **New + → Web Service** dan hubungkan repo ini (atau pakai **Blueprint** agar `render.yaml` terbaca otomatis).
2. Build command: `pip install -r requirements.txt` — Start command: `gunicorn web:app --bind 0.0.0.0:$PORT --workers 1 --threads 4 --timeout 120` (sudah ada di `render.yaml` dan `Procfile`).
3. Set env `ATM_SECRET_KEY` dengan nilai acak panjang. Port dibaca dari `$PORT` secara otomatis.

Catatan plan gratis: layanan *sleep* setelah ±15 menit idle (akses pertama setelah bangun memakan waktu ±1 menit), dan filesystem bersifat ephemeral — `bank.db` di-seed ulang ke kartu demo setiap redeploy/restart. Platform berbasis `Procfile` (Railway, Fly.io) juga bisa memakai konfigurasi yang sama.

[Kembali ke Daftar Isi](#daftar-isi)

---

## Akses dari Jaringan Lain (Cloudflare Tunnel)

Alamat `http://127.0.0.1:5000` hanya bisa dibuka di laptop yang menjalankan server, dan `http://<IP-LAN>:5000` hanya bisa dibuka dari jaringan/Wi-Fi yang **sama** (IP LAN bersifat privat). Dari jaringan lain — misalnya data seluler atau Wi-Fi di tempat lain — kedua alamat itu tidak akan tembus. Perbedaannya diringkas di tabel ini:

| Cara | Link | Host harus nyala? | Nama link |
| --- | --- | --- | --- |
| Lokal | `http://127.0.0.1:5000` | Ya | — |
| Wi-Fi yang sama | `http://<IP-LAN>:5000` | Ya | — |
| Cloudflare Tunnel *quick tunnel* | `https://<acak>.trycloudflare.com` | Ya | Acak, **tidak bisa dipilih** |
| Deploy Render | `https://<nama>.onrender.com` | Tidak | Bisa dipilih saat deploy |

### Cara menjalankan Cloudflare Tunnel (Windows)

```powershell
# 1. Install cloudflared (sekali saja)
winget install --id Cloudflare.cloudflared -e --accept-package-agreements --accept-source-agreements

# Jika perintah `cloudflared` belum dikenali, tutup lalu buka lagi PowerShell.
# Lokasi bawaannya: "C:\Program Files (x86)\cloudflared\cloudflared.exe"

# 2. Pastikan Flask sudah jalan (di terminal lain)
py web.py

# 3. Jalankan tunnel — salin URL https://*.trycloudflare.com yang muncul di log
cloudflared tunnel --url http://127.0.0.1:5000 --no-autoupdate
```

Link publik yang sedang berjalan saat dokumentasi ini ditulis (17 Des 2026):

> https://cnet-showtimes-pgp-startup.trycloudflare.com

Link itu hanya berlaku selama proses tunnel di atas hidup — **akan berubah setiap tunnel di-restart**.

### Batasan *quick tunnel* (tanpa akun Cloudflare)

- **Nama link tidak bisa diganti.** Subdomain `*.trycloudflare.com` dibuat acak oleh Cloudflare.
- **Laptop/host harus tetap nyala** (tidak *sleep*) dan server Flask + tunnel jangan ditutup, karena web-nya berjalan dari mesin itu.
- Tunnel jenis ini **tidak punya jaminan uptime** dan tunduk pada Cloudflare Online Services Terms of Use; jangan dipakai untuk produksi serius.
- Karena ini simulasi dengan PIN *plaintext* (lihat [Batasan](#batasan-yang-perlu-diketahui)), jangan paparkan link ini ke publik luas dalam waktu lama.

### Kalau mau nama link yang tetap & rapi

- **Deploy ke Render** — link tetap, misalnya `https://atm-mini-multi-bank.onrender.com`, dan bisa dibuka walau laptop mati. Konfigurasinya sudah siap di `render.yaml` dan `Procfile` (lihat [Deploy ke Render](#deploy-ke-render-gratis)).
- **Named Tunnel + domain sendiri** — bila punya domain yang dikelola Cloudflare, tunnel bisa dipasang di subdomain sendiri, misalnya `https://atm.domainkamu.com`. Perlu akun Cloudflare dan login (`cloudflared tunnel login`).
- **Vercel tidak direkomendasikan untuk app ini.** Vercel memang bisa menjalankan Flask sebagai *serverless function*, tetapi filesystem-nya tidak bisa menyimpan data secara permanen, sehingga SQLite `bank.db` (saldo, mutasi, notifikasi) akan hilang/reset. Memakai Vercel berarti harus rombak kode mengganti SQLite dengan database cloud (mis. Turso/Neon) dan menambah *entrypoint* Vercel — untuk itu Render jauh lebih sederhana.

[Kembali ke Daftar Isi](#daftar-isi)

---

## Preview

Belum ada tangkapan layar di repo ini. Setelah menjalankan server, tampilan berikut dapat dibuka langsung dari alamat lokal/LAN:

1. **Pilih Bank** — 5 kartu bank; tema layar berubah mengikuti pilihan.
2. **Login** — kartu fisik realistis, pratinjau digit, keypad layar, banner percobaan PIN.
3. **Menu Utama** — tombol kiri/kanan ala ATM asli, banner notifikasi transfer masuk, 5 transaksi terbaru.
4. **Transfer 3 langkah** — pilih jenis → detail (termasuk dropdown bank/e-wallet/negara dan kurs) → konfirmasi + PIN.
5. **Struk Digital** — struk thermal yang dapat dicetak (`Media print` hanya mencetak struk, selebar 320px).

[Kembali ke Daftar Isi](#daftar-isi)

---

## Hasil Pengujian

Belum ada test suite otomatis di repo. Pengujian berikut dijalankan manual sebagai *smoke test* Flask `test_client` terhadap salinan proyek di folder temp (database baru, 7 kartu demo ter-*seed*), sehingga `bank.db` Anda tidak ikut berubah:

| # | Skenario | Hasil |
| --- | --- | --- |
| 1 | `GET /` memuat halaman ATM | Lulus (200) |
| 2 | `GET /api/session` tanpa login → `authenticated: false` | Lulus |
| 3 | `GET /api/balance` tanpa login → 401 | Lulus |
| 4 | `POST /api/register` kartu BCA baru → saldo Rp 1.000.000 (201) | Lulus |
| 5 | Login dengan PIN kartu baru | Lulus |
| 6 | `POST /api/deposit` Rp 50.000 → saldo Rp 1.050.000 | Lulus |
| 7 | Tarik tunai melebihi saldo → `400 INSUFFICIENT_BALANCE` | Lulus |
| 8 | Transfer sesama bank Rp 100.000 ke ANDI PRATAMA (`8820192837`) → saldo pengirim Rp 950.000 | Lulus |
| 9 | Penerima ter-credit menjadi Rp 1.100.000 dan menerima notifikasi | Lulus |
| 10 | `GET /api/card-status` kartu demo BRI | Lulus |
| 11 | 3 kali PIN salah → kartu terblokir | Lulus |
| 12 | Buka blokir dengan PIN Admin `999999` | Lulus |

**Total: 12/12 skenario smoke test lulus.**

[Kembali ke Daftar Isi](#daftar-isi)

---

## Roadmap

| Rencana | Alasan |
| --- | --- |
| Hash PIN (mis. `werkzeug.security`) sebelum disimpan | Menghilangkan batas *plaintext* poin #2 |
| Hapus pembuatan akun otomatis di `/api/login` | Satu jalur pendaftaran yang jelas lewat `/api/register` |
| Pisah `web.py` menjadi modul (config, db, auth, routes) | `web.py` kini ±1.300 baris dalam satu berkas |
| Tambahkan test otomatis (`pytest`) untuk skenario tabel Hasil Pengujian | Smoke test di atas belum menjadi berkas di repo |
| Tambahkan berkas `LICENSE` dan screenshot di bagian Preview | Melengkapi dokumentasi seperti proyek lain |
| `.gitignore` untuk `bank.db`, `__pycache__`, `.venv` | Database adalah data runtime, bukan kode sumber |

[Kembali ke Daftar Isi](#daftar-isi)

---

## Lisensi

Belum ada berkas `LICENSE` di repo ini — tambahkan bila proyek akan dibagikan/dipublikasikan.

[Kembali ke Daftar Isi](#daftar-isi)
