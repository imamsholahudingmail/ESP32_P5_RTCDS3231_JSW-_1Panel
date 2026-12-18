# ESP32_P5_RTCDS3231_JSW-_1Panel

Berikut program Arduino IDE untuk membuat **jam digital dan tanggal berjalan (running text)** pada panel LED P5 RGB 64×32 menggunakan ESP32 dengan mapping GPIO yang Anda berikan.

### **1. Desain tampilan panel P5**

# **08:02**

KAMIS, 17 DESEMBER 2026

Ilustrasi tampilan panel P5 64×32 pixel

**Fitur program:**

1. Jam menggunakan format HH:MM.
2. Tanda titik dua (`:`) berkedip setiap 500 milidetik.
3. Ukuran font jam 2× font standar, sehingga tinggi karakter sekitar 16 pixel atau setengah tinggi panel 32 pixel.
4. Tanggal berjalan dari kanan ke kiri.
5. Format tanggal: `dddd, dd mmmm yyyy`.
6. Hari dan bulan menggunakan bahasa Indonesia.
7. Waktu dibaca dari modul RTC DS3231 melalui GPIO 21 (SDA) dan GPIO 22 (SCL).

### **2. Library yang diperlukan**

Install melalui Arduino IDE → Library Manager:

- ESP32-HUB75-MatrixPanel-I2S-DMA
- RTClib by Adafruit
- Adafruit GFX Library

**Catatan:** Program ini menggunakan RTC DS3231 sebagai sumber waktu agar jam tetap akurat meskipun ESP32 dimatikan.

### **3. Program lengkap ESP32 + P5 + RTC DS3231**

Salin program berikut ke Arduino IDE.

