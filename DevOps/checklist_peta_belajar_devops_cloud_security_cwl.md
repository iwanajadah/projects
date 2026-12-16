# Peta Belajar Fondasi DevOps, DevSecOps & Cloud Security (CWL)

Dokumen ini merupakan panduan terarah hasil penyaringan dari `roadmap.sh/devops` yang disesuaikan dengan lingkungan lab lokal **Debian** (`kali-lab`, `minio-lab`, `dvwa-lab`) serta modul **CWL (Cyber Warfare Labs)**. Fokus utama dokumen ini adalah membangun fondasi infrastruktur terlebih dahulu (**Build**), lalu menyisipkan aspek keamanan di setiap lapisannya (**Harden**).

---

## Garis Waktu Eksekusi

* **16 – 22 Desember 2026 (Fase Persiapan / Fokus Kampus):** Tuntaskan seluruh jadwal UAS dan tugas akhir semester. Hindari membuka materi infrastruktur baru agar fokus tidak terpecah.
* **23 Desember 2026 – Minggu ke-1 Januari 2027 (Fase 1: Linux, Git & Docker Dasar):** Matangkan perintah administrasi terminal Debian, skrip Bash dasar, alur *branching* Git, dan penulisan `Dockerfile` / `docker-compose.yml`.
* **Minggu ke-2 Januari 2027 (Fase 2: Titik Masuk Modul CWL + `minio-lab`):** Mulai buka dan praktikkan **Modul 1 CWL** bersamaan dengan simulasi konfigurasi IAM serta *Bucket Policy* pada kontainer `minio-lab`.
* **Minggu ke-3 Januari 2027 & Seterusnya (Fase 3: CI/CD, DevSecOps & Terraform):** Otomatiskan pengujian dan pemindaian keamanan lewat GitHub Actions serta praktikkan *Infrastructure as Code* dasar.

---

## Daftar Materi Wajib & Sumber Belajar Gratis

### Tahap 1: Pemrograman Otomasi & Scripting (Python + Bash)
*Target: Memahami cara mengotomatisasi tugas sistem dan memvalidasi data konfigurasi tanpa terjebak tutorial tingkat lanjut.*
- [ ] **Python untuk Otomasi:** Fokus pada fungsi (`def`), pembacaan/validasi format `json` dan `yaml`, modul `os`/`subprocess`, penanganan *error* (`try/except`), serta `requests`.
- [ ] **Bash Scripting Dasar:** Variabel, percabangan (`if`), perulangan (`for`), serta pengolahan keluaran teks (`|`, `>`, `grep`, `awk` dasar).
- **Sumber Belajar & Praktik:**
  - *Automate the Boring Stuff with Python* (`https://automatetheboringstuff.com`) — Baca bab manipulasi file, JSON, dan otomasi sistem.
  - **Terminal Debian Lokal:** Tulis skrip `.sh` sederhana untuk memeriksa status kesehatan kontainer Docker yang sedang aktif.

### Tahap 2: Sistem Operasi Linux & Terminal Knowledge (Debian)
*Target: Menguasai administrasi server dan troubleshooting dasar lewat CLI (lewati FreeBSD, Windows Server, Samba Server, dan Emacs).*
- [ ] **Process & Resource Monitoring:** `ps aux`, `htop`, `free -h`, `df -h`, dan `kill`.
- [ ] **Service & Log Management:** `systemctl` (start/stop/status) dan `journalctl` / `tail -f`.
- [ ] **Networking & Debugging:** `ss -tulpn`, `curl -i`, `ping`, `dig`, `ssh`, dan `scp`.
- [ ] **Text Editor:** Gunakan **Nano** untuk harian dan kuasai 5 perintah dasar **Vim** (`i`, `Esc`, `:wq`, `:q!`, `/`).
- **Sumber Belajar & Praktik:**
  - *OverTheWire: Bandit* (`https://overthewire.org/wargames/bandit/`) — Latihan navigasi, *permission*, dan manipulasi teks CLI.
  - *SadServers* (`https://sadservers.com`) — Simulasi gratis memperbaiki server Linux yang bermasalah.
  - *Linux Journey* (`https://linuxjourney.com`) — Referensi cepat per topik sistem operasi.

### Tahap 3: Version Control & Keamanan Repositori (Git & GitHub)
*Target: Membiasakan alur kerja kolaborasi tim sekaligus mencegah kebocoran kredensial.*
- [ ] **Alur Kerja Kolaborasi:** Membuat cabang baru (`git switch -c`), menggabungkan perubahan (`git merge`), dan membuat *Pull Request* (PR).
- [ ] **Inspeksi & Pemulihan:** Menggunakan `git log`, `git diff`, dan `git restore`.
- [ ] **Keamanan Kredensial:** Mengatur `.gitignore` agar file sensitif (`.env`, *API key*, sertifikat) tidak pernah ikut terunggah.
- **Sumber Belajar & Praktik:**
  - *GitHub Skills* (`https://skills.github.com`) — Kursus interaktif resmi mengenai *branching*, *merge*, dan *Pull Request*.
  - **Repositori `pentest-cloud-notes`:** Terapkan alur pembuatan *branch* setiap kali menambahkan dokumentasi lab baru.

