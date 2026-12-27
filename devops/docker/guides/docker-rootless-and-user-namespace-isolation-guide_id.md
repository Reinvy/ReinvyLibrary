---
title: "Panduan Rootless Mode Docker dan Isolasi User Namespace"
description: "Panduan praktis menjalankan daemon Docker dan container di dalam user namespace: alokasi ID subordinat, instalasi rootless, delegasi cgroup, kendala storage dan jaringan, perbandingan userns-remap, serta verifikasinya."
category: "devops"
technology: "docker"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Rootless Mode Docker dan Isolasi User Namespace

## Pendahuluan

Sebagian besar saran hardening Docker dimulai dari dalam container: buang capability, mount root filesystem sebagai read-only, jalankan aplikasi sebagai user non-root. Semua itu layak dilakukan, dan semuanya ditegakkan oleh daemon yang berjalan sebagai root. Kalau penyerang mencapai daemon tersebut, seluruh kontrol itu tidak lagi berarti. Socket Unix `/var/run/docker.sock` dimiliki root, dan proses mana pun yang punya akses tulis ke sana bisa meminta container privileged dengan filesystem host di-bind-mount — setara root di host. Karena itu socket lebih tepat disebut kredensial setara root, bukan sekadar API key.

Panduan ini membahas dua mekanisme yang disediakan Docker untuk memperkecil radius dampak itu memakai user namespace kernel, beserta detail operasional yang membuatnya benar-benar berjalan. `userns-remap` membiarkan daemon tetap berjalan sebagai root tetapi me-remap UID dan GID yang dilihat container, sehingga root di dalam container menjadi UID bernomor tinggi tanpa hak istimewa di host. Rootless mode melangkah lebih jauh: daemon itu sendiri, beserta semua yang dijalankannya, hidup di dalam user namespace milik akun biasa — tanpa daemon root, tanpa socket milik root, tanpa helper setuid selain `newuidmap` dan `newgidmap`.

Kedua mode sering dianggap pengganti satu sama lain. Sebenarnya tidak. Keduanya berbeda dalam siapa pemilik socket, bagaimana UID container dipetakan ke UID host, fitur kernel apa yang masih tersedia, dan apa yang rusak. Rootless mode memberi isolasi terbesar dengan syarat lebih berat: rentang ID subordinat, sesi user systemd dengan cgroup yang didelegasikan, aturan port forwarding untuk port istimewa, dan storage driver yang bisa bekerja tanpa root. `userns-remap` memberi lebih sedikit dengan biaya lebih ringan, tetapi menyembunyikan image yang sudah ada di balik graph root baru dan membuat kepemilikan volume membingungkan.

Panduan ini adalah pendamping sisi kepemilikan-dan-isolasi untuk materi hardening runtime di bagian lain pustaka ini. Cheat sheet keamanan mencantumkan flag (`--cap-drop`, `--read-only`, profil seccomp); silabus supply chain membahas provenance dan penandatanganan image; cheat sheet konfigurasi daemon mencantumkan kunci `daemon.json`. Yang belum dijawab ketiganya adalah pertanyaan yang lebih sempit: user mana yang memiliki proses yang berhak membuat container, dan apa yang masih bisa dilakukan proses itu terhadap host kalau ia dikompromikan? Langkah-langkah di bawah menjawabnya untuk host Debian atau RHEL, memverifikasi hasilnya dari dalam container, dan mencatat pengecualian yang dibutuhkan beban kerja nyata.

## Praktik Terbaik

### Perlakukan socket daemon sebagai kredensial root

Siapa pun yang bisa berbicara dengan socket bisa menjalankan container yang me-mount `/` milik host lalu menulis ke `/etc/shadow` dari dalamnya. Keanggotaan grup `docker` karena itu setara `sudo` tanpa prompt kata sandi, dan biasanya diberikan ke semua developer di mesin build bersama. Sebelum mengubah satu pemetaan UID pun, inventarisasi siapa yang bisa menjangkau socket: `stat` socket-nya, daftar anggota grup `docker`, dan periksa apakah `DOCKER_HOST` atau entri `tcp://` pada context membukanya ke jaringan. Rootless mode menghilangkan socket milik root sepenuhnya — perbaikan paling bersih — tetapi inventaris itulah yang menunjukkan apakah migrasinya sepadan.

### Pilih rootless atau userns-remap sebelum memasang apa pun