```

#include <ESP32-HUB75-MatrixPanel-I2S-DMA.h>
#include <Wire.h>
#include <RTClib.h>

// =================================================
// KONFIGURASI PANEL P5
// =================================================
#define PANEL_WIDTH  64
#define PANEL_HEIGHT 32
#define PANEL_CHAIN  1

// ---------------- GPIO ----------------
static const int PIN_R1=13, PIN_G1=14, PIN_B1=27;
static const int PIN_R2=26, PIN_G2=25, PIN_B2=23;

static const int PIN_A=5, PIN_B=2;
static const int PIN_C=4, PIN_D=19;

static const int PIN_CLK=18;
static const int PIN_LAT=15;
static const int PIN_OE=12;

static const int PIN_SDA=21;
static const int PIN_SCL=22;

// =================================================
// OBJEK PANEL DAN RTC
// =================================================
MatrixPanel_I2S_DMA *matrix = nullptr;
RTC_DS3231 rtc;

// =================================================
// DATA HARI DAN BULAN INDONESIA
// =================================================
const char* hari[] = {
  "MINGGU", "SENIN", "SELASA",
  "RABU", "KAMIS", "JUMAT", "SABTU"
};

const char* bulan[] = {
  "JANUARI", "FEBRUARI", "MARET",
  "APRIL", "MEI", "JUNI",
  "JULI", "AGUSTUS", "SEPTEMBER",
  "OKTOBER", "NOVEMBER", "DESEMBER"
};

// =================================================
// VARIABEL JAM
// =================================================
unsigned long lastClockUpdate = 0;
unsigned long lastBlink = 0;
unsigned long lastScroll = 0;

bool colonVisible = true;

String dateText = "";

int scrollX = PANEL_WIDTH;
int dateWidth = 0;

// Warna
uint16_t colorClock;
uint16_t colorDate;

// =================================================
// FUNGSI MEMBUAT TANGGAL
// =================================================
String getDateText(DateTime now) {

  String result = "";

  result += hari[now.dayOfTheWeek()];
  result += ", ";

  if (now.day() < 10) result += "0";

  result += String(now.day());
  result += " ";

  result += bulan[now.month() - 1];
  result += " ";

  result += String(now.year());

  return result;
}

// =================================================
// FUNGSI MENGGAMBAR JAM
// =================================================
void drawClock(DateTime now) {

  char jam[3];
  char menit[3];

  sprintf(jam, "%02d", now.hour());
  sprintf(menit, "%02d", now.minute());

  // Font ukuran 2 = tinggi sekitar 16 pixel
  matrix->setTextSize(2);
  matrix->setTextColor(colorClock);

  // Jam
  matrix->setCursor(2, 0);
  matrix->print(jam);

  // Titik dua berkedip
  if (colonVisible) {
    matrix->setCursor(26, 0);
    matrix->print(":");
  }

  // Menit
  matrix->setCursor(38, 0);
  matrix->print(menit);
}

// =================================================
// FUNGSI MEMBUAT RUNNING TEXT TANGGAL
// =================================================
void drawDate() {

  matrix->setTextSize(1);
  matrix->setTextColor(colorDate);

  matrix->setCursor(scrollX, 23);
  matrix->print(dateText);

}

// =================================================
// SETUP
// =================================================
void setup() {

  Serial.begin(115200);

  // ---------------- I2C RTC ----------------
  Wire.begin(PIN_SDA, PIN_SCL);

  if (!rtc.begin()) {
    Serial.println("RTC DS3231 tidak ditemukan!");
    while (1) delay(100);
  }

  if (rtc.lostPower()) {
    Serial.println("RTC kehilangan daya!");
    // Atur waktu RTC satu kali jika diperlukan:
    // rtc.adjust(DateTime(F(__DATE__), F(__TIME__)));
  }

  // ---------------- KONFIGURASI HUB75 ----------------
  HUB75_I2S_CFG::i2s_pins pins = {
    PIN_R1, PIN_G1, PIN_B1,
    PIN_R2, PIN_G2, PIN_B2,
    PIN_A, PIN_B, PIN_C, PIN_D,
    -1,                 // E tidak digunakan
    PIN_LAT, PIN_OE, PIN_CLK
  };

  HUB75_I2S_CFG mxconfig(
    PANEL_WIDTH,
    PANEL_HEIGHT,
    PANEL_CHAIN,
    pins
  );

  mxconfig.gpio.e = -1;

  mxconfig.clkphase = false;

  matrix = new MatrixPanel_I2S_DMA(mxconfig);

  matrix->begin();

  matrix->setBrightness8(80);
  matrix->clearScreen();
  matrix->setTextWrap(false);

  // Warna tampilan
  colorClock = matrix->color565(0, 255, 0);
  colorDate  = matrix->color565(255, 255, 0);

  // ---------------- TANGGAL AWAL ----------------
  DateTime now = rtc.now();

  dateText = getDateText(now);

  int16_t x1, y1;
  uint16_t w, h;

  matrix->getTextBounds(
    dateText.c_str(),
    0, 23,
    &x1, &y1, &w, &h
  );

  dateWidth = w;
  scrollX = PANEL_WIDTH;

  Serial.println("Jam P5 siap!");
}

// =================================================
// LOOP
// =================================================
void loop() {

  unsigned long currentMillis = millis();

  // ---------------- BLINK TITIK DUA ----------------
  if (currentMillis - lastBlink >= 500) {

    lastBlink = currentMillis;
    colonVisible = !colonVisible;
  }

  // ---------------- UPDATE JAM ----------------
  if (currentMillis - lastClockUpdate >= 200) {

    lastClockUpdate = currentMillis;

    DateTime now = rtc.now();

    // Perbarui teks tanggal jika hari berubah
    String newDate = getDateText(now);

    if (newDate != dateText) {

      dateText = newDate;
      scrollX = PANEL_WIDTH;

      int16_t x1, y1;
      uint16_t w, h;

      matrix->getTextBounds(
        dateText.c_str(),
        0, 23,
        &x1, &y1, &w, &h
      );

      dateWidth = w;
    }

    // Gambar ulang tampilan
    matrix->clearScreen();

    drawClock(now);
    drawDate();
  }

  // ---------------- SCROLL TANGGAL ----------------
  if (currentMillis - lastScroll >= 40) {

    lastScroll = currentMillis;

    scrollX--;

    // Jika seluruh tanggal sudah keluar,
    // mulai kembali dari sisi kanan.
    if (scrollX < -dateWidth) {
      scrollX = PANEL_WIDTH;
    }
  }
}

```

### **4. Mapping koneksi RTC DS3231**

| RTC DS3231 | ESP32   |
| ---------- | ------- |
| VCC        | 3.3V    |
| GND        | GND     |
| SDA        | GPIO 21 |
| SCL        | GPIO 22 |

