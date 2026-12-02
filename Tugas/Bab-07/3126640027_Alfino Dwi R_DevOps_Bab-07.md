**LAPORAN WORKSHOP 7**

**Workshop DevOps**

Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana

<img src="./media/image1.png" style="width:4.11458in;height:3.90625in" alt="https://lh3.googleusercontent.com/50AxiJHeGJ4AVk6byyh4mtGncGon7VrciFgyBxwv9d_Uk-gUnqhWku54uhgyZyGgLUelSOH7MXF3psL8Ctlp8FUSHVu6XNpqCpy5F2jYP2n_diol-p486IyGik4d_jWuuWFQnOqz" />

> Nama : Alfino Dwi Rahmatullah – 3126640027
>
> Kelas : RPL LJ Teknik Informatika B
>
> Dosen : Dr. Ferry Astika Saputra, ST, M.Sc.

Politeknik Elektronika Negeri Surabaya

Departemen Teknik Informatika dan Komputer

Program Studi Teknik Informatika

2026

1.  Langkah Praktikum Eksploratif

    Struktur File :

    <img src="./media/image2.png" style="width:3.02793in;height:4.13216in" />

> **Kotak Perintah A - Menyiapkan Direktori Bab 7**

1.  **Membuat struktur direktori kerja Bab 7**

> <img src="./media/image3.png" style="width:6.5in;height:0.22431in" />**Analisis:** Perintah ini menggunakan *brace expansion* dan opsi -p untuk membangun pohon direktori bab-7 beserta seluruh subdirektori konfigurasi Prometheus, *rules*, *unit tests*, *provisioning* Grafana, skrip, dan laporan secara sekaligus tanpa memicu galat apabila direktori sudah ada. Pemisahan direktori kerja per bab memastikan berkas konfigurasi, *bind mount*, dan bukti praktikum terisolasi secara rapi dari bab lainnya.

2.  **Berpindah ke direktori kerja Bab 7**

> <img src="./media/image4.png" style="width:2.75014in;height:0.54864in" />
>
> **Analisis:** Perintah ini memindahkan sesi terminal aktif ke dalam direktori ~/docker-lab/bab-7 agar seluruh perintah pembuatan berkas dan pemanggilan *path* relatif pada Docker Compose berjalan pada konteks direktori yang tepat.
>
> **Kotak Script 1 — File .env.example dan Aktivasi .env**

3.  **Membuat berkas templat variabel lingkungan .env.example**

> <img src="./media/image5.png" style="width:2.5418in;height:0.86115in" />
>
> **Analisis:** Perintah nano .env.example membuka editor teks untuk mendefinisikan templat kredensial sintetis akun administrator Grafana serta akun pembaca log PostgreSQL (grafana_reader). Pemisahan konfigurasi ini menjaga agar kredensial tidak ditulis secara langsung (*hardcoded*) di dalam berkas compose.yaml.

4.  **Menyalin templat menjadi berkas .env lokal**

> <img src="./media/image6.png" style="width:3.70852in;height:0.29168in" />
>
> **Analisis:** Perintah ini menggandakan templat .env.example menjadi berkas .env aktif yang secara otomatis dibaca oleh Docker Compose saat melakukan interpolasi variabel lingkungan.

5.  **Membatasi izin akses berkas .env**

> <img src="./media/image7.png" style="width:3.47935in;height:0.42363in" />
>
> **Analisis:** Perintah ini memperketat izin berkas .env menjadi rw------- sehingga hanya pemilik akun di komputer *host* yang dapat membaca maupun mengubah kredensial di dalamnya.
>
> **Kotak Script 2 — File .gitignore**

6.  **Membuat berkas pengecualian Git .gitignore**

> Bash
>
> nano .gitignore
>
> <img src="./media/image8.png" style="width:5.2711in;height:1.0695in" />
>
> **Analisis:** Perintah nano .gitignore membuat aturan filter agar berkas kredensial .env, catatan \*.log, serta isi direktori bukti reports/\* (kecuali .gitkeep) tidak ikut terlacak atau ter-*commit* ke dalam repositori Git.
>
> **Kotak Script 3 — File compose.yaml**

