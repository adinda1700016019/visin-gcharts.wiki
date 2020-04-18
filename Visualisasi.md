## Data Penjualan Berdasarkan Region
Algoritma Konversi
Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:
1. Buatlah variabel array C.
2. Lakukan perulangan untuk setiap data.
3. Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
4. Jika terdapat region yang sama dalam C maka jumlahkan unit.
5. Algoritma diatas kita konversi dalam PHP:

![controller3](https://user-images.githubusercontent.com/55944547/79632404-761bdd00-8191-11ea-82cd-6f2ff65ac12a.PNG)

akses melalui browser ke alamat localhost/visin-gcharts.

![Tampilan4](https://user-images.githubusercontent.com/55944547/79632426-a794a880-8191-11ea-8068-0b0448a8c8c0.PNG)

Sekarang kita perlu untuk mengkonversi data tersebut agar sesuai. Lakukan prosedur konversi sehingga fungsi `region()` menjadi seperti kode berikut:

![controller4](https://user-images.githubusercontent.com/55944547/79632455-d90d7400-8191-11ea-9f35-b86d06c3e2cc.PNG)

akses melalui browser ke alamat localhost/visin-gcharts.

![Tampilan5](https://user-images.githubusercontent.com/55944547/79632503-4a4d2700-8192-11ea-8686-5e5ab44e0308.PNG)

### Visualisasi
Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan Google Charts. Pertama, pastikan kode pada file controllers/Visin.php adalah seperti berikut:

![controller5](https://user-images.githubusercontent.com/55944547/79633492-82efff00-8198-11ea-9c09-e6a9b921a52b.PNG)

Update file *application/views/visin.php*

![view3](https://user-images.githubusercontent.com/55944547/79633939-2ab9fc80-819a-11ea-9100-93481d54b31a.PNG)

akses melalui browser ke alamat localhost/visin-gcharts.

![tampilan6](https://user-images.githubusercontent.com/55944547/79633959-43c2ad80-819a-11ea-8e9f-a5f12cbbc43c.PNG)

## Data Penjualan Berdasarkan Sales
update file *controllers/visin.php*. `Update function index()` :

![controller5 index sales](https://user-images.githubusercontent.com/55944547/79634309-46be9d80-819c-11ea-9b23-da29439e4e06.PNG)

Tambahkan  `function sales($data)` pada file file *controllers/Visin.php*

![controller6 func sales](https://user-images.githubusercontent.com/55944547/79634360-88e7df00-819c-11ea-8b4f-a680ff4557a9.PNG)

Update file *application/views/visin.php*

![view4 var sales](https://user-images.githubusercontent.com/55944547/79634393-a61cad80-819c-11ea-8765-b67f23958891.PNG)

akses melalui browser ke alamat localhost/visin-gcharts.

![tampilan7](https://user-images.githubusercontent.com/55944547/79634413-b765ba00-819c-11ea-9788-791c7d2c4c36.PNG)

## Data Penjualan Berdasarkan Produk
update file *controllers/visin.php*. `Update function index()` :

![controller7 index produk](https://user-images.githubusercontent.com/55944547/79634738-03b1f980-819f-11ea-8a9d-1a20e82bbf8d.PNG)

Tambahkan  `function produk($data)` pada file file *controllers/visin.php*

![controller8 func produk](https://user-images.githubusercontent.com/55944547/79634745-13c9d900-819f-11ea-90d6-d44fce2d3a84.PNG)

Update file *application/views/visin.php*

![view5 var produk](https://user-images.githubusercontent.com/55944547/79634756-1fb59b00-819f-11ea-9cdf-909b87ecbd3f.PNG)

akses melalui browser ke alamat localhost/visin-gcharts. 

![tampilan8](https://user-images.githubusercontent.com/55944547/79634764-30661100-819f-11ea-8bdd-5b59c93d467c.PNG)


## Data Penjualan Berdasarkan Bulan dalam suatu Tahun
update file *controllers/visin.php*. `Update function index()` :

![controller9 index bulanan](https://user-images.githubusercontent.com/55944547/79637291-b9d20f00-81b0-11ea-9117-0a080e5a8159.PNG)

Tambahkan  `function bulanan($data)` pada file file *controllers/visin.php*

![controller10 func bulanan1](https://user-images.githubusercontent.com/55944547/79637301-d2422980-81b0-11ea-90ec-ffca86dbcf65.PNG)
![controller10 func bulanan2](https://user-images.githubusercontent.com/55944547/79637304-d5d5b080-81b0-11ea-9d6e-614c15a58f23.PNG)

Update file *application/views/visin.php*

![view5 var bulanan](https://user-images.githubusercontent.com/55944547/79637310-ed149e00-81b0-11ea-8c31-36a907c09d10.PNG)

akses melalui browser ke alamat localhost/visin-gcharts. 

![tampilan9](https://user-images.githubusercontent.com/55944547/79637315-fc93e700-81b0-11ea-9fcc-2f2bb54955de.PNG)


## Data Pemasukan Bulanan seluruh Toko 
update file *controllers/visin.php*. `Update function index()` :

![controller11 index pendapatan](https://user-images.githubusercontent.com/55944547/79637620-8fce1c00-81b3-11ea-83c4-d55b664616d7.PNG)

Tambahkan  `function pendapatan($data)` pada file file *controllers/visin.php*

![controller12 func pendapatan1](https://user-images.githubusercontent.com/55944547/79637663-e0de1000-81b3-11ea-991a-bf9960dbc250.PNG)

![controller12 func pendapatan2](https://user-images.githubusercontent.com/55944547/79637567-2b12c180-81b3-11ea-8a4d-cc51dd81059a.PNG)

Update file *application/views/visin.php*

![view6 var pendapatan](https://user-images.githubusercontent.com/55944547/79637441-3e715d00-81b2-11ea-9124-3d7bf2f4ec29.PNG)
![view6 var pendapatan2](https://user-images.githubusercontent.com/55944547/79637444-4204e400-81b2-11ea-9d28-80471f70a6f3.PNG)

akses melalui browser ke alamat localhost/visin-gcharts. 

![tampilan10](https://user-images.githubusercontent.com/55944547/79637530-e1c27200-81b2-11ea-852c-570f271900db.PNG)


## Data Pemasukan Bulanan berdasarkan Wilayah
update file *controllers/visin.php*. `Update function index()` :

![controller index pemreg](https://user-images.githubusercontent.com/55944547/79637827-c6f0fd00-81b4-11ea-9253-5eb6b282fb79.PNG)

Tambahkan  `function region_pemasukan($data)` pada file file *controllers/visin.php*

![controller func pemreg](https://user-images.githubusercontent.com/55944547/79637916-3c5ccd80-81b5-11ea-817e-f033180a73f2.PNG)

Update file *application/views/visin.php*

![view pemreg](https://user-images.githubusercontent.com/55944547/79637836-d3755580-81b4-11ea-8748-3fba85acce7f.PNG)
![view pemreg2](https://user-images.githubusercontent.com/55944547/79637837-d5d7af80-81b4-11ea-9c81-933f78c8dbc1.PNG)

akses melalui browser ke alamat localhost/visin-gcharts. 

![tampilan 11](https://user-images.githubusercontent.com/55944547/79637860-f273e780-81b4-11ea-8df4-d983108efc55.PNG)


## Data Persentase Penghasilan berdasarkan Produk
update file *controllers/visin.php*. `Update function index()` :

![controller index totbia](https://user-images.githubusercontent.com/55944547/79638535-6fed2700-81b8-11ea-9a34-2807b84c4770.PNG)

Tambahkan  `function total_biaya($data)` pada file file *controllers/visin.php*

![controller func totbia](https://user-images.githubusercontent.com/55944547/79638533-6f549080-81b8-11ea-9457-8a87b6294a7c.PNG)

Update file *application/views/visin.php*

![view totbia](https://user-images.githubusercontent.com/55944547/79638537-71b6ea80-81b8-11ea-9d19-d8f29ac95b40.PNG)

![view totbia2](https://user-images.githubusercontent.com/55944547/79638532-6cf23680-81b8-11ea-82d7-a6ea62e3ab5d.PNG)

akses melalui browser ke alamat localhost/visin-gcharts. 

![tampilan12](https://user-images.githubusercontent.com/55944547/79638536-711e5400-81b8-11ea-883d-560cf46687ae.PNG)


## Total Pemasukan Oleh Sales
update file *controllers/visin.php*. `Update function index()` :

![controller index mas](https://user-images.githubusercontent.com/55944547/79638647-31a43780-81b9-11ea-9f98-5e85164eb0a1.PNG)

Tambahkan  `function mas_sales($data)` pada file file *controllers/visin.php*

![controller func mas](https://user-images.githubusercontent.com/55944547/79638645-310ba100-81b9-11ea-94f9-165d8c999460.PNG)

Update file *application/views/visin.php*

![view mas 1](https://user-images.githubusercontent.com/55944547/79638641-2d781a00-81b9-11ea-97ee-09fca4e4690c.PNG)

![view mas 2](https://user-images.githubusercontent.com/55944547/79638643-30730a80-81b9-11ea-9d12-3a8485223b1d.PNG)

akses melalui browser ke alamat localhost/visin-gcharts. 

![tampilan13](https://user-images.githubusercontent.com/55944547/79638650-336dfb00-81b9-11ea-9031-7d8688b08b2e.PNG)