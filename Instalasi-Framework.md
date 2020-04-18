Kita akan mulai dengan melakukan instalasi pada framework yang di gunakan : 

## Instalasi Codeigniter
1. Unduh file master Codeigniter v3.1.11
2. Extrak file CI dan letakkan folder CI pada folder *htdocs* Xampp. 
   Nama folder yang kita gunakan adalah visin-gcharts.
3. Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat *localhost/visin-gcharts*.

## Instalasi UIKIT
1. Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.4.0 
2. Simpan folder CSS dan JS dari Uikit kedalam folder *vendor/uikit/*.
3. Buka file *application/config/autoload.php* dan cari baris kode `$autoload['helper']=array()`. 
   Update menjadi `$autoload['helper']=array('url')` agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi 
   seperti *base_url()*.

![autoload](https://user-images.githubusercontent.com/55944547/79632056-7a46fb00-818f-11ea-9418-680759bcac3c.PNG)

4. Buat file *application/views/visin.php* dan isi dengan kode berikut;

![view1](https://user-images.githubusercontent.com/55944547/79631387-aeb8b800-818b-11ea-902f-e54848c918e6.PNG)

5. Buat file *application/controllers/Visin.php* dan isi dengan kode dibawah ini. Fungsi `$this->load->view('visin');` akan menampilkan view ke file *views/visin.php*.

![controller1](https://user-images.githubusercontent.com/55944547/79631372-947eda00-818b-11ea-89e4-a0a5616697d5.PNG)

6. Update file *application/config/routes.php.* cari kode `$route['default_controller'] = 'welcome';` dan ganti menjadi `$route['default_controller'] = 'visin';`. Ini akan membuat default controller mengarah ke file Visin.php sehingga saat diakses melalui browser *localhost/visin-gcharts* maka akan langsung mengarah ke halaman visin.

7. akses melalui browser ke alamat *localhost/visin-gcharts*.

![tampilan1](https://user-images.githubusercontent.com/55944547/79631593-ebd17a00-818c-11ea-8749-ce09e09d72fa.PNG)


## Instalasi Gchart
1. Update file *application/views/visin.php*. Tambahkan librari Javascript pada elemen `head` :

![Instalasi Gcharts view](https://user-images.githubusercontent.com/55944547/79631697-8f228f00-818d-11ea-9956-5c7623d00b68.PNG)

2. Buat contoh grafik seperti berikut ini untuk memeriksa apakah librari sudah berhasil diintegrasikan kedalam Codeigniter. Lalu Update file *application/views/visin.php*

![Instalasi Gcharts view2](https://user-images.githubusercontent.com/55944547/79631814-d9a40b80-818d-11ea-8aac-68eb129146e0.PNG)

3. akses melalui browser ke alamat *localhost/visin-gcharts*.

![Tampilan2](https://user-images.githubusercontent.com/55944547/79631832-09531380-818e-11ea-88f2-23caa5d666fe.PNG)