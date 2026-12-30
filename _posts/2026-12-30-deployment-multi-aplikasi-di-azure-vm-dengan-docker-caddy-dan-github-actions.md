---
layout: post
title: Deployment Multi-Aplikasi di Azure VM dengan Docker, Caddy, dan GitHub Actions
date: 2026-12-30 10:11 +0700
categories: [Blogging, Tips]
tags: [infrastruktur, deployment] 
authors: [<author1_id>] 
mermaid: true
image: /assets/img/infra.jpg
---
# Deployment Multi-Aplikasi di Azure VM dengan Docker, Caddy, dan GitHub Actions

Panduan ini mendokumentasikan pendekatan deployment dua aplikasi web pada satu Azure Virtual Machine: aplikasi Next.js dan aplikasi Laravel + Vue. Infrastruktur dirancang agar aplikasi dapat diperbarui secara independen, data tetap persisten, dan akses administrasi tidak perlu bergantung pada SSH publik.

Seluruh nama domain, alamat, nama pengguna, dan repository pada artikel ini merupakan contoh. Potongan konfigurasi merupakan template yang perlu disesuaikan dengan project masing-masing.

## 1. Tech stack

| Komponen | Teknologi |
|---|---|
| Cloud infrastructure | Microsoft Azure Virtual Machine |
| Infrastructure as Code | Terraform |
| Operating system | Ubuntu Server 24.04 LTS |
| Container runtime | Docker Engine dan Docker Compose |
| Reverse proxy dan HTTPS | Caddy |
| Private networking | Tailscale |
| Container registry | GitHub Container Registry (GHCR) |
| CI/CD | GitHub Actions |
| Aplikasi pertama | Next.js, Prisma, SQLite |
| Aplikasi kedua | Laravel, Vue, Vite, PHP-FPM, Nginx, SQLite |

## 2. Arsitektur deployment

```mermaid
flowchart TD
    U[Browser] --> DNS[DNS domain]
    DNS --> NSG[Azure NSG: HTTP/HTTPS]
    NSG --> C[Caddy pada host VM]
    C -->|127.0.0.1:3000| N[Next.js container]
    C -->|127.0.0.1:8000| W[Nginx container]
    W -->|Internal network: 9000| P[Laravel PHP-FPM]
    N --> D1[(SQLite volume)]
    P --> D2[(SQLite volume)]
    P --> S[(Upload volume)]
    S --> W
    G[GitHub Actions] --> R[GHCR]
    G -->|Tailscale + SSH| V[VM deployment]
    R -->|Docker pull| V
```

Caddy menerima traffic publik melalui port 80 dan 443. Setiap aplikasi memiliki port loopback yang berbeda sehingga port aplikasi tidak perlu dibuka ke internet. Tailscale digunakan untuk akses administrasi dan deployment, bukan untuk traffic pengunjung website.

## 3. Provisioning Azure VM

Infrastruktur awal dibuat menggunakan Terraform. Resource utama yang diperlukan meliputi resource group, virtual network, subnet, network security group (NSG), network interface, public IP, dan Linux virtual machine beserta OS disk.

Spesifikasi yang digunakan pada percobaan ini adalah VM kelas burstable dengan 2 vCPU dan 4 GB RAM. Kapasitas tersebut cukup masuk akal sebagai titik awal untuk dua aplikasi kecil, tetapi kebutuhan aktual bergantung pada traffic dan penggunaan memori.

Alur Terraform:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Simpan konfigurasi Terraform dalam version control, tetapi jangan commit state, file plan, atau file variabel yang berisi secret. Gunakan backend state yang terlindungi apabila bekerja bersama tim.

NSG mengizinkan TCP 80 dan 443 untuk website. Akses SSH publik dapat dibatasi sementara saat bootstrap, lalu ditutup setelah akses Tailscale berhasil diuji dari sesi terpisah. Jangan menutup akses administrasi sebelum jalur alternatif terbukti berfungsi.

## 4. Menyiapkan server

