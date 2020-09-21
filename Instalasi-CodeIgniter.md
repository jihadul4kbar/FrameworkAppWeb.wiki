CodeIgniter4 dapat diinstal dalam beberapa cara yeng berbeda yakni Secara manual, menggunakan [Composer](https://getcomposer.org/), atau menggunakan [Git](https://git-scm.com/). Mana yang tepat untuk Anda?

Jika Anda ingin menginstal "Download & Jalankan" sederhana Seperti CodeIgniter3 yang sudah dikenal.

Jika Anda berencana untuk menambahkan paket pihak ketiga ke proyek Anda, atau ingin terus memperbarui CodeIgniter dengan mudah, kami merekomendasikan menginstalasi dengan menggunakan [Composer](https://getcomposer.org/).

## Instalasi Manual

Repositori framework CodeIgniter 4 menyimpan versi framework yang dirilis. Ini ditujukan untuk pengembang yang tidak ingin menggunakan Composer.
Kembangkan aplikasi Anda di dalam folder `app`, dan folder `public` akan menjadi root dokumen publik Anda. Jangan ubah apa pun di dalam folder `system`!

Catatan: Ini adalah teknik instalasi yang paling mirip dengan yang dijelaskan untuk CodeIgniter 3.

## Instalasi dengan  Composer 

Untuk menginstal CodeIngiter menggunakan Composer terlebih dahulu anda harus menginstal composer pada sistem oprasi yang anda gunakan.

### Instalasi Composer pada Sistem Oprasi Windows 

Tahapannya Adalah :
1. Download composer pada website resminya dengan link berikut [https://getcomposer.org/download/](https://getcomposer.org/download/)
2. Jalankan Composer-Setup.exe - dan ikuti instruksi instalasinya hingga selesai.
3. Buka CMD pada windows dan ketik perintah composer -V untuk melihat versi composer yang terinstall

### Instalasi Composer pada Sistem Oprasi Linux

Tahapannya adalah :
1. Buka terminal dan ketik perintah berikut 
- `php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`
- `php -r "if (hash_file('sha384', 'composer-setup.php') === '795f976fe0ebd8b75f26a6dd68f78fd3453ce79f32ecb33e7fd087d39bfeb978342fb73ac986cd4f54edd0dc902601dc') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"`
- `php composer-setup.php`
- `php -r "unlink('composer-setup.php');"`

Dua teknik pertama menjelaskan pembuatan proyek kerangka menggunakan CodeIgniter4, yang akan Anda gunakan sebagai basis untuk aplikasi web baru. Teknik ketiga yang dijelaskan di bawah memungkinkan Anda menambahkan CodeIgniter4 ke aplikasi web yang ada,

Catatan: jika Anda menggunakan repositori Git untuk menyimpan kode Anda, atau untuk berkolaborasi dengan orang lain, folder vendor biasanya akan "diabaikan git". Dalam kasus seperti itu, Anda perlu melakukan pembaruan komposer saat Anda menggandakan repositori ke sistem baru.