### **5. Pengaturan tampilan**

| Parameter                 | Pengaturan  |
| ------------------------- | ----------- |
| Resolusi panel            | 64 × 32     |
| Ukuran font jam           | 2×          |
| Tinggi karakter jam       | ±16 pixel   |
| Posisi jam                | X=2, Y=0    |
| Posisi tanggal            | Y=23        |
| Kecepatan kedip titik dua | 500 ms      |
| Kecepatan running text    | 40 ms/pixel |
| Warna jam                 | Hijau       |
| Warna tanggal             | Kuning      |
| Kecerahan                 | 80/255      |

### **6. Catatan penting sebelum upload**

- Pastikan panel P5 Anda menggunakan HUB75 RGB 64×32 dengan konfigurasi scan 1/16.
- GPIO C dan D tetap dicantumkan sesuai mapping Anda, meskipun konfigurasi scan 1/16 umumnya tidak memerlukan keduanya.
- GPIO E tidak digunakan.
- Jika tulisan atau warna tidak tampil dengan benar, pengaturan urutan RGB dan fase clock panel mungkin perlu disesuaikan.
- Atur waktu RTC satu kali menggunakan `rtc.adjust()` jika jam DS3231 belum sesuai.

**Satu hal yang perlu saya pastikan:** apakah panel P5 Anda benar-benar berukuran 64×32 pixel dengan scan 1/16 dan menggunakan satu panel saja? Ini penting untuk memastikan konfigurasi refresh dan tampilan tidak terbalik atau bergeser.


Bisa. Kita kembangkan program jam digital P5 sebelumnya menjadi **sistem informasi waktu salat otomatis berbasis ESP32**, dilengkapi halaman pengaturan melalui Wi-Fi Access Point, RTC DS3231, DFPlayer Mini, relay amplifier, buzzer, dan jadwal salat metode Kemenag Indonesia.

Saya sarankan sistem dibuat dalam satu program ESP32 agar jam, jadwal salat, audio, dan pengaturan web bekerja secara terintegrasi.

# **1. Rancangan sistem**

## **Sistem Jam Digital & Informasi Salat**

**ESP32 30 PIN**

Pusat kendali seluruh perangkat

**Panel P5 64×32**

Jam, tanggal, jadwal salat, countdown

**RTC DS3231**

Waktu real-time

**DFPlayer Mini**

Adzan dan pengumuman

**Wi-Fi Access Point**

Pengaturan melalui browser

**Relay**

Kontrol amplifier

**Buzzer**

Notifikasi jam dan waktu salat

# **2. Fitur yang akan dimasukkan**

| Fitur           | Keterangan                                |
| --------------- | ----------------------------------------- |
| Wi-Fi AP        | ESP32 membuat jaringan sendiri            |
| Web konfigurasi | Dibuka melalui browser HP/laptop          |
| RTC DS3231      | Sinkronisasi dari waktu perangkat browser |
| Koordinat       | Input latitude dan longitude              |
| Zona waktu      | WIB, WITA, WIT                            |
| Jadwal salat    | Metode perhitungan Kemenag Indonesia      |
| Panel P5        | Jam dan tanggal berjalan                  |
| Jadwal salat    | Subuh, Zuhur, Asar, Magrib, Isya          |
| Audio           | Adzan umum, Subuh, pengumuman             |
| Buzzer          | Penanda pergantian jam dan waktu salat    |
| Relay amplifier | ON saat audio, OFF setelah selesai        |
| Iqamah          | Countdown berbeda setiap salat            |
| Jumat           | Mode khusus menggantikan informasi Zuhur  |
| Hijriah         | Bergantian dengan tanggal Masehi          |
| Volume          | Pengaturan dari browser                   |
| Durasi audio    | Pengaturan dari browser                   |
| Kalibrasi       | Koreksi menit masing-masing waktu salat   |

# **3. Metode jadwal salat Kemenag Indonesia**

Untuk perhitungan jadwal salat, saya sarankan menggunakan metode astronomi dengan parameter acuan Kemenag Indonesia.

Parameter dasar yang digunakan:

