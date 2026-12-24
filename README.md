# NgabPamSec • Satpam Siber

**v3.2** · Asisten analis SOC yang bisa dipakai offline di browser.

NgabPamSec berawal dari **MBG (Masking Bukti Gratis)**, tool untuk menyamarkan informasi sensitif pada bukti insiden. Sekarang kamu bisa memeriksa log, membaca screenshot, menguji rule deteksi, dan menyusun laporan di satu aplikasi. Bukti dan draft laporan tampil berdampingan supaya kamu bisa mengecek kembali sumber setiap temuan.

[Download](#download) · [Mulai pakai](#mulai-pakai) · [Hubungkan Ollama](#hubungkan-ollama) · [Fitur](#fitur) · [Privasi](#privasi)

## Download

Di halaman utama repo ini, buka **Releases → NgabPamSec v3.2 → Assets**. Pilih salah satu file berikut.

| File | Cocok untuk | Cara menjalankan |
| --- | --- | --- |
| `NgabPamSec-v3.2.html` | Langsung mencoba fitur utama tanpa instalasi | Buka file di Chrome atau Edge versi terbaru. |
| `NgabPamSec-v3.2.zip` | Pengguna Windows yang ingin memakai Ollama atau melihat source code aplikasi | Ekstrak semua file, lalu klik dua kali `Mulai-NgabPamSec.cmd`. |

Pilih file dengan nama persis seperti di atas. Arsip **Source code (zip)** dan **Source code (tar.gz)** yang otomatis dibuat GitHub berisi snapshot repo. Paket aplikasi lengkap ada di **NgabPamSec-v3.2.zip**.

## Mulai pakai

1. Buka **Analisis**. Tempel log atau screenshot dengan **Ctrl+V**, seret file, atau klik **Upload file**.
2. Untuk screenshot, cocokkan hasil OCR dengan gambar asli. Periksa IP, username, waktu, ID, dan aksi yang tercatat.
3. Pilih template laporan. Klik referensi sumber untuk membuka baris bukti yang ingin diperiksa.
4. Edit draft, tambahkan catatan analis, lalu salin teks, download TXT, atau simpan sebagai PDF lewat dialog cetak.
5. Untuk menyimpan pekerjaan sebelum pindah ke insiden berikutnya, pilih **Simpan arsip**. Klik **Analisis baru** saat sudah siap.

### Coba dengan data simulasi

Salin log berikut ke kolom **Bukti** di halaman Analisis.

```json
{
  "timestamp": 1767225600000,
  "formatVersion": 1,
  "webaclId": "example-acl",
  "terminatingRuleId": "Default_Action",
  "terminatingRuleType": "REGULAR",
  "action": "ALLOW",
  "httpRequest": {
    "clientIp": "192.0.2.27",
    "httpMethod": "GET",
    "uri": "/catalog",
    "args": "page=5",
    "requestId": "demo-001",
    "headers": [{"name": "Host", "value": "demo.example.org"}]
  },
  "ruleGroupList": [{
    "ruleGroupId": "AWS#AWSManagedRulesSQLiRuleSet",
    "terminatingRule": null,
    "nonTerminatingMatchingRules": [{
      "ruleId": "SQLi_QUERYARGUMENTS",
      "action": "COUNT",
      "overriddenAction": "BLOCK"
    }]
  }]
}
```

Di draft, cek **Aksi rule** dan **Action**. Pada contoh ini, aksi awal rule adalah `BLOCK`, lalu diubah menjadi `COUNT`. WAF mencatat kecocokan rule dan mengizinkan request lewat dengan keputusan akhir `ALLOW`. Dampak pada aplikasi masih perlu diperiksa lewat log aplikasi.

## Hubungkan Ollama

**Opsional.** Analisis log, OCR, laporan, masking, dan pengujian rule tetap berjalan tanpa AI. Ollama dan file model perlu disiapkan terpisah di komputer yang menjalankan NgabPamSec.

1. Jalankan Ollama. Cek model yang sudah terpasang dengan `ollama list` di terminal.
2. Ekstrak `NgabPamSec-v3.2.zip` dan jalankan `Mulai-NgabPamSec.cmd`. Biarkan jendela launcher terbuka.
3. Di halaman yang terbuka, masuk ke **Pengaturan → Umum & AI → Cari model**.
4. Pilih model yang tersedia, misalnya `llama3.2:3b`, lalu klik **Uji AI**.
5. Setelah koneksi berhasil, kembali ke **Analisis**, masukkan bukti, lalu buka **Tanya AI**. Periksa konteks sebelum klik **Kirim ke Ollama**.

Untuk mencoba contoh AWS WAF tadi, tanyakan “Apa yang perlu dicek saat rule mencatat COUNT tapi request diizinkan?”

Model teks menerima hasil OCR yang sudah kamu periksa. Untuk beberapa pertanyaan, model memilih prioritas pemeriksaan dan aplikasi menyusun jawaban berdasarkan bukti. Jawaban AI tidak otomatis mengubah draft.

<details>
<summary>Model tidak muncul atau koneksi gagal?</summary>

- Pastikan Ollama aktif di komputer yang sama. NgabPamSec mengakses `http://127.0.0.1:11434`. Jika server belum aktif, jalankan `ollama serve` di terminal.
- Jika browser menolak koneksi saat HTML dibuka langsung, buka aplikasi lewat launcher di ZIP.
- Jika launcher dibatasi oleh kebijakan kantor, hubungi tim TI. Fitur tanpa AI tetap bisa digunakan lewat HTML.
- Untuk penggunaan offline, pastikan model sudah tersedia di perangkat dan konfigurasi Ollama mengikuti kebijakan jaringan organisasi.

</details>

## Fitur

| Fitur | Kegunaan |
| --- | --- |
| Tanya AI | Diskusikan bukti dengan model di komputer sendiri dan cek referensi jawabannya. |
| Evidence Masking | Samarkan IP, email, hostname, dan data sensitif lain. Periksa alias sebelum mengembalikan nilai asli pada teks. |
| Screenshot OCR | Baca teks dan tabel dari screenshot, koreksi hasilnya, atau pilih area untuk dibaca ulang. |
| Incident Report | Buat draft dari bukti menggunakan template bawaan atau template tim. |
| IOC Extraction | Cari indikator seperti IP, domain, URL, dan hash tanpa membuka tautan. |
| Timeline | Tinjau urutan event dan telusuri baris sumber. |
| Referensi alert | Gunakan 12 referensi awal atau tambahkan panduan khusus tim. |
| MITRE ATT&CK | Telusuri katalog Enterprise, Mobile, dan ICS versi 20.2 serta rule yang tersedia. |
| Custom Rule Builder | Uji kondisi, pengecualian, dan kombinasi AND/OR. Ekspor draft Sigma atau QRadar AQL sesuai dukungan field dan operator. |

## Privasi

- Laporan internal dapat memuat data asli. Gunakan menu **Masking** untuk membuat salinan teks yang disamarkan.
- **Masking screenshot hanya mengubah teks hasil OCR.** Gambar asli tetap utuh.
- Opsi AI cloud manual tidak mengunggah data secara otomatis. Gunakan hanya jika kebijakan organisasi mengizinkan dan periksa seluruh teks sebelum membagikannya.
- Arsip `.ngab.json` menyertakan bukti asli dan draft tanpa enkripsi. Simpan hanya di lokasi internal yang diizinkan.
- Pekerjaan yang belum disimpan bisa hilang saat tab ditutup atau dimuat ulang. Template, referensi tim, dan rule dapat tersimpan di browser.

## Batasan

OCR masih bisa keliru, terutama pada tabel padat atau screenshot yang dikompres. Parser juga belum mencakup semua format vendor. Cocokkan hasil analisis dengan sumber asli, validasi draft rule di SIEM tujuan, dan gunakan penilaian analis untuk menentukan status insiden.

## Isi paket ZIP

- `NgabPamSec.html` — aplikasi siap pakai.
- `Mulai-NgabPamSec.cmd` dan `Mulai-NgabPamSec.ps1` — launcher Windows.
- `MULAI-DI-SINI.txt` — panduan penggunaan.
- `source/` — source code, panduan build, dan pengujian.
- `THIRD-PARTY-NOTICES.txt` dan `source/data/ATTACK-LICENSE.txt` — informasi komponen pihak ketiga.
- `SHA256SUMS.txt` — checksum file di dalam paket.

<details>
<summary>Verifikasi download v3.2 dengan SHA-256</summary>

Jalankan perintah ini di PowerShell dari folder download untuk file yang kamu pilih.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\NgabPamSec-v3.2.html
Get-FileHash -Algorithm SHA256 -LiteralPath .\NgabPamSec-v3.2.zip
```

| File | SHA-256 |
| --- | --- |
| HTML | `45ae741bea5d3f834f6d6255cabdc79025c93dfc933e91a62f94ce822863dea0` |
| ZIP | `eaeeba9915db1939ba6b7af3279b1028daa221b6a7d5cf1f12c5363796c99add` |

</details>

## Feedback

Kalau menemukan bug atau punya ide fitur, buka **Issues** di repo ini. Sertakan versi aplikasi, browser, langkah untuk mengulang masalah, dan contoh data simulasi. Hindari membagikan log kantor, screenshot asli, kredensial, atau arsip insiden di forum publik.
