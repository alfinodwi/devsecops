# Dokumentasi Tugas & Laporan Praktikum DevSecOps

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Linux](https://img.shields.io/badge/Ubuntu_Linux-E95420?style=flat&logo=ubuntu&logoColor=white)

Repositori ini berisi kumpulan laporan praktikum, bukti eksekusi (*evidence*), dan analisis teknis untuk mata kuliah **Workshop DevSecOps** (Tutorial DevSecOps Praktis Berbasis Docker).

## Identitas Mahasiswa

| Keterangan | Detail |
| :--- | :--- |
| **Nama** | Alfino Dwi Rahmatullah |
| **NRP** | `3126640027` |
| **Program Studi** | D4 Teknik Informatika — Politeknik Elektronika Negeri Surabaya (PENS) |
| **Repositori Utama** | [`alfinodwi/devsecops`](https://github.com/alfinodwi/devsecops) |

---

## Daftar Penugasan & Navigasi Bab (Bab 1 – 7)

Klik tautan pada kolom **Folder Tugas** untuk melihat seluruh berkas pendukung dan folder `media/`, atau klik **Laporan (`.md`)** untuk langsung membaca dokumen laporan.

| Bab | Topik & Deskripsi Singkat Penugasan | Folder Tugas | File Laporan |
| :---: | :--- | :---: | :---: |
| **Bab 01** | **Pengenalan DevSecOps & Dasar Container**<br>Konsep dasar kontainerisasi, arsitektur Docker Engine, dan siklus hidup *container*. | [Buka Folder](./Bab-01/) | [Lihat Laporan](./Bab-01/3126640027_Alfino%20Dwi%20Rahmatullah_Bab-1.md) |
| **Bab 02** | **Manajemen Image & Dockerfile**<br>Pembuatan *custom image*, instruksi `Dockerfile`, manajemen *layer*, dan optimasi ukuran *image*. | [Buka Folder](./Bab-02/) | [Lihat Laporan](./Bab-02/3126640027_Alfino%20Dwi%20Rahmatullah_Bab-2.md) |
| **Bab 03** | **Manajemen Data Persisten (Volume & Bind Mount)**<br>Penyimpanan data persisten menggunakan *Docker Volume* dan *Bind Mount* antar-siklus hidup *container*. | [Buka Folder](./Bab-03/) | [Lihat Laporan](./Bab-03/3126640027_Alfino%20Dwi%20Rahmatullah_Bab-3.md) |
| **Bab 04** | **Docker Networking & Isolasi Layanan**<br>Konfigurasi jaringan *bridge*, DNS internal antar-*container*, dan segmentasi lalu lintas jaringan. | [Buka Folder](./Bab-04/) | [Lihat Laporan](./Bab-04/3126640027_Alfino%20Dwi%20Rahmatullah_Bab-4.md) |
| **Bab 05** | **Orkestrasi Multi-Container dengan Docker Compose**<br>Pendefinisian *multi-service stack*, manajemen variabel lingkungan (`.env`), dan *healthcheck*. | [Buka Folder](./Bab-05/) | [Lihat Laporan](./Bab-05/3126640027_Alfino%20Dwi%20Rahmatullah_Bab-5.md) |
| **Bab 06 & PMB** | **Centralized Logging (Fluent Bit & PostgreSQL) + Studi Kasus Portal PMB**<br>Pengumpulan *structured log* via *Docker fluentd driver* ke PostgreSQL (`JSONB`), ekspor bukti CSV & `sha256sum`, korelasi `request_id`, serta audit privasi/PII pada simulasi Portal PMB. | [Buka Folder](./Bab-06%26PMB/) | [Lihat Laporan](./Bab-06%26PMB/3126640027_Alfino%20Dwi%20Rahmatullah_Bab-6&PMB.md) |
| **Bab 07** | **Monitoring Resource (Prometheus, cAdvisor, Node Exporter & Grafana)**<br>Pengumpulan metrik *host* & *container*, *recording/alerting rules*, uji beban (`load-generator`), serta integrasi log PostgreSQL Bab 6 ke dashboard Grafana. | [Buka Folder](./Bab-07/) | [Lihat Laporan](./Bab-07/3126640027_Alfino%20Dwi%20R_DevOps_Bab-07.md) |

---

## Struktur Direktori Tugas

Setiap folder bab disusun dengan format seragam untuk memudahkan pemeriksaan laporan maupun lampiran tangkapan layar:

```text
Tugas/
├── README.md                                        # Indeks navigasi tugas Bab 1–7
├── Bab-01/
│   ├── media/                                       # Bukti tangkapan layar (screenshot)
│   ├── 3126640027_Alfino Dwi R_DevOps_Bab-01.docx
│   └── 3126640027_Alfino Dwi Rahmatullah_Bab-1.md
├── ...
├── Bab-06&PMB/
│   ├── media/
│   ├── 3126640027_Alfino Dwi R_DevOps_Bab-06.docx
│   └── 3126640027_Alfino Dwi Rahmatullah_Bab-06.md
└── Bab-07/
    ├── media/
    ├── 3126640027_Alfino Dwi R_DevOps_Bab-07.docx
    └── 3126640027_Alfino Dwi R_DevOps_Bab-07.md