7.  **Membuat berkas orkestrasi compose.yaml**

> Bash
>
> nano compose.yaml
>
> <img src="./media/image9.png" style="width:3.87975in;height:2.83283in" />
>
> **Analisis:** Perintah nano compose.yaml mendefinisikan layanan Prometheus, Grafana, Node Exporter, cAdvisor, dan load-generator menggunakan versi *image* yang di-*pin* secara spesifik di dalam jaringan internal bab7-monitoring-net. Port antarmuka Prometheus (9090) dan Grafana (3000) hanya diikat ke *loopback* 127.0.0.1 serta dilengkapi opsi keamanan no-new-privileges:true dan penonaktifan akses anonim, sementara *endpoint* Node Exporter dan cAdvisor tidak dipublikasikan ke *host*.
>
> **Kotak Script 4 — File prometheus/prometheus.yml**

8.  **Membuat berkas konfigurasi utama prometheus/prometheus.yml**

> Bash
>
> nano prometheus/prometheus.yml
>
> <img src="./media/image10.png" style="width:6.06281in;height:3.46546in" />
>
> **Analisis:** Perintah nano prometheus/prometheus.yml mengatur jadwal penarikan metrik (*pull model*) dan evaluasi *rule* setiap 15 detik dengan batas *scrape timeout* 10 detik yang lebih pendek dari interval *scrape*. Berkas ini juga menghubungkan daftar *recording/alerting rules* serta mendaftarkan ketiga target *scrape* (prometheus:9090, node-exporter:9100, cadvisor:8080) melalui resolusi DNS internal Docker Compose.
>
> **Kotak Script 5 — File prometheus/rules/recording-rules.yml**

9.  **Membuat berkas aturan pra-agregasi prometheus/rules/recording-rules.yml**

> Bash
>
> nano prometheus/rules/recording-rules.yml
>
> <img src="./media/image11.png" style="width:6.00725in;height:4.15299in" />
>
> **Analisis:** Perintah nano prometheus/rules/recording-rules.yml menyusun *recording rules* yang menghitung ekspresi PromQL berbiaya komputasi tinggi menjadi *time series* turunan baru secara berkala setiap 15 detik. Hal ini mempercepat pemuatan panel dashboard di Grafana sekaligus membakukan penamaan metrik berdasarkan level agregasi, rasio, dan jendela waktunya.
>
> **Kotak Script 6 — File prometheus/rules/alert-rules.yml**

10. **Membuat berkas aturan peringatan prometheus/rules/alert-rules.yml**

> Bash
>
> nano prometheus/rules/alert-rules.yml
>
> <img src="./media/image12.png" style="width:5.81974in;height:4.13216in" />
>
> **Analisis:** Perintah nano prometheus/rules/alert-rules.yml menetapkan lima aturan peringatan detektif untuk memantau ketersediaan target (TargetDown), saturasi *resource* *host* maupun kontainer (HostHighCPU, HostLowAvailableMemory, ContainerHighCPU), serta kesehatan evaluasi rule internal Prometheus. Penambahan parameter durasi for memastikan *alert* hanya menyala (*firing*) apabila kondisi ambang batas bertahan melewati waktu tunggu yang ditentukan, sehingga mencegah *alert fatigue* akibat lonjakan sesaat.
>
> **Kotak Script 7 — File prometheus/tests/rules.test.yml**

11. **Membuat berkas unit test aturan alert prometheus/tests/rules.test.yml**

> Bash
>
> nano prometheus/tests/rules.test.yml
>
> <img src="./media/image13.png" style="width:5.77113in;height:3.38212in" />
>
> **Analisis:** Perintah nano prometheus/tests/rules.test.yml mendefinisikan *unit test* deterministik yang menyuntikkan deret data sintetis 1 0 0 0 pada metrik up milik node-exporter. Pengujian ini memvalidasi bahwa aturan TargetDown tepat memicu peringatan pada menit ke-2 lengkap dengan label dan anotasi yang sesuai tanpa perlu menunggu insiden nyata.
>
> **Kotak Script 8 — File grafana/provisioning/datasources/datasources.yml**

