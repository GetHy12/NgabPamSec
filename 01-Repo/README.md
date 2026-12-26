# NgabPamSec v4.0 · Satpam Siber

**Dari log dan screenshot ke draft laporan insiden.** NgabPamSec membantu analis SOC mengecek bukti, menyusun kronologi, dan menulis laporan di browser. Fitur utama bisa dipakai offline. Kalau sudah punya Ollama, kamu juga bisa mendiskusikan alert dengan model yang berjalan di komputer sendiri.

**[Download ZIP untuk Windows](https://github.com/GetHy12/NgabPamSec/releases/download/v4.0/NgabPamSec-v4.0.zip)** · **[Download HTML](https://github.com/GetHy12/NgabPamSec/releases/download/v4.0/NgabPamSec-v4.0.html)** · [Catatan rilis](https://github.com/GetHy12/NgabPamSec/releases/tag/v4.0)

[Mulai pakai](#mulai-pakai) · [Hubungkan Ollama](#hubungkan-ollama) · [Fitur](#fitur) · [Masking](#masking) · [Privasi](#privasi)

![NgabPamSec menampilkan log VPN fiktif di kiri dan jawaban Asisten AI beserta rujukan bukti di kanan.](assets/v4.0/assistant.png)

*Login VPN berhasil pukul 02.14 WIB. Sebelum eskalasi, apa yang perlu dicek? Contoh di atas memakai data fiktif dan model `llama3.2:3b`.*

NgabPamSec berawal dari **MBG (Masking Bukti Gratis)**. Fitur masking masih ada, jadi kamu bisa menyiapkan salinan yang disamarkan sambil mempertahankan bukti asli untuk laporan internal.

## Download

| Kalau kamu ingin… | Pilih file | Cara menjalankan |
| --- | --- | --- |
| Langsung mencoba tanpa instalasi | [NgabPamSec-v4.0.html](https://github.com/GetHy12/NgabPamSec/releases/download/v4.0/NgabPamSec-v4.0.html) | Simpan file lalu buka di Chrome atau Edge terbaru. |
| Menggunakan Ollama di Windows atau melihat source code | [NgabPamSec-v4.0.zip](https://github.com/GetHy12/NgabPamSec/releases/download/v4.0/NgabPamSec-v4.0.zip) | Ekstrak semua file. Klik dua kali `NgabPamSec.exe` dan biarkan `NgabPamSec.html` di folder yang sama. |

Di [GitHub Releases](https://github.com/GetHy12/NgabPamSec/releases), pilih file dengan nama di atas di bagian **Assets**. Arsip **Source code (zip)** dan **Source code (tar.gz)** yang dibuat otomatis oleh GitHub hanya memuat isi repo. Source aplikasi, petunjuk build, dan hasil pengujian ada di paket `NgabPamSec-v4.0.zip`.

Launcher Windows memakai .NET Framework 4.x dan belum ditandatangani secara digital. Ikuti kebijakan TI di tempat kerja. Untuk menghentikannya, klik kanan ikon NgabPamSec di system tray lalu pilih **Keluar**.

## Mulai pakai

### Coba satu alert VPN

1. Di **Assistant**, pilih **Buat laporan**. Biarkan template di **Otomatis**.
2. Tempel JSON berikut lalu tekan **Ctrl+Enter**. Kalau ingin mencoba upload file, buka [vpn-demo.json](contoh/vpn-demo.json), klik **Download raw file** di GitHub, lalu pilih **Upload** di Assistant.

```json
{
  "event_name": "VPN Login Outside Office Hours",
  "timestamp": "2026-10-12T02:14:07+07:00",
  "user": "raka.demo",
  "src_ip": "192.0.2.25",
  "dst_ip": "198.51.100.8",
  "action": "success"
}
```

3. Buka **Laporan → Telusuri bukti**. Cocokkan akun `raka.demo`, waktu `02:14:07 +07:00`, IP sumber `192.0.2.25`, IP tujuan `198.51.100.8`, dan aksi `success` dengan log.
4. Cek jadwal piket, hasil MFA, dan konfirmasi pemilik akun. Status `success` menunjukkan login berhasil. Status ini belum menjawab apakah aksesnya sah.
5. Edit draft, lalu pilih **Salin laporan**, **TXT**, atau **PDF**. Untuk PDF, pilih **Simpan sebagai PDF** di dialog cetak browser.
6. Pilih **Simpan arsip** sebelum menutup tab jika ingin melanjutkan nanti. Gunakan **Buka arsip** untuk memuatnya lagi atau **Analisis baru** untuk pindah ke insiden berikutnya.

### Pakai template sendiri

Masuk ke **Library → Template laporan → Baru**. Beri nama **Triage VPN**, salin isi [contoh template](contoh/triage-vpn.txt) ke **Isi template**, lalu klik **Simpan**. Kembali ke **Assistant** dan pilih **Triage VPN** di panel **Laporan**. Variabel seperti `{{user_name}}` dan `{{source_ip}}` akan terisi dari bukti yang terbaca.

<details>
<summary>Lihat contoh log dan hasil laporan dengan template Triage VPN</summary>

![Log VPN dan draft laporan dalam mode terang. Laporan mencantumkan sumber, langkah investigasi dan status verifikasi.](assets/v4.0/laporan-desktop.png)

</details>

### Pakai screenshot, Excel, atau dokumen

| Input | Yang perlu kamu lakukan |
| --- | --- |
| Screenshot | Tekan **Ctrl+V** di Assistant atau pilih **Upload**. Cek sel yang ditandai, koreksi bila perlu, tekan **Enter** untuk mengonfirmasi, lalu pilih **Simpan hasil OCR**. Cek juga angka penting yang tidak ditandai. |
| XLSX atau XLS | Pilih sheet dan baris header, cek preview, lalu klik **Gunakan sheet**. Formula tidak dijalankan. Periksa nilai kosong atau hasil formula yang tersimpan. |
| Log, CSV, TSV, JSON, JSONL | Buka **Investigation → Validasi** untuk melihat jumlah record yang terbaca. Cek baris yang belum terurai sebelum menyimpulkan hasil. |
| PDF, DOCX, EML, MSG | Konfirmasi impor teks. Simpan dokumen asli terpisah. Lampiran email tidak ikut dibaca. Untuk halaman scan, ambil screenshot lalu gunakan OCR. |

## Hubungkan Ollama

**Sudah punya Ollama dan model di PC?** Langsung ikuti langkah di bawah. Kamu bisa menjalankan NgabPamSec lewat launcher Windows tanpa membuka terminal.

1. Buka Ollama di komputer yang sama. Ekstrak ZIP v4.0, lalu jalankan `NgabPamSec.exe`.
2. Cek nama model di kanan atas. Jika belum muncul, klik **Pilih model → Cari model**, pilih model teks yang sudah terpasang, lalu klik **Selesai**.
3. Buka ikon roda gigi **Pengaturan → Koneksi Ollama → Uji AI**. **Terdeteksi** berarti aplikasi mengenali model. **Teruji** dan pesan **Koneksi berhasil** berarti model sudah menjawab uji coba dengan event fiktif.
4. Kembali ke **Assistant**, masukkan log VPN tadi, lalu klik **Tanya AI**. Coba tanyakan *“Login VPN berhasil jam 02.14 WIB. Apa yang perlu dicek sebelum eskalasi?”*
5. Klik tombol kirim. Periksa cuplikan bukti yang akan dipakai, lalu klik **Kirim ke Ollama**. Cocokkan jawabannya dengan bukti sebelum memilih **Tambahkan ke draft**.

<p align="center">
  <a href="assets/v4.0/koneksi-ollama.png"><img src="assets/v4.0/koneksi-ollama.png" width="31%" alt="Pengaturan Ollama dengan model llama3.2:3b dan status Teruji"></a>
  <a href="assets/v4.0/konteks-ollama.png"><img src="assets/v4.0/konteks-ollama.png" width="31%" alt="Preview cuplikan bukti sebelum dikirim ke Ollama"></a>
  <a href="assets/v4.0/tanya-ai.png"><img src="assets/v4.0/tanya-ai.png" width="31%" alt="Jawaban AI tentang verifikasi login VPN di luar jam kerja"></a>
</p>

Klik gambar untuk memperbesar. Model teks memakai hasil OCR yang sudah kamu cek. Untuk beberapa pertanyaan seperti contoh VPN, model memilih prioritas pemeriksaan dan aplikasi menyusun jawaban dari bukti serta panduan yang tersedia. Untuk bertanya dengan format sendiri, buka **Library → Prompt → Prompt baru**.

<details>
<summary>Belum punya Ollama atau model?</summary>

Instal [Ollama untuk Windows](https://ollama.com/download/windows) lalu buka aplikasinya. NgabPamSec tidak menyertakan Ollama atau file model. Untuk menyiapkan [Llama 3.2 3B](https://ollama.com/library/llama3.2:3b) yang dipakai di contoh, jalankan perintah ini di PowerShell saat terhubung ke internet.

```powershell
ollama pull llama3.2:3b
ollama ls
```

Setelah model muncul di daftar, kembali ke **Pilih model → Cari model**. Lihat [panduan Windows](https://docs.ollama.com/windows) dan [referensi perintah Ollama](https://docs.ollama.com/cli) jika perlu.

</details>

<details>
<summary>Model belum muncul atau Uji AI gagal?</summary>

- **Cek layanan.** Buka `http://127.0.0.1:11434/api/tags` di browser. Jika halaman tidak terbuka, pastikan Ollama berjalan. Jika daftar kosong, siapkan model lokal dulu. [Dokumentasi daftar model](https://docs.ollama.com/api/tags).
- **Cek cara membuka aplikasi.** Browser bisa membatasi koneksi dari file HTML. Pakai `NgabPamSec.exe` dari ZIP. Launcher memakai `127.0.0.1` di port `18735` atau `18736`. API Ollama tetap di port `11434`.
- **Cek model.** Pilih model teks yang terpasang di PC. Jika sebelumnya memilih **Tanpa AI**, buka **Pilih model → Cari model** lagi. Saat berganti model, ulangi **Uji AI**.
- **Jika launcher dibatasi kantor**, ikuti kebijakan TI. OCR, laporan, masking, dan pengujian rule tetap bisa dipakai melalui file HTML.

</details>

## Fitur

| Menu | Yang bisa kamu lakukan |
| --- | --- |
| **Assistant** | Tempel log, upload file, jalankan OCR, buat draft laporan, atau diskusikan bukti lewat **SOC Triage**, **Jelaskan alert**, dan **Langkah investigasi**. |
| **Investigation** | Cek cakupan data, ekstrak IOC seperti IP, domain, URL, dan hash, lalu lihat urutan event di **Timeline**. |
| **Investigation → MITRE & Rule Builder** | Telusuri ATT&CK Enterprise, Mobile dan ICS versi 20.2. Uji custom rule pada bukti aktif atau log uji. Periksa dukungan field dan uji ulang hasil ekspor di SIEM tujuan. |
| **Library** | Kelola prompt, template laporan, dan referensi alert tim. Ekspor konfigurasi sebelum pindah browser atau perangkat. |
| **Masking** | Samarkan nilai sensitif, periksa hasilnya, dan kembalikan alias dari balasan yang ditempel ke sesi yang sama. |

## Masking

Laporan internal bisa memakai data asli. Jika kamu perlu membagikan cuplikan bukti, buka **Masking**, masukkan log, lalu bandingkan **Teks sumber** dan **Hasil masking**. Tambahkan masking manual untuk nama atau informasi sensitif yang terlewat.

![Perbandingan log asli dan hasil masking. Username dan dua alamat IP diganti dengan alias.](assets/v4.0/masking-desktop.png)

**Untuk screenshot, masking hanya berlaku pada teks hasil OCR. Gambar asli tetap memuat data semula.**

Jika kebijakan kantor mengizinkan penggunaan AI cloud, buka **AI cloud manual**. Pilih field, buat ekspor, lalu cek setiap nilai sebelum menyalinnya sendiri ke layanan tujuan. Tempel balasan kembali ke sesi yang sama, pilih **Cek alias**, lalu **Kembalikan nilai asli**. Jangan bagikan file mapping karena berisi nilai asli.

<details>
<summary>Lihat screenshot lainnya</summary>

![Assistant dengan prompt SOC Triage dan contoh log VPN.](assets/v4.0/assistant-home.png)

<p align="center">
  <a href="assets/v4.0/soc-triage.png"><img src="assets/v4.0/soc-triage.png" width="31%" alt="Input log dengan prompt SOC Triage"></a>
  <a href="assets/v4.0/laporan.png"><img src="assets/v4.0/laporan.png" width="31%" alt="Draft laporan dengan template Triage VPN"></a>
  <a href="assets/v4.0/masking.png"><img src="assets/v4.0/masking.png" width="31%" alt="Perbandingan teks sebelum dan sesudah masking"></a>
</p>

</details>

## Privasi

- **Bukti dan laporan.** Arsip `.ngab.json` tidak dienkripsi dan bisa menyertakan seluruh workbook, termasuk sheet lain. Simpan di lokasi internal yang diizinkan. Chat dan mapping alias tidak ikut disimpan di arsip.
- **Penyimpanan browser.** Prompt, template, referensi, dan rule custom bisa tersimpan di profil browser. Hindari menyimpan token, password, atau data insiden di dalamnya.
- **Koneksi.** NgabPamSec memeriksa Ollama di komputer sendiri. Pilih **Tanpa AI** untuk mematikan deteksi otomatis. Untuk lingkungan yang mewajibkan isolasi, cek juga [pengaturan cloud Ollama](https://docs.ollama.com/faq#how-do-i-disable-ollamas-cloud-features) dan kebijakan jaringan kantor.
- **Web.** Pencarian bersifat opsional. Setelah kamu menyetujui kueri, situs pencarian terbuka di tab baru. Gunakan istilah publik saja. Hasilnya tidak otomatis masuk ke AI.

## Verifikasi dan source code

Di ZIP aplikasi, buka `MULAI-DI-SINI.txt` untuk panduan singkat, `HASIL-UJI.md` untuk cakupan tes, dan `source/README.md` untuk build serta pengujian. Lisensi komponen pihak ketiga ada di `THIRD-PARTY-NOTICES.txt` dan `source/data/ATTACK-LICENSE.txt`.

<details>
<summary>Cek SHA-256 file v4.0</summary>

Dari folder download di PowerShell, jalankan perintah untuk file yang kamu unduh.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\NgabPamSec-v4.0.html
Get-FileHash -Algorithm SHA256 -LiteralPath .\NgabPamSec-v4.0.zip
```

```text
6dc7d10000a79580e1e191a0d40f6f2d0c3959627ae6f5711f04a41f0b3d0175  NgabPamSec-v4.0.html
6b01dbb151ce0352cfdb53c30825c104e589fae2270aa85db1b43a628ffbd831  NgabPamSec-v4.0.zip
```

</details>

## Feedback

Kalau menemukan bug, buka [Issues](https://github.com/GetHy12/NgabPamSec/issues) dan sertakan versi aplikasi, browser, langkah reproduksi, serta data fiktif. Hindari mengunggah bukti perusahaan, kredensial, atau arsip insiden.