Kedua mode mengubah lokasi image dan container, dan tidak ada yang bisa dikonversi dengan mulus dari instalasi yang sudah ada. `userns-remap` menutupi isi `/var/lib/docker` yang lama begitu diaktifkan, sehingga image seolah hilang; dan menonaktifkannya membuat semua yang dibuat selama mode itu aktif tidak bisa dijangkau lagi. Rootless mode memakai data root yang sama sekali berbeda (`~/.local/share/docker`), jadi ia mulai kosong secara desain. Ambil keputusan pada instalasi pertama host, atau terima jendela re-pull dan migrasi. Jangan aktifkan keduanya di daemon yang sama dengan harapan keduanya saling melengkapi — pilih satu dan dokumentasikan alasannya.

### Alokasikan rentang ID subordinat secara eksplisit dan jangan sampai tumpang tindih

Rootless mode memetakan UID 0 container ke UID asli Anda dan UID container 1 sampai 65535 ke rentang subordinat di `/etc/subuid` dan `/etc/subgid`. Kalau rentang itu tidak ada, `newuidmap` gagal dan container tidak bisa mulai; kalau rentangnya tumpang tindih dengan akun lain, dua namespace bisa menjangkau UID host yang sama, dan isolasinya hilang. Alokasikan minimal 65.536 ID per user, jaga agar rentangnya tidak bertumpuk, dan periksa lewat configuration management, bukan manual. Ingat bahwa kernel hanya membaca lima entri dari `uid_map`, sehingga Docker memakai maksimal lima rentang subordinat pertama yang ditemukan.

### Jadikan delegasi cgroup v2 prasyarat, bukan tambahan belakangan

Dalam mode rootless, `--memory`, `--cpus`, dan `--pids-limit` hanya diterapkan kalau host memakai cgroup v2 dan Docker bisa memakai cgroup driver systemd. Kalau syarat itu tidak terpenuhi, flag tersebut diabaikan tanpa peringatan — container tetap jalan, tidak ada error, dan limitnya sebenarnya tidak ada. Pastikan `docker info` melaporkan `systemd` sebagai cgroup driver, lalu pastikan controller yang Anda harapkan benar-benar didelegasikan ke user service. Secara bawaan sebagian besar distribusi hanya mendelegasikan `memory` dan `pids`; tambahkan `cpu`, `cpuset`, dan `io` lewat drop-in systemd kalau Anda menjadwalkan berdasarkan CPU atau block I/O.

### Utamakan pasta dibanding slirp4netns dan siapkan rencana untuk port istimewa

Container rootless menjangkau jaringan lewat forwarder di user space, karena daemon tidak bisa membuat tap device atau menyentuh iptables host. `slirp4netns` adalah opsi lama dan masih menjadi fallback bawaan; `pasta` punya performa lebih baik, lebih andal untuk port yang di-bind ke host, dan menangani IPv6 tanpa konfigurasi tambahan. Apa pun pilihannya, bind ke port di bawah 1024 butuh `CAP_NET_BIND_SERVICE` pada binary `rootlesskit` atau penurunan `net.ipv4.ip_unprivileged_port_start`. Tentukan mana yang diizinkan kebijakan keamanan Anda, terapkan di base image host, dan jangan mengandalkan `--privileged` sebagai jalan pintas karena ia tidak memberi apa pun di luar namespace.

### Jauhkan data root dari NFS dan pilih driver overlay secara sadar

Direktori data rootless secara bawaan berada di `~/.local/share/docker`. Overlay filesystem di atas NFS atau storage jaringan lain menghasilkan kegagalan `invalid argument` dan `operation not permitted` yang berselang-seling dan terlihat seperti image korup, jadi simpan data root di disk lokal. Untuk storage-nya sendiri, overlayfs native di dalam user namespace bekerja pada kernel 5.11 ke atas; kernel lebih lama butuh `fuse-overlayfs`, yang lebih lambat dan memakan CPU lebih besar per layer. Periksa versi kernel sebelum menganggap jalur cepat tersedia, dan kalau memang harus memakai `fuse-overlayfs`, ukur waktu build-nya alih-alih menganggapnya wajar.

### Jangan pakai isolasi namespace sebagai pengganti pembuangan hak istimewa container

