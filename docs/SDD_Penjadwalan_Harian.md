# Aplikasi Penjadwalan Kegiatan Harian
## Android — Software Design Document (SDD)

---

> **Versi 1.0 | Mei 2026 | Platform: Android (Flutter)**
>
> *Dokumen ini bersifat rahasia dan hanya untuk keperluan internal.*

---

## Daftar Isi

1. [Pendahuluan](#1-pendahuluan)
2. [Gambaran Umum Sistem](#2-gambaran-umum-sistem)
3. [Arsitektur Sistem](#3-arsitektur-sistem)
4. [Desain Database](#4-desain-database)
5. [Desain Fitur & Alur Kerja](#5-desain-fitur--alur-kerja)
6. [Desain UI/UX](#6-desain-uiux)
7. [Arsitektur Notifikasi & Alarm](#7-arsitektur-notifikasi--alarm)
8. [Spesifikasi Modul & Komponen](#8-spesifikasi-modul--komponen)
9. [Keamanan & Performa](#9-keamanan--performa)
10. [Rencana Implementasi](#10-rencana-implementasi)
11. [Strategi Pengujian](#11-strategi-pengujian)
12. [Lampiran](#12-lampiran)

---

## 1. Pendahuluan

### 1.1 Tujuan Dokumen

Dokumen Software Design Document (SDD) ini mendefinisikan arsitektur, komponen, antarmuka, dan mekanisme teknis untuk aplikasi mobile **Penjadwalan Kegiatan Harian**. Dokumen ini menjadi acuan utama bagi tim pengembang, desainer, dan pemangku kepentingan dalam membangun aplikasi dari fase desain hingga implementasi.

### 1.2 Ruang Lingkup

Aplikasi Penjadwalan Kegiatan Harian adalah aplikasi mobile Android yang dibangun menggunakan framework Flutter, memungkinkan pengguna untuk:

- Membuat dan mengelola jadwal kegiatan harian secara terstruktur
- Mengatur alarm dan pengingat (reminder) otomatis untuk setiap kegiatan
- Menambahkan catatan (note) pada setiap aktivitas terjadwal
- Melacak dan memvisualisasikan progres penyelesaian kegiatan harian
- Mendapatkan notifikasi motivasional untuk mendorong konsistensi
- Membangun kebiasaan melalui sistem streak dan gamifikasi

### 1.3 Definisi & Akronim

| Istilah | Definisi |
|---|---|
| SDD | Software Design Document – dokumen teknis perancangan perangkat lunak |
| UI | User Interface – antarmuka pengguna aplikasi mobile |
| UX | User Experience – pengalaman keseluruhan pengguna saat menggunakan aplikasi |
| API | Application Programming Interface – antarmuka komunikasi antar komponen/sistem |
| Local DB | Database lokal pada perangkat pengguna (SQLite / Hive) |
| Push Notif | Notifikasi yang dikirimkan ke perangkat meskipun aplikasi tidak aktif |
| Streak | Jumlah hari berturut-turut pengguna menyelesaikan semua jadwal hariannya |
| Progress | Persentase kegiatan yang berhasil diselesaikan dalam periode tertentu |
| Template | Jadwal preset siap pakai yang dapat diimpor pengguna |
| Multi-Schedule | Kemampuan mengaktifkan lebih dari satu jadwal berbeda per hari |

### 1.4 Referensi

- Software Requirements Specification (SRS) – Penjadwalan Kegiatan Harian v1.0
- Material Design 3 Guidelines – Google
- Android Developer Guidelines – developer.android.com
- Duolingo App UX Pattern Study – Internal Research
- Flutter Documentation – flutter.dev

---

## 2. Gambaran Umum Sistem

### 2.1 Deskripsi Aplikasi

Aplikasi ini dirancang dengan filosofi **"scheduling made motivating"** – menggabungkan kenyamanan manajemen jadwal harian dengan mekanisme gamifikasi ala Duolingo dan visualisasi progres seperti aplikasi kebugaran (workout tracker). Pengguna dapat mendefinisikan blok waktu kegiatan, mengatur alarm berbasis waktu, menerima reminder sebelum aktivitas dimulai, serta memantau konsistensi mereka melalui dashboard progres yang informatif dan memotivasi.

### 2.2 Fitur Utama

| ID | Fitur | Deskripsi Singkat | Prioritas |
|---|---|---|---|
| F-01 | Manajemen Jadwal | Buat, edit, hapus jadwal kegiatan harian dengan nama, waktu, dan ikon | Tinggi |
| F-02 | Alarm Kegiatan | Alarm berbunyi tepat pada waktu kegiatan yang ditetapkan | Tinggi |
| F-03 | Reminder Sebelum Kegiatan | Notifikasi pengingat N menit sebelum waktu kegiatan | Tinggi |
| F-04 | Note per Kegiatan | Pengguna dapat menambahkan catatan teks bebas pada setiap kegiatan | Sedang |
| F-05 | Pelacak Progres Harian | Dashboard menampilkan % kegiatan selesai hari ini | Tinggi |
| F-06 | Streak & Gamifikasi | Hitungan hari berturut-turut semua jadwal terselesaikan | Sedang |
| F-07 | Riwayat Kegiatan | Grafik mingguan/bulanan penyelesaian kegiatan | Sedang |
| F-08 | Template Jadwal | Jadwal preset yang dapat diimpor pengguna (Pagi Muslim, Workout, dll) | Rendah |
| F-09 | Multi-Schedule | Lebih dari satu template jadwal yang dapat diaktifkan berbeda hari | Sedang |
| F-10 | Notifikasi Motivasional | Pesan dorongan semangat jika pengguna melewatkan kegiatan | Sedang |

### 2.3 Pengguna Target

Aplikasi ini ditujukan untuk individu dewasa (15–45 tahun) yang ingin membangun rutinitas harian yang konsisten, khususnya dengan kegiatan ibadah, olahraga, dan produktivitas. Tidak diperlukan keahlian teknis khusus untuk menggunakan aplikasi.

---

## 3. Arsitektur Sistem

### 3.1 Pola Arsitektur

Aplikasi ini mengadopsi pola arsitektur **Clean Architecture** yang dikombinasikan dengan **BLoC (Business Logic Component)** pattern untuk state management. Pendekatan ini memisahkan kepedulian (separation of concerns) antara UI, logika bisnis, dan sumber data secara tegas.

```
🏗️ Lapisan Arsitektur Clean Architecture

Presentation Layer (Flutter Widgets + BLoC)
        ↓
Domain Layer (Use Cases + Entities)
        ↓
Data Layer (Repositories + Data Sources)
        ↓
Local Storage (SQLite/Hive) + System Services (AlarmManager / Local Notifications)
```

### 3.2 Diagram Arsitektur Komponen

| Lapisan | Komponen | Teknologi / Framework |
|---|---|---|
| Presentation | Halaman UI, Widget, BLoC Cubit, State | Flutter, Dart |
| Domain | Use Cases, Entities, Repository Interface | Pure Dart |
| Data | Repository Impl, Local Data Source, Models | Dart, SQLite, Hive |
| Platform Services | Alarm, Notifikasi, Audio, Background Task | flutter_local_notifications, android_alarm_manager_plus, audioplayers |
| State Management | BLoC / Cubit Pattern | flutter_bloc |
| Navigation | Routing deklaratif | go_router |
| Dependency Injection | Service Locator | get_it |

### 3.3 Teknologi Stack

| Kategori | Pilihan Teknologi | Alasan |
|---|---|---|
| Framework | Flutter 3.x (Dart) | Framework utama Android, min SDK 21 (Android 5.0 Lollipop) |
| Database Lokal | SQLite (via sqflite) | Terstruktur, query kompleks, relasi antar tabel |
| Key-Value Store | Hive / SharedPreferences | Preferensi pengguna, settings ringan |
| Notifikasi | flutter_local_notifications | Mendukung scheduled notification, sound custom |
| Alarm | android_alarm_manager_plus + AlarmManager API | Alarm tepat waktu bahkan saat app ditutup |
| Grafik & Chart | fl_chart | Grafik progres yang menarik dan customizable |
| State Mgmt | flutter_bloc | Predictable state, testable, standar industri |
| Routing | go_router | Deklaratif, deep-link support |
| DI Container | get_it | Ringan, mudah mock saat testing |

---

## 4. Desain Database

### 4.1 Gambaran Umum

Database lokal menggunakan **SQLite** yang diakses melalui package `sqflite`. Seluruh data disimpan on-device untuk menjamin privasi pengguna dan kemampuan offline. Terdapat **6 tabel utama** yang saling berelasi, mencakup jadwal, item kegiatan, catatan, log aktivitas, template jadwal, dan pengaturan pengguna.

### 4.2 Entity Relationship Overview

```
📈 Relasi Antar Entitas

schedule_templates (1) → (*) schedules
        schedules (1) ←→ (*) schedule_items
   schedule_items (1) → (1) notes
   schedule_items (1) → (*) activity_logs
     activity_logs → Streak Calculation
          users (1) → (*) schedules
    user_settings → Global App Config
```

### 4.3 Skema Tabel

#### Tabel: `schedules`

| Kolom | Tipe | Constraint | Deskripsi |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | ID unik jadwal |
| template_id | INTEGER | FOREIGN KEY (schedule_templates.id), NULLABLE | Referensi ke template asal (jika dibuat dari template) |
| name | TEXT | NOT NULL | Nama jadwal, contoh: 'Rutinitas Pagi' |
| description | TEXT | | Deskripsi singkat jadwal |
| is_active | INTEGER | DEFAULT 1 | Status aktif (1=aktif, 0=nonaktif) |
| active_days | TEXT | | Hari aktif dalam JSON, contoh: `[1,2,3,4,5]` |
| created_at | TEXT | NOT NULL | Timestamp pembuatan |
| updated_at | TEXT | NOT NULL | Timestamp terakhir diubah |

#### Tabel: `schedule_items`

| Kolom | Tipe | Constraint | Deskripsi |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | ID unik item kegiatan |
| schedule_id | INTEGER | FOREIGN KEY (schedules.id) | Referensi ke jadwal induk |
| title | TEXT | NOT NULL | Nama kegiatan, cth: 'Shalat Subuh' |
| description | TEXT | | Deskripsi tambahan kegiatan |
| start_time | TEXT | NOT NULL | Waktu mulai format HH:mm |
| duration_minutes | INTEGER | DEFAULT 30 | Durasi kegiatan dalam menit |
| icon_name | TEXT | | Nama ikon Material/custom |
| color_hex | TEXT | | Warna label kegiatan |
| alarm_enabled | INTEGER | DEFAULT 1 | Alarm aktif (1=ya) |
| reminder_minutes | INTEGER | DEFAULT 10 | Menit sebelum kegiatan untuk reminder |
| sort_order | INTEGER | DEFAULT 0 | Urutan tampil dalam jadwal |
| created_at | TEXT | NOT NULL | Timestamp pembuatan |

#### Tabel: `notes`

| Kolom | Tipe | Constraint | Deskripsi |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | ID unik catatan |
| schedule_item_id | INTEGER | FOREIGN KEY (schedule_items.id) | Referensi ke kegiatan |
| content | TEXT | NOT NULL | Isi catatan teks bebas |
| updated_at | TEXT | NOT NULL | Timestamp terakhir diedit |

#### Tabel: `activity_logs`

| Kolom | Tipe | Constraint | Deskripsi |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | ID unik log |
| schedule_item_id | INTEGER | FOREIGN KEY (schedule_items.id) | Kegiatan yang dicatat |
| log_date | TEXT | NOT NULL | Tanggal aktivitas (YYYY-MM-DD) |
| status | TEXT | NOT NULL | `done` / `skipped` / `missed` |
| completed_at | TEXT | | Waktu penyelesaian aktual |
| created_at | TEXT | NOT NULL | Timestamp record dibuat |

#### Tabel: `schedule_templates`

| Kolom | Tipe | Constraint | Deskripsi |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | ID unik template |
| name | TEXT | NOT NULL | Nama template, cth: 'Rutinitas Pagi Muslim' |
| description | TEXT | | Deskripsi template |
| category | TEXT | | Kategori: ibadah / olahraga / produktivitas / umum |
| thumbnail_icon | TEXT | | Nama ikon representasi template |
| items_json | TEXT | NOT NULL | Daftar kegiatan dalam format JSON |
| is_builtin | INTEGER | DEFAULT 0 | 1=bawaan sistem, 0=buatan pengguna |
| created_at | TEXT | NOT NULL | Timestamp pembuatan |

#### Tabel: `user_settings`

| Kolom | Tipe | Deskripsi |
|---|---|---|
| key | TEXT (PK) | Kunci pengaturan, cth: `theme`, `notification_sound`, `motivational_notif_enabled` |
| value | TEXT | Nilai pengaturan dalam bentuk string |
| updated_at | TEXT | Timestamp terakhir diubah |

---

## 5. Desain Fitur & Alur Kerja

### 5.1 Manajemen Jadwal & Item Kegiatan

#### 5.1.1 Membuat Jadwal Baru

1. Pengguna membuka halaman utama, menekan tombol **'+ Jadwal Baru'**
2. Form input muncul: nama jadwal, deskripsi, pilihan hari aktif
3. Opsional: pilih dari daftar template yang tersedia (F-08)
4. Pengguna menyimpan, sistem membuat record di tabel `schedules`
5. Halaman dialihkan ke daftar item kegiatan jadwal tersebut (kosong / terisi dari template)

```mermaid
flowchart TD
    A([Pengguna buka Halaman Utama]) --> B[Tekan tombol '+ Jadwal Baru']
    B --> C[Tampilkan Form Input\nNama · Deskripsi · Hari Aktif]
    C --> D{Gunakan Template?}
    D -- Ya --> E[Tampilkan Daftar Template]
    E --> F[Pengguna Pilih Template]
    F --> G[Pre-fill Form dari Template]
    G --> H[Pengguna Simpan]
    D -- Tidak --> H
    H --> I{Validasi Form}
    I -- Gagal --> J[Tampilkan Pesan Error]
    J --> C
    I -- Sukses --> K[(Simpan ke tabel schedules)]
    K --> L{Dari Template?}
    L -- Ya --> M[(Buat schedule_items\ndari items_json template)]
    L -- Tidak --> N[Schedule Item Kosong]
    M --> O([Redirect ke Schedule Detail Screen])
    N --> O
```

#### 5.1.2 Menambah Item Kegiatan

1. Pada halaman jadwal, pengguna menekan **'+ Tambah Kegiatan'**
2. Form input: nama kegiatan, jam mulai (time picker), durasi, ikon, warna
3. Pengaturan alarm: toggle alarm, pilih waktu reminder (5/10/15/30 menit sebelum)
4. Sistem menyimpan ke tabel `schedule_items`
5. Sistem menjadwalkan alarm & reminder via `flutter_local_notifications`

```mermaid
flowchart TD
    A([Halaman Schedule Detail]) --> B[Tekan '+ Tambah Kegiatan']
    B --> C[Tampilkan Form Input\nNama · Jam Mulai · Durasi · Ikon · Warna]
    C --> D[Atur Preferensi Alarm\nToggle ON/OFF]
    D --> E{Alarm Aktif?}
    E -- Ya --> F[Pilih Waktu Reminder\n5 / 10 / 15 / 30 menit sebelum]
    F --> G[Pengguna Simpan]
    E -- Tidak --> G
    G --> H{Validasi Form}
    H -- Gagal --> I[Tampilkan Pesan Error]
    I --> C
    H -- Sukses --> J[(Simpan ke tabel schedule_items)]
    J --> K{Alarm Aktif?}
    K -- Ya --> L[ScheduleAlarmUseCase\nHitung timestamp alarm]
    L --> M[Daftarkan Alarm ke OS\nID = schedule_item_id x 1000]
    M --> N[Jadwalkan Reminder\ntimestamp = start_time - reminder_minutes]
    N --> O([Kembali ke Schedule Detail\nItem baru tampil di list])
    K -- Tidak --> O
```

> 💡 **Contoh Data Kegiatan Pengguna**
>
> `04:00` – Bangun Pagi (alarm: aktif, reminder: 5 mnt sebelum)
> `04:30` – Shalat Subuh (alarm: aktif, reminder: 10 mnt sebelum)
> `06:00` – Mandi & Persiapan (alarm: aktif)
> `07:00` – Sarapan (alarm: aktif, durasi: 30 mnt)

#### 5.1.3 Multi-Schedule (F-09)

- Pengguna dapat memiliki lebih dari satu jadwal aktif secara bersamaan
- Setiap jadwal memiliki `active_days` yang dapat dikonfigurasi berbeda
- Contoh: Jadwal "Weekday" aktif Senin–Jumat, Jadwal "Weekend" aktif Sabtu–Minggu
- Semua item dari jadwal aktif pada hari tersebut ditampilkan di Today Screen secara terurut

```mermaid
flowchart TD
    A([App dibuka / Hari berganti]) --> B[GetTodayItemsUseCase\nambil hari ini: Senin–Minggu]
    B --> C[(Query schedules\nwhere is_active = 1)]
    C --> D[Filter jadwal\nyang active_days mengandung hari ini]
    D --> E{Ada lebih dari\nsatu jadwal aktif?}
    E -- Ya --> F[Kumpulkan semua schedule_items\ndari tiap jadwal yang lolos filter]
    E -- Tidak --> G[Ambil schedule_items\ndari satu jadwal aktif]
    F --> H[Gabungkan & urutkan\nberdasarkan start_time ASC]
    G --> H
    H --> I([Tampilkan di Today Screen\nsebagai satu daftar terurut])
```

### 5.2 Sistem Alarm & Reminder

Alarm dan reminder merupakan fitur kritis yang harus bekerja bahkan ketika aplikasi dalam kondisi tertutup (background/killed). Implementasi dilakukan melalui Android AlarmManager API yang dikombinasikan dengan BroadcastReceiver untuk ketepatan alarm.

| Aspek | Implementasi Android | Keterangan |
|---|---|---|
| Alarm tepat waktu | `AlarmManager.setExactAndAllowWhileIdle()` | Berfungsi meski layar mati / Doze mode aktif |
| Notifikasi background | `BroadcastReceiver` + `NotificationManager` | Alarm tetap muncul saat app di-force stop |
| Suara alarm | `audioplayers` via background Isolate | Suara custom MP3/WAV didukung penuh |
| Izin sistem | `SCHEDULE_EXACT_ALARM` + `USE_EXACT_ALARM` (Android 12+) | Runtime permission wajib di Android 12+ |
| Ketepatan waktu | ±1-2 detik (`setExactAndAllowWhileIdle`) | Lebih tepat dibanding `setExact()` biasa |
| Boot receiver | `RECEIVE_BOOT_COMPLETED` + `BootBroadcastReceiver` | Jadwal ulang alarm setelah restart perangkat |
| Foreground Service | Opsional untuk alarm audio panjang | Mencegah sistem mematikan proses audio |

#### 5.2.1 Alur Penjadwalan Alarm

1. Pengguna menyimpan kegiatan dengan alarm aktif
2. Use case `ScheduleAlarmUseCase` dipanggil dengan data `start_time`
3. `AlarmService` menghitung timestamp berikutnya berdasarkan hari aktif jadwal
4. Alarm didaftarkan ke sistem OS dengan ID unik (`schedule_item_id * 1000`)
5. Reminder dijadwalkan dengan offset: `start_time - reminder_minutes`
6. Saat alarm terpicu, sistem memainkan suara dan menampilkan notifikasi
7. Pengguna dapat memilih **'Selesai'** atau **'Tunda'** dari notifikasi

```mermaid
flowchart TD
    A([Kegiatan disimpan\nalarm_enabled = 1]) --> B[ScheduleAlarmUseCase\ndipanggil dengan start_time]
    B --> C[AlarmService\nhitung next timestamp\nberdasarkan active_days]
    C --> D{Android 12+?}
    D -- Ya --> E{SCHEDULE_EXACT_ALARM\ndiberikan?}
    E -- Ya --> F[setExactAndAllowWhileIdle\nalarm_id = item_id x 1000]
    E -- Tidak --> G[Fallback: notifikasi reminder\nbiasa tanpa suara custom]
    D -- Tidak --> F
    F --> H[Jadwalkan Reminder\nalarm_id = item_id x 1000 + 1\nwaktu = start_time - reminder_minutes]
    H --> I([Alarm & Reminder terdaftar di OS])
    I --> J{Waktu alarm tiba}
    J --> K[BroadcastReceiver terpicu]
    K --> L[Mainkan suara alarm\nvia audioplayers Isolate]
    L --> M[Tampilkan Notifikasi\nchannel: alarm_channel]
    M --> N{Aksi Pengguna}
    N -- Selesai --> O[(Catat ActivityLog\nstatus = done)]
    N -- Tunda --> P[Jadwalkan ulang\n+10 menit]
    P --> J
    O --> Q([Update Progress Ring\ndi Today Screen])
```

### 5.3 Template Jadwal (F-08)

Template jadwal adalah kumpulan kegiatan preset yang dapat langsung diimpor oleh pengguna.

- Template bawaan sistem meliputi: Rutinitas Pagi Muslim, Workout Pagi, Produktivitas Kerja, Rutinitas Malam
- Template tersimpan di tabel `schedule_templates` dengan kolom `items_json` berisi definisi kegiatan
- Pengguna dapat menyimpan jadwal yang telah dikustomisasi sebagai template baru
- Saat mengimpor template, sistem membuat record baru di `schedules` + `schedule_items` tanpa mengubah template asli

```mermaid
flowchart TD
    A([Pengguna buka Template Screen]) --> B[(Load schedule_templates\ndari SQLite)]
    B --> C[Tampilkan Grid Template\ndengan filter kategori]
    C --> D{Aksi Pengguna}

    D -- Preview --> E[Tampilkan isi items_json\nsebagai daftar kegiatan]
    E --> F{Lanjut Impor?}
    F -- Tidak --> C
    F -- Ya --> G

    D -- Impor Langsung --> G[ImportTemplateUseCase\nTemplate ID dikirim]
    G --> H[(Buat record baru\ndi tabel schedules\ndengan template_id referensi)]
    H --> I[(Parse items_json\nbuat schedule_items\nsatu per satu)]
    I --> J[Jadwalkan alarm\ntiap item jika alarm_enabled]
    J --> K([Redirect ke Schedule Detail\njadwal baru siap digunakan])

    D -- Simpan Jadwal sebagai Template --> L[SaveAsTemplateUseCase\nSchedule ID dikirim]
    L --> M[Serialize schedule_items\nke format items_json]
    M --> N[(Simpan ke schedule_templates\nis_builtin = 0)]
    N --> O([Template tersimpan\nmuncul di Template Screen])
```

### 5.4 Catatan (Note) per Kegiatan (F-04)

Setiap item kegiatan memiliki satu catatan teks bebas. Catatan dapat diakses melalui ikon buku/pensil pada kartu kegiatan.

- Editor teks sederhana dengan dukungan multiline
- Auto-save saat pengguna keluar dari halaman editor (debounce 500ms)
- Catatan kosong tidak ditampilkan pada ringkasan jadwal
- Timestamp terakhir diedit ditampilkan di bawah konten catatan

```mermaid
flowchart TD
    A([Pengguna tap ikon Note\npada kartu kegiatan]) --> B[NoteCubit: loadNote\nambil note by schedule_item_id]
    B --> C{Note sudah ada?}
    C -- Ya --> D[Tampilkan Note Editor\ndengan konten existing]
    C -- Tidak --> E[Tampilkan Note Editor\nkosong / placeholder]
    D --> F[Pengguna mengedit teks]
    E --> F
    F --> G{Pengguna keluar\ndari halaman editor}
    G --> H{Konten berubah?}
    H -- Tidak --> I([Kembali ke kartu kegiatan\ntanpa perubahan])
    H -- Ya --> J{Konten kosong?}
    J -- Ya --> K[(Hapus record note\njika sebelumnya ada)]
    J -- Tidak --> L[Debounce 500ms]
    L --> M[(SaveNoteUseCase\nUpsert ke tabel notes\nupdate updated_at)]
    M --> N([Kembali ke kartu kegiatan\nikon note aktif / badge updated])
    K --> I
```

### 5.5 Sistem Progres & Gamifikasi

#### 5.5.1 Pelacak Progres Harian (F-05)

Tampilan utama progres berupa lingkaran progress bar yang menunjukkan persentase kegiatan hari ini yang telah diselesaikan.

| Komponen UI | Deskripsi |
|---|---|
| Circular Progress Ring | Lingkaran besar di atas halaman utama; warna berubah: merah → kuning → hijau seiring persentase naik |
| Counter Kegiatan | `X dari Y kegiatan selesai hari ini` |
| Kartu Kegiatan | Daftar semua kegiatan hari ini dengan status (selesai/terlewat/mendatang) |
| Grafik Mingguan | Bar chart 7 hari terakhir, tinggi bar = % kegiatan selesai |
| Grafik Bulanan | Heatmap kalender (seperti GitHub contribution graph) |
| Streak Counter | Badge berapi 🔥 menampilkan jumlah hari streak berturut-turut |

```mermaid
flowchart TD
    A([Today Screen dibuka\natau Pull-to-Refresh]) --> B[GetTodayItemsUseCase\nambil semua item hari ini]
    B --> C[(Query activity_logs\nwhere log_date = today)]
    C --> D[Hitung total item Y\ndan item selesai X]
    D --> E[Kalkulasi persentase\npct = X / Y x 100]
    E --> F{Nilai persentase}
    F -- 0–39% --> G[Progress Ring: Merah\nteks: Ayo mulai kegiatanmu!]
    F -- 40–79% --> H[Progress Ring: Kuning\nteks: Terus semangat!]
    F -- 80–100% --> I[Progress Ring: Hijau\nteks: Luar biasa!]
    G --> J[Render Kartu Kegiatan\ndengan label status]
    H --> J
    I --> J
    J --> K{Status tiap item}
    K -- done --> L[Label Hijau: Selesai ✓]
    K -- missed --> M[Label Merah: Terlewat ✗]
    K -- upcoming --> N[Label Abu: Mendatang ⏱]
    L --> O([Today Screen terupdate\nProgress Ring + Daftar Kartu])
    M --> O
    N --> O
```

#### 5.5.2 Mekanisme Streak (F-06)

- Streak bertambah **+1** jika seluruh kegiatan aktif pada hari tersebut ditandai selesai sebelum tengah malam
- Streak akan **reset ke 0** jika ada hari yang terlewat tanpa menyelesaikan semua kegiatan
- Streak terpanjang (best streak) disimpan terpisah dan tidak pernah di-reset
- Pencapaian streak tertentu (7, 30, 100 hari) membuka achievement badge

```mermaid
flowchart TD
    A([Tengah malam tiba\n00:00 WIB]) --> B[GetStreakUseCase\ndipanggil oleh AlarmManager]
    B --> C[(Query activity_logs\nwhere log_date = kemarin)]
    C --> D{Semua kegiatan\nberstatus done?}
    D -- Ya --> E[Streak +1]
    E --> F[(Update streak_count\ndi user_settings)]
    F --> G{streak_count lebih besar\ndari best_streak?}
    G -- Ya --> H[(Update best_streak\n= streak_count)]
    G -- Tidak --> I{Streak mencapai\nmilestone?}
    H --> I
    I -- 7 / 30 / 100 hari --> J[Kirim notifikasi\nchannel: streak_channel\nUnlock achievement badge]
    I -- Tidak --> K([Streak counter\ndi Today Screen terupdate])
    J --> K
    D -- Tidak --> L{Ada hari yang\nbenar-benar dilewati\ntanpa satu pun done?}
    L -- Ya --> M[Streak reset ke 0]
    M --> N[(Update streak_count = 0\ndi user_settings)]
    N --> O[Kirim notifikasi motivasional\nStreak terputus]
    O --> K
    L -- Tidak --> P[Streak tetap\ntidak berubah]
    P --> K
```

#### 5.5.3 Riwayat Kegiatan (F-07)

- Grafik mingguan interaktif: tap pada bar untuk melihat detail kegiatan hari tersebut
- Heatmap kalender bulanan dengan gradasi warna berdasarkan persentase penyelesaian
- Filter riwayat berdasarkan jadwal spesifik atau semua jadwal
- Export riwayat ke format CSV (opsional)

```mermaid
flowchart TD
    A([Pengguna buka Progress Screen]) --> B{Pilih tampilan}
    B -- Mingguan --> C[GetHistoryUseCase\ndate_range = 7 hari terakhir]
    B -- Bulanan --> D[GetHistoryUseCase\ndate_range = 30 hari terakhir]
    C --> E[(Query activity_logs\nGROUP BY log_date\nCOUNT done / total)]
    D --> E
    E --> F[Hitung % penyelesaian\nper hari]
    F --> G{Tampilan aktif}
    G -- Mingguan --> H[Render Bar Chart\n7 bar · tinggi = %\nfl_chart]
    G -- Bulanan --> I[Render Heatmap Kalender\ngradasi warna per sel hari\nfl_chart]
    H --> J{Pengguna tap bar?}
    J -- Ya --> K[Tampilkan Detail Hari\ndaftar kegiatan + statusnya]
    J -- Tidak --> L([Progress Screen\nstatis tertampil])
    K --> L
    I --> L
    L --> M{Pengguna tap\nExport CSV?}
    M -- Ya --> N[GetHistoryUseCase\nambil semua log dalam range]
    N --> O[Serialize ke CSV\ntanggal, kegiatan, status]
    O --> P[share_plus\nbuka share sheet]
    P --> L
    M -- Tidak --> L
```

#### 5.5.4 Notifikasi Motivasional – Duolingo Style (F-10)

> 🦉 **Pesan Motivasional Otomatis**
>
> - **Pukul 20:00**: Jika belum semua kegiatan selesai → *"Masih ada X kegiatan yang belum selesai hari ini! Jangan biarkan streak-mu terputus!"*
> - **Pukul 22:00**: Pengingat terakhir → *"Ini kesempatan terakhir! Selesaikan kegiatanmu sebelum tengah malam."*
> - **Setelah streak 7 hari**: *"Luar biasa! 7 hari berturut-turut! Tetap semangat!"*
> - **Setelah streak terputus**: *"Streak-mu terputus, tapi bukan akhir segalanya. Mulai lagi hari ini!"*

```mermaid
flowchart TD
    A([AlarmManager terpicu\npukul 20:00]) --> B{Fitur notifikasi\nmotivasional aktif\ndi user_settings?}
    B -- Tidak --> Z([Tidak ada aksi])
    B -- Ya --> C[(Query activity_logs\nhari ini)]
    C --> D{Semua kegiatan\nberstatus done?}
    D -- Ya --> E([Tidak ada notifikasi\npengguna sudah selesai 🎉])
    D -- Tidak --> F[Hitung sisa kegiatan\nyang belum done: X item]
    F --> G[Kirim notifikasi 20:00\nke channel motivation_channel\npesan dengan nilai X]
    G --> H([Tunggu hingga 22:00\nvia AlarmManager berikutnya])
    H --> I[(Query ulang\nactivity_logs hari ini)]
    I --> J{Semua kegiatan\nsudah selesai?}
    J -- Ya --> E
    J -- Tidak --> K[Kirim notifikasi 22:00\nPengingat terakhir]
    K --> L([Tunggu hingga 00:00\nproses streak berjalan])
```

---

## 6. Desain UI/UX

### 6.1 Navigasi Utama

Aplikasi menggunakan **Bottom Navigation Bar** dengan 4 tab utama:

| Tab | Ikon | Halaman | Fungsi Utama |
|---|---|---|---|
| 1 | 🏠 Hari Ini | Today Screen | Daftar kegiatan hari ini + progres ring |
| 2 | 🗓️ Jadwal | Schedule List | Daftar semua jadwal + kelola item |
| 3 | 📊 Progres | Progress Screen | Grafik mingguan, bulanan, streak |
| 4 | ⚙️ Pengaturan | Settings Screen | Preferensi alarm, tema, profil |

### 6.2 Deskripsi Halaman Utama

#### 6.2.1 Today Screen (Halaman Hari Ini)

- Header: Tanggal hari ini + sapaan pengguna
- Circular Progress Ring besar + persentase + teks motivasi
- Streak badge (jika streak > 1)
- Daftar kartu kegiatan hari ini berurutan waktu, dengan status visual
- Tombol FAB (+) untuk menambah kegiatan instan
- Pull-to-refresh untuk memperbarui status kegiatan

#### 6.2.2 Schedule List Screen

- Daftar semua jadwal (aktif & nonaktif)
- Chip filter: Semua / Aktif / Nonaktif
- Setiap kartu jadwal: nama, hari aktif, jumlah kegiatan, toggle aktif
- Tap untuk masuk ke detail jadwal

#### 6.2.3 Schedule Detail Screen

- Nama jadwal + hari aktif (badge M T W T F S S)
- Daftar item kegiatan diurutkan berdasarkan waktu
- Setiap kartu: ikon + nama + jam + toggle alarm + ikon note
- Long press untuk edit / hapus kegiatan
- Swipe kanan untuk tandai selesai, swipe kiri untuk hapus

#### 6.2.4 Template Screen

- Grid tampilan template tersedia
- Kategori filter: Semua / Ibadah / Olahraga / Produktivitas
- Preview isi template sebelum mengimpor
- Tombol "Simpan sebagai Template" dari jadwal yang sudah ada

#### 6.2.5 Progress Screen

- Ringkasan statistik: total hari aktif, rata-rata penyelesaian, streak terpanjang
- Bar chart mingguan interaktif (tap bar untuk detail hari itu)
- Heatmap kalender bulanan
- Daftar pencapaian (achievements) yang dapat di-unlock

#### 6.2.6 Settings Screen

- Preferensi notifikasi: suara alarm, suara reminder, notifikasi motivasional
- Pengaturan waktu notifikasi motivasional (jam 20:00 dan 22:00 dapat dikustomisasi)
- Tema: Light / Dark / Ikuti Sistem
- Export & Import data (backup JSON)
- Tentang aplikasi & versi

### 6.3 Design System

| Elemen | Nilai / Spesifikasi |
|---|---|
| Font | Poppins (heading) + Inter (body) – keduanya Google Fonts |
| Warna Primer | `#1A73E8` (Google Blue) – tombol aksi, highlight |
| Warna Sukses | `#34A853` (Green) – kegiatan selesai, streak aktif |
| Warna Peringatan | `#FBBC04` (Yellow) – reminder, kegiatan mendatang |
| Warna Bahaya | `#EA4335` (Red) – kegiatan terlewat, alarm |
| Radius Kartu | 16dp |
| Spacing Base | 8dp (kelipatan 8 untuk semua margin/padding) |
| Icon System | Material Symbols Rounded |
| Dark Mode | Didukung penuh, auto-ikuti sistem OS |

---

## 7. Arsitektur Notifikasi & Alarm

### 7.1 Channel Notifikasi

| Channel ID | Nama | Prioritas | Suara | Penggunaan |
|---|---|---|---|---|
| `alarm_channel` | Alarm Kegiatan | MAX | Ya (custom) | Alarm tepat waktu kegiatan |
| `reminder_channel` | Reminder | HIGH | Ya (default) | Pengingat sebelum kegiatan |
| `motivation_channel` | Motivasi | DEFAULT | Tidak | Pesan dorongan semangat |
| `streak_channel` | Streak Alert | HIGH | Ya | Peringatan streak akan terputus |

### 7.2 Siklus Hidup Alarm

Alarm dijadwalkan ulang (reschedule) pada skenario berikut:

- Saat pengguna mengubah waktu kegiatan
- Saat pengguna mengubah hari aktif jadwal
- Saat perangkat di-restart (via `BootBroadcastReceiver` + `RECEIVE_BOOT_COMPLETED`)
- Saat pengguna mengaktifkan kembali toggle alarm yang sempat dimatikan
- Saat jadwal di-nonaktifkan: semua alarm terkait dibatalkan (`cancelAll`)
- Saat jadwal kembali diaktifkan: semua alarm dijadwalkan ulang dari `AlarmService`

> ⚠️ **Catatan Penting: Android Doze Mode**
>
> Android 6+ memiliki Doze Mode yang dapat menunda alarm. Aplikasi wajib menggunakan `setExactAndAllowWhileIdle()` agar alarm tetap tepat waktu. Untuk Android 12+, izin `SCHEDULE_EXACT_ALARM` harus diminta secara eksplisit melalui dialog sistem. Jika pengguna menolak, aplikasi akan fallback ke notifikasi reminder biasa tanpa suara alarm custom.

### 7.3 Alur Notifikasi Motivasional

```
Setiap hari pukul 20:00 (dijadwalkan harian via AlarmManager)
    ↓
MotivationalNotifWorker memeriksa activity_logs hari ini
    ↓
Jika semua kegiatan selesai → tidak ada notifikasi
Jika ada kegiatan belum selesai → kirim notifikasi channel motivation_channel
    ↓
Pukul 22:00: pengingat kedua jika masih ada yang belum selesai
    ↓
Setelah tengah malam: hitung streak, kirim notifikasi pencapaian jika ada
```

---

## 8. Spesifikasi Modul & Komponen

### 8.1 Daftar Use Case

| ID | Use Case | Input | Output | Layer |
|---|---|---|---|---|
| UC-01 | `CreateScheduleUseCase` | `ScheduleEntity` | Schedule ID | Domain |
| UC-02 | `AddScheduleItemUseCase` | `ScheduleItemEntity` | Item ID + alarm terjadwal | Domain |
| UC-03 | `UpdateScheduleItemUseCase` | `ScheduleItemEntity` | Success/Failure + reschedule | Domain |
| UC-04 | `DeleteScheduleItemUseCase` | Item ID | Success + cancel alarm | Domain |
| UC-05 | `GetTodayItemsUseCase` | Date | `List<ScheduleItemEntity>` | Domain |
| UC-06 | `MarkItemDoneUseCase` | Item ID + timestamp | `ActivityLog` record | Domain |
| UC-07 | `GetProgressUseCase` | Date range | `ProgressStats` object | Domain |
| UC-08 | `GetStreakUseCase` | – | Streak count (int) | Domain |
| UC-09 | `SaveNoteUseCase` | Item ID + content | Note ID | Domain |
| UC-10 | `ScheduleAlarmUseCase` | `ScheduleItemEntity` | Alarm registered | Domain |
| UC-11 | `ImportTemplateUseCase` | Template ID | Schedule ID (baru) | Domain |
| UC-12 | `SaveAsTemplateUseCase` | Schedule ID | Template ID | Domain |
| UC-13 | `GetHistoryUseCase` | Date range + Schedule ID? | `List<ActivityLog>` | Domain |
| UC-14 | `CancelAlarmUseCase` | Item ID | Alarm cancelled | Domain |

### 8.2 BLoC / Cubit

| Cubit | State | Events/Methods |
|---|---|---|
| `ScheduleCubit` | `ScheduleState` (loading/loaded/error) | `loadSchedules()`, `createSchedule()`, `deleteSchedule()`, `toggleActive()` |
| `TodayItemsCubit` | `TodayState` | `loadToday()`, `markDone()`, `markSkipped()` |
| `ProgressCubit` | `ProgressState` | `loadWeekly()`, `loadMonthly()`, `loadStreak()` |
| `AlarmCubit` | `AlarmState` | `toggleAlarm()`, `updateReminder()` |
| `NoteCubit` | `NoteState` | `loadNote()`, `saveNote()`, `clearNote()` |
| `SettingsCubit` | `SettingsState` | `loadSettings()`, `updateSetting()` |
| `TemplateCubit` | `TemplateState` | `loadTemplates()`, `importTemplate()`, `saveAsTemplate()` |
| `HistoryCubit` | `HistoryState` | `loadWeeklyHistory()`, `loadMonthlyHistory()` |

### 8.3 Repository Interface (Domain Layer)

```dart
// Contoh interface repository
abstract class IScheduleRepository {
  Future<int> createSchedule(ScheduleEntity schedule);
  Future<List<ScheduleEntity>> getAllSchedules();
  Future<ScheduleEntity?> getScheduleById(int id);
  Future<bool> updateSchedule(ScheduleEntity schedule);
  Future<bool> deleteSchedule(int id);
}

abstract class IActivityLogRepository {
  Future<int> logActivity(ActivityLogEntity log);
  Future<List<ActivityLogEntity>> getLogsByDateRange(DateTime start, DateTime end);
  Future<int> getStreakCount();
  Future<ProgressStats> getProgressStats(DateTime start, DateTime end);
}

abstract class ITemplateRepository {
  Future<List<TemplateEntity>> getAllTemplates();
  Future<int> saveAsTemplate(int scheduleId, String name, String description);
  Future<int> importTemplate(int templateId);
}
```

---

## 9. Keamanan & Performa

### 9.1 Keamanan Data

- Seluruh data disimpan secara lokal (on-device) – tidak ada transmisi ke server eksternal
- Tidak ada autentikasi akun yang diperlukan – privasi pengguna terjaga penuh
- Backup opsional: pengguna dapat mengekspor data ke file JSON terenkripsi
- Tidak ada koleksi data analitik tanpa persetujuan pengguna
- Izin yang diminta dibatasi seminimal mungkin sesuai kebutuhan fitur

### 9.2 Target Performa

| Metrik | Target | Metode Pengukuran |
|---|---|---|
| App startup time (cold) | < 2 detik | Flutter DevTools / Trace |
| Frame rate UI | 60 fps (konsisten) | Flutter Performance Overlay |
| Ketepatan alarm | ±2 detik (Android 6+, `setExactAndAllowWhileIdle`) | Manual QA + automated timing test |
| Waktu simpan item baru | < 200ms | Stopwatch di Use Case |
| Query progres 30 hari | < 100ms | SQLite `EXPLAIN QUERY PLAN` |
| Query riwayat 90 hari | < 200ms | SQLite benchmark |
| Ukuran APK release | < 25 MB | `flutter build appbundle --analyze-size` |

### 9.3 Optimasi Database

- Index pada kolom `log_date` dan `schedule_item_id` di tabel `activity_logs`
- Index pada kolom `schedule_id` di tabel `schedule_items`
- Query progres menggunakan aggregation SQL (`COUNT`, `GROUP BY`) bukan loop Dart
- Lazy loading pada daftar jadwal (pagination jika > 50 item)
- Heatmap kalender di-cache setelah query pertama hingga ada perubahan data

---

## 10. Rencana Implementasi

### 10.1 Fase Pengembangan

| Fase | Durasi | Cakupan |
|---|---|---|
| Fase 1: Fondasi | 2 Minggu | Setup project, struktur folder, database schema, model & repository layer |
| Fase 2: Core Feature | 3 Minggu | Manajemen jadwal & item, UI Today Screen, sistem alarm Android |
| Fase 3: Alarm & Notif | 2 Minggu | Alarm Android (Doze-safe), reminder, notifikasi background, Boot receiver, pengujian alarm |
| Fase 4: Progres & Gamifikasi | 2 Minggu | Dashboard progres, grafik, streak, pesan motivasional |
| Fase 5: Template & Multi-Schedule | 1 Minggu | Template jadwal bawaan, impor template, multi-schedule per hari |
| Fase 6: Polish & Testing | 2 Minggu | Note editor, UI refinement, dark mode, unit test, integration test |
| Fase 7: Release | 1 Minggu | Build release, store listing, crash monitoring setup |

**Total estimasi: ±13 Minggu**

### 10.2 Dependensi Package Flutter

| Package | Versi | Fungsi |
|---|---|---|
| flutter_bloc | ^8.x | State management |
| get_it | ^7.x | Dependency injection |
| go_router | ^13.x | Navigasi deklaratif |
| sqflite | ^2.x | SQLite database |
| hive_flutter | ^1.x | Key-value storage |
| flutter_local_notifications | ^17.x | Notifikasi lokal & terjadwal |
| android_alarm_manager_plus | ^3.x | Alarm exact Android |
| fl_chart | ^0.68.x | Grafik progres |
| google_fonts | ^6.x | Font Poppins & Inter |
| intl | ^0.19.x | Format tanggal & waktu |
| uuid | ^4.x | Generate ID unik |
| equatable | ^2.x | Value equality untuk entity |
| audioplayers | ^5.x | Putar suara alarm custom |
| path_provider | ^2.x | Akses direktori file lokal |
| share_plus | ^7.x | Export/share file backup |

---

## 11. Strategi Pengujian

### 11.1 Level Pengujian

| Level | Target Coverage | Tool | Cakupan |
|---|---|---|---|
| Unit Test | 80% | flutter_test | Use cases, repository, cubit, model parsing |
| Widget Test | 60% | flutter_test | Komponen UI kritis: kartu kegiatan, progress ring, form input |
| Integration Test | Skenario utama | integration_test | Alur lengkap: buat jadwal → alarm → tandai selesai → progres update |
| Manual QA | 100% fitur | Test plan dokumen | Alarm ketepatan, notifikasi background, dark mode, edge cases |

### 11.2 Skenario Uji Kritis

- Alarm berbunyi saat aplikasi ditutup (force stop) pada berbagai versi Android (6, 10, 12, 13, 14)
- Reminder muncul 10 menit sebelum kegiatan pada jadwal aktif hari ini
- Streak bertambah setelah semua kegiatan hari ini diselesaikan sebelum tengah malam
- Streak tidak bertambah jika ada kegiatan yang terlewat
- Alarm dijadwalkan ulang setelah restart perangkat
- Performa query progres 90 hari tidak melebihi 200ms
- Aplikasi tidak crash saat >20 alarm aktif terjadwal bersamaan
- Impor template membuat jadwal baru tanpa memodifikasi template asal
- Multi-schedule: kegiatan dari dua jadwal berbeda tampil berurutan di Today Screen
- Notifikasi motivasional muncul tepat pukul 20:00 meski layar terkunci

---

## 12. Lampiran

### 12.1 Struktur Folder Proyek

```
📁 Struktur Direktori Flutter

lib/
├── core/                     # konstanta, tema, ekstensi, utilitas global
│   ├── constants/
│   ├── theme/
│   └── utils/
├── data/                     # model, data source, repository implementasi
│   ├── datasources/
│   │   └── local_datasource.dart
│   ├── models/
│   │   ├── schedule_model.dart
│   │   ├── schedule_item_model.dart
│   │   ├── activity_log_model.dart
│   │   ├── note_model.dart
│   │   └── template_model.dart
│   └── repositories/
│       ├── schedule_repository_impl.dart
│       ├── activity_log_repository_impl.dart
│       └── template_repository_impl.dart
├── domain/                   # entity, repository interface, use case
│   ├── entities/
│   │   ├── schedule.dart
│   │   ├── schedule_item.dart
│   │   ├── activity_log.dart
│   │   ├── note.dart
│   │   └── template.dart
│   ├── repositories/
│   │   ├── i_schedule_repository.dart
│   │   ├── i_activity_log_repository.dart
│   │   └── i_template_repository.dart
│   └── usecases/
│       ├── create_schedule.dart
│       ├── get_today_items.dart
│       ├── mark_item_done.dart
│       ├── get_streak.dart
│       ├── import_template.dart
│       └── ...
├── presentation/             # halaman UI, widget, cubit
│   ├── today/
│   │   ├── today_screen.dart
│   │   └── today_cubit.dart
│   ├── schedule/
│   │   ├── schedule_screen.dart
│   │   ├── schedule_detail_screen.dart
│   │   └── schedule_cubit.dart
│   ├── progress/
│   │   ├── progress_screen.dart
│   │   └── progress_cubit.dart
│   ├── template/
│   │   ├── template_screen.dart
│   │   └── template_cubit.dart
│   ├── note/
│   │   ├── note_editor_screen.dart
│   │   └── note_cubit.dart
│   └── settings/
│       ├── settings_screen.dart
│       └── settings_cubit.dart
├── services/                 # layanan platform
│   ├── alarm_service.dart
│   ├── notification_service.dart
│   └── database_service.dart
├── injection.dart            # dependency injection setup
└── main.dart
```

### 12.2 Contoh Data Template Bawaan (`items_json`)

```json
{
  "template_name": "Rutinitas Pagi Muslim",
  "items": [
    { "title": "Bangun Pagi", "start_time": "04:00", "duration_minutes": 15, "icon": "alarm", "color": "#1A73E8" },
    { "title": "Shalat Subuh", "start_time": "04:30", "duration_minutes": 20, "icon": "mosque", "color": "#34A853" },
    { "title": "Dzikir Pagi", "start_time": "05:00", "duration_minutes": 15, "icon": "auto_stories", "color": "#34A853" },
    { "title": "Olahraga Ringan", "start_time": "05:30", "duration_minutes": 30, "icon": "fitness_center", "color": "#FBBC04" },
    { "title": "Mandi & Persiapan", "start_time": "06:15", "duration_minutes": 30, "icon": "shower", "color": "#1A73E8" },
    { "title": "Sarapan", "start_time": "07:00", "duration_minutes": 30, "icon": "restaurant", "color": "#FBBC04" }
  ]
}
```

### 12.3 Riwayat Dokumen

| Versi | Tanggal | Penulis | Perubahan |
|---|---|---|---|
| 1.0 | Mei 2026 | Tim Pengembang | Dokumen awal – mencakup seluruh spesifikasi desain v1, termasuk fitur Template Jadwal dan Multi-Schedule |
| 1.1 | Mei 2026 | Tim Pengembang | Penambahan diagram flowchart Mermaid.js pada seluruh sub-bab Bab 5 (Desain Fitur & Alur Kerja) |

---

*Dokumen ini adalah milik tim pengembang Aplikasi Penjadwalan Kegiatan Harian. Dilarang mendistribusikan tanpa izin tertulis.*