Masuk ke VM menggunakan SSH dengan key authentication, kemudian perbarui paket:

```bash
sudo apt update
sudo apt upgrade -y
```

Instal Docker Engine, Compose plugin, dan Caddy menggunakan repository resmi masing-masing. Instal Tailscale mengikuti petunjuk resmi untuk Ubuntu.

Referensi instalasi:

- [Docker Engine untuk Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Caddy](https://caddyserver.com/docs/install)
- [Tailscale untuk Linux](https://tailscale.com/kb/1031/install-linux)

Aktifkan layanan dan periksa instalasi:

```bash
sudo systemctl enable --now docker caddy tailscaled
sudo tailscale up
docker --version
docker compose version
```

Jika diperlukan, tambahkan user deployment ke grup Docker, lalu login ulang:

```bash
sudo usermod -aG docker "$USER"
```

**Catatan keamanan:** grup Docker memiliki hak yang praktis setara root. Batasi akses hanya untuk akun deployment yang dipercaya.

## 5. Akses privat melalui Tailscale

Setelah VM terhubung ke tailnet, uji SSH melalui alamat privat Tailscale. Contoh konfigurasi pada `~/.ssh/config` di komputer lokal:

```sshconfig
Host cloud-vm
    HostName <TAILSCALE_HOST_OR_IP>
    User <DEPLOY_USER>
    IdentityFile ~/.ssh/cloud-vm
    IdentitiesOnly yes
```

```bash
ssh cloud-vm
```

Gunakan key terpisah untuk CI/CD. Public key CI dipasang pada `~/.ssh/authorized_keys` di VM, sedangkan private key disimpan sebagai GitHub Actions secret. Jangan mengganti public key akses pribadi dengan public key CI; keduanya dapat berada pada baris terpisah.

## 6. Dockerisasi aplikasi Next.js

Aplikasi pertama menggunakan Next.js dan Prisma dengan SQLite. Dockerfile membangun aplikasi beserta dependency yang diperlukan. Image dibangun di CI agar VM tidak terbebani proses kompilasi.

Contoh `compose.yaml` pada server:

```yaml
services:
  app:
    image: ghcr.io/example-owner/next-app:latest
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      NODE_ENV: production
      DATABASE_URL: file:/app/data/app.db
    volumes:
      - app_data:/app/data
    command: sh -c 'npx prisma migrate deploy && npm start'

volumes:
  app_data:
```

Contoh tersebut mengasumsikan image menyediakan Prisma CLI, migration files, dan script `npm start`. Next.js harus mendengarkan pada `0.0.0.0` di dalam container. Sesuaikan path SQLite dengan konfigurasi Prisma dan adapter yang digunakan.

```bash
docker compose pull
docker compose up -d
docker compose ps
curl -I http://127.0.0.1:3000
```

## 7. Dockerisasi Laravel + Vue

Aplikasi kedua menggunakan Laravel, Vue, Vite, dan SQLite. Berbeda dengan Next.js, runtime dipisahkan menjadi PHP-FPM dan Nginx. Node.js hanya diperlukan pada build stage untuk menghasilkan asset Vite.

Struktur konfigurasi:

```text
Dockerfile
compose.yaml
.dockerignore
docker/
├── entrypoint.sh
├── nginx/default.conf
├── php/php.ini
└── php-fpm/zz-laravel.conf
```

Dockerfile menggunakan beberapa stage: Composer untuk dependency PHP, Node.js untuk build frontend, PHP-FPM untuk runtime Laravel, dan Nginx untuk melayani public assets. Kedua image harus berasal dari revisi source dan konfigurasi build Vite yang sama agar manifest dan nama asset konsisten.

Contoh Compose khusus deployment (image sudah dibangun di CI):

```yaml
services:
  app:
    image: ghcr.io/example-owner/laravel-app:${IMAGE_TAG:-latest}
    restart: unless-stopped
    environment:
      APP_ENV: production
      APP_DEBUG: "false"
      APP_KEY: ${APP_KEY:?APP_KEY required}
      APP_URL: ${APP_URL:?APP_URL required}
      APP_TIMEZONE: ${APP_TIMEZONE:-Asia/Jakarta}
      DB_CONNECTION: sqlite
      DB_DATABASE: /var/lib/laravel/database.sqlite
      SESSION_DRIVER: database
      CACHE_STORE: database
      RUN_MIGRATIONS: "true"
    volumes:
      - sqlite_data:/var/lib/laravel
      - storage_public:/var/www/html/storage/app/public
    healthcheck:
      test: ["CMD", "php", "-r", "exit(@fsockopen('127.0.0.1', 9000) ? 0 : 1);"]
      interval: 30s
      timeout: 5s
      retries: 5
      start_period: 40s
  web:
    image: ghcr.io/example-owner/laravel-web:${IMAGE_TAG:-latest}
    restart: unless-stopped
    depends_on:
      app:
        condition: service_healthy
    ports:
      - "127.0.0.1:8000:80"
    volumes:
      - storage_public:/var/www/html/public/storage:ro

volumes:
  sqlite_data:
  storage_public:
```

Contoh ini mengandalkan entrypoint bawaan image untuk menyiapkan SQLite, permission, storage, cache konfigurasi, dan migration. PHP-FPM harus mendengarkan pada port 9000 di network Compose, dan Nginx meneruskan request Laravel ke `app:9000`. Jangan mengekspos PHP-FPM ke host publik. Pastikan tabel session dan cache tersedia jika menggunakan driver database.

### Environment production

Buat `.env` deployment pada VM, bukan di repository:

```dotenv
APP_KEY=<GENERATED_LARAVEL_KEY>
APP_URL=https://laravel.example.com
APP_TIMEZONE=Asia/Jakarta
```

Generate key satu kali untuk instalasi baru menggunakan `php artisan key:generate --show` pada lingkungan Laravel yang tersedia. Pertahankan key tersebut selama aplikasi digunakan. Jangan memasukkan key ke image, log publik, atau artikel.

### Migration dan seeding

Migration dapat dijalankan melalui entrypoint dengan `php artisan migrate --force`. Seeder tidak otomatis dijalankan oleh migration biasa.

```bash
docker compose exec --user www-data app php artisan migrate:status
docker compose exec --user www-data app php artisan migrate --force
# Hanya untuk initial deployment setelah memeriksa isi seeder:
docker compose exec --user www-data app php artisan db:seed --force
```

Pisahkan data awal yang wajib tersedia dari data dummy pengujian. Hindari menjalankan seeder yang tidak idempotent setiap kali container restart.

### Pengujian lokal

```bash
docker compose config --quiet
docker compose build
docker compose up -d
docker compose ps
curl -I http://127.0.0.1:8000
```

Perintah build digunakan pada Compose development/build yang memiliki definisi `build` untuk target `app` dan `web`, bukan template image-only di atas. Uji login, asset Vite, upload, migration, dan persistensi data sebelum deployment.

## 8. DNS dan reverse proxy Caddy

Buat DNS A record untuk masing-masing subdomain menuju public IP VM. Gunakan IP statis apabila alamat harus tetap konsisten setelah deallocation.

Contoh `/etc/caddy/Caddyfile`:

```caddyfile
next.example.com {
    reverse_proxy 127.0.0.1:3000
}

laravel.example.com {
    reverse_proxy 127.0.0.1:8000
}
```

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
sudo systemctl status caddy
```

Caddy mengelola HTTPS secara otomatis ketika DNS, akses jaringan, dan persyaratan penerbitan sertifikat terpenuhi. Untuk Laravel, pastikan trusted proxy dikonfigurasi secara tepat agar skema HTTPS dan URL yang diteruskan dikenali; jangan mempercayai header proxy dari sumber sembarang.

## 9. CI/CD menggunakan GitHub Actions dan GHCR

Pipeline dirancang untuk memindahkan proses build dari VM ke GitHub Actions:

1. Push source code ke branch deployment.
2. GitHub Actions membangun Docker image.
3. Image dipublikasikan ke GHCR.
4. Runner terhubung ke Tailscale melalui OIDC.
5. Runner melakukan SSH ke VM dengan deployment key.
6. VM menarik image terbaru dan memperbarui container.

### Build dan publish image

Contoh workflow minimal untuk aplikasi Laravel (dua target image):

```yaml
name: Build Laravel images
on:
  push:
    branches: [main]
permissions:
  contents: read
  packages: write
jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        target: [app, web]
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - id: image
        run: echo "name=ghcr.io/${GITHUB_REPOSITORY,,}-${{ matrix.target }}" >> "$GITHUB_OUTPUT"
      - uses: docker/build-push-action@v6
        with:
          context: .
          target: ${{ matrix.target }}
          push: true
          tags: |
            ${{ steps.image.outputs.name }}:${{ github.sha }}
            ${{ steps.image.outputs.name }}:latest
```

Untuk Next.js, gunakan satu target image sesuai Dockerfile. Nama image pada Compose harus sama dengan nama yang dipublikasikan. Contoh versi action di atas perlu ditinjau saat digunakan; untuk keamanan yang lebih kuat, pin action ke commit SHA yang telah diverifikasi.

### Koneksi CI melalui Tailscale

Buat trust credential OIDC di Tailscale untuk GitHub Actions. Cocokkan issuer, subject aktual repository dan branch, audience, serta scope yang dibutuhkan. Format subject dapat berbeda antar repository; jangan menyalin identifier dari repository lain. Gunakan tag CI dan kebijakan akses yang hanya mengizinkan koneksi ke VM pada port SSH.

Job deployment membutuhkan `id-token: write` dan harus berjalan setelah seluruh image selesai dibangun. Konfigurasikan action Tailscale sesuai [dokumentasi integrasi GitHub Actions](https://tailscale.com/kb/1276/tailscale-github-action). Simpan identifier dan SSH key pada GitHub Actions secrets/variables yang sesuai. Verifikasi host key SSH, jangan menonaktifkan pemeriksaan host key.

Setelah autentikasi jaringan dan SSH berhasil, jalankan perintah berikut pada VM melalui job deployment:

```bash
cd ~/apps/laravel-app
# IMAGE_TAG harus berisi commit SHA yang sudah dipublikasikan untuk kedua image.
export IMAGE_TAG=<COMMIT_SHA>
docker compose pull
docker compose up -d --no-build --wait
```

Simpan tag deployment yang aktif dalam konfigurasi server agar konsisten saat menjalankan Compose berikutnya. Untuk registry private, VM perlu autentikasi GHCR dengan akses baca paket. Jangan menggunakan token berhak tulis jika hanya membutuhkan pull.

Workflow di atas merupakan contoh build yang dapat dikembangkan menjadi pipeline lengkap; bagian autentikasi Tailscale dan SSH perlu disesuaikan dengan akun dan kebijakan masing-masing. Keberhasilan end-to-end seluruh workflow tidak diasumsikan dalam artikel ini.

## 10. Persistent storage dan backup

Gunakan named volume yang berbeda untuk setiap aplikasi. SQLite harus menyimpan file database beserta file journal/WAL pada direktori yang writable dan persisten. File upload Laravel juga harus berada di volume terpisah yang dapat dibaca Nginx.

```bash
docker compose down
docker compose up -d
```

Perintah tersebut mempertahankan named volume. Sebaliknya, `docker compose down -v` dapat menghapus database dan upload secara permanen.

Lakukan backup sebelum migration atau perubahan infrastruktur. Gunakan SQLite online backup API atau hentikan proses penulis database sebelum menyalin database secara konsisten. Backup upload dan konfigurasi penting ke lokasi terpisah dari VM, lindungi secret, dan uji proses restore. Persistent volume bukan pengganti backup.

## 11. Troubleshooting yang ditemui

| Gejala | Penyebab atau pemeriksaan | Penanganan |
|---|---|---|
| Docker socket tidak ditemukan | Docker daemon belum berjalan atau context salah | Periksa `systemctl status docker` dan `docker context ls` |
| Tailscale OIDC 403 | Subject atau credential tidak cocok | Cocokkan claim aktual GitHub dengan trust credential |
| SSH permission denied (publickey) | Key deployment tidak cocok atau belum diotorisasi | Periksa public key VM dan private key CI tanpa membocorkan isinya |
| Container Laravel unhealthy | Startup PHP-FPM atau entrypoint gagal | `docker compose logs --tail=100 app` |
| APP_KEY is not set | Key tidak diteruskan ke runtime | Isi environment production dan recreate container |
| Seeder gagal pada `fake()` | Faker tidak tersedia pada image `--no-dev`, atau factory masih dipanggil | Pisahkan seeder production dari factory dummy; pastikan image sudah memuat revisi terbaru |
| Timezone tidak sesuai | Environment, konfigurasi Laravel, cache, atau serialisasi frontend berbeda | Periksa timezone runtime dan konfigurasi aplikasi |

Untuk debugging timezone Laravel:

```bash
docker compose exec app printenv APP_TIMEZONE
docker compose exec app php artisan config:show app
```

Periksa `config/app.php` agar membaca `env('APP_TIMEZONE', 'UTC')` jika ingin mengatur timezone lewat environment. Recreate container setelah perubahan environment. Jika file konfigurasi berubah, rebuild dan publish image terlebih dahulu. Periksa juga konversi waktu di frontend; penyimpanan UTC dan tampilan lokal merupakan pendekatan yang valid.

## 12. Optimasi biaya Azure

Biaya VM tidak hanya terdiri dari compute. Managed disk, public IP, dan bandwidth dapat menjadi komponen tambahan. Dalam pengalaman penggunaan ini, biaya meningkat ketika VM dibiarkan aktif lebih lama.

Untuk project yang tidak harus online 24/7, gunakan **Stop (deallocate)** melalui Azure Portal. Pastikan status benar-benar `Stopped (deallocated)`, bukan sekadar `Stopped`. Alternatif dengan Azure CLI:

```bash
az vm deallocate --resource-group <RESOURCE_GROUP> --name <VM_NAME>
```

Untuk menyalakan kembali:

```bash
az vm start --resource-group <RESOURCE_GROUP> --name <VM_NAME>
```

Compute tidak ditagih selama deallocated, tetapi disk dan public IP dapat tetap ditagih. Website juga tidak dapat diakses selama VM mati. Pantau Cost Analysis berdasarkan resource, bukan hanya total tagihan. Untuk memperkirakan biaya bulanan, hitung biaya disk dan IP selama seluruh bulan ditambah biaya compute selama jam aktif. Jangan menganggap biaya disk dan IP hanya muncul ketika VM hidup.

Sebelum downgrade, periksa penggunaan RAM, CPU, disk, dan kondisi burstable CPU credits. Hindari menurunkan spesifikasi semata-mata berdasarkan harga jika kedua aplikasi masih membutuhkan kapasitas tersebut.

## 13. Kesimpulan

Satu Azure VM dapat digunakan untuk beberapa aplikasi dengan memisahkan container, network, port, dan persistent volume. Caddy menyederhanakan routing domain dan HTTPS, sedangkan Tailscale memungkinkan administrasi privat. GHCR dan GitHub Actions memindahkan proses build ke CI sehingga server cukup menarik image yang telah dibangun.

Pelajaran utama dari deployment ini adalah bahwa keberhasilan build belum menjamin aplikasi siap production. Environment variable, permission, migration, seeder, healthcheck, persistensi data, dan biaya operasional perlu diperiksa secara terpisah. Dengan konfigurasi yang terdokumentasi, deployment berikutnya dapat dilakukan lebih konsisten tanpa harus mengulang seluruh proses dari awal.