User namespace membatasi dampak kalau proses container lolos; ia tidak mengubah apa yang diberikan kepada proses itu sejak awal. Container rootless yang dijalankan dengan `--privileged` tetap memegang semua capability di dalam namespace-nya, tetap bisa me-mount filesystem yang diberikan, dan tetap bisa menghabiskan memori host kalau limitnya tidak didelegasikan. Pertahankan `--user`, `--read-only`, `--cap-drop=ALL`, `--security-opt no-new-privileges`, dan profil seccomp; perlakukan namespace sebagai lapisan terakhir, bukan yang pertama. Kedua lapisan gagal dengan cara berbeda, dan justru karena itu keduanya perlu ada di Dockerfile maupun perintah run.

### Verifikasi pemetaan dari dalam container, bukan hanya dari docker info

`docker info` yang melaporkan `rootless` membuktikan klien sedang berbicara dengan daemon rootless; itu tidak membuktikan pemetaan UID container sesuai dugaan Anda. Baca `/proc/self/uid_map` dari dalam container: pada mode rootless ia menunjukkan UID 0 container dipetakan ke UID host tak berhak istimewa milik Anda dan UID container 1 sampai 65535 ke rentang subordinat dalam dua baris. Pada mode `userns-remap` ia menunjukkan satu jendela selebar 65.536 mulai dari basis remap. Masukkan pemeriksaan itu ke smoke test supaya perubahan `/etc/subuid`, upgrade kernel, atau kembali ke daemon rootful langsung tertangkap, bukan baru ketahuan saat audit berikutnya.

### Simpan daftar pengecualian dan jalur rollback

Beban kerja nyata butuh host networking, device privileged, atau volume yang kepemilikannya tidak bisa di-remap, dan masing-masing adalah ketidakcocokan terdokumentasi pada satu atau kedua mode. Catat pengecualian per container — `--userns=host`, `--network=host`, mount device read-only — beserta alasan dan penanggung jawabnya, dan simpan daemon rootful sebagai fallback terdokumentasi untuk host yang tidak bisa dikonversi. Mode isolasi yang tidak bisa di-rollback akan dimatikan seluruhnya pada kegagalan deploy pertama.

## Langkah Implementasi

### Langkah 1: Audit prasyarat host

Mulailah dengan mencatat apa yang disediakan host. Mode rootless butuh `newuidmap` dan `newgidmap`, kernel dengan dukungan user namespace, kebijakan clone user namespace yang mengizinkan akun tersebut, dan cgroup v2 untuk limit resource.

```bash
# Versi kernel dan cgroup: "cgroup2fs" di host modern
uname -r
stat -fc %T /sys/fs/cgroup

# Dukungan user namespace dan kebijakan clone tingkat distro
cat /proc/sys/user/max_user_namespaces
sysctl kernel.unprivileged_userns_clone 2>/dev/null || echo "knob khusus debian"

# Helper pemetaan ID (uidmap di Debian/Ubuntu, shadow-utils di RHEL)
command -v newuidmap newgidmap || echo "pasang uidmap / shadow-utils"

# Siapa yang sudah bisa menjangkau socket milik root
stat -c '%U %G %a' /var/run/docker.sock 2>/dev/null
getent group docker
```

Di Ubuntu 23.10 dan sesudahnya, AppArmor membatasi user namespace tak berhak istimewa secara bawaan dan container gagal dengan `failed to create new user namespace`. Kernel ≥ 6.5 + AppArmor 4 (Ubuntu 24.04) menyediakan `kernel.apparmor_restrict_unprivileged_userns`; periksa `sysctl -n kernel.apparmor_restrict_unprivileged_userns` dan set ke `0` hanya kalau model ancaman Anda menerimanya, atau terapkan profil AppArmor yang memberi capability userns pada binary `rootlesskit`.

### Langkah 2: Alokasikan rentang UID dan GID subordinat

`shadow-utils` terkini bisa menambahkan rentangnya untuk Anda; lakukan sebelum start rootless pertama supaya `newuidmap` punya sesuatu untuk dipetakan.

```bash
# Tambahkan 65.536 ID subordinat untuk akun pemilik daemon
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 "$USER"

# Verifikasi: kedua file harus menunjukkan rentang sama yang tidak bertumpuk
grep "^${USER}:" /etc/subuid /etc/subgid

# Alternatif di distribusi tanpa dukungan usermod tersebut
# echo "${USER}:100000:65536" | sudo tee -a /etc/subuid /etc/subgid
```

Kalau rentangnya bertumpuk dengan `dockremap` atau alokasi developer lain, nomori ulang salah satunya sebelum mengaktifkan mode rootless; tabrakan tidak terdeteksi saat startup dan hanya muncul sebagai dua namespace yang berbagi UID host.

