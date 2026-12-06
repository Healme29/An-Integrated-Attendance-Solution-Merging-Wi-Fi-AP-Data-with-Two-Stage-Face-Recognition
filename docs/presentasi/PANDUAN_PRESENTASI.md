# PANDUAN PRESENTASI DEPAN JURI

**Proyek:** Sistem Kehadiran Terintegrasi (QR Code Berputar + Face Recognition)  
**Presenters:** 2 orang — Presenter A dan Presenter B  
**Tanggal:** Rabu  
**Bahasa slide:** English (wajib)  
**Bahasa pidata/script:** Indonesian (boleh)

---

## 1. PEMBAGIAN PERAN (2 ORANG)

| Peran | Presenter A | Presenter B |
|-------|-------------|-------------|
| **Demo** | Siswa | Guru |
| **Bicara** | Sedikit (lebih padat) | Banyak (narator utama) |
| **Tugas utama** | Menjawab pertanyaan juri (Q&A) | Memandu kelas dan alur demo |
| **HP** | HP A — absensi sukses | HP B — absensi gagal (muka orang lain) |
| **Laptop** | — | Dashboard guru (proyektor) |

---

## 2. URUTAN PRESENTASI (SCENARIO)

Estimasi waktu total: 15–20 menit.

| # | Bagian | Waktu | Siapa bicara |
|---|--------|-------|--------------|
| 1 | Pembuka & perkenalan | ~1.5 menit | A + B |
| 2 | Latar belakang masalah | ~2 menit | B |
| 3 | Solusi & arsitektur sistem | ~2.5 menit | B |
| 4 | Tech Stack | ~1 menit | A |
| 5 | Flowchart cara kerja | ~1.5 menit | B |
| 6 | **Demo Live** | ~5 menit | B (narasi) + A (aksi) |
| 7 | Hasil & evaluasi | ~1.5 menit | B |
| 8 | Target kedepan (Future Work) | ~1 menit | A |
| 9 | Penutup & Q&A | ~3 menit | A (utama) + B |

---

## 3. RENCANA SLIDE (12 SLIDE)

Semua teks pada slide harus dalam **English**. Gunakan bullet points singkat, diagram, dan screenshot.

### Slide 1 — Title
- Judul: Integrated Attendance System: Rotating QR Code + Face Recognition
- Subtitle: Final Project Presentation
- Presenters: Presenter A & Presenter B
- Date: Wednesday
- **Bicara:** A + B perkenalkan diri dan topik.

### Slide 2 — Problem Background
- Absensi manual mudah dicurangi (absensi belakangan).
- Tidak ada verifikasi lokasi dan identitas siswa secara real-time.
- Guru butuh sistem absensi yang cepat, akurat, dan dapat di audit.
- **Bicara:** B

### Slide 3 — Solution Overview
- Guru memulai sesi kelas dari dashboard.
- QR code ditampilkan di LCD dan berputar setiap 5 detik.
- Siswa scan QR, ambil selfie, dan kehadiran diberikan hanya jika **ketiga syarat** terpenuhi:
  1. Perangkat terhubung ke jaringan Wi-Fi sekolah (`SCHOOL_SUBNET`)
  2. Token QR masih valid
  3. Selfie cocok dengan wajah terdaftar
- **Bicara:** B

### Slide 4 — Tech Stack (1 slide saja, sederhana)

| Layer | Teknologi |
|-------|-----------|
| Backend | Python (FastAPI) |
| Frontend | Flutter (Android + iOS) |
| Database | SQLite |
| Face Detection | YOLOv8 (`yolov8m-face.pt`) |
| Face Recognition | InsightFace ArcFace (`buffalo_l`) |
| QR Code | `qrcode[pil]` (server) + `mobile_scanner` (app) |
| Pengecekan Jaringan | `SCHOOL_SUBNET` (validasi IP) |

- **Bicara:** A

### Slide 5 — System Architecture
- Backend: FastAPI mengelola siklus sesi QR, token rotasi, logika wajah, dan absensi.
- Frontend: Aplikasi Flutter untuk scan QR dan kamera selfie.
- Database: SQLite menyimpan students, faces, qr_sessions, attendance.
- Dashboard: Antarmuka web guru menampilkan daftar hadir secara real-time.
- **Bicara:** B

### Slide 6 — How It Works (Flowchart)

