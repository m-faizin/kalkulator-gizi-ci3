# Kalkulator Gizi - CodeIgniter 3 + Docker

Aplikasi ini menghitung kebutuhan gizi harian berdasarkan jenis kelamin, usia, berat badan, tinggi badan, dan tingkat aktivitas. Dibungkus dalam Docker agar mudah dijalankan tanpa XAMPP.

## Cara Menjalankan

1. Clone:
git clone https://github.com/username/kalkulator-gizi-ci3.git

2. Build:
docker build -t kalkulator-gizi .

3. Jalankan:
docker run -d -p 8080:80 --name gizi-web kalkulator-gizi

4. Buka di browser:
http://localhost:8080/kalkulator