### Langkah 3: Delegasikan controller cgroup ke sesi user

Langkah inilah yang menentukan apakah `--memory` dan `--cpus` bekerja. Pastikan user service sudah ada, lalu tambahkan drop-in yang mendelegasikan seluruh set controller dan muat ulang systemd.

```bash
# Apakah delegasi sudah aktif untuk user ini?
cat "/sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers"

# Secara historis ini hanya mencetak "memory pids"; tambahkan sisanya
sudo mkdir -p /etc/systemd/system/user@.service.d
```

Tulis drop-in-nya:

```ini
# /etc/systemd/system/user@.service.d/delegate.conf
[Service]
Delegate=cpu cpuset io memory pids
```

Lalu muat ulang dan periksa lagi daftar controller-nya. Delegasi `cpuset` butuh systemd 244 atau lebih baru; di host yang lebih lama delegasikan semuanya kecuali `cpuset` dan dokumentasikan bahwa `--cpuset-cpus` tidak akan ditegakkan.

```bash
sudo systemctl daemon-reload
systemctl --user daemon-reexec
cat "/sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers"
```

### Langkah 4: Pasang daemon rootless dan context kliennya

Matikan service rootful lebih dulu agar dua daemon tidak berebut rentang subordinat yang sama, lalu jalankan setup tool dari paket `docker-ce-rootless-extras` (atau skrip `get.docker.com/rootless` di host tanpa akses package manager).

```bash
# Hentikan daemon rootful beserta unit socket activation-nya
sudo systemctl disable --now docker.service docker.socket
sudo rm -f /var/run/docker.sock

# Pasang sebagai akun tak berhak istimewa — tidak ada sudo setelah titik ini
dockerd-rootless-setuptool.sh install

# Sejak Docker Engine 23.0, installer membuat dan memilih context CLI
# "rootless" secara otomatis; verifikasi
docker context ls
docker context use rootless
```

Installer menulis `~/.config/systemd/user/docker.service` dan membuat context yang menunjuk ke `unix:///run/user/<uid>/docker.sock`. Kalau klien harus bekerja tanpa context, ekspor path socket-nya:

```bash
export DOCKER_HOST="unix://${XDG_RUNTIME_DIR}/docker.sock"
docker info --format '{{.SecurityOptions}}'
```

Harapkan `seccomp`, `cgroupns`, dan `rootless` di daftar itu. Kalau `rootless` tidak ada, klien masih berbicara dengan socket rootful.

### Langkah 5: Jalankan daemon sebagai user service yang lingering

Service berlingkup user berhenti saat sesi terakhir akun itu berakhir, artinya container mati ketika Anda logout dari SSH. Lingering mengubah sesi user menjadi unit saat boot; mengaktifkannya juga yang menempatkan daemon di bawah delegasi cgroup systemd.

```bash
systemctl --user enable docker.service
systemctl --user start docker.service
sudo loginctl enable-linger "$USER"

# Pastikan daemon dimiliki akun tak berhak istimewa, bukan root
ps -o user=,pid=,cmd= -C dockerd | head -3
systemctl --user status docker.service --no-pager
```

Daemon rootless tidak boleh dijalankan dari `/etc/systemd/system` — dokumentasi vendor secara eksplisit tidak mendukung unit system-wide dengan direktif `User=`, karena daemon butuh `XDG_RUNTIME_DIR` dan cgroup terdelegasi dari sesi user. Simpan direktori runtime di tmpfs dan jangan pernah di bawah `/tmp`, tempat jendela TOCTOU pada path socket bisa dijangkau user lokal lain.

### Langkah 6: Perbaiki jaringan untuk container rootless

Container rootless menempel pada network namespace yang dibuat `rootlesskit`, jadi mereka menjangkau dunia luar lewat `slirp4netns` atau `pasta`, dan `--network=host` memberi akses ke namespace itu, bukan ke network stack host yang sesungguhnya. Pilih forwarder-nya dan tentukan bagaimana port istimewa diekspos.

```bash
# Utamakan pasta kalau host menyediakannya; atur per user di ~/.config/docker/daemon.json
cat ~/.config/docker/daemon.json 2>/dev/null || echo "daemon.json rootless belum ada"
```

```json
{
  "userland-proxy": false
}
```

Pilih satu mekanisme untuk port di bawah 1024 dan terapkan secara konsisten:

