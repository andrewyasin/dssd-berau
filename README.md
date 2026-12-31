# Dashboard Keterisian DSSD

[**Lihat dashboard Kabupaten Berau**](https://andrewyasin.github.io/dssd-berau/)

Dashboard ini menampilkan keterisian Data Statistik Sektoral Daerah (DSSD) dari e-Walidata SIPD per urusan pemerintahan. Pengunjung dapat memilih tahun, mencari OPD, menyaring tingkat keterisian, serta mengunduh Excel, CSV, atau PDF.

**Ingin memakai dashboard ini untuk daerah lain?** Salin repositori ini, siapkan rekap daerah Anda, lalu terbitkan melalui GitHub Pages. Panduan manual ini hanya membutuhkan akun GitHub, akses resmi ke e-Walidata SIPD, dan komputer Windows dengan PowerShell. Anda tidak perlu menyalin repositori otomatisasi, menyimpan kata sandi di GitHub, atau menyalakan komputer sepanjang hari.

| Kebutuhan | Bagian yang diikuti |
|---|---|
| Memasang dashboard untuk pertama kali | [Langkah 1–5](#1-salin-repositori) |
| Memperbarui angka setelah pemasangan | [Pembaruan rutin](#pembaruan-rutin) |
| Memahami jadwal situs Berau | [Jadwal Berau](#jadwal-berau) |
| Mengatasi kendala | [Pemecahan masalah](#pemecahan-masalah) |

## 1. Salin repositori

1. Masuk ke GitHub dan buka [andrewyasin/dssd-berau](https://github.com/andrewyasin/dssd-berau).
2. Pilih **Fork**. Pilih akun atau organisasi pengelola dan beri nama, misalnya `dssd-kota-contoh`.
3. Klik **Create fork**. Pastikan nama pemilik di bagian atas sudah berubah ke akun Anda.
4. Tunda pengaktifan Pages sampai identitas, angka, dan arsip Berau selesai diganti. Semua perubahan berikut dilakukan di salinan Anda pada cabang `main`.

> Repositori publik beserta riwayat perubahannya dapat dibaca siapa saja. Unggah hanya rekap agregat yang diizinkan untuk dipublikasikan. Simpan respons mentah di komputer pengelola. Jangan mengunggah kata sandi, token, cookie, URL sesi, berkas HAR, atau rincian internal OPD.

## 2. Ambil rekap dari SIPD

1. Masuk ke [e-Walidata SIPD](https://sipd.go.id/ewalidata/) dengan akun resmi. Pastikan daerah dan **tahun data** sudah benar. Tahun data bisa berbeda dari tahun kalender.
2. Buka **Master → Rekap Tahapan DSSD**. Catat jumlah urusan, data digunakan, dan data terisi untuk pengecekan.
3. Di Chrome atau Edge, tekan **F12**, buka **Network**, lalu tekan **F5**. Ketik `ajax_list_pemda_keterisian` pada kotak filter.
4. Pilih permintaan yang sesuai. Di tab **Response**, pastikan terlihat daftar urusan dengan kolom `kodepemda`, `kodeurusan`, dan `ssd_terisi`. Catat nilai `kodepemda` persis seperti yang ditampilkan.
5. Klik kanan permintaan tersebut dan pilih **Copy → Copy response**. Tempel ke Notepad. Simpan sebagai `sipd.json` dengan jenis **All files** dan encoding **UTF-8** dalam folder kerja kosong di komputer. Pastikan namanya tidak berakhiran `.txt`.

## 3. Buat rekap yang siap dipublikasikan

Berkas [data/rekap.json](data/rekap.json) memuat daftar urusan di `data` serta identitas daerah, tahun, sumber, dan waktu pembaruan di `meta`. Respons mentah SIPD perlu disesuaikan ke bentuk ini.

1. Buka folder berisi `sipd.json` di File Explorer. Klik bilah alamat, ketik `powershell`, lalu tekan **Enter**.
2. Salin seluruh blok di bawah, tempel ke PowerShell, lalu tekan **Enter**. Perintah ini membaca berkas lokal, memilih kolom rekap, dan memeriksa jumlah. Berkas `rekap.json` di folder tersebut akan diganti jika pemeriksaan berhasil.
3. Masukkan kode pemda dan tahun dari langkah 2. Jika seluruh urusan ditampilkan, tekan **Enter** pada pertanyaan terakhir. Jika ada pengecualian, masukkan kode yang sudah disepakati daerah, misalnya `3.28,3.29`. Gunakan daftar yang sama setiap kali memperbarui data.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $kode = (Read-Host 'Kode pemda sesuai SIPD').Trim()
    $tahun = (Read-Host 'Tahun data yang dipilih di SIPD').Trim()
    $abaikan = (Read-Host 'Kode urusan yang dikecualikan, pisahkan dengan koma atau Enter jika tidak ada') -split ',' | ForEach-Object { $_.Trim() }
    if ($kode -notmatch '^[0-9]+$' -or $tahun -notmatch '^[0-9]{4}$') { throw 'Periksa kode dan tahun' }
    $src = Get-Content -LiteralPath '.\sipd.json' -Raw -Encoding UTF8 | ConvertFrom-Json
    $rows = if ($null -ne $src.data) { $src.data } else { $src }
    $angka = 'ssd_jml','ssd_digunakan','ssd_disabled','ssd_tidakterisi','ssd_terisi','ssd_ver_walidata','ssd_ver_pembina','ssd_final'
    $seen = @{}
    $data = @(foreach ($r in $rows) {
        $u = [string]$r.kodeurusan
        if ([string]$r.kodepemda -ne $kode -or $u -notmatch '^[0-9]+[.][0-9]+$' -or !$r.namaurusan) { throw 'Periksa daerah dan format data' }
        if ($u -in $abaikan) { continue }
        if ($seen.ContainsKey($u)) { throw "Kode ganda $u" }
        $seen[$u] = $true
        $item = [ordered]@{kodepemda=$kode; namapemda=[string]$r.namapemda; kodeurusan=$u; namaurusan=[string]$r.namaurusan}
        foreach ($k in $angka) {
            if ([string]$r.$k -notmatch '^[0-9]+$') { throw "Periksa $k pada $u" }
            $item[$k] = [string]$r.$k
        }
        if (([int]$r.ssd_terisi + [int]$r.ssd_tidakterisi -ne [int]$r.ssd_digunakan) -or
            ([int]$r.ssd_digunakan + [int]$r.ssd_disabled -ne [int]$r.ssd_jml)) { throw "Jumlah tidak cocok pada $u" }
        $item
    })
    if (!$data.Count) { throw 'Tidak ada urusan untuk diterbitkan' }
    $meta = @{tahun=$tahun; kodepemda=$kode; source='e-Walidata SIPD'; last_updated=[DateTimeOffset]::Now.ToString('yyyy-MM-ddTHH:mm:sszzz')}
    $json = @{data=$data; meta=$meta} | ConvertTo-Json -Depth 5
    [IO.File]::WriteAllText((Join-Path $PWD 'rekap.json'), $json, [Text.UTF8Encoding]::new($false))
    Write-Host "rekap.json siap diperiksa. Jumlah urusan $($data.Count)"
}
```

4. Buka hasil `rekap.json` di Notepad. Periksa nama daerah, kode, tahun, jumlah urusan, dan beberapa angka terhadap SIPD. Waktu pembaruan berasal dari jam komputer saat rekap dibuat. Pastikan zona waktu komputer benar.
5. Di GitHub, buka folder **data** pada salinan Anda. Pilih **Add file → Upload files** dan unggah **hanya** `rekap.json`. Pilih **Commit changes** ke `main`. Pastikan jalurnya `data/rekap.json` dan tidak ada folder `data` ganda.

## 4. Sesuaikan tampilan daerah

Buka [index.html](index.html) **di salinan Anda**, klik ikon pensil, lalu gunakan pencarian editor. Simpan melalui **Commit changes**. Tabel ini memakai konfigurasi awal Berau sebagai penanda pencarian.

| Cari di index.html | Perubahan yang diperlukan |
|---|---|
| `Kabupaten Berau`, `KAB. BERAU`, `Dinas Komunikasi dan Informatika`, `rekap-dssd-berau` | Ganti judul, instansi, teks alternatif logo, footer, judul PDF, dan nama unduhan. |
| `assets/berau.png` | Unggah logo transparan Anda ke folder `assets`, misalnya `assets/logo.png`. Ganti kedua jalur untuk ikon tab dan logo header. |
| `json.meta.kodepemda !== '6403'` | Ganti `6403` dengan kode dari SIPD. Pertahankan tanda kutip. |
| `2026` dan `2025` | Untuk satu tahun, samakan `currentTahun`, `tahun-hero`, tombol aktif, dan kunci `FILE_MAP` dengan tahun sumber. Ganti kedua daftar `['2025','2026']` dengan daftar tahun yang diperbarui. Contoh satu tahun di bawah memakai `data/rekap.json`. |
| `const EXCLUDE_KODE` | Karena pengecualian sudah dilakukan pada langkah 3, gunakan `const EXCLUDE_KODE = [];` agar aturan Berau tidak menyembunyikan urusan daerah Anda. |
| `const DINAS_MAP` | Ganti pemetaan kode urusan dan nama OPD sesuai daerah. Jika belum tersedia, ganti seluruh deklarasi hingga penutupnya dengan `const DINAS_MAP = {};` agar nama OPD Berau tidak tampil. |

**Arsip tahun sebelumnya.** Hapus tombol tahun 2023, 2024, dan 2025 beserta entri terkait di `FILE_MAP` jika belum memiliki arsip sendiri. Hapus berkas contoh Berau dari folder `data` pada salinan Anda atau ganti dengan rekap daerah Anda. Untuk menambahkan arsip, ulangi langkah 2–3 untuk setiap tahun, ubah nama hasil menjadi misalnya `rekap-2024.json`, unggah ke `data`, lalu tambahkan entri dan tombol tahun yang sesuai. Pastikan setiap tahun hanya muncul sekali.

**Contoh pengaturan untuk satu tahun aktif** jika tahun data Anda 2026. Ganti seluruh kelompok tombol tahun dan deklarasi `FILE_MAP` di lokasi masing-masing. Gunakan `['2026']` untuk kedua daftar tahun yang diperbarui.

```html
<button class="tahun-btn active" onclick="switchTahun('2026',this)">2026</button>
```

```javascript
const FILE_MAP = { '2026': 'data/rekap.json' };
```

**Status pembaruan manual.** Cari baris yang dimulai dengan `const stale =` dan baris yang mengatur teks `schedule`. Ganti kedua baris tersebut di lokasi masing-masing agar situs Anda tidak menampilkan jadwal otomatis dan peringatan 13 jam milik Berau.

```javascript
const stale = false;
document.getElementById('schedule').textContent = archive ? 'Arsip tahun ' + tahun : 'Pembaruan manual oleh pengelola';
```

**Zona waktu.** Tampilan awal menggunakan `Asia/Makassar` dan WITA. Untuk WIB gunakan `Asia/Jakarta`, `WIB`, dan `+07:00`. Untuk WIT gunakan `Asia/Jayapura`, `WIT`, dan `+09:00`. Sesuaikan juga nilai cadangan `+08:00` di kode.

## 5. Terbitkan dan periksa

1. Di repositori Anda, buka **Settings → Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**.
2. Pilih **main** dan **/ (root)**, lalu klik **Save**. Tunggu proses publikasi di tab **Actions** selesai. Buka tautan yang ditampilkan di **Settings → Pages**.
3. Periksa nama daerah, logo, tahun, dan waktu pembaruan. Cocokkan total dengan SIPD untuk cakupan urusan yang sama. Coba pencarian OPD, filter, dan unduhan.
4. Hitung ulang persentase keseluruhan dengan rumus **jumlah terisi ÷ jumlah digunakan × 100%**. Contoh Berau, 4.368 dari 4.538 menghasilkan **96,25%**. Data tidak aktif tidak masuk penyebut. Filter menghitung urusan. Untuk satu urusan yang ditangani beberapa OPD, angka yang tampil adalah gabungan.

## Pembaruan rutin

Setelah pemasangan, cukup ulangi tiga langkah ini.

1. Ambil respons terbaru dari SIPD untuk tahun aktif dan simpan sebagai `sipd.json` di komputer.
2. Jalankan kembali perintah pada langkah 3 dengan kode, tahun, dan pengecualian yang sama. Periksa hasilnya.
3. Unggah `rekap.json` ke folder `data` pada cabang `main`. Setelah publikasi berhasil, buka kembali dashboard dan cocokkan waktu serta jumlah terbaru.

### Opsi tambahan melalui GitHub Actions

Jika ingin memakai tombol **Run workflow**, siapkan dahulu rekap awal melalui langkah 3. Alur [Update Data DSSD](.github/workflows/update-data.yml) memakai daftar kode dan nama urusan pada rekap lama sebagai acuan. Di salinan Anda, sesuaikan kedua nilai `6403`, tahun `2025`, dan daftar `EXCLUDE` di berkas tersebut. Gunakan `EXCLUDE = set()` jika tidak ada pengecualian. Aktifkan Actions jika diminta, lalu pilih **Actions → Update Data DSSD → Run workflow → main**. Tempel hanya JSON agregat yang sudah diperiksa ke `json_data`. Jangan memasukkan respons mentah yang mengandung informasi internal. Periksa hasil commit dan publikasi secara terpisah. Commit otomatis dengan `GITHUB_TOKEN` tidak memicu build Pages berbasis cabang. Untuk jalur manual paling sederhana, unggah langsung seperti di atas. [Panduan GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Jadwal Berau

Dashboard membuka **2026** secara default. [Rekap 2026](data/rekap-2026.json) dan [rekap 2025](data/rekap.json) disimpan terpisah. Tahun 2023 dan 2024 tersedia sebagai arsip. Alur impor manual bawaan hanya menulis rekap 2025.

Penarikan kedua tahun aktif dari SIPD dijadwalkan **4 kali sehari** melalui repositori terpisah. Target mulai pukul **02.17, 08.17, 14.17, dan 20.17 WITA**. Antrean GitHub dapat menggeser waktu aktual. Jadwal ini tidak ikut tersalin saat Anda melakukan fork.

Saat tab aktif dan tahun 2025 atau 2026 dipilih, dashboard memeriksa berkas publik setiap 15 menit. Dashboard juga memeriksa rekap saat pengunjung kembali ke tab tahun aktif. Pengunjung dapat memuat ulang halaman untuk melihat rekap terakhir yang sudah terbit. Hanya pengelola dan jadwal otomatis yang dapat memulai penarikan dari SIPD. Jika penarikan gagal, rekap terakhir tetap tampil. Saat dimuat, rekap aktif yang berusia lebih dari 13 jam ditandai **Pembaruan tertunda**.

## Pemecahan masalah

| Kendala | Yang perlu diperiksa |
|---|---|
| PowerShell tidak menemukan berkas | Buka PowerShell dari folder yang berisi `sipd.json`. Periksa ekstensi berkas. |
| JSON tidak valid atau data kosong | Pastikan Anda menyalin seluruh **Response** yang berisi data, bukan halaman login. Periksa kembali pengecualian. |
| Dashboard gagal memuat | Cocokkan `meta.kodepemda` dan `meta.tahun` dengan nilai di `index.html`. Keduanya harus berupa teks dalam tanda kutip. Periksa lokasi berkas di `FILE_MAP`. |
| Nama OPD atau angka masih milik Berau | Periksa `DINAS_MAP`, berkas tahun aktif, arsip, dan alamat situs salinan Anda. |
| Daftar urusan tidak sesuai | Bandingkan kode, nama, dan pengecualian dengan rekap sebelumnya. Jika ada perubahan resmi, buat ulang rekap acuan melalui langkah 3. |
| Angka belum berubah | Periksa isi commit terakhir di `data/rekap.json`, status publikasi Pages, dan tahun yang dipilih. Setelah publikasi selesai, tekan **Ctrl+F5**. |

## Lisensi

Bebas digunakan dan dimodifikasi untuk keperluan pemerintahan daerah di Indonesia.

Dibuat oleh **Diskominfo Kabupaten Berau** · Kalimantan Timur