12. **Membuat berkas provisioning datasource grafana/provisioning/datasources/datasources.yml**

> Bash
>
> nano grafana/provisioning/datasources/datasources.yml
>
> <img src="./media/image14.png" style="width:5.8128in;height:4.09049in" />
>
> **Analisis:** Perintah nano grafana/provisioning/datasources/datasources.yml mengotomatiskan pendaftaran sumber data Prometheus Bab 7 (sebagai *default datasource*) dan PostgreSQL Logs Bab 6 begitu kontainer Grafana dinyalakan. Atribut editable: false mengunci pengaturan *datasource* dari perubahan manual di UI agar tetap tunduk pada prinsip *configuration-as-code*.
>
> **Kotak Script 9 — File grafana/provisioning/dashboards/provider.yml**

13. **Membuat berkas penyedia dashboard grafana/provisioning/dashboards/provider.yml**

> Bash
>
> nano grafana/provisioning/dashboards/provider.yml
>
> <img src="./media/image15.png" style="width:5.94475in;height:2.35429in" />
>
> **Analisis:** Perintah nano grafana/provisioning/dashboards/provider.yml mengatur agar Grafana memindai berkas JSON di /var/lib/grafana/dashboards setiap 30 detik dan memuatnya secara otomatis ke dalam folder **DevSecOps Lab**. Pengaturan allowUiUpdates: false mencegah modifikasi langsung dari peramban sehingga setiap perubahan struktur dashboard wajib melewati kontrol versi.
>
> **Kotak Script 10 — File grafana/dashboards/bab-7-overview.json**

14. **Membuat berkas definisi visualisasi grafana/dashboards/bab-7-overview.json**

> Bash
>
> nano grafana/dashboards/bab-7-overview.json
>
> <img src="./media/image16.png" style="width:5.7503in;height:4.19466in" />
>
> **Analisis:** Perintah nano grafana/dashboards/bab-7-overview.json membangun spesifikasi visualisasi dashboard **Bab 7 — Resource Monitoring** yang terdiri atas lima panel: Jumlah Target Up, Utilisasi CPU Host, Utilisasi Memori Host, Top 5 CPU Container, dan Top 5 Memori Container. Setiap panel diikat ke UID datasource prometheus-bab7 dengan satuan ukuran yang presisi (percent, cores, bytes) dan penyegaran otomatis setiap 15 detik.
>
> **Kotak Script 11 — File scripts/verify-stack.sh**

15. **Membuat skrip verifikasi otomatis scripts/verify-stack.sh**

> Bash
>
> nano scripts/verify-stack.sh
>
> <img src="./media/image17.png" style="width:5.36139in;height:4.22938in" />
>
> **Analisis:** Perintah nano scripts/verify-stack.sh membuat skrip pengujian berlapis yang memeriksa kesiapan HTTP Prometheus dan Grafana, memverifikasi bahwa minimal 3 target *scrape* berstatus up tanpa ada yang down, serta mengeksekusi empat kueri PromQL melalui API. Skrip ini juga memanggil utilitas promtool di dalam kontainer Prometheus untuk memastikan konfigurasi dan berkas *rule* bebas dari kesalahan sintaks.
>
> **Kotak Script 12 — File scripts/connect-bab6.sh**

16. **Membuat skrip integrasi database log Bab 6 scripts/connect-bab6.sh**

> Bash
>
> nano scripts/connect-bab6.sh
>
> <img src="./media/image18.png" style="width:5.36139in;height:4.12521in" />
>
> **Analisis:** Perintah nano scripts/connect-bab6.sh menyiapkan skrip untuk menghubungkan kontainer postgres-db milik Bab 6 ke dalam jaringan bab7-monitoring-net dengan alias postgres-db tanpa perlu mengekspos port 5432 ke *host*. Skrip ini juga mengonfigurasi *role* khusus grafana_reader yang hanya diberi izin baca (SELECT) pada skema logs guna menegakkan prinsip hak akses minimal bagi dashboard visualisasi.
>
> **Kotak Perintah B — Memberi Izin dan Memvalidasi Konfigurasi**

