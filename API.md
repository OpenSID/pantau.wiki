RESTful API SERVER - PANTAU OPENSID
A. API PELANGGAN PREMIUM

Data Seluruh Pelanggan Premium (Akses Admin)
https://pantau.opensid.my.id/index.php/api/pelanggan/admin?token={TOKEN-ADMIN}

Data Pelanggan Premium Berdasarkan ID Pelanggan (Akses Admin)
https://pantau.opensid.my.id/index.php/api/pelanggan/admincs?token={TOKEN-ADMIN}&id={ID-PELANGGAN}

Data Pelanggan Premium Yg Bisa Dilihat Pelanggan (Akses Pelanggan)
https://pantau.opensid.my.id/index.php/api/pelanggan/customer?token={TOKEN-PELANGGAN}

B. API PENGGUNA

Data Seluruh Pengguna (Akses Admin)
https://pantau.opensid.my.id/index.php/api/user/admin?token={TOKEN-ADMIN}

Data Pengguna Berdasarkan ID Pengguna (Akses Admin)
https://pantau.opensid.my.id/index.php/api/user/admincs?token={TOKEN-ADMIN}&id={ID-PENGGUNA}

C. API KODE WILAYAH (Akses Publik)

Data Seluruh Kode Wilayah
https://pantau.opensid.my.id/index.php/api/wilayah/all?token={TOKEN-ADMIN}

Data Kode Wilayah Berdasarkan Nama Provinsi
https://pantau.opensid.my.id/index.php/api/wilayah/namaprov?nama={NAMA-PROVINSI}&token={TOKEN-PENGGUNA}

Data Kode Wilayah Berdasarkan Kode Provinsi
https://pantau.opensid.my.id/index.php/api/wilayah/kodeprov?kode={KODE-PROVINSI}&token={TOKEN-PENGGUNA}

Data Kode Wilayah Berdasarkan Nama Kabupaten
https://pantau.opensid.my.id/index.php/api/wilayah/namakab?nama={NAMA-KABUPATEN}&token={TOKEN-PENGGUNA}

Data Kode Wilayah Berdasarkan Kode Kabupaten
https://pantau.opensid.my.id/index.php/api/wilayah/kodekab?kode={KODE-KABUPATEN}&token={TOKEN-PENGGUNA}

Data Kode Wilayah Berdasarkan Nama Kecamatan
https://pantau.opensid.my.id/index.php/api/wilayah/namakec?nama={NAMA-KECAMATAN}&token={TOKEN-PENGGUNA}

Data Kode Wilayah Berdasarkan Kode Kecamatan
https://pantau.opensid.my.id/index.php/api/wilayah/kodekec?kode={KODE-KECAMATAN}&token={TOKEN-PENGGUNA}

Data Kode Wilayah Berdasarkan Nama Desa
https://pantau.opensid.my.id/index.php/api/wilayah/namadesa?nama={NAMA-DESA}&token={TOKEN-PENGGUNA}

Data Kode Wilayah Berdasarkan Kode Desa
https://pantau.opensid.my.id/index.php/api/wilayah/kodedesa?kode={KODE-DESA}&token={TOKEN-PENGGUNA}

TESTING RESPONSE API SERVER :
Menggunakan aplikasi POSTMAN https://www.postman.com/downloads/

* Metode Request : GET
* KEY dan VALUE dientry ke PARAMS
KEY = token, id, nama, kode
VALUE = TOKEN ADMIN, TOKEN PENGGUNA, ID PELANGGAN, ID PENGGUNA, NAMA dan KODE PROVINSI / KABUPATEN / KECAMATAN / DESA

postman
[[https://user-images.githubusercontent.com/10391199/96697511-3343f780-13b6-11eb-8237-3ba0305f53ed.PNG]]