---
title: Kebijakan Privasi Kekuatan Kata
lang: id
---

# Kebijakan Privasi Kekuatan Kata

**Berlaku sejak:** 1 Januari 2027  
**Pengembang:** Kuru2Entertainment  
**Kontak:** kuru2entertainment@gmail.com

Kebijakan ini menjelaskan data apa yang dikumpulkan oleh permainan **Kekuatan Kata** ("aplikasi", "kami"), untuk apa data
itu dipakai, dengan siapa data dibagikan, dan bagaimana kamu dapat menghapusnya.

## 1. Ringkasan

- Kamu bisa bermain **tanpa akun** (sebagai tamu). Progres tamu hanya disimpan di perangkatmu dan tidak dikirim ke kami.
- **Masuk dengan Google bersifat opsional** dan hanya dipakai untuk menyimpan progres permainan di akunmu agar bisa
  dipulihkan di perangkat lain atau setelah aplikasi dipasang ulang.
- Aplikasi menampilkan **iklan dari Google AdMob**. Semua iklan diatur untuk audiens anak-anak: **tanpa iklan
  personalisasi** dan dengan rating konten maksimum **G** (semua umur).
- Kami **tidak** memakai layanan analitik, **tidak** menjual data, dan **tidak** meminta akses ke lokasi, kontak,
  kamera, mikrofon, atau file pribadimu.

## 2. Data yang dikumpulkan

### 2.1 Data yang disimpan di perangkatmu saja

Data berikut disimpan di penyimpanan aplikasi di perangkatmu dan tidak dikirim ke kami:

- Progres permainan: level tertinggi yang terbuka, level yang sudah tamat, dan jumlah bintang.
- Pengaturan: volume musik dan efek suara.
- Pilihan akun: apakah kamu sudah memilih bermain sebagai tamu atau masuk dengan Google.

Data ini terhapus bila aplikasi dihapus (uninstall) atau data aplikasi dibersihkan.

### 2.2 Akun Google (opsional)

Bila kamu memilih **Masuk dengan Google**, kami memakai **Firebase Authentication** (layanan Google) untuk membuat akun
permainan yang terhubung dengan akun Googlemu. Data berikut diterima dan disimpan oleh Firebase:

- ID pengguna Firebase (kode acak yang mengidentifikasi akun permainanmu).
- Alamat email, nama, dan foto profil akun Google sesuai yang diberikan Google saat masuk.
- Waktu pembuatan akun dan waktu terakhir masuk.

Di dalam permainan kami hanya menampilkan **nama** akunmu (misalnya "Masuk sebagai …"). Kami tidak menerima kata sandi
akun Googlemu.

### 2.3 Progres yang disimpan di cloud (hanya bila masuk dengan Google)

Progres permainanmu disalin ke **Cloud Firestore** (layanan Google Firebase) dalam satu dokumen milik akunmu, berisi:

- Level tertinggi yang terbuka, daftar level yang sudah tamat, dan bintang per level.
- Versi format data simpanan dan waktu terakhir diperbarui.

Dokumen ini hanya dapat dibaca dan diubah oleh akunmu sendiri.

### 2.3a Peringkat online (hanya bila masuk dengan Google)

Bila kamu masuk dengan Google, aplikasi mengirim **level tertinggi yang terbuka** dan **jumlah bintang** ke daftar
peringkat di Cloud Firestore, bersama ID akun permainan (UID acak dari Firebase) dan waktu pembaruan. Daftar ini dapat
dilihat oleh pemain lain yang juga masuk dengan Google. **Namamu, emailmu, dan fotomu tidak pernah ditampilkan**: di
peringkat kamu muncul dengan **nama samaran buatan permainan** (mis. "Ksatria Cerdik 4821") yang dibentuk dari ID akun.
Pemain tidak dapat menulis teks atau mengirim pesan kepada pemain lain. Pemain tamu tidak masuk ke daftar peringkat.

### 2.4 Iklan (Google AdMob)

Aplikasi menampilkan iklan interstitial (setelah mengalahkan boss dunia) dan iklan berhadiah (bila kamu memilih menonton
iklan untuk mendapatkan potion tambahan). Iklan disediakan oleh **Google AdMob**. Untuk menampilkan iklan, mengukur
tampilannya, dan mencegah penipuan, Google dapat memproses data seperti:

- Informasi perangkat (model, sistem operasi, bahasa) dan alamat IP (yang dapat menunjukkan perkiraan lokasi negara/kota).
- Pengenal perangkat untuk iklan dan informasi interaksi dengan iklan (misalnya apakah iklan ditampilkan atau diketuk).

Semua permintaan iklan kami tandai sebagai **ditujukan untuk anak-anak** (perlakuan usia anak di AdMob, rating konten
maksimum G, tanpa iklan personalisasi). Bila kamu berada di wilayah yang mewajibkannya (misalnya Uni Eropa/Inggris),
aplikasi meminta persetujuanmu melalui formulir persetujuan Google sebelum iklan dimuat.

### 2.5 Data teknis layanan Google

