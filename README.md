# Dokumentasi Teknis: Penggunaan Pixhawk untuk Aktuator Test (T200 Thruster)

Dokumentasi ini menjelaskan langkah-langkah konfigurasi Pixhawk menggunakan QGroundControl (QGC) untuk melakukan pengujian aktuator pada thruster Blue Robotics T200, serta panduan troubleshooting kendala yang sering dihadapi.

---

## 1. Instalasi Firmware

Cara menggunakan Pixhawk sebagai pengontrol utama bisa dilakukan dengan menginstall firmware (kalau sudah download tidak usah di-download lagi). 

1. Buka aplikasi **QGroundControl (QGC)**.
2. Pada *side bar*, pilih menu **Firmware**.
3. Hubungkan (colok) Pixhawk ke komputer menggunakan kabel USB.
4. Ikuti instruksi pada QGC untuk menyelesaikan proses instalasi firmware.

![Gambar 1: Pemilihan/Instalasi Firmware](Gambar%201.png)

---

## 2. Referensi Pinout Pixhawk (MAIN OUT vs AUX OUT)

Sebelum melakukan konfigurasi parameter, penting untuk memahami pemetaan pin pada Pixhawk. Berikut adalah tabel referensi pinout standar untuk mempermudah penghubungan sinyal ESC ke Pixhawk:

| Tipe Pinout | Label Fisik di Pixhawk | Pemetaan di Parameter QGC (Servo Function) | Catatan / Kegunaan Utama |
| :--- | :--- | :--- | :--- |
| **MAIN OUT** | MAIN 1 s/d MAIN 8 | Servo 1 s/d Servo 8 | Biasanya digunakan untuk Motor/Servo Utama pada Fixed-wing atau Multirotor |
| **AUX OUT** | AUX 1 s/d AUX 6 | Servo 9 s/d Servo 14 | Sering digunakan untuk aktuator tambahan, payload, atau thruster tambahan pada ROV/UUV |
| **RC IN** | RCIN | - | Input sinyal PPM / SBUS dari Receiver Remote Control |
| **SBUS OUT** | SBUS | - | Sinyal output SBUS untuk diteruskan ke perangkat lain |

---

## 3. Konfigurasi Frame dan Parameter Fungsi Servo

Setelah download firmware, kalian bisa langsung ke *side bar* **Frame** dan sesuaikan dengan bentuk frame yang digunakan (misal: jenis wahana air/ROV/UUV jika menggunakan T200). 

Jika frame sudah sesuai, langkah selanjutnya adalah mengatur fungsi pin melalui parameter:
1. Masuk ke menu **Parameter** atau **Actuators** di QGC.
2. Pilih GPIO yang sesuai dan inisiasikan fungsinya (mengatur *Servo Function*).
3. Untuk penggunaan **Thruster T200**, kalian bisa menggunakan konfigurasi dari **Motor 1** sampai **Motor 8** tergantung slot yang kalian pilih.

Pada saat milih Servox_function (dalam kasus ini, Servo9 jadi Motor 3) itu nanti bakal banyak pilihan. Semisal untuk keperluan thruster, cukup pilih yang **Motor 1** sampai **Motor 8** (Tergantung berapa thruster yang kalian gunakan). Tesnya juga bisa langsung lewat joystick. Tinggal di colok aja joysticknya ke Laptop dan dikalibrasi sesuai fungsinya. Masih banyak fungsi di Parameternya bisa di explore lagi sesuai kebutuhan. Untuk servo makenya function RCIN (Soon bakal testing dan update lagi)

![Gambar 2: Contoh Pemilihan Servo Function](Gambar%202.png)

---

## 4. Pengujian Aktuator (Motor/Actuator Test)

Kalau semua parameter sudah dikonfigurasi, kalian bisa lanjut ke *side bar* **Motor** atau **Actuators** buat ngetes apakah ESC (Electronic Speed Controller) menerima PWM (Pulse Width Modulation) apa tidak.

![Gambar 3: Cara Aktuator Test](Gambar%203.png)

### Indikasi & Prosedur Pengujian:
* **Tanda ESC Menerima PWM:** Thruster T200 akan mengeluarkan bunyi bip yang kedap-kedip (beeping tone) dalam waktu yang lumayan lama. 
* **Perbedaan Bunyi:** Perhatikan suara thruster. Ada perbedaan bunyi yang jelas antara waktu awal dikasih baterai (inisialisasi power) dengan waktu saat ESC mulai menerima sinyal PWM valid dari Pixhawk. 
* **Pengujian Gerak:** Jika bunyinya sudah berubah menandakan PWM diterima, kalian bisa mencoba menggerakkan T200 secara perlahan melalui slider di QGC.
* **⚠️ PERINGATAN PENTING:** 
  1. **Jangan langsung dikasih nilai tertinggi** agar motor dan bearing T200 tidak rusak secara mendadak.
  2. **Usahakan beri air (bilas/rendam)** setelah digunakan, terutama jika diuji di lingkungan air asin atau berpasir, untuk menjaga keawetan *coreless/brushless motor* T200.

---

## 5. Troubleshooting (Masalah & Solusi)

Berikut adalah beberapa masalah yang sering terjadi selama proses *setup* beserta solusinya:

### ❌ Masalah 1: T200 tidak bergerak dan tidak ada bunyi sama sekali
* **Solusi A (Cek Kabel Sinyal):** Pastikan pemasangan pin kabel ESC sudah benar. Gunakan pin kabel berwarna **Hitam** dan **Putih**. Kabel **Putih** dipasang ke pin **S (Signal)**, dan kabel **Hitam** dipasang ke pin **G (Ground)**. Jangan sampai terbalik.
* **Solusi B (Salah Pemetaan Pin):** Periksa kembali kesesuaian pin fisik dan konfigurasi software. Sebagai contoh: Jika kalian mengatur konfigurasi pada **Servo9** di parameter QGC, maka kabel fisik dari ESC harus ditancapkan ke **AUX OUT Pin 1** pada Pixhawk (karena Servo 9 = AUX 1).

### ❌ Masalah 2: Pixhawk tidak bisa di-ARM secara manual
* **Solusi A (Fitur Keselamatan / Safety Feature):** Pixhawk mendeteksi orientasi kemiringan. Pixhawk **harus ditaruh di tempat yang rata** sebelum dinyalakan/digunakan. Jika posisinya miring atau tidak rata, sistem *pre-arm check* akan menolak perintah ARM demi keselamatan.
* **Solusi B (Kalibrasi Sensor):** Masalah ini sering terjadi setelah *flash* firmware baru. Setelah memasang firmware, **wajib melakukan kalibrasi sensor** terlebih dahulu (Kompas, Akselerometer, Giroskop) yang dapat diakses pada *side bar* **Sensors** di QGC.