```bash
# Opsi A: beri capability pada helper (diutamakan, cakupannya sempit)
sudo setcap cap_net_bind_service=ep "$(command -v rootlesskit)"
systemctl --user restart docker.service

# Opsi B: izinkan semua proses tak berhak istimewa bind ke port rendah (seluruh host)
sudo sysctl -w net.ipv4.ip_unprivileged_port_start=0

# Juga perlu dilonggarkan kalau container butuh ping
sudo sysctl -w net.ipv4.ping_group_range="0 2147483647"
```

Port yang dipublikasikan diteruskan oleh rootless port driver. Itu bekerja untuk `-p 8080:80`, tetapi proses forwarder-nya berjalan sebagai user tak berhak istimewa, sehingga port yang sudah dipakai service user lain gagal dengan `address already in use` meski pemetaannya terlihat bebas di `ss -ltn`.

### Langkah 7: Pastikan perilaku storage driver dan data root

Daemon rootless menyimpan graph root-nya di direktori home user, dan driver yang dipilih bergantung pada kernel. Verifikasi keduanya sebelum membangun image besar.

```bash
docker info --format 'Driver={{.Driver}} Root={{.DockerRootDir}}'
grep -v '^#' ~/.config/docker/daemon.json 2>/dev/null

# Kernel lebih lama dari 5.11 butuh fuse-overlayfs (lebih lambat, CPU lebih besar)
uname -r | awk -F. '{ if ($1 > 5 || ($1 == 5 && $2 >= 11)) print "overlayfs native"; else print "pakai fuse-overlayfs" }'
```

Kalau driver-nya keluar sebagai `fuse-overlayfs` padahal kernel mendukung overlay native, daemon kemungkinan jatuh ke fallback karena data root berada di filesystem yang tidak bisa dipakai overlay — mount jaringan atau home terenkripsi tanpa opsi yang tepat. Pindahkan data root ke disk lokal lewat `data-root` di `~/.config/docker/daemon.json` lalu restart user service. Bind mount butuh perhatian yang sama: file yang dibuat di dalam container dimiliki UID subordinat, jadi direktori host yang ditulis user host tidak bisa ditulis dari container kecuali pemetaan UID-nya cocok atau mount-nya world-writable.

### Langkah 8: Buat limit resource benar-benar berlaku

Dengan delegasi sudah terpasang, pastikan limit-nya ditegakkan, bukan sekadar percaya pada flag. Uji dengan container yang mencoba mengalokasikan lebih dari batasnya dan periksa akunting kernel.

```bash
# Cgroup Driver harus terbaca "systemd"; "none" berarti limit diabaikan
docker info --format 'CgroupDriver={{.CgroupDriver}} Rootless={{.SecurityOptions}}'

# Container yang harus dibunuh oleh limit memorinya sendiri
docker run --rm --memory 64m --memory-swap 64m \
  alpine sh -c 'cat /sys/fs/cgroup/memory.max 2>/dev/null; \
    head -c 200m /dev/zero | tail -c 1 >/dev/null; echo selamat'

# Limit per container seperti yang dilihat kernel
docker run -d --name limited --memory 128m --cpus 0.5 --pids-limit 100 alpine sleep 300
cat "/sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/$(docker inspect -f '{{.Id}}' limited).scope/memory.max"
```

Kalau `memory.max` tidak ada, path scope-nya berbeda di versi systemd Anda — daftar isi slice-nya untuk menemukannya. Kalau container mencetak "selamat", limit tidak didelegasikan dan langkah sebelumnya harus ditelusuri ulang sebelum capacity planning bergantung padanya.

### Langkah 9: Bangun image tanpa root

BuildKit berjalan di dalam daemon rootless secara bawaan, jadi `docker build` biasa sudah berjalan sepenuhnya sebagai user tak berhak istimewa. Build multi-platform dan build dengan cache butuh instance builder, yang bisa dibuat daemon rootless sebagai container, dengan konsekuensi kehilangan entitlement yang menuntut hak istimewa nyata.

```bash
docker buildx create --name rootless-builder --driver docker-container --use
docker buildx inspect --bootstrap
docker buildx build --platform linux/amd64,linux/arm64 -t registry.example.com/app:1.0 --push .
```