Saat aplikasi terhubung ke Firebase atau AdMob, Google dapat memproses data teknis seperti alamat IP dan informasi
perangkat yang diperlukan agar layanan berjalan dan aman. **Firebase Analytics dimatikan** di aplikasi ini; kami tidak
mengumpulkan statistik penggunaan atau perilaku bermain.

## 3. Untuk apa data dipakai

- Menyimpan dan memulihkan progres permainanmu (di perangkat dan, bila masuk, di akunmu).
- Menggabungkan progres tamu ke akunmu saat kamu masuk dengan Google untuk pertama kali.
- Menampilkan iklan non-personalisasi yang mendanai permainan ini.
- Menjaga keamanan layanan dan mencegah penyalahgunaan.

Kami tidak memakai datamu untuk membuat profil, menargetkan iklan, atau tujuan lain di luar daftar ini.

## 4. Pihak ketiga

Kami tidak menjual atau menyewakan data pribadimu. Data hanya diproses oleh penyedia layanan berikut, sesuai kebijakan
mereka:

- **Google Firebase** (Authentication, Cloud Firestore): https://firebase.google.com/support/privacy
- **Google AdMob**: https://policies.google.com/technologies/ads
- **Kebijakan Privasi Google**: https://policies.google.com/privacy

Kami dapat mengungkapkan data bila diwajibkan oleh hukum yang berlaku.

## 5. Penyimpanan dan keamanan

- Data cloud disimpan di server Google Firebase (region asia-southeast2, Jakarta, Indonesia) dan dapat
  diproses di negara lain sesuai infrastruktur Google.
- Data dikirim melalui koneksi terenkripsi (HTTPS/TLS).
- Aturan akses database hanya mengizinkan pemilik akun membaca dan mengubah dokumen progresnya sendiri.

## 6. Berapa lama data disimpan dan cara menghapusnya

- **Data di perangkat**: tersimpan sampai aplikasi dihapus atau data aplikasi dibersihkan.
- **Akun dan progres cloud**: tersimpan selama akunmu ada. **Keluar** (logout) dari aplikasi tidak menghapus data cloud,
  sehingga progres bisa dipulihkan saat kamu masuk lagi.
- **Menghapus akun dari dalam aplikasi**: ketuk **foto profil (Akun) di kiri atas layar utama → HAPUS AKUN**, lalu pilih akun Googlemu untuk
  memastikan. Akun permainan dan progres yang tersimpan di cloud langsung dihapus permanen. Progres yang tersimpan di
  perangkatmu tetap ada (kamu lanjut sebagai tamu) sampai aplikasi dihapus. Entri peringkatmu ikut dihapus.
- **Peringkat**: tersimpan selama akunmu ada. Keluar akun tidak menghapus entri peringkat; menghapus akun menghapusnya.
- **Menghapus akun tanpa aplikasi**: bila aplikasi sudah tidak terpasang, kirim permintaan ke kuru2entertainment@gmail.com dari alamat
  email akun Google yang kamu pakai, dengan subjek "Hapus akun Kekuatan Kata". Kami akan menghapus akun dan progres cloudmu dalam waktu 30 hari dan memberi tahu bila sudah selesai.
- Kamu juga dapat mencabut akses aplikasi dari akun Googlemu di https://myaccount.google.com/permissions. Mencabut akses
  menghentikan proses masuk, tetapi tidak otomatis menghapus data yang sudah tersimpan; gunakan permintaan penghapusan di
  atas untuk itu.

## 7. Anak-anak

Kekuatan Kata dibuat untuk keluarga, termasuk anak-anak. Karena itu:

- Permainan dapat dimainkan sepenuhnya tanpa akun dan tanpa memberikan data pribadi.
- Semua iklan ditandai untuk anak-anak, tanpa personalisasi, dengan rating konten maksimum G.
- Tidak ada fitur obrolan, berbagi konten, atau interaksi dengan pemain lain.
- Masuk dengan Google bersifat opsional; kami menyarankan **orang tua atau wali** yang melakukannya untuk anak.

Bila kamu orang tua atau wali dan yakin anakmu telah memberikan data pribadi kepada kami, hubungi kuru2entertainment@gmail.com dan
kami akan menghapusnya.

## 8. Hak kamu

Sesuai hukum perlindungan data yang berlaku (termasuk Undang-Undang No. 27 Tahun 2022 tentang Pelindungan Data Pribadi),
kamu dapat meminta akses, perbaikan, atau penghapusan data pribadimu, serta menarik persetujuan. Hubungi kuru2entertainment@gmail.com;
kami akan menanggapi dalam waktu yang wajar.

## 9. Perubahan kebijakan

Kami dapat memperbarui kebijakan ini bila fitur atau layanan yang dipakai aplikasi berubah. Versi terbaru selalu tersedia
di halaman ini dengan tanggal berlaku yang diperbarui. Perubahan penting akan diberitahukan di dalam aplikasi atau di
halaman toko.

## 10. Kontak

Kuru2Entertainment  
Email: kuru2entertainment@gmail.com
