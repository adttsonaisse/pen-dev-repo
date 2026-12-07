# pen-dev-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`pen-dev-bin`** (repack dari tarball Linux `x64` resmi [highagency/pen-desktop-releases](https://github.com/highagency/pen-desktop-releases) / [pen.dev](https://www.pen.dev/downloads)).

Paket ini dibuat dengan mengekstrak langsung tarball resmi `Pen-<ver>-linux-x64.tar.gz` ke `/opt/pen-dev` menjadi `.pkg.tar.zst` tanpa kompilasi ulang, lengkap dengan symlink `/usr/bin/pen-dev` (`pencil-dev`), file `.desktop`, ikon, serta referensi lisensi EULA.

Satu workflow GitHub Actions berjalan setiap 4 jam (dan bisa dipicu manual lewat **Actions -> Build & publish pen-dev-repo -> Run workflow**):

1. cek rilis stable terbaru upstream lewat GitHub API (`releases/latest`);
2. kalau versinya berubah (atau asset/DB belum terbit), perbarui `pkgver`, `source`, dan `sha256sums` di `PKGBUILD`;
3. build di container `archlinux:base-devel` sebagai user non-root;
4. buat database `pacman` dengan `repo-add`;
5. ubah symlink `.db` dan `.files` jadi file biasa (GitHub Releases tidak menyimpan symlink);
6. upload paket + database ke **satu tag tetap bernama `repo`**;
7. commit `PKGBUILD` ke branch `main`.

Karena tag-nya tetap, URL di `pacman.conf` tidak pernah berubah.

## Install

### 1. Tambahkan repo ke `/etc/pacman.conf`

Taruh di bagian bawah `/etc/pacman.conf`:

```ini
[pen-dev-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/pen-dev-repo/releases/download/repo
```

`SigLevel = Optional TrustAll` diperlukan karena database dan paket di repo ini tidak ditandatangani dengan kunci PGP.

### 2. Sinkronkan database dan install

```bash
sudo pacman -Syu pen-dev-bin
```

> Hindari menjalankan `pacman -Sy` diikuti `pacman -S <paket>` secara terpisah dalam jangka panjang karena berisiko menyebabkan *partial upgrade*. Memakai `pacman -Syu` sekali jalan lebih aman.

### 3. Jalankan

```bash
pen-dev
```

Atau `pencil-dev`, maupun lewat menu aplikasi (`Pen`).

Paket ini hanya tersedia untuk arsitektur `x86_64`.

## Update

Workflow terjadwal otomatis mengecek rilis stable baru setiap 4 jam. Untuk memperbarui paket di sistem kamu:

```bash
sudo pacman -Syu
```

## Build Lokal

Kalau ingin mencoba build paket secara manual di Arch Linux:

```bash
makepkg --noconfirm --clean --nodeps
```