17. **Memberikan hak eksekusi pada skrip verifikasi dan integrasi**

> Bash
>
> <img src="./media/image19.png" style="width:5.8128in;height:0.19445in" />
>
> **Analisis:** Perintah ini memberikan izin eksekusi (+x) pada berkas verify-stack.sh dan connect-bab6.sh agar keduanya dapat dijalankan langsung sebagai program dari terminal.

18. **Memeriksa sintaks Bash pada skrip verify-stack.sh**

> Bash
>
> <img src="./media/image20.png" style="width:4.3405in;height:0.23612in" />
>
> **Analisis:** Opsi -n melakukan validasi sintaks (*dry-parse*) pada skrip verify-stack.sh tanpa mengeksekusi perintah di dalamnya untuk mendeteksi kesalahan penulisan sejak awal.

19. **Memeriksa sintaks Bash pada skrip connect-bab6.sh**

> Bash
>
> <img src="./media/image21.png" style="width:4.42384in;height:0.23612in" />
>
> **Analisis:** Perintah ini memeriksa keabsahan struktur sintaks Bash pada connect-bab6.sh sebelum skrip tersebut digunakan untuk memodifikasi jaringan Docker dan hak akses PostgreSQL.

20. **Memvalidasi struktur konfigurasi Docker Compose**

