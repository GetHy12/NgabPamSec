# NgabPamSec · Satpam Siber

**Asisten SOC dengan AI lokal untuk Chrome dan Microsoft Edge.** Lampirkan log, ajukan pertanyaan lewat Ollama, lalu buat draft laporan insiden dengan format tim kamu. Fitur **MBG (Masking Bukti Gratis)** juga tersedia di menu **Masking**.

**[Download ekstensi v4.2.1](https://github.com/GetHy12/NgabPamSec/releases/download/v4.2.1/NgabPamSec-v4.2.1-Extension.zip)** · [Cara pasang](#cara-pasang) · [Hubungkan Ollama](#hubungkan-ollama) · [Coba log dummy](#coba-log-dummy) · [Catatan rilis](https://github.com/GetHy12/NgabPamSec/releases/tag/v4.2.1)

![Tanya AI membaca CSV dan merangkum enam login gagal di enam akun untuk operan shift.](assets/v4.2.1/tanya-ai.png)

*Satu IP, enam login gagal. Apakah targetnya satu akun atau enam akun yang berbeda? Contoh di atas memakai data dummy dan model `llama3.2:3b` di Ollama.*

## Cara pasang

1. Download [NgabPamSec-v4.2.1-Extension.zip](https://github.com/GetHy12/NgabPamSec/releases/download/v4.2.1/NgabPamSec-v4.2.1-Extension.zip) dan ekstrak ke folder tetap.
2. Ketik `chrome://extensions` di Chrome atau `edge://extensions` di Microsoft Edge.
3. Aktifkan **Developer mode**, klik **Load unpacked**, lalu pilih folder yang langsung berisi `manifest.json`.
4. Pin **NgabPamSec** dari menu ekstensi dan klik ikonnya. Biarkan folder hasil ekstrak di tempatnya.

Gunakan Chrome 116 ke atas atau Microsoft Edge terbaru. Kalau kantor membatasi pemasangan ekstensi, hubungi pengelola browser.

<details>
<summary>Bedanya Extension.zip, Source.zip, dan Source code (zip)</summary>

| File di GitHub Releases | Kegunaan |
| --- | --- |
| [NgabPamSec-v4.2.1-Extension.zip](https://github.com/GetHy12/NgabPamSec/releases/download/v4.2.1/NgabPamSec-v4.2.1-Extension.zip) | Pilih ini untuk memasang ekstensi dan memakai Ollama. |
| [NgabPamSec-v4.2.1-Source.zip](https://github.com/GetHy12/NgabPamSec/releases/download/v4.2.1/NgabPamSec-v4.2.1-Source.zip) | Berisi source aplikasi, HTML mandiri, tujuh contoh input, panduan build dan hasil pengujian. |
| Source code (zip) / (tar.gz) | Arsip otomatis dari isi repo pada tag tersebut. Untuk instalasi, pilih **Extension.zip**. |

HTML mandiri bisa dipakai untuk Masking dan Tools. Browser bisa membatasi koneksi dari file HTML ke Ollama. Gunakan ikon ekstensi untuk membuka aplikasi dengan dukungan AI.

</details>

## Hubungkan Ollama

**Tanya AI dan pembuatan laporan baru membutuhkan Ollama dengan model chat yang siap dipakai.** Masking dan Tools tetap bisa digunakan tanpa AI.

1. Jalankan [Ollama](https://ollama.com/download) di komputer yang sama. Buka **NgabPamSec → Tanya AI**.
2. Pilih model di atas percakapan. Kalau Ollama baru dibuka, tunggu sebentar atau klik **Cek ulang**. Klik **Tes & pakai** jika diminta.
3. Kalau belum punya model, buka **Rekomendasi model**, sesuaikan RAM dan beban kerja, lalu pilih model untuk di-download.
4. Pilih prompt atau langsung ketik pertanyaan. Kamu bisa melampirkan file, memilih bukti dari laporan, atau menyertakan SOP sebagai konteks.

Ekstensi terhubung ke Ollama di `http://127.0.0.1:11434`. Tidak perlu menjalankan terminal, Node.js, atau launcher tambahan. Download model membutuhkan internet. Siapkan model di komputer sebelum bekerja offline.

## Coba log dummy

Buka [windows-security.csv](contoh/v4.2.1/windows-security.csv), lalu klik **Download raw file** di GitHub.

### 1. Tanya AI

Lampirkan CSV di chat. Coba dua pertanyaan ini secara berurutan.

> Di CSV ini, login yang gagal terjadi di satu akun atau beberapa akun? Sebutkan juga IP sumbernya.

> Bantu ringkas buat operan shift. Cukup satu kalimat berisi jumlah login gagal, akun yang terlibat dan IP sumber. Pakai data dari CSV saja.

CSV memuat **6 login gagal pada 6 akun berbeda** dari `192.0.2.1`, mulai pukul 12.00 hingga 12.05 UTC. Tidak ada login sukses di file ini. Buka chat baru dan ulangi pertanyaan dengan [CSV satu akun](contoh/v4.2.1/satu-akun.csv). Jumlah login gagal dan IP sumber tetap sama, tapi kali ini keenamnya terjadi pada `lab-user-01`.

Klik ikon di sebelah logo untuk menciutkan sidebar. Buka kembali untuk mencari percakapan dalam sesi yang sama. Label sumber di bawah jawaban menunjukkan nama model, **Parser**, atau **Referensi WAF**, sesuai cara jawaban dibuat.

### 2. Buat draft laporan

Di **Laporan**, klik **Pilih file** dan masukkan CSV yang sama. Pilih prompt **Serah terima shift** dan format **Ringkasan shift**, lalu klik **Buat laporan dengan AI**. Untuk log berupa teks, tempel di halaman awal dan tekan **Ctrl+Enter** setelah model siap.

![Contoh operan shift yang sudah diedit di kolom draft laporan dengan enam login gagal dan dua langkah verifikasi.](assets/v4.2.1/laporan.png)

*Contoh setelah review. Draft awal dari model menyebut ada serangan. Di sini kesimpulannya sudah dikoreksi karena CSV hanya menunjukkan enam login gagal. Penyebabnya masih perlu dicek.*

Prompt mengatur tugas AI. Format output mengatur susunan hasil. Tersedia **10 prompt laporan dan 14 format bawaan**. Buka **Kelola prompt → Duplikat** untuk membuat versi sendiri atau **Kelola template** untuk menyesuaikan format tim.

Cek jumlah event, waktu, identitas, dan kesimpulan sebelum menyalin atau mengekspor draft ke TXT atau PDF. Jawaban di chat tidak otomatis mengubah laporan.

### 3. Cek kronologi dan indikator

Buka **Tools → Timeline** untuk membandingkan waktu tiap event. Di **IOC**, kamu bisa memeriksa IP, domain, URL dan hash. Kemunculan indikator di log saja belum membuktikan aktivitas berbahaya.

![Timeline memperlihatkan enam event Windows Security dari CSV dummy.](assets/v4.2.1/timeline.png)

**Tools** juga menyediakan pencarian MITRE ATT&CK dan **Rule Builder** untuk membuat serta menguji rule sendiri. **Katalog Sigma** berisi indeks nama file rule [SigmaHQ](https://github.com/SigmaHQ/sigma/tree/7e5653f48a85fd2e12f79f2ead7451776e49dce0/rules). Membuka isi rule di GitHub membutuhkan internet. Katalog tidak menjalankan semua rule terhadap log.

## MBG di menu Masking

Fitur **Masking Bukti Gratis** menyamarkan data sensitif secara otomatis atau manual. Coba [contoh log masking](contoh/v4.2.1/masking-demo.log) dan perhatikan IP sumber yang sama di kedua event. Nilai yang sama mendapat alias yang konsisten. Gunakan **Restore** untuk memulihkan teks selama mapping masih tersedia di sesi tersebut.

![Masking menampilkan teks asli dan hasil penyamaran data dummy berdampingan.](assets/v4.2.1/masking.png)

## Input yang didukung

| Jenis bukti | Cara pakai |
| --- | --- |
| CSV, TSV, XLSX, XLS | Pilih sheet dan baris header jika perlu. Gunakan **Mapping kolom** untuk menyesuaikan hasil ekspor SIEM. |
| JSON, JSONL, NDJSON, LOG, TXT, Syslog, CEF, LEEF, MD, YAML, XML | Impor file atau tempel teks. Cek field yang terbaca. Untuk JSON bertingkat, bedakan waktu alert dan waktu setiap event. |
| DOCX, EML, MSG, PDF digital | Aplikasi mengambil teks yang terbaca. Lampiran email dan halaman hasil scan tanpa teks tidak ikut diproses. |
| Screenshot dan foto | Gunakan OCR di **Masking** atau **Tanya AI**. Untuk laporan, gunakan log, teks atau file yang bisa dibaca. |

<details>
<summary>Batas impor dan kualitas jawaban</summary>

Satu laporan menampung hingga 20 sumber dengan total teks maksimal 2 MiB dan 2 juta karakter. Batas dokumen dan Excel adalah 8 MiB per file, dengan maksimal 10.000 baris data per sheet.

Model punya batas konteks sendiri. Jika tersedia opsi **Gunakan sampel**, periksa jumlah baris yang akan dibaca sebelum menyetujuinya. Persempit rentang log jika seluruh bukti perlu ditinjau. Untuk JSON dengan hingga 32 event di `correlated_events`, aplikasi mengambil kronologi dan indikator dari field sumber. Model menulis narasinya. Periksa hasil AI dan OCR karena keduanya bisa salah.

</details>

## Privasi dan update

- Bukti yang kamu pilih untuk laporan dan chat bisa diproses oleh Ollama **tanpa masking otomatis**. Jika perlu menyamarkan data, gunakan hasil dari menu Masking dan cek ulang sebelum dibagikan.
- Gunakan **Simpan arsip** sebelum menutup atau me-refresh tab. Arsip dapat berisi bukti asli. Riwayat chat dan mapping alias hanya tersedia dalam sesi berjalan.
- Jika pindah dari HTML, ekspor data tim terlebih dahulu dan impor kembali di ekstensi. Simpan arsip asli karena draft versi lama tidak otomatis dianggap hasil AI.
- Untuk memperbarui ekstensi, tutup tab NgabPamSec setelah menyimpan pekerjaan. Perbarui isi folder instalasi yang sama lalu klik **Reload** di halaman ekstensi.

<details>
<summary>Izin ekstensi</summary>

Izin host mencakup `http://127.0.0.1/*`. Koneksi aplikasi ke Ollama dibatasi ke port `11434`. Izin `declarativeNetRequestWithHostAccess` digunakan untuk menghapus header `Origin` pada permintaan POST dari ekstensi ini ke `/api/show`, `/api/chat` dan `/api/pull` di alamat Ollama tersebut. Ekstensi tidak memasang script di situs yang kamu kunjungi atau meminta izin membaca riwayat browser.

</details>

## Source dan feedback

Di [paket source](https://github.com/GetHy12/NgabPamSec/releases/download/v4.2.1/NgabPamSec-v4.2.1-Source.zip), buka `source/README.md` untuk build, `PROMPT-LAPORAN.md` untuk instruksi bawaan, `HASIL-UJI.md` untuk pengujian dan `THIRD-PARTY-NOTICES.txt` untuk atribusi komponen.

Kalau menemukan bug, buka [Issues](https://github.com/GetHy12/NgabPamSec/issues). Sertakan versi browser, langkah untuk mengulang masalah dan data dummy. Hindari mengunggah log kantor, token atau arsip insiden asli.
