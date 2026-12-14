# PROJECT 1
## Simulasi Navigasi Robot pada Arena Bola Menggunakan ROS 2 dan Gazebo

**Politeknik Negeri Batam**  
**Program Studi D4 Robotika**  
**Nama: Muhammad Kenzi Idris**

---

## 1. Deskripsi Proyek

Project-1 merupakan proyek simulasi robot navigasi pada arena bola menggunakan ROS 2 Jazzy dan Gazebo.

Robot dirancang untuk menjalankan misi secara otomatis pada arena berukuran 150 × 300 cm. Robot harus melewati beberapa gerbang, mengikuti jalur yang telah direncanakan, melewati area objek, dan mencapai titik akhir.

Sistem menggunakan kamera atas untuk memperkirakan posisi robot. Perencanaan jalur dilakukan menggunakan algoritma A* dan pergerakan robot dikendalikan melalui sistem ROS 2.

Proyek ini juga dilengkapi dua LED, yaitu LED biru dan hijau, sebagai indikator ketika robot berada pada posisi tertentu di arena.

## 2. Tujuan Proyek

1. Memahami penggunaan ROS 2 Jazzy.
2. Membuat simulasi robot menggunakan Gazebo.
3. Membuat model robot menggunakan URDF/Xacro.
4. Mengimplementasikan sistem navigasi robot.
5. Menggunakan algoritma A* untuk perencanaan jalur.
6. Menggunakan kamera atas untuk memperkirakan posisi robot.
7. Mengatur urutan titik misi robot.
8. Mengimplementasikan indikator LED biru dan hijau.
9. Memvisualisasikan proses simulasi menggunakan RViz2.

## 3. Software yang Digunakan

| No. | Software | Fungsi |
|---|---|---|
| 1 | Ubuntu 24.04 | Sistem operasi |
| 2 | ROS 2 Jazzy | Middleware robot |
| 3 | Gazebo Harmonic | Simulasi robot |
| 4 | RViz2 | Visualisasi robot |
| 5 | Python | Pemrograman |
| 6 | OpenCV | Pengolahan gambar kamera |

## 4. Package yang Digunakan

### A. robot_aku_description
Berfungsi untuk membuat deskripsi dan model robot menggunakan URDF/Xacro.

### B. robot_aku_gazebo
Berfungsi untuk membuat lingkungan arena dan menjalankan simulasi robot pada Gazebo.

### C. robot_aku_control
Berfungsi untuk mengatur pergerakan robot, urutan misi, waypoint, dan pengendalian LED.

### D. robot_aku_vision
Berfungsi untuk memproses gambar kamera, mendeteksi marker ArUco, memperkirakan posisi robot, dan melakukan perencanaan jalur.

### E. robot_aku_monitor
Berfungsi untuk memantau posisi robot selama simulasi.

## 5. Cara Kerja Sistem

Sistem robot bekerja melalui beberapa tahapan:

1. Inisialisasi sistem ROS 2 dan Gazebo.
2. Robot ditempatkan pada titik Start.
3. Kamera atas mengambil gambar lingkungan arena.
4. Pose Estimator memperkirakan posisi robot.
5. Mission Manager menentukan target berdasarkan urutan misi.
6. Path Planner menggunakan algoritma A* untuk menentukan jalur.
7. Goal Controller mengatur pergerakan robot.
8. Robot menjalankan misi hingga mencapai titik Finish.
9. LED biru dan hijau menyala ketika robot berada pada posisi kotak yang ditentukan.

## 6. Alur Komunikasi Sistem

```text
Kamera Atas
     |
     v
Pose Estimator
     |
     v
/robot_pose_estimated
     |
     v
Mission Manager
     |
     v
/target_pose
     |
     v
Path Planner (A*)
     |
     v
/planned_path
     |
     v
Goal Controller
     |
     v
/cmd_vel
     |
     v
Robot Bergerak
```

## 7. Spesifikasi Arena

- Ukuran arena: 150 × 300 cm.
- Kamera atas: resolusi 720 × 1280.
- Tinggi kamera: 2 meter.
- Diameter bola: 3 cm.
- Jumlah titik misi: 15 titik.
- Robot dilengkapi marker ArUco.
- Robot memiliki dua LED indikator.

## 8. Sistem LED

Robot menggunakan dua LED sebagai indikator posisi.

- LED biru menyala ketika robot sejajar dengan bagian tengah kotak biru.
- LED hijau menyala ketika robot sejajar dengan bagian tengah kotak hijau.

LED akan tetap menyala setelah berhasil diaktifkan sampai robot mencapai Finish.

Sistem juga memiliki fitur penyimpanan foto otomatis ketika LED terlihat menyala melalui kamera atas.

## 9. Cara Menjalankan Simulasi

### Terminal 1 - Menjalankan Gazebo

```bash
cd ~/uts_ws
source install/setup.bash
ros2 launch robot_aku_gazebo uts_gazebo.launch.py
```

### Terminal 2 - Menjalankan Navigasi

```bash
cd ~/uts_ws
source install/setup.bash
ros2 launch robot_aku_gazebo uts_nav.launch.py
```

### Terminal 3 - Menjalankan RViz2

```bash
cd ~/uts_ws
source install/setup.bash
ros2 launch robot_aku_gazebo uts_rviz.launch.py
```

## 10. Dokumentasi Hasil

Dokumentasi berikut menunjukkan rancangan arena, proses simulasi, navigasi robot, dan indikator LED pada Project-1.

### 10.1 Rancangan Arena
![Rancangan Arena](screenshots/01-rancangan-arena.png)

### 10.2 Tampilan Simulasi
![Tampilan Simulasi](screenshots/02-tampilan-simulasi.png)

### 10.3 Model Arena Gazebo
![Model Arena Gazebo](screenshots/03-model-arena-gazebo.png)

### 10.4 Simulasi Gazebo
![Simulasi Gazebo](screenshots/04-simulasi-gazebo.png)

### 10.5 Visualisasi Navigasi
![Visualisasi Navigasi](screenshots/05-visualisasi-navigasi.png)

### 10.6 Hasil Navigasi
![Hasil Navigasi](screenshots/06-hasil-navigasi.png)

### 10.7 Indikator LED Biru
![LED Biru](screenshots/foto1_led_biru_20261211_033424.png)

### 10.8 Indikator LED Hijau
![LED Hijau](screenshots/foto2_led_hijau_20261211_033429.png)

## 11. Kesimpulan

Project-1 merupakan implementasi simulasi navigasi robot menggunakan ROS 2 Jazzy dan Gazebo.

Melalui proyek ini, dipelajari bagaimana mengintegrasikan model robot, simulasi lingkungan, pengolahan gambar kamera, estimasi posisi, perencanaan jalur menggunakan algoritma A*, pengendalian pergerakan, serta indikator LED.

Proyek ini memberikan pemahaman mengenai proses pengembangan sistem robotika yang terdiri dari beberapa package dan node yang saling berkomunikasi menggunakan ROS 2.

---

## 12. Identitas Pengembang

**Nama:** Muhammad Kenzi Idris  
**NIM:** 4222411054  
**Program Studi:** D4 Robotika  
**Institusi:** Politeknik Negeri Batam  
**Proyek:** Project-1  
**Tahun:** 2026