> Bash
>
> docker compose config –quiet
>
> <img src="./media/image22.png" style="width:4.50023in;height:0.27085in" />
>
> **Analisis:** Perintah ini memverifikasi format YAML pada compose.yaml serta interpolasi variabel dari .env, di mana opsi --quiet hanya mengembalikan *exit code* 0 tanpa output teks apabila konfigurasi valid.
>
> **21. Memvalidasi sintaks JSON pada berkas dashboard Grafana**
>
> Bash
>
> <img src="./media/image23.png" style="width:4.10438in;height:0.4653in" />
>
> **Analisis:** Perintah ini memanfaatkan modul json.tool pada Python 3 untuk menguji keabsahan struktur JSON dashboard dan mengarahkan output normal ke /dev/null sehingga terminal hanya menampilkan pesan galat jika format JSON rusak.
>
> **22. Memvalidasi berkas konfigurasi Prometheus menggunakan promtool**
>
> Bash
>
> <img src="./media/image24.png" style="width:6.5in;height:2.40278in" />
>
> <img src="./media/image25.png" style="width:5.6114in;height:0.54864in" />
>
> <img src="./media/image26.png" style="width:4.33356in;height:0.29168in" />
>
> <img src="./media/image27.png" style="width:5.38222in;height:4.13216in" />
>
> <img src="./media/image28.png" style="width:4.63218in;height:2.04872in" />
>
> **Analisis:** Perintah ini menjalankan kontainer sementara (--rm) tanpa menyalakan dependensi lain (--no-deps) menggunakan *entrypoint* /bin/promtool untuk memastikan sintaks prometheus.yml serta tautan berkas *rule* di dalamnya valid sebelum *stack* dijalankan.
>
> **23. Menjalankan unit test aturan alert menggunakan promtool**
>
> Bash
>
> <img src="./media/image29.png" style="width:4.54885in;height:1.11117in" />
>
> **Analisis:** Perintah ini mengeksekusi *unit test* pada rules.test.yml menggunakan promtool test rules untuk membuktikan secara deterministik bahwa aturan *alert* TargetDown lulus pengujian (SUCCESS) sebelum layanan dinyalakan.
>
> **Kotak Perintah C — Menjalankan Stack Monitoring**
>
> **24. Mengunduh seluruh image kontainer monitoring**
>
> Bash
>
> docker compose pull
>
> <img src="./media/image30.png" style="width:4.17383in;height:0.86115in" />
>
> **Analisis:** Perintah ini mengunduh *image* Prometheus, Grafana, Node Exporter, dan cAdvisor sesuai tag versi yang telah di-*pin* pada compose.yaml agar siap dijalankan secara lokal.
>
> **25. Menjalankan stack monitoring di latar belakang**
>
> Bash
>
> docker compose up -d
>
> <img src="./media/image31.png" style="width:4.15299in;height:0.94449in" />
>
> **Analisis:** Perintah ini membangun jaringan bab7-monitoring-net dan menjalankan keempat layanan utama monitoring dalam mode *detached* (-d), sementara load-generator belum ikut menyala karena berada di bawah profil khusus load.
>
> **26. Memeriksa status kontainer yang berjalan**
>
> Bash
>
> docker compose ps
>
> <img src="./media/image32.png" style="width:6.5in;height:0.975in" />
>
> **Analisis:** Perintah ini menampilkan daftar kontainer aktif untuk memastikan seluruh layanan monitoring berstatus Up dan hanya port 127.0.0.1:9090 serta 127.0.0.1:3000 yang terekspos ke *host*.
>
> **27. Menjalankan skrip verifikasi otomatis stack**
>
> Bash
>
> ./scripts/verify-stack.sh
>
> <img src="./media/image33.png" style="width:4.56968in;height:3.22933in" />
>
> **Analisis:** Perintah ini menjalankan skrip pemeriksaan menyeluruh untuk memastikan kesiapan endpoint HTTP Prometheus dan Grafana, status kesehatan ketiga target *scrape* (up), keabsahan kueri PromQL, serta validasi promtool.
>
> **Kotak Perintah D — Query PromQL Dasar (Pada Prometheus UI / Grafana Explore)**
>
> **28. Memeriksa status kesehatan seluruh target scrape**
>
> Cuplikan kode
>
> up
>
> **Analisis:** Kueri PromQL ini menampilkan nilai metrik up untuk setiap *target job*, di mana angka 1 membuktikan bahwa *endpoint* berhasil dikunjungi oleh Prometheus pada siklus *scrape* terakhir.
>
> **29. Menampilkan persentase utilisasi CPU host**
>
> Cuplikan kode
>
> instance:node_cpu_utilisation:ratio_rate5m \* 100
>
> <img src="./media/image34.png" style="width:6.5in;height:3.47014in" />
>
> **Analisis:** Ekspresi ini mengambil *recording rule* rasio pemakaian CPU *host* dalam jendela rata-rata 5 menit (yang diturunkan dari rate(node_cpu_seconds_total{mode="idle"}\[5m\])) lalu mengalikannya dengan 100 agar tersaji dalam satuan persen. Fungsi rate() wajib dipakai pada tipe metrik *counter* karena nilai mentahnya hanya terus bertambah sejak sistem menyala.
>
> **30. Menampilkan persentase utilisasi memori host**
>
> Cuplikan kode
>
> instance:node_memory_utilisation:ratio \* 100
>
> <img src="./media/image35.png" style="width:6.5in;height:2.96319in" />
>
> **Analisis:** Ekspresi ini mengambil *recording rule* proporsi memori *host* yang terpakai berdasarkan selisih MemAvailable terhadap MemTotal dari Node Exporter dan mengonversinya ke skala persentase 0–100%.
>
> **31. Menampilkan 5 kontainer dengan konsumsi CPU tertinggi**
>
> Cuplikan kode
>
> topk(5, container:cpu_usage_cores:rate1m)
>
> <img src="./media/image36.png" style="width:6.5in;height:3.49514in" />
>
> **Analisis:** Operator topk(5, ...) menyaring dan mengurutkan lima kontainer dengan laju pemakaian *core* CPU tertinggi selama satu menit terakhir berdasarkan metrik yang dikumpulkan oleh cAdvisor.
>
> **32. Menampilkan 5 kontainer dengan penggunaan memori aktif tertinggi**
>
> Cuplikan kode
>
> topk(5, container:memory_working_set_bytes:sum)
>
> <img src="./media/image37.png" style="width:6.5in;height:3.09792in" />
>
> **Analisis:** Kueri ini menampilkan lima kontainer dengan nilai *working set memory* tertinggi dalam satuan *bytes*, yang memberikan gambaran tekanan memori aktif secara lebih akurat dibandingkan metrik total memori yang menyertakan *cache*.
>
> **Login Grafana**
>
> <img src="./media/image38.png" style="width:5.0443in;height:2.72209in" />
>
> **Kotak Perintah E — Menguji Beban Container**
>
> **33. Menjalankan kontainer pembangkit beban CPU**
>
> Bash
>
> docker compose --profile load up -d load-generator
>
> <img src="./media/image39.png" style="width:5.56973in;height:0.54169in" />
>
> **Analisis:** Perintah ini mengaktifkan profil load untuk menyalakan kontainer load-generator yang mengeksekusi *infinite loop* (while :; do :; done) dengan pembatasan *cgroup* sebesar 0.50 CPU dan memori 64m.
>
> **34. Memantau lonjakan pemakaian CPU pada kontainer load-generator**
>
> Cuplikan kode
>
> container:cpu_usage_cores:rate1m{name=~".\*load-generator.\*"}
>
> <img src="./media/image40.png" style="width:6.5in;height:3.49236in" />
>
> **Analisis:** Kueri PromQL dengan pencocokan *regex* name=~".\*load-generator.\*" ini digunakan untuk mengamati kenaikan konsumsi CPU kontainer penguji hingga mendekati batas kuota 0.50 *core* selama minimal dua menit pengamatan.
>
> **35. Memeriksa aktifnya alert ContainerHighCPU**
>
> Cuplikan kode
>
> ALERTS{alertname="ContainerHighCPU"}
>
> <img src="./media/image41.png" style="width:6.5in;height:1.21111in" />
>
> <img src="./media/image42.png" style="width:6.5in;height:1.88611in" />
>
> **Analisis:** Kueri ini memeriksa metrik internal ALERTS untuk membuktikan bahwa ketika konsumsi CPU load-generator melampaui ambang 0.30 *core* selama lebih dari 1 menit (for: 1m), aturan peringatan ContainerHighCPU berubah status menjadi aktif.
>
> **36. Menghentikan kontainer load-generator**
>
> Bash
>
> docker compose --profile load stop load-generator
>
> <img src="./media/image43.png" style="width:5.63223in;height:0.4653in" />
>
> **Analisis:** Perintah ini menghentikan proses pembangkit beban di dalam kontainer load-generator setelah bukti kenaikan grafik CPU dan perubahan *state alert* berhasil didokumentasikan.
>
> **37. Menghapus kontainer load-generator**
>
> Bash
>
> docker compose --profile load rm -f load-generator
>
> <img src="./media/image44.png" style="width:6.00725in;height:0.62503in" />
>
> **Analisis:** Perintah ini menghapus kontainer load-generator yang telah berhenti secara paksa (-f) agar tidak menyisakan kontainer uji pada lingkungan praktikum.
>
> **Kotak Perintah F — Negative Test Target Down dan Pemulihan**
>
> **38. Menghentikan layanan node-exporter untuk simulasi kegagalan target**
>
> Bash
>
> docker compose stop node-exporter
>
> <img src="./media/image45.png" style="width:4.50023in;height:0.48614in" />
>
> **Analisis:** Perintah ini melakukan *failure injection* terarah dengan mematikan kontainer node-exporter guna menguji respons Prometheus saat kehilangan koneksi ke salah satu target *scrape*.
>
> **39. Memeriksa penurunan status ketersediaan node-exporter**
>
> Cuplikan kode
>
> up{job="node-exporter"}
>
> <img src="./media/image46.png" style="width:6.5in;height:0.98889in" />
>
> **Analisis:** Kueri ini dijalankan untuk memverifikasi bahwa metrik up pada *job* node-exporter berubah nilai dari 1 menjadi 0 akibat kegagalan *scrape*.
>
> **40. Memverifikasi pemicuan alert TargetDown ke status firing**
>
> Cuplikan kode
>
> ALERTS{alertname="TargetDown",alertstate="firing"}
>
> <img src="./media/image47.png" style="width:6.5in;height:0.95625in" />
>
> **Analisis:** Setelah node-exporter berhenti sedikitnya 75 detik (melewati durasi for: 1m dan interval evaluasi), kueri ini membuktikan bahwa *alert* TargetDown telah beralih dari status pending menjadi firing.
>
> <img src="./media/image48.png" style="width:6.5in;height:3.97361in" />
>
> **41. Menyalakan kembali layanan node-exporter**
>
> Bash
>
> docker compose start node-exporter
>
> <img src="./media/image49.png" style="width:4.67385in;height:0.54864in" />
>
> **Analisis:** Perintah ini menghidupkan kembali kontainer node-exporter untuk menguji pemulihan (*recovery*), di mana nilai up{job="node-exporter"} akan kembali menjadi 1 dalam satu hingga dua interval *scrape* dan *alert* TargetDown otomatis padam.
>
> <img src="./media/image50.png" style="width:5.46203in;height:3.27955in" />
>
> **Kotak Perintah G — Integrasi Opsional Log Bab 6**
>
> **42. Menjalankan skrip penghubung PostgreSQL Bab 6**
>
> Bash
>
> ./scripts/connect-bab6.sh
>
> <img src="./media/image51.png" style="width:4.09049in;height:1.35424in" />
>
> **Analisis:** Perintah ini mengeksekusi skrip untuk menyambungkan kontainer postgres-db dari proyek Bab 6 ke jaringan bab7-monitoring-net, membuat akun *read-only* grafana_reader, serta me-*restart* Grafana agar sumber data log siap digunakan.
>
> **43. Menjalankan query SQL log pada menu Grafana Explore**
>
> SQL
>
> SELECT
>
> time AS "time",
>
> tag,
>
> replace(data -\>\> 'container_name', '/', '') AS container_name,
>
> data -\>\> 'source' AS source,
>
> data -\>\> 'log' AS log_message
>
> FROM logs.fluentbit
>
> WHERE \$\_\_timeFilter(time)
>
> ORDER BY time DESC
>
> LIMIT 200;
>
> <img src="./media/image52.png" style="width:6.5in;height:2.13125in" />
>
> **Analisis:** Kueri SQL pada *datasource* **PostgreSQL Logs Bab 6** ini mengekstrak nama kontainer, sumber aliran, dan isi pesan log dari kolom JSONB data untuk mengorelasikan lonjakan metrik dengan *event* log pada rentang waktu yang sama. Penggunaan makro \$\_\_timeFilter(time) menyinkronkan klausa WHERE secara dinamis dengan rentang waktu yang dipilih pada antarmuka Grafana.
>
> **Kotak Perintah H — Cleanup (Pembersihan Lingkungan)**
>
> **44. Menghentikan stack monitoring tanpa menghapus volume data**
>
> Bash
>
> docker compose --profile load down --remove-orphans
>
> **Analisis:** Perintah ini menghentikan dan menghapus seluruh kontainer (termasuk profil load dan kontainer *orphan*) beserta jaringan bab7-monitoring-net, namun tetap mempertahankan data *time-series* Prometheus dan konfigurasi lokal Grafana di dalam *named volume*.
>
> **45. Menghapus seluruh stack monitoring beserta volume penyimpanan (Reset Total)**
>
> Bash
>
> docker compose --profile load down --volumes --remove-orphans
>
> **Analisis:** Penambahan opsi --volumes bersifat destruktif karena menghapus seluruh kontainer sekaligus memusnahkan volume prom-data dan grafana-data secara permanen. Perintah ini hanya boleh dijalankan setelah seluruh bukti pengujian (*screenshot* dan ekspor data) untuk laporan praktikum selesai diamankan.