```
Start Session (Teacher)
      ↓
QR shown on LCD (rotates every 5s)
      ↓
Student logs in (NIM) → Scans QR
      ↓
Server validates token + subnet
      ↓
Selfie captured → YOLOv8 detects face
      ↓
InsightFace ArcFace compares embedding (threshold ~0.5)
      ↓
Match NIM? → Attendance recorded
      ↓
Result shown on Dashboard (real-time)
```

- **Bicara:** B

### Slide 7 — Demo 1: Teacher Starts Session
- B buka dashboard di laptop.
- B login sebagai guru.
- B masukkan nama kelas + ruangan → klik "Start Class Session".
- QR code muncul dan berputar di layar.
- **Bicara:** B (mengoperasikan laptop)

### Slide 8 — Demo 2: Successful Check-in (HP A)
- A login di HP A dengan NIM.
- A scan QR yang berputar.
- A ambil selfie.
- Hasil: **SUCCESS** muncul di HP A.
- Kehadiran langsung muncul di dashboard laptop.
- **Bicara:** A (mengoperasikan HP A), B menjelaskan

### Slide 9 — Demo 3: Failed Attempt (HP B — Wrong Face)
- B gunakan HP B.
- B coba check-in dengan **wajah orang lain**.
- Hasil: **FAILED** — identity mismatch, tidak ada baris yang ditulis.
- Sistem menolak identitas yang salah.
- **Bicara:** B (mengoperasikan HP B), A mengamati

### Slide 10 — Results & Evaluation
- Threshold face match: cosine similarity ~0.5.
- Check-in duplikat untuk sesi sama ditolak (409).
- Dua wajah signifikan dalam satu frame ditolak (400).
- Di luar jaringan sekolah → 403 access denied.
- Dashboard update setiap 5 detik; export CSV tersedia.
- **Bicara:** B

### Slide 11 — Target Kedepan (Future Work)
- Merapikan antarmuka frontend (Flutter).
- Menyimpan data kehadiran ke database secara otomatis.
- Mengatasi deteksi foto dipakai ulang (reused photo) yang cukup berat.
- Pertimbangkan migrasi ke Rust untuk performa lebih ringan.
- **Bicara:** A

### Slide 12 — Conclusion & Q&A
- Sistem memastikan kehadiran aman, real-time, dan terikat identitas.
- Siap untuk diterapkan di kelas.
- Terima kasih — pertanyaan?
- **Bicara:** A + B (A memimpin Q&A)

---

## 4. DEMO LIVE — PERANGKAT & SKENARIO

| Perangkat | Peran | Skenario |
|-----------|-------|----------|
| Laptop | Dashboard guru | Dibawa B; menampilkan QR dan daftar hadir real-time |
| HP A | Siswa (milik A) | Absensi **berhasil** → tampilkan pesan sukses |
| HP B | Uji gagal (milik B) | Coba absen dengan **wajah orang lain** → ditolak |

**Alur demo:**
1. B (guru) login → mulai sesi QR di laptop → tampilkan QR di layar proyektor
2. A (siswa) login di HP A → scan QR → selfie → **sukses** muncul di dashboard
3. B coba di HP B dengan wajah orang lain → **gagal** (identity mismatch)
4. B akhiri sesi

**Backup:** Rekam video demo dan siapkan screenshot setiap langkah jika jaringan atau kamera error.

---

## 5. ATURAN PENTING

- **Jangan sebutkan MAC address HP siswa.** Fitur koleksi MAC address, ARP scanning, dan `wifi_scanner.py` sudah dihapus dalam v2. Sekarang sistem hanya memeriksa IP subnet sekolah (`SCHOOL_SUBNET`).
- **Jangan bawa pembicaraan tentang skema lama.** Skema awal (jadwal/roster, dua-stage check-in, MAC scanning) tidak boleh dimasukkan ke slide atau pidata. Hanya boleh digunakan sebagai diskusi internal jika juri menanya.
- **Bahasa slide English**, bahasa pidata Indonesian.

---

## 6. CHECKLIST SEBELUM RABU

- [ ] 12 slide selesai dalam English
- [ ] Script pembicara lengkap; A dan B tahu kira-kira kapan bicara
- [ ] Demo live berhasil dijalankan minimal 2 kali sebelumnya
- [ ] Backup video + screenshot demo siap
- [ ] Perangkat demo (laptop, HP A, HP B, kabel, proyektor, charger) siap dan terisi penuh
- [ ] Backend server dan model ML (`yolov8m-face.pt`, InsightFace) sudah running
- [ ] Waktu presentasi telah dilatih agar tidak melebihi batas

---

Selamat presentasi di depan juri! Semoga lancar dan sukses.