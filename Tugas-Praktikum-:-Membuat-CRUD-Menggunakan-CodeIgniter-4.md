Nama : David Edy Kuncoro 

NIM  : 1800016058

Kelas Teori : C

Kelas Praktikum : E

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

# Database

Setelah tabel dibuat, isi database tersebut seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87270094-4adb2c80-c4f9-11ea-960b-2c1b2041fa67.png)

Terakhir isi nama database dan username database di file database.php, seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87270263-d2c13680-c4f9-11ea-8914-14470fda10b9.png)

# Read

Pertama buat file M_siswa.php dalam folder Models. Seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266405-680afd80-c4ef-11ea-93b3-d13660f097be.png)

Kemudian tambahkan code seperti berikut ini dalam file M_siswa.php ,seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266414-6e00de80-c4ef-11ea-8c1b-0a41e182c30b.png)

Lengkapi code pada bagian controllers, hingga seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266423-72c59280-c4ef-11ea-9dba-f3c39dd57bd1.png)

Kemudian tambahkanlah kode untuk membuat tabel pada bagian index.php , seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266436-778a4680-c4ef-11ea-9ae0-c8dd0be6313f.png)

Kemudian secara otomatis akan membaca data yang berada di dalam database, seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87266440-7ce79100-c4ef-11ea-8b19-551d922b3492.png)

# Bagian Create : 

Buat button tambah seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87266478-97216f00-c4ef-11ea-8661-fccbfc315210.png)

Kemudian tambahkan code seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87266491-9e487d00-c4ef-11ea-82f7-db956a247d81.png)

![image](https://user-images.githubusercontent.com/62317435/87266496-a30d3100-c4ef-11ea-888b-fac05a6f15fc.png)

Lengkapi code pada bagian controllers, hingga seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266504-a6a0b800-c4ef-11ea-81b8-9595459c11dc.png)

Buat fungsi tambah pada controllers seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266509-aaccd580-c4ef-11ea-86c6-905af514cff6.png)

Buat fungsi tambah pada file M_siswa.php  seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266518-b02a2000-c4ef-11ea-97fd-c4f7512dade1.png)

Lalu buka lagi http://localhost/crud_ci4/public/ . Akan muncul tampilan seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266529-b4eed400-c4ef-11ea-8cdc-00a3c5c05d28.png)

Klik button Tambah data, akan muncul tampilan seperti berikut. Isi data lalu simpan. 

![image](https://user-images.githubusercontent.com/62317435/87266568-ca63fe00-c4ef-11ea-87e7-65cc671e40b1.png)

Kemudian akan secara otomatis menambah data di bagian tampilan awal seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266572-cf28b200-c4ef-11ea-97b4-111fcfefb6d5.png)

# Tambahan menggunakan flash data

Lengkapi code berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266787-45c5af80-c4f0-11ea-83ae-85589a9e7cc6.png)

Kemudian tambahkan code pada bagian Views/home/index.php seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266802-4bbb9080-c4f0-11ea-8fb4-321d9e832520.png)

Kemudian tambah data, isi data dan simpan data seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87266811-5118db00-c4f0-11ea-8a8b-124ecec52d1f.png)

Ketika data tersimpan maka secara otomatis akan muncul flashdata seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266821-583fe900-c4f0-11ea-9034-27715ea85417.png)

# DELETE ( CRUD )

Kemudian tambahkan code seperti digambar berikut ini ( *note = titik warna hijau ) : 

![image](https://user-images.githubusercontent.com/62317435/87266645-f5e6e880-c4ef-11ea-941c-099a03fba6b1.png)

Kemudian cek http://localhost/crud_ci4/public/ , nanti akan muncul ikon sampah seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266661-fed7ba00-c4ef-11ea-979d-9ed598535ea8.png)

Kemudian tambahkan code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266669-04350480-c4f0-11ea-8733-3b85f523c771.png)

Lalu buat fungsi controller untuk delete, codenya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266679-07c88b80-c4f0-11ea-86e0-91e103a71809.png)

Buat fungsi delete pada M_siswa.php seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87266682-0bf4a900-c4f0-11ea-994e-141ba3ca1316.png)

Begini untuk tampilannya : 

![image](https://user-images.githubusercontent.com/62317435/87266711-1ca51f00-c4f0-11ea-9dce-fc3910a38f32.png)

Jika diklik icon hapus maka secara otomatis muncul tampilan seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87266714-2169d300-c4f0-11ea-967e-6d7fe56bbe56.png)

