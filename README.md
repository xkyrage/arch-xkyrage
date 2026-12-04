# Panduan Arch Linux + 43PR Dotfiles

## MSI Modern 14 B10MW --- instalasi, konfigurasi Hyprland, dan troubleshooting

> Panduan ini disusun dari proses yang telah dilakukan. Bagian instalasi
> Arch Linux menggunakan alur Archinstall sebagai panduan umum. Detail
> partisi, filesystem, dan bootloader dari instalasi awal tidak tercatat
> lengkap, jadi jangan menganggap contoh di sini sebagai rekaman pasti
> konfigurasi laptop.

## 1. Perangkat dan konfigurasi tujuan

-   Laptop: MSI Modern 14 B10MW REV:1.0
-   CPU: Intel Core i3-10110U
-   GPU: Intel UHD Graphics, driver kernel `i915`
-   RAM: 8 GB
-   Resolusi: 1920×1080
-   Sistem: Arch Linux x86_64
-   Dotfiles: [43PR/dotfiles](https://github.com/43PR/dotfiles)

Komponen desktop:

  Komponen                Digunakan
  ----------------------- ------------
  Window manager          Hyprland
  Panel / desktop shell   Quickshell
  Terminal                Kitty
  Shell                   Zsh
  Prompt                  Starship
  File manager            Thunar
  Wallpaper selector      Quickshell
  Konfigurasi Hyprland    Lua

**Penting:** dotfiles 43PR yang dipasang menggunakan Quickshell, bukan
Waybar. Konfigurasi Hyprland menggunakan file Lua, bukan `hyprland.conf`
sebagai file utama.

# Bagian A --- Instalasi Arch Linux

## 2. Persiapan

Siapkan USB installer Arch Linux, koneksi internet, charger, dan backup
data penting.

Unduh ISO dari https://archlinux.org/download/ lalu buat USB bootable
menggunakan aplikasi pembuat USB di komputer lain.

> **Peringatan:** instalasi dengan menghapus partisi akan menghilangkan
> data pada partisi yang dipilih. Pastikan disk target benar dan data
> sudah dibackup.

Boot laptop dari USB installer melalui boot menu/UEFI.

## 3. Cek UEFI dan koneksi internet

Cek mode boot:

``` bash
ls /sys/firmware/efi/efivars
```

Jika direktori tersedia dan berisi file, installer kemungkinan boot
dalam mode UEFI.

Cek interface jaringan:

``` bash
ip link
```

Untuk Wi-Fi, jalankan:

``` bash
iwctl
```

Di dalam `iwctl`:

``` text
device list
station wlan0 scan
station wlan0 get-networks
station wlan0 connect NAMA_WIFI
exit
```

Ganti `wlan0` dan `NAMA_WIFI` sesuai hasil di perangkat.

Tes internet:

``` bash
ping -c 3 archlinux.org
```

Periksa radio perangkat:

``` bash
rfkill list
```

Jika `rfkill list` tidak menampilkan perangkat atau perintah tidak
tersedia, jangan langsung menyimpulkan Wi-Fi rusak. Lanjutkan diagnosis
berdasarkan output yang tersedia.

Sinkronkan waktu:

``` bash
timedatectl set-ntp true
```

## 4. Jalankan Archinstall

``` bash
archinstall
```

Pilihan yang dapat digunakan sebagai panduan:

1.  **Disk configuration:** pilih disk internal yang benar. Pilih
    penghapusan disk hanya jika memang ingin instalasi bersih dan data
    sudah dibackup.
2.  **Filesystem:** pilih filesystem sesuai kebutuhan. ext4 dan Btrfs
    merupakan pilihan umum; pilihan instalasi sebelumnya tidak tercatat.
3.  **Bootloader:** pilih bootloader yang sesuai dengan mode boot dan
    kebutuhan.
4.  **Hostname:** `archlinux`.
5.  **User account:** buat user `xkyrage` dan berikan hak
    administrator/sudo.
6.  **Root password:** buat password yang kuat.
7.  **Profile:** pilih instalasi minimal atau profil yang sesuai.
    Lingkungan desktop akan disiapkan melalui dotfiles.
8.  **Audio:** PipeWire merupakan pilihan umum.
9.  **Network configuration:** aktifkan NetworkManager.
10. **Additional packages:** dapat menambahkan `git`, `base-devel`, dan
    `nano`.

Tinjau ringkasan konfigurasi sebelum memulai instalasi. Pastikan disk
target benar.

Setelah instalasi selesai, reboot dan lepaskan USB installer.

## 5. Setelah boot ke Arch Linux

Login menggunakan user yang dibuat, lalu update sistem:

``` bash
sudo pacman -Syu
```

Pasang paket dasar:

``` bash
sudo pacman -S --needed git base-devel nano curl wget
```

Pastikan NetworkManager aktif:

``` bash
systemctl status NetworkManager
```

Jika belum aktif:

``` bash
sudo systemctl enable --now NetworkManager
```

Periksa sistem:

``` bash
uname -r
lscpu
free -h
lspci -k | grep -A3 -E 'VGA|Display'
```

Pada laptop Intel UHD, driver kernel `i915` biasanya digunakan otomatis.

# Bagian B --- Instalasi 43PR Dotfiles

## 6. Clone repository

``` bash
mkdir -p ~/Projects
cd ~/Projects
git clone https://github.com/43PR/dotfiles.git
cd ~/Projects/dotfiles
ls -la
```

## 7. Backup konfigurasi sebelum mengganti dotfiles

Tujuan konfigurasi ini adalah menjadikan 43PR sebagai konfigurasi
desktop utama, menggantikan konfigurasi desktop lama, tetapi tetap
mempertahankan Arch Linux, file pribadi, aplikasi, dan Cisco Secure
Client.

Backup konfigurasi user:

``` bash
BACKUP="$HOME/dotfiles-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP"
cp -a ~/.config "$BACKUP/config"
cp -a ~/.zshrc "$BACKUP/zshrc" 2>/dev/null || true
cp -a ~/.bashrc "$BACKUP/bashrc" 2>/dev/null || true
echo "Backup tersimpan di: $BACKUP"
```

Backup ini tidak mencadangkan seluruh sistem atau semua data pribadi.
Simpan data penting di lokasi terpisah.

## 8. Jalankan installer 43PR

``` bash
cd ~/Projects/dotfiles
chmod +x install.sh
./install.sh
```

Ikuti prompt yang ditampilkan installer. Installer repository dapat
memperbarui paket, menyiapkan dependensi, memasang konfigurasi, dan
membuat symlink. Baca setiap prompt sebelum menyetujuinya.

**Jangan menjalankan `rm -rf ~/.config` sebagai langkah instalasi
rutin.** Perintah tersebut menghapus seluruh konfigurasi aplikasi user,
bukan hanya konfigurasi Hyprland. Gunakan installer repository dan
backup terlebih dahulu.

Setelah installer selesai:

``` bash
reboot
```

## 9. Verifikasi konfigurasi

``` bash
ls -la ~/.config/hypr
```

Pada instalasi yang telah dilakukan, file berikut terhubung ke
repository:

``` text
~/.config/hypr/hyprland.lua
~/.config/hypr/keybinds.lua
~/.config/hypr/look.lua
~/.config/hypr/monitors.lua
~/.config/hypr/rules.lua
```

Target symlink berada di:

``` text
~/Projects/dotfiles/.config/hypr/
```

Periksa target:

``` bash
readlink -f ~/.config/hypr/hyprland.lua
```

Jangan menganggap `~/.config/hypr/hyprland.conf` sebagai file utama
untuk konfigurasi ini.

## 10. Zsh dan Starship

Periksa shell dan username:

``` bash
echo "$SHELL"
echo "$USER"
```

Pada sistem ini hasilnya:

``` text
/bin/zsh
xkyrage
```

Inisialisasi Starship berada di `~/.zshrc`:

``` bash
eval "$(starship init zsh)"
```

Konfigurasi Starship:

``` bash
cat ~/.config/starship.toml
```

Untuk menampilkan username dan hostname, tambahkan `$username` dan
`$hostname` pada bagian `format`, misalnya:

``` toml
format = """\
$username\
$hostname\
$directory\
$git_branch\
$git_status\
$python\
$nodejs\
$rust\
$cmd_duration\
$line_break\
$character"""
```

Tambahkan modul:

``` toml
[username]
show_always = true
style_user = "bold cyan"
format = "[$user]($style)"

[hostname]
ssh_only = false
style = "bold purple"
format = "[@$hostname]($style) "
```

Muat ulang Zsh:

``` bash
exec zsh
```

# Bagian C --- Penggunaan Desktop

## 11. Shortcut

Shortcut yang pernah digunakan atau diperiksa:

  Shortcut           Fungsi
  ------------------ ---------------------------------------------
  `Super + T`        Membuka Kitty
  `Super + W`        Wallpaper selector (pastikan keybind aktif)
  `Delete`           Sebelumnya dipakai untuk screenshot
  `Shift + Delete`   Sebelumnya dipakai untuk screenshot area

Shortcut dapat berubah jika konfigurasi keybind diedit. Periksa:

``` bash
nano ~/Projects/dotfiles/.config/hypr/keybinds.lua
```

Cari definisi screenshot:

``` bash
grep -nEi 'delete|screenshot|grim|print|screen' ~/Projects/dotfiles/.config/hypr/keybinds.lua
```

Untuk memindahkan screenshot penuh dari Delete ke Print, ubah:

``` lua
local shot_key = "Delete"
```

menjadi:

``` lua
local shot_key = "Print"
```

Simpan lalu reload:

``` bash
hyprctl reload
```

## 12. Wallpaper

Buat folder wallpaper:

``` bash
mkdir -p ~/Pictures/Wallpapers
```

Simpan gambar wallpaper di folder tersebut. Wallpaper selector 43PR
tidak otomatis menyediakan koleksi gambar; tambahkan file wallpaper
sendiri.

Buka selector dengan shortcut yang terpasang (pada setup ini dicoba
dengan `Super + W`).

### Jika wallpaper selector hang

Pada kasus yang ditemui, selector Quickshell kembali normal setelah
cache thumbnail dibersihkan:

``` bash
rm -rf ~/.cache/quickshell/thumbs
```

Kemudian buka selector kembali. Perintah ini menghapus cache thumbnail,
bukan file wallpaper atau konfigurasi.

Jika masih bermasalah:

``` bash
pgrep -a qs
pgrep -a swww
pgrep -a hyprpaper
journalctl --user -b --no-pager | grep -iE 'quickshell|wallpaper|swww|error' | tail -80
```

Jangan menghapus folder konfigurasi Quickshell tanpa diagnosis.

# Bagian D --- Troubleshooting

## 13. Tidak bisa login ke Hyprland atau layar blank

Jika login manager bermasalah, coba pindah ke TTY dengan
`Ctrl + Alt + F2`. Jika layar TTY blank, coba TTY lain atau reboot dan
periksa log dari sesi yang berhasil.

Periksa sesi Wayland:

``` bash
ls /usr/share/wayland-sessions/
```

Pada proses sebelumnya terlihat:

``` text
hyprland.desktop
hyprland-uwsm.desktop
```

Untuk mencoba menjalankan Hyprland langsung dari TTY, perintah yang
pernah dicoba:

``` bash
start-hyprland
```

Jika gagal, ambil log:

``` bash
journalctl -b -p err --no-pager | tail -50
journalctl --user -b -p err --no-pager | tail -50
```

Periksa juga:

``` bash
hyprctl version
hyprctl monitors
hyprctl clients
```

## 14. Quickshell atau panel tidak muncul

``` bash
pgrep -a qs
journalctl --user -b --no-pager | grep -iE 'qs|quickshell|error' | tail -80
```

Dotfiles 43PR yang digunakan memakai Quickshell sebagai shell/panel
desktop. Jangan memasang Waybar hanya karena panel tidak terlihat.

## 15. Kitty tidak menampilkan username

Username berasal dari shell dan prompt, bukan dari Kitty secara
langsung.

``` bash
echo "$SHELL"
echo "$USER"
echo "$PROMPT"
grep -nEi 'prompt|starship|powerlevel|oh-my-zsh|p10k' ~/.zshrc
```

Jika menggunakan Starship, periksa:

``` bash
cat ~/.config/starship.toml
```

Pastikan `$username` dan `$hostname` ada di `format`, serta modul
`[username]` dan `[hostname]` dikonfigurasi. Terapkan dengan:

``` bash
exec zsh
```

## 16. Desktop terasa lambat

Periksa RAM dan proses:

``` bash
free -h
ps aux --sort=-%mem | head -15
```

Periksa GPU:

``` bash
lspci -k | grep -A3 -E 'VGA|Display'
```

Pada pemeriksaan sebelumnya, Firefox menggunakan RAM cukup besar dan
Quickshell juga menggunakan sebagian RAM. Itu hanya snapshot pada saat
pemeriksaan, bukan bukti bahwa satu proses selalu menjadi penyebab lag.

### Mengurangi efek visual Hyprland

File konfigurasi:

``` bash
nano ~/Projects/dotfiles/.config/hypr/look.lua
```

Jika blur dan shadow membebani sistem, bagian `decoration` dapat
disederhanakan:

``` lua
decoration = {
    rounding = 6,
    blur = { enabled = false },
    shadow = { enabled = false },
},
```

Simpan lalu:

``` bash
hyprctl reload
```

Lakukan perubahan satu per satu agar mudah mengetahui perubahan yang
membantu.

## 17. Konfigurasi tidak berubah setelah diedit

Pastikan file yang diedit adalah file sumber yang benar:

``` bash
readlink -f ~/.config/hypr/look.lua
readlink -f ~/.config/hypr/keybinds.lua
```

Periksa nilai konfigurasi:

``` bash
grep -nEi 'blur|shadow|shot_key|shot_area_key' ~/Projects/dotfiles/.config/hypr/*.lua
```

Reload:

``` bash
hyprctl reload
```

Periksa log jika ada error Lua:

``` bash
journalctl --user -b --no-pager | grep -iE 'hypr|lua|error' | tail -80
```

## 18. Cisco Secure Client setelah update Arch

Cisco Secure Client pernah mengalami masalah library ICU setelah update
sistem. Setelah paket ICU diperbarui, GUI `vpnui` kemudian dapat
berjalan. Ini catatan troubleshooting khusus, bukan langkah instalasi
wajib.

Periksa service:

``` bash
systemctl status vpnagentd
```

Jika gagal:

``` bash
journalctl -u vpnagentd -b --no-pager | tail -80
```

Jangan mengunduh library ICU lama secara manual atau membuat symlink
library versi secara sembarangan. Cocokkan versi Cisco Secure Client
dengan library sistem yang tersedia.

# Bagian E --- Perawatan dan Referensi

## 19. Update sistem

``` bash
sudo pacman -Syu
```

Jika menggunakan AUR helper seperti `yay`:

``` bash
yay -Syu
```

## 20. Backup konfigurasi

``` bash
BACKUP="$HOME/config-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP"
cp -a ~/.config "$BACKUP/config"
cp -a ~/.zshrc "$BACKUP/zshrc" 2>/dev/null || true
echo "$BACKUP"
```

Simpan juga perubahan di repository:

``` bash
cd ~/Projects/dotfiles
git status
```

Jangan menjalankan `git reset --hard` atau menghapus repository jika
perubahan lokal ingin dipertahankan.

## 21. Perintah diagnostik ringkas

``` bash
# Informasi sistem
uname -a
lscpu
free -h

# Hyprland
hyprctl version
hyprctl monitors
hyprctl clients

# Proses desktop
pgrep -a Hyprland
pgrep -a qs
pgrep -a waybar

# Symlink konfigurasi
ls -la ~/.config/hypr
readlink -f ~/.config/hypr/hyprland.lua

# Error boot dan sesi user
journalctl -b -p err --no-pager | tail -50
journalctl --user -b -p err --no-pager | tail -50
```

Saat meminta bantuan, sertakan perintah yang dijalankan, pesan error,
dan apakah seluruh desktop freeze atau hanya satu aplikasi.

## 22. Referensi

-   Arch Linux: https://archlinux.org/
-   ArchWiki: https://wiki.archlinux.org/
-   Archinstall: https://wiki.archlinux.org/title/Archinstall
-   Hyprland: https://hypr.land/
-   43PR Dotfiles: https://github.com/43PR/dotfiles
-   Starship: https://starship.rs/
-   Quickshell: https://quickshell.org/

------------------------------------------------------------------------

**Akhir panduan.**