2.  **Jawaban Evaluasi dan Latihan Mandiri**

<!-- -->

1.  **Mengapa Prometheus menggunakan scrape model dan bukan hanya push model?**

    Pada scrape model, server Prometheus yang aktif menarik data dari endpoint /metrics milik setiap target (seperti Node Exporter dan cAdvisor) secara terjadwal, bukan menunggu target mengirimkan laporan terus-menerus. Ini dipilih karena jauh lebih bagus untuk mendeteksi target yang bermasalah, jadi begitu sebuah container mati atau jaringan terputus, Prometheus langsung mengetahui kegagalan koneksi tersebut dan otomatis mencatat status up = 0 untuk memicu peringatan. Selain itu, model penarikan data membuat server Prometheus dapat mengatur ritme pengambilan datanya sendiri sehingga tidak gampang overload saat ratusan layanan aktif bersamaan, sementara layanan yang dipantau cukup membuka endpoint metrik melalui DNS internal jaringan Docker tanpa perlu menyimpan konfigurasi alamat server tujuan.

2.  **Apa dampak scrape_interval terlalu kecil terhadap storage dan network?**

    Mengatur scrape_interval terlalu kecil (misalnya diubah dari 15 detik menjadi 1 atau 2 detik) paksa Prometheus menarik data berkali-kali lipat lebih sering dalam satu menit. Dampaknya pada sisi jaringan, lalu lintas permintaan HTTP ke setiap endpoint /metrics menjadi sangat padat dan membebani CPU baik pada server Prometheus maupun pada layanan target yang harus terus melayani permintaan pengambilan data. Sementara pada sisi penyimpanan storage, setiap siklus pengambilan data akan menciptakan sampel time-series baru lengkap dengan cap waktu dan labelnya, sehingga kapasitas disk database Prometheus (TSDB) akan membengkak dan penuh jauh lebih cepat.