# Update ( CRUD )

Tambahkan code seperti berikut ini ( *note : line 47 dan 48 ) :

![image](https://user-images.githubusercontent.com/62317435/87267515-1ca61e80-c4f2-11ea-80f0-d22815bdbca8.png)

Kemudian tambahkan code seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87267521-22036900-c4f2-11ea-83d2-c525fcaf4694.png)

![image](https://user-images.githubusercontent.com/62317435/87267533-2891e080-c4f2-11ea-9367-1fcc48cef259.png)

Setelah itu kita download JQuery, untuk linknya sudah diberi diawal tadi. Disini saya menggunakan JQuery versi 3.4.1 seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/87267539-2d569480-c4f2-11ea-892d-59675e745d5e.png)

Salin linknya kemudian paste di tab baru. Kemudian setelah muncul klik kanan kemudian pilih save as, simpan file di folder Public/asssets/js. Seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87267544-334c7580-c4f2-11ea-842f-27f3bcdb9943.png)

![image](https://user-images.githubusercontent.com/62317435/87267605-56772500-c4f2-11ea-8b92-73e65e74b0ac.png)

Setelah itu cek filenya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87267619-5d9e3300-c4f2-11ea-894d-2103b1c1b136.png)

Buka file v_footer.php kemudian tambahkan “assets/” seperti berikut ini ( *note : tambahkan pada yang di beri tanda hijau ) : 

![image](https://user-images.githubusercontent.com/62317435/87267627-6262e700-c4f2-11ea-8117-7bfddd89b899.png)

Setelah itu buat file baru dengan nama script.js dan tambahkanlah code berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87267634-67279b00-c4f2-11ea-83d8-276105ea0c36.png)

Buat fungsi update pada controllers seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87267638-6b53b880-c4f2-11ea-881e-eb358289f8d9.png)

Buat fungsi Update pada file M_siswa.php seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87267644-70b10300-c4f2-11ea-929a-51eaeeb999c1.png)

Kemudian untuk tampilannya akan berubah menjadi seperti berikut ini. Disebelah icon delete terdapat icon untuk mengupdate data ( berwarna kuning ) : 

![image](https://user-images.githubusercontent.com/62317435/87267649-76a6e400-c4f2-11ea-879c-82c982ea78ab.png)

Setelah icon update data diklik maka akan seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/87267665-7eff1f00-c4f2-11ea-8eb2-079734526cf2.png)

## Controllers dan Model 

Code Controllers secara lengkap =

![image](https://user-images.githubusercontent.com/62317435/87265588-59234b80-c4ed-11ea-9ebe-448a15674eb7.png)

![image](https://user-images.githubusercontent.com/62317435/87265595-5fb1c300-c4ed-11ea-9b01-37aa44abdab7.png)

![image](https://user-images.githubusercontent.com/62317435/87265603-64767700-c4ed-11ea-9c16-1a7ceefa59bb.png)

Code M_Siswa secara lengkap = 

![image](https://user-images.githubusercontent.com/62317435/87265609-693b2b00-c4ed-11ea-83c5-e797bf5cbf8b.png)

## Hasil CRUD : 

![image](https://user-images.githubusercontent.com/62317435/87267748-b7066200-c4f2-11ea-9b74-92392ac2e5b9.png)

![image](https://user-images.githubusercontent.com/62317435/87267753-ba99e900-c4f2-11ea-8a53-7237d6fe3f46.png)

![image](https://user-images.githubusercontent.com/62317435/87267763-c2598d80-c4f2-11ea-9502-ccd4902a6ce7.png)

![image](https://user-images.githubusercontent.com/62317435/87267770-c71e4180-c4f2-11ea-8051-d929765df84a.png)

Kita Menggabungkan tugas kemarin ( Login Form ) dengan Crud. Dimana jika berhasil login maka secara otomatis laman akan masuk kedalam 

file CRUD seperti berikut ini

![image](https://user-images.githubusercontent.com/62317435/87267785-cc7b8c00-c4f2-11ea-8d67-213f70c404e0.png)

![image](https://user-images.githubusercontent.com/62317435/87267792-d00f1300-c4f2-11ea-9ae9-864b23f9ad6c.png)


### Sekian Terima Kasih 