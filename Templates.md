Nama : David Edy Kuncoro 

NIM  : 1800016058

### Tugas Praktikum Teknologi WEB Lanjut..

Sebelum masuk dalam langkah-langkah pembuatan CRUD dalam CodeIgniter 4

Hal-hal yang dibutuhkan yaitu : 

1. CodeIgniter 4

2. Template ( SB ADMIN 2. Link download =  https://startbootstrap.com/previews/sb-admin-2/ )

3. JQuerry ( Link Download JQuery = https://cdnjs.com/libraries/jquery )


# Kustomisasi template 

Setelah mendownload template dari halam website SB Admin2, kemudian cari file tersebut seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87363778-166c7c80-c59c-11ea-9cf6-2e5edb7678a4.png)

Extract file tersebut seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87363785-1a989a00-c59c-11ea-9f0e-7076acef3f77.png)

Setelah selesai diextract rename nama folder menjadi assets, seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87363807-297f4c80-c59c-11ea-9a92-ae2e916bac78.png)

Kemudian copy folder tersebut ke dalam folder crud_ci4/public seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87363793-1ff5e480-c59c-11ea-9391-d9821195ad0f.png)

Pertama buat terlebih dahulu folder templates, dan buat juga file v_footer.php , v_head.php , v_header.php , v_sidebar.php dan v_topbar.php. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87265868-08602280-c4ee-11ea-9342-004fa38d4b5a.png)

![image](https://user-images.githubusercontent.com/62317435/87265901-1c0b8900-c4ee-11ea-849e-4d362283783f.png)

![image](https://user-images.githubusercontent.com/62317435/87265922-2463c400-c4ee-11ea-8581-12c13ad480a5.png)

Kemudian buka file blank.html (tampilan template di folder public), seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87265928-29287800-c4ee-11ea-8842-31e201059221.png)

Copy file bagian header seperti berikut ini, lalu paste kedalam file v_header.php seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87265934-2c236880-c4ee-11ea-8d8b-38c45ec27f7b.png)

![image](https://user-images.githubusercontent.com/62317435/87265944-304f8600-c4ee-11ea-8378-5df41c4dafa2.png)

Lalu copy juga bagian sidebar sampai habis, dan paste kedalam file v_sidebar.php seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87265949-35acd080-c4ee-11ea-9782-f261f613fa4a.png)

![image](https://user-images.githubusercontent.com/62317435/87265958-3b0a1b00-c4ee-11ea-99ea-9a5e78834e95.png)

![image](https://user-images.githubusercontent.com/62317435/87265966-3fcecf00-c4ee-11ea-9831-f2cbf11ed613.png)

Copy bagian topbar, dan paste kedalam file v_topbar.php seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87265991-4d845480-c4ee-11ea-8fc5-6c5556817113.png)

![image](https://user-images.githubusercontent.com/62317435/87266008-55dc8f80-c4ee-11ea-9a23-e28496b5087d.png)

![image](https://user-images.githubusercontent.com/62317435/87266106-a05e0c00-c4ee-11ea-8215-4dda2ab45bcf.png)

Dan yang terakhir copy bagian footer, lalu paste kedalam file v_footer.php seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266115-a48a2980-c4ee-11ea-9fcc-44211a3527f7.png)

![image](https://user-images.githubusercontent.com/62317435/87266122-a94edd80-c4ee-11ea-9450-ea5ca333ee08.png)

![image](https://user-images.githubusercontent.com/62317435/87266131-ae139180-c4ee-11ea-9d1d-500df3457047.png)

Membuat folder home dalam folder views, disini tujuan dibuat folder home yaitu untuk menempatkan file index.php yang akan jadi tampilan utama di dalam folder home. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87266135-b23faf00-c4ee-11ea-99ef-12b31d3e8f66.png)

Setelah itu buat file index.php seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266140-b66bcc80-c4ee-11ea-920a-f18614067952.png)

Copy file yang tersisa dalam blank.html dan paste ke dalam file index.php yang berada di dalam folder home, seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266150-ba97ea00-c4ee-11ea-80cf-f02f2f768665.png)

![image](https://user-images.githubusercontent.com/62317435/87266176-d13e4100-c4ee-11ea-8259-6b3e9abb26c7.png)

Membuat Controllers tampilan utama menjadi file index.php yang berada di dalam folder Views/home. Codenya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266187-d69b8b80-c4ee-11ea-945f-7f89f5658a20.png)

Kemudian menambahkan code “assets/” pada file v_header.php seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266200-df8c5d00-c4ee-11ea-889b-78e7cc527156.png)

Kemudian menambahkan file v_header kedalam Controllers tampilan utama. Seperti berikut ini:

![image](https://user-images.githubusercontent.com/62317435/87266206-e4511100-c4ee-11ea-806a-3d9972384ca8.png)

Tambahkan juga code “assets/” pada file v_footer.php seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266212-e9ae5b80-c4ee-11ea-89b0-ca667818bcc2.png)

Kemudian menambahkan file v_footer , v_sidebar , dan v_topbar kedalam Controllers tampilan utama. Seperti berikut ini:

![image](https://user-images.githubusercontent.com/62317435/87266224-ee730f80-c4ee-11ea-9a88-09fb1d769503.png)

Kemudian menambahkan judul, yaitu dengan code “$data” seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266237-faf76800-c4ee-11ea-8ab4-c438980cb13c.png)

Kemudian menambahkan code “<? = $judul; ?>” pada title seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266247-0054b280-c4ef-11ea-847d-556b6a1c060a.png)

Kemudian menambahkan code “<? = $judul; ?>” pada title seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266288-13678280-c4ef-11ea-853d-5898c0118b0b.png)

Maka tampilannya akan menjadi Seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266308-224e3500-c4ef-11ea-91de-396ddd28bd24.png)