3.  **Apa dampak scrape_interval terlalu kecil terhadap storage dan network?**

    Metrik bertipe counter seperti node_cpu_seconds_total bekerja persis seperti odometer pada kendaraan bermotor, yaitu angkanya hanya terus bertambah secara akumulatif sejak sistem menyala dan baru kembali ke nol ketika mesin atau container mengalami restart. Jika ditampilkan secara mentah tanpa fungsi rate(), grafik pada dashboard hanya akan terlihat menanjak lurus terus ke atas sehingga tidak menggambarkan seberapa sibuk CPU pada saat tertentu. Dengan menambahkan fungsi rate() dalam rentang waktu tertentu (misalnya 5 menit), Prometheus menghitung kecepatan kenaikan angka per detik sekaligus otomatis menyesuaikan perhitungan apabila terjadi reset angka akibat restart, sehingga grafik benar-benar mencerminkan beban pemakaian CPU yang aktual.

4.  **Apa dampak scrape_interval terlalu kecil terhadap storage dan network?\**
    Memory pressure terjadi ketika penggunaan memori sebuah container terus mendesak batas maksimal /melimiT yang ditetapkan oleh sistem sebelum container tersebut terpaksa dimatikan paksa oleh kernel Linux. Awalnya dapat dikenali dari metrik container_memory_working_set_bytes yang terus naik mendekati batas kuota memori, karena angka working set ini menunjukkan memori aktif yang sedang dipakai aplikasi dan tidak bisa begitu saja dibersihkan seperti cache biasa. Kondisi ini biasanya diiringi dengan melonjaknya kegagalan alokasi halaman memori serta melambatnya respons aplikasi karena sistem operasi sibuk berupaya membebaskan sisa ruang memori yang semakin sempit.

5.  **Apa dampak scrape_interval terlalu kecil terhadap storage dan network?**

    Metrik berfungsi memberi tahu apa gejala yang terjadi beserta waktunya (misalnya penggunaan CPU tiba-tiba melonjak tinggi), sedangkan log menjelaskan alasan mengapa hal itu terjadi melalui catatan kejadian yang rinci. Untuk menghubungkan keduanya saat terjadi insiden, langkah pertama adalah menyamakan time window antara waktu munculnya alert di Prometheus dengan filter rentang waktu pencarian log di Grafana (misalnya menggunakan makro \$\_\_timeFilter(time) pada query PostgreSQL). Setelah rentang waktunya sejajar, pencarian log dipersempit menggunakan identitas yang sama dari label alert tersebut seperti nama container, nama layanan, atau request_id sehingga operator dapat langsung membaca pesan galat spesifik yang memicu lonjakan metrik.

    **Notes :** Penggunaan AI disini untuk membantu menganalisis dalam melakukan langkah praktikum di VM Linux, untuk troubleshoot error saat menjalankan langkah praktikum. Dan penyusunan laporan untuk membantu merapikan agar laporan lebih rapi.