| Waktu    | Kriteria                       |
| -------- | ------------------------------ |
| Subuh    | Matahari -20°                  |
| Terbit   | Matahari -1°                   |
| Zuhur    | Matahari melewati meridian     |
| Asar     | Faktor bayangan 1              |
| Magrib   | Matahari -1°                   |
| Isya     | Matahari -18°                  |
| Ihtiyath | 2 menit sebagai parameter awal |

Kriteria sudut Subuh -20° juga ditegaskan oleh Kemenag.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://sulteng.kemenag.go.id\&sz=32)

sulteng.kemenag.go.id+2



Ada satu hal penting: Kemenag sekarang memiliki layanan resmi SIHAT untuk jadwal salat dan kalender Hijriah. API resminya memerlukan pengajuan akses dan token. Karena ESP32 dalam mode AP tidak selalu terhubung internet, saya sarankan perhitungan astronomi dilakukan secara offline di ESP32, dengan kalibrasi per waktu salat melalui browser. Hasilnya nantinya perlu dibandingkan dengan jadwal resmi SIHAT sebelum digunakan sebagai jadwal operasional masjid.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://sihat.kemenag.go.id\&sz=32)

Sistem Informasi Hisab Rukyat+1



Referensi resmi: [SIHAT Kementerian Agama](https://sihat.kemenag.go.id/?utm_source=chatgpt.com).

# **4. Rancangan GPIO tambahan**

Saya pertahankan seluruh mapping P5 dan RTC dari program sebelumnya. Untuk perangkat tambahan, saya usulkan:

| Perangkat         | GPIO ESP32 | Fungsi             |
| ----------------- | ---------- | ------------------ |
| DFPlayer RX ESP32 | 17         | UART TX            |
| DFPlayer TX ESP32 | 16         | UART RX            |
| Relay amplifier   | 32         | Kontrol ON/OFF     |
| Buzzer            | 33         | Beep pemberitahuan |
| RTC SDA           | 21         | I2C                |
| RTC SCL           | 22         | I2C                |

GPIO P5 sebelumnya tetap dipertahankan

Skema hubungan perangkat:

**ESP32**

**GPIO 16/17**

DFPlayer Mini

**GPIO 32**

Relay amplifier

**GPIO 33**

Buzzer

**GPIO 21/22**

RTC DS3231

**Catatan kelistrikan:**

- Gunakan catu daya terpisah yang memadai untuk panel P5 dan DFPlayer.
- Semua GND harus tersambung bersama.
- Pasang resistor pembagi tegangan pada jalur TX DFPlayer menuju RX ESP32 jika diperlukan sesuai level logika modul.
- Gunakan transistor/driver untuk buzzer jika arusnya melebihi kemampuan GPIO.
- Relay harus memakai driver dan proteksi yang sesuai. Jangan menghubungkan amplifier langsung ke GPIO ESP32.

# **5. Struktur file microSD DFPlayer**

**microSD / MP3**

`0001.mp3`

Adzan umum

`0002.mp3`

Adzan Subuh

`0003.mp3`

Pengumuman

Logika audio:

- Subuh → `0002.mp3`.
- Zuhur, Asar, Magrib, Isya → `0001.mp3`.
- Pengumuman manual → `0003.mp3`.
- Relay amplifier ON sebelum audio diputar.
- Relay OFF setelah audio selesai atau durasi maksimum yang ditentukan.
- Buzzer memberikan tanda sebelum audio dan saat memasuki waktu salat.

# **6. Rancangan halaman web pengaturan**

ESP32 akan membuat Wi-Fi AP sendiri.

**PENGATURAN JAM DIGITAL MASJID**

ESP32 AP

Nama Wi-Fi

**JAM-MASJID-ESP32**

Alamat browser

**192.168.4.1**

**Lokasi dan waktu**

Latitude

`-7.xxxxxx`

Longitude

`113.xxxxxx`

Zona waktu

**WIB (UTC+7)**

Sinkronisasi RTC

**DS3231**

Terbaca

Waktu browser akan dikirim ke ESP32 untuk mengatur RTC.

**Simpan Koordinat**

**Sinkronkan RTC dari waktu perangkat ini**

**Pengaturan audio**

- Volume DFPlayer: 0–30
- Durasi relay amplifier
- Durasi adzan
- Durasi pengumuman\
  **Pengaturan iqamah**
- Subuh: 15 menit
- Zuhur: 10 menit
- Asar: 10 menit
- Magrib: 5 menit
- Isya: 10 menit\
  **Kalibrasi jadwal**
- Subuh: ± menit
- Zuhur: ± menit
- Asar: ± menit
- Magrib: ± menit
- Isya: ± menit

  Pratinjau rancangan halaman web, bukan halaman ESP32 yang sudah aktif.

# **7. Logika operasional otomatis**

Urutan kerja sistem yang akan diprogram:

1. **ESP32 dinyalakan**

   Membuat Wi-Fi AP, membaca RTC, memuat konfigurasi dan menghitung jadwal salat.
2. **Jam digital berjalan**

   Panel P5 menampilkan jam, garis biru, tanggal Masehi dan Hijriah secara bergantian.
3. **Jadwal salat ditampilkan**

   Lima waktu salat bergantian dengan waktu berikutnya dan hitung mundur.
4. **Memasuki waktu salat**

   Buzzer berbunyi, relay amplifier ON, kemudian DFPlayer memutar file adzan.
5. **Adzan selesai**

   Relay amplifier OFF sesuai pengaturan. Countdown iqamah mulai berjalan.
6. **Waktu iqamah selesai**

   Panel menampilkan informasi iqamah atau persiapan salat.
7. **Hari Jumat**

   Informasi Zuhur diganti dengan informasi khusus salat Jumat sesuai waktu yang dikonfigurasi.

# **8. Konfigurasi tambahan yang saya rekomendasikan**

Saya akan menggunakan konfigurasi berikut sebagai nilai awal:

| Komponen               | Konfigurasi                                 |
| ---------------------- | ------------------------------------------- |
| DFPlayer               | UART2, GPIO 16/17                           |
| Relay                  | GPIO 32, aktif LOW                          |
| Buzzer                 | GPIO 33, buzzer pasif                       |
| DFPlayer BUSY          | GPIO 34                                     |
| RTC                    | DS3231                                      |
| Penyimpanan pengaturan | Preferences ESP32                           |
| Web server             | Port 80                                     |
| Wi-Fi                  | Access Point tanpa internet                 |
| Sinkronisasi RTC       | Browser menggunakan waktu perangkat         |
| Perhitungan salat      | Offline, parameter Kemenag                  |
| Hijriah                | Kalender perhitungan, dengan koreksi manual |

GPIO 34 digunakan sebagai input untuk membaca status BUSY DFPlayer sehingga relay bisa dimatikan setelah pemutaran audio selesai. Tambahkan juga timeout sebagai pengaman apabila sinyal BUSY tidak terbaca.

**Catatan tentang kalender Hijriah:** hasil perhitungan kalender lokal merupakan estimasi. Untuk mengikuti tanggal Hijriah resmi Indonesia, perlu tersedia mekanisme koreksi berdasarkan keputusan sidang isbat Kemenag.

# **9. Konfirmasi sebelum membuat firmware lengkap**

Saya ingin mempertahankan seluruh mapping P5 yang sudah Anda berikan, kemudian menambahkan perangkat baru dengan GPIO usulan di atas.

**Konfirmasi konfigurasi perangkat**

1\. GPIO perangkat tambahan

Gunakan GPIO usulan (16, 17, 32, 33, 34)

Saya ingin menentukan pin sendiri

2\. Jenis relay amplifier

Aktif LOW (umum pada modul relay)

Aktif HIGH

3\. Kalender Hijriah

Hitung otomatis dan bisa dikoreksi manual

Atur tanggal Hijriah secara manual

4\. Mode Jumat

Ganti Zuhur menjadi informasi Salat Jumat

Jadwal dan waktu Jumat dapat diatur melalui web

Simpan Konfigurasi dan Buat Program

Target akhirnya adalah satu firmware `.ino` lengkap, halaman web konfigurasi, skema wiring, serta panduan instalasi library Arduino IDE.


Saya gunakan konfigurasi yang sudah Anda konfirmasi:

- GPIO tambahan: DFPlayer 16/17, relay 32, buzzer 33, BUSY DFPlayer 34.
- Relay aktif LOW.
- Kalender Hijriah dihitung secara estimasi dan dapat dikoreksi.
- Mode Jumat menggantikan tampilan Zuhur dengan informasi Salat Jumat.
- RTC DS3231 menyimpan waktu lokal sesuai pilihan WIB/WITA/WIT.
- Wi-Fi AP bernama `JAM-MASJID-ESP32`, dengan halaman pengaturan di `192.168.4.1`.

Saya susun firmware sebagai berkas Arduino IDE, disertai panduan pemasangan, daftar library, struktur microSD, dan cara pengujian. Perhitungan waktu salat memakai pendekatan astronomi dengan parameter yang dapat dikalibrasi; jadwal tetap perlu dicocokkan dengan jadwal resmi Kemenag/SIHAT sebelum digunakan di masjid.

## **1. Berkas firmware**

**JAM_MASJID_ESP32.ino**

Firmware Arduino IDE — sekitar 27 KB

Siap diunduh

Unduh firmware Arduino IDE

**PETUNJUK_JAM_MASJID_ESP32.txt**

Wiring, library, microSD, dan panduan penggunaan

Unduh panduan pemasangan

## **2. Wiring perangkat**

### **ESP32 ke perangkat tambahan**

| Perangkat       | Pin ESP32 | Keterangan   |
| --------------- | --------- | ------------ |
| DS3231 SDA      | GPIO 21   | I2C          |
| DS3231 SCL      | GPIO 22   | I2C          |
| DFPlayer TX     | GPIO 16   | RX2 ESP32    |
| DFPlayer RX     | GPIO 17   | TX2 ESP32    |
| Relay amplifier | GPIO 32   | Aktif LOW    |
| Buzzer          | GPIO 33   | Buzzer pasif |
| DFPlayer BUSY   | GPIO 34   | Input        |

### **ESP32 ke panel P5**

| Sinyal       | GPIO       |
| ------------ | ---------- |
| R1, G1, B1   | 13, 14, 27 |
| R2, G2, B2   | 26, 25, 23 |
| A, B         | 5, 2       |
| C, D         | 4, 19      |
| CLK, LAT, OE | 18, 15, 12 |

Pertahankan rangkaian 74HCT245 pada jalur A dan B sesuai rangkaian sebelumnya. Jalur daya panel P5 harus menggunakan catu 5V tersendiri dengan arus yang mencukupi. Satukan GND seluruh perangkat.

[KeeYees ESP32S ESP32 Development Board 2.4 GHz Dual Core India | Ubuy](https://images.openai.com/static-rsc-4/3p3RQubuZpsUwtZEmT5L8Ftv9Y9JGa8mdpJPUELlVB5kr6qW9gTTHZAmTxCXqWXqySIqWPZ-uwwB9OKA9GqeuUGbquw7U5KHLr22Gsk4I-8B_3qnaw0KpQdDDuWaFforN4T4ZPAhnqPGXvfVqobSeHgapGmK1RdAZA8XBV-nul8?purpose=inline)

[Módulo Reproductor MP3 DFPlayer Mini para Arduino y Microcontroladores  – MECABOT](https://images.openai.com/static-rsc-4/xljW3mRuxb0d4u_Ks3D-zLQzB3su-pyTMISQiQFtTj7anJ8BOht1ppLgX8wHdWEpnwRYwyPCvoHakNbepIMyJ5CP0aJBEcUGWf5ZIOvKHTe9ru2c70acP7WdTWAb_XTCmz0v9inWcXYrbCm92Sv5BHxEf_OxqqQfnQki6g8apxo?purpose=inline)

[64x32 RGB LED Matrix Panel with Adjustable Kenya | Ubuy](https://images.openai.com/static-rsc-4/dOkttFxombhuHMg-XwVvzgPIqVS4TWYu2n9Bgib6Fvn6iq9iRfWOEG1bc1DdU7kPgfJgZljPyeSsHXnmuvm8mREHNgXHq4G3wvZyANsVI_wUbCJDUtFZW_-GWUi2FNZjCTQPtLGamBGXlIK7CvXQBrPVYOePZ_1aCl1pk-2CVBg?purpose=inline)

6

**Perhatian:** GPIO 2, 5, 12, dan 15 merupakan pin yang dapat memengaruhi proses boot ESP32. Karena pemetaan P5 Anda sudah menggunakan pin tersebut, pastikan rangkaian eksternal tidak memaksakan level logika yang mengganggu saat ESP32 dinyalakan. Untuk relay, gunakan modul driver yang sesuai, bukan menghubungkan beban langsung ke GPIO.

## **3. Library yang harus dipasang**

Buka Arduino IDE → Library Manager, kemudian pasang:

1. `ESP32-HUB75-MatrixPanel-I2S-DMA`
2. `Adafruit GFX Library`
3. `RTClib by Adafruit`
4. `DFRobotDFPlayerMini`

Library `WiFi`, `WebServer`, `Preferences`, dan `Wire` sudah tersedia melalui paket board ESP32.

## **4. Susunan microSD DFPlayer**

Format kartu microSD dengan FAT32, kemudian buat folder `MP3` di direktori utama.

**microSD**

**MP3**

`0001.mp3` — Adzan umum

`0002.mp3` — Adzan Subuh

`0003.mp3` — Pengumuman

## **5. Cara menjalankan**

1. Buka file `JAM_MASJID_ESP32.ino` di Arduino IDE.
2. Pilih board **ESP32 Dev Module**.
3. Pilih port COM ESP32, lalu upload.
4. Hubungkan HP atau laptop ke Wi-Fi berikut:

| Pengaturan | Nilai                |
| ---------- | -------------------- |
| SSID       | `JAM-MASJID-ESP32`   |
| Password   | `jammasjid123`       |
| Alamat web | `http://192.168.4.1` |

5. Isi latitude dan longitude masjid.
6. Pilih WIB, WITA, atau WIT.
7. Klik **Simpan Koordinat dan Pengaturan**.
8. Klik **Sinkronkan RTC dari waktu perangkat ini**.
9. Tes audio melalui tombol tes pada halaman web.

## **6. Fitur yang sudah dimasukkan**

| Fitur           | Implementasi                                   |
| --------------- | ---------------------------------------------- |
| Jam digital P5  | HH:MM, titik dua berkedip merah                |
| Tanggal         | Gregorian dan Hijriah bergantian               |
| Jadwal salat    | Lima waktu, berganti pada panel                |
| Kalibrasi       | Offset menit masing-masing salat               |
| Buzzer          | Pergantian jam dan waktu salat                 |
| Adzan           | Track 0001 dan 0002                            |
| Pengumuman      | Track 0003                                     |
| Relay amplifier | Aktif selama pemutaran audio                   |
| Iqamah          | Hitung mundur pada panel P5                    |
| Jumat           | Menggantikan jadwal Zuhur pada hari Jumat      |
| Web AP          | Pengaturan koordinat, waktu, audio, dan iqamah |

## **7. Catatan penting sebelum digunakan di masjid**

Ada beberapa hal yang perlu diperhatikan:

- **Jadwal salat:** firmware memakai pendekatan astronomi offline dengan parameter Subuh -20°, Isya -18°, terbit/terbenam -1°, Asar faktor 1, dan ihtiyath awal 2 menit. Hasilnya harus dibandingkan dengan jadwal resmi Kemenag/SIHAT setempat dan dikalibrasi.
- **Hijriah:** perhitungan masih berupa estimasi kalender tabular. Koreksi manual tersedia, tetapi bukan pengganti penetapan awal bulan resmi.
- **RTC:** firmware menyimpan waktu lokal. Jika mengganti WIB menjadi WITA atau WIT, sinkronkan ulang RTC.
- **Relay:** pastikan modul relay benar-benar aktif LOW sebelum menghubungkan amplifier.
- **Audio:** firmware menggunakan batas durasi maksimum sebagai pengaman jika pembacaan BUSY DFPlayer tidak sesuai.

**Saran pengujian:** pertama uji ESP32, DS3231, dan web AP tanpa panel maupun amplifier. Setelah waktu dan jadwal benar, sambungkan P5, kemudian uji DFPlayer, buzzer, dan relay satu per satu.

Firmware ini merupakan versi dasar terintegrasi. Sebelum dipasang permanen, saya sarankan kita melakukan pengujian kompilasi dan validasi jadwal pada lokasi masjid Anda agar tidak ada masalah pada pemetaan panel, versi library, maupun selisih waktu salat.
