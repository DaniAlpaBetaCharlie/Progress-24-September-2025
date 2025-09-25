PROGRESS 24 SEPT 2025

Saya telah membuat desain rangkaian IoT berbasis ESP8266 (NodeMCU) menggunakan software Fritzing sebagai dokumentasi sebelum perakitan nyata. Tujuan rangkaian ini adalah memantau kondisi lingkungan serta mengontrol beberapa perangkat secara otomatis maupun manual.

Rangkaian dibagi menjadi tiga bagian utama.
Bagian pertama berfokus pada sensor gerak. NodeMCU menerima input dari sensor PIR untuk mendeteksi pergerakan. Data gerakan digunakan untuk mengaktifkan LED indikator, kipas DC, atau beban lain melalui relay. Daya rangkaian berasal dari baterai Li-Po 3,7 V yang diatur melalui modul charger/step-up agar sesuai kebutuhan komponen.

Bagian kedua menangani pemantauan lingkungan. NodeMCU kedua terhubung ke sensor DHT22 dan SHT31 untuk membaca suhu, kelembapan, dan tekanan. PIR tambahan dipasang untuk mendeteksi kehadiran orang. Data sensor dapat memicu kipas DC agar menyala otomatis bila suhu atau kelembapan melebihi ambang tertentu. Semua komponen juga mendapat daya dari baterai Li-Po.

Bagian ketiga adalah kontrol manual. NodeMCU ketiga mengendalikan modul relay 4 channel yang dioperasikan oleh empat push button dengan resistor pull-down. Setiap tombol dapat menyalakan atau mematikan kipas atau perangkat lain secara manual, sekaligus memungkinkan integrasi dengan perintah IoT.

Saat ini progres yang sudah dicapai adalah desain hardware lengkap di Fritzing dengan penataan pin, jalur kabel, dan pembagian blok sistem. Desain ini siap untuk proses perakitan di breadboard atau PCB. Langkah berikutnya adalah melakukan uji koneksi nyata, menulis program pada Arduino IDE untuk membaca sensor dan mengontrol relay, serta menyiapkan integrasi ke platform IoT seperti Blynk atau MQTT untuk pemantauan jarak jauh.