### Tahap 4: Kontainerisasi, Web Server & Protokol Inti (Docker & Nginx)
*Target: Mampu membungkus aplikasi ke dalam kontainer yang terisolasi dan mengamankan konfigurasinya.*
- [ ] **Docker & Docker Compose:** Menulis `Dockerfile` mandiri, merangkai multi-kontainer dalam `docker-compose.yml`, serta mengatur *network* internal dan *volume*.
- [ ] **Container Hardening (SecOps):** Menjalankan proses sebagai *non-root user* (`--user`), membatasi eksposur *port* ke `127.0.0.1`, dan menambahkan opsi `--security-opt=no-new-privileges`.
- [ ] **Nginx & Protokol Jaringan:** Mengatur Nginx sebagai *Reverse Proxy* dasar, memblokir akses file tersembunyi (seperti `/.git`), serta memahami alur HTTP/HTTPS, DNS, SSL/TLS, dan SSH.
- **Sumber Belajar & Praktik:**
  - **Lab Lokal Debian (`minio-lab` & `dvwa-lab`):** Migrasikan perintah `docker run` menjadi satu berkas `docker-compose.yml` yang aman.
  - *Play with Docker* (`https://labs.play-with-docker.com`) — Sandbox Docker gratis berbasis peramban.

---

## Tahap 5: Cloud Security & Modul CWL (Mulai Minggu ke-2 Januari 2027)

> **Kapan Modul CWL Dibuka?**
> Modul CWL sudah bisa kamu buka **tepat setelah Tahap 1–4 dasar selesai dipraktikkan (sekitar awal/pertengahan Januari 2027)**, tanpa perlu menunggu materi CI/CD maupun Terraform tuntas terlebih dahulu.

- [ ] **Teori Konsep Cloud (AWS / CWL):** Memahami empat layanan inti yaitu komputasi virtual (**EC2**), isolasi jaringan (**VPC/Subnet**), manajemen identitas (**IAM**), dan penyimpanan objek (**S3**).
- [ ] **Praktik Modul 1 CWL + `minio-lab`:**
  - Membuat akun *IAM User* khusus aplikasi (menghindari pemakaian akun *root* `minioadmin`).
  - Menguji celah akses anonim pada *bucket* dari kontainer `kali-lab` memakai `awscli`.
  - Menulis ulang kebijakan akses JSON (*Bucket Policy*) berbasis prinsip ***Least Privilege***.
- [ ] **Latihan Eksploitasi Cloud:** Menguji pemahaman audit konfigurasi *storage* dan kredensial melalui arena CTF khusus *cloud*.
- **Sumber Belajar & Praktik:**
  - **Modul CWL (PDF/Materi Lokal)** dipadukan langsung dengan kontainer **`minio-lab`**.
  - *AWS Skill Builder* (`https://explore.skillbuilder.aws`) — Jalur gratis *Cloud Essentials* untuk memahami arsitektur jaringan VPC dan EC2.
  - *flaws.cloud* (`http://flaws.cloud`) & *flaws2.cloud* (`http://flaws2.cloud`) — CTF gratis khusus miskonfigurasi S3, IAM, dan kontainer.

---

## Tahap 6: CI/CD, DevSecOps Otomatis & Infrastructure as Code
*Target: Mengotomatiskan proses pengujian, pemindaian keamanan, dan pembuatan infrastruktur.*
- [ ] **GitHub Actions (CI/CD):** Menulis file *workflow* berformat **YAML** untuk menjalankan tes skrip Python dan membangun *Docker image* secara otomatis saat `git push`.
- [ ] **Security Scanning (DevSecOps):** Menyisipkan **Gitleaks** (deteksi kebocoran kredensial di kode) dan **Trivy** (pemindai kerentanan *Docker image*) ke dalam *pipeline* GitHub Actions.
- [ ] **Terraform Dasar (IaC):** Mendefinisikan infrastruktur dalam bentuk kode deklaratif (`init`, `plan`, `apply`, `destroy`).
- **Sumber Belajar & Praktik:**
  - *GitHub Skills (Bagian GitHub Actions)* (`https://skills.github.com`).
  - *HashiCorp Developer Tutorials* (`https://developer.hashicorp.com/terraform/tutorials`) — Bisa dipraktikkan secara lokal menggunakan *Docker provider* tanpa memerlukan kartu kredit akun *cloud*.

---

## Zona Merah (Tahan Dulu di Fase Fondasi)
Lewati topik-topik berikut di `roadmap.sh` sampai seluruh daftar periksa dari Tahap 1 hingga Tahap 6 berjalan lancar di lab lokalmu:
* **Container Orchestration:** Kubernetes (EKS, GKE, AKS).
* **Service Mesh:** Istio, Linkerd, Consul.
* **Configuration Management & GitOps:** Ansible, Puppet, Chef, ArgoCD, FluxCD.
* **Enterprise Monitoring Stack:** Prometheus, Grafana, ELK Stack.

---

## Ritme Akhir Pekan (Menjaga Insting Pentesting)
* Luangkan maksimal **1–2 jam di akhir pekan** untuk mengerjakan 1 soal **PicoCTF (Level Medium — kategori Web Exploitation / General Skills)** atau **PortSwigger Web Security Academy (Level Apprentice)**.
* Gunakan aturan **30 menit analisis mandiri** sebelum membaca *write-up*, lalu dokumentasikan ringkasan 4 poin (*Temuan Awal, Akar Masalah, Langkah Eksekusi, Solusi Perbaikan*) ke folder `04-thm-ctf-writeups/`.