Dua entitlement akan menolak berjalan secara rootless, memang disengaja: `RUN --security=insecure` dan setiap langkah yang meminta `--allow=fs.*` atau bind-mount path host di luar build context. Tulis ulang langkah tersebut — vendor artefaknya, atau pindahkan pekerjaan privileged ke builder rootful yang hanya bisa dijangkau dari CI — alih-alih mencoba memberi `--privileged`. Untuk daemon rootless di dalam CI, image `docker:<version>-dind-rootless` adalah titik mulai yang didukung; ia tetap butuh `--privileged` pada container luar untuk menonaktifkan seccomp dan mount mask, dan itulah sebabnya runner CI tempat yang buruk untuk mengklaim isolasi.

### Langkah 10: Bandingkan dengan userns-remap pada daemon rootful

Ketika host tidak bisa sepenuhnya rootless — ia butuh `--network=host`, AppArmor, atau storage driver dengan akses host — `userns-remap` adalah opsi tengahnya. Daemon tetap root, tetapi setiap container mendapat jendela UID hasil remap dari `/etc/subuid`. Aktifkan di `daemon.json` pada instalasi baru.

```json
{
  "userns-remap": "default"
}
```

```bash
sudo systemctl restart docker
id dockremap                    # dibuat oleh nilai "default"
grep dockremap /etc/subuid /etc/subgid

# Image lama kini tak terlihat; graph root terpecah ke subdirektori hasil remap
docker image ls
sudo ls -ld /var/lib/docker/*.*.* 2>/dev/null
```

Kelahui empat batasannya sebelum memutuskan: `--pid=host` dan `--network=host` ditolak, plugin volume eksternal yang mengabaikan pemetaan akan bermasalah, `--privileged` butuh escape `--userns=host` yang eksplisit, dan `mknod` ditolak bahkan untuk root container. Escape hatch itu punya efek samping yang perlu didokumentasikan: dengan `--userns=host`, layer writable container tetap dimiliki rentang hasil remap sementara layer image dipakai bersama, sehingga `sudo` dan binary setuid di dalam container tersebut bisa berperilaku tak terduga. Gunakan `--userns=host` per container hanya untuk container yang benar-benar membutuhkannya, dan catat daftarnya.

### Langkah 11: Verifikasi batas isolasi dengan pengujian

Jalankan pemeriksaan yang akan menangkap regresi — update kernel, sysctl yang dikembalikan, daemon rootful yang tersisa — bukan hanya mengandalkan `docker info`.

```bash
# 1. Siapa pemilik daemon, dan socket mana yang dipakai klien
ps -o user=,cmd= -C dockerd
docker context inspect --format '{{.Endpoints.docker.Host}}'

# 2. Pemetaan UID seperti yang dilihat kernel (rootless: dua baris, UID host + subrange)
docker run --rm alpine sh -c 'cat /proc/self/uid_map; id; cat /proc/self/gid_map'

# 3. Root container tidak boleh sama dengan root host: penulisan ini harus gagal
docker run --rm -v /etc:/host-etc:ro alpine sh -c 'touch /host-etc/pwned' ; echo "exit=$?"

# 4. Limit terdelegasi (lihat Langkah 8); 5. tidak ada proses container milik root di host
ps -eo user=,cmd= | grep -E 'containerd-shim|runc' | grep -c '^root'
```

Pemeriksaan ketiga harus gagal dengan error izin dan exit code bukan nol. Pemeriksaan kelima seharusnya melaporkan nol proses shim milik root untuk container yang dijalankan lewat daemon rootless; angka bukan nol biasanya berarti ada daemon rootful kedua yang juga berjalan di host.

### Langkah 12: Gulirkan dengan daftar pengecualian yang terdokumentasi

Konversi host satu arah dan satu kelompok sekaligus: satu workstation developer, lalu host build, lalu runner bersama. Untuk masing-masing, catat pemilik socket sebelum dan sesudah, output pemetaan UID, apakah limit terdelegasi, dan setiap container yang membawa flag escape.

```text
Kelas host        Mode            Pemilik socket      Pengecualian
workstation-dev   rootless        user (0660)         tidak ada
host-build        rootless        user (0660)         build privileged untuk signing image
node-gpu          userns-remap    root:docker (0660)  --userns=host untuk container device
runner-lama       rootful         root:docker (0660)  terdokumentasi, migrasi tertunda
```

Simpan daemon rootful tetap terpasang tetapi nonaktif di host yang sudah dikonversi agar rollback cukup satu panggilan `systemctl`, dan tambahkan pemeriksaan ke audit fleet yang menandai host mana pun yang `docker info`-nya tidak lagi melaporkan `rootless` padahal inventaris menyatakan seharusnya begitu.
