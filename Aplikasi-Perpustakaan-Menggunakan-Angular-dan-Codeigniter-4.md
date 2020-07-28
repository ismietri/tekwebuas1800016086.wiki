## NAMA : ISMIE TRI OKTAVIANI
## NIM : 1800016086
## KELAS TEORI : B

## FrontEnd
1. Buat project baru pada lokal komputer D: dengan mengetik ng new uastekweb, kemudian pilih Stylesheet CSS. Tunggu sampai proses selesai.

![1](https://user-images.githubusercontent.com/62318609/88603246-961b4080-d09e-11ea-982a-44f3438b0eec.JPG)

![2](https://user-images.githubusercontent.com/62318609/88603247-96b3d700-d09e-11ea-85c2-06fc26418a58.JPG)

2. Kemudian masuk ke folder project yang telah dibuat dengan mengetik cd uastekweb. Untuk menjalankan aplikasinya dengan menggunakan perintah ng serve . Saat menjalankan aplikasi, command prompt tidak boleh ditutup.

![3](https://user-images.githubusercontent.com/62318609/88603249-974c6d80-d09e-11ea-9b7e-f258074303ab.JPG)

![4](https://user-images.githubusercontent.com/62318609/88603252-97e50400-d09e-11ea-86fa-d9ec03078afb.JPG)

3. Buka kembali Command Prompt untuk membuat Component baru untuk membuat desain login dan perpustakaan dengan perintah ng g c login. Kemudian secara otomatis file-file yang dibutuhkan akan muncul. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Lakukan hal yang sama untuk perpustakaan.

![5](https://user-images.githubusercontent.com/62318609/88603255-987d9a80-d09e-11ea-82c5-a9200bf141e4.JPG)

4. Buka command prompt baru, kemudian untuk mengintegrasikan Material Desain kedalam project Angular dengan menggunakan perintah ng add @angular/material. Material Desain akan memberikan pilihan untuk tema yang digunakan. Material Desain memberikan 4 pilihan tema yang dapat kita pilih.

![6](https://user-images.githubusercontent.com/62318609/88603260-99aec780-d09e-11ea-8c93-4d288a5c7d55.JPG)

5. Buka teks editor, kemudian buat folder material di dalam folder app, lalu di folder material tersebut buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material angular

![7](https://user-images.githubusercontent.com/62318609/88603264-9adff480-d09e-11ea-9df1-6dbcc83c1e3e.JPG)

![8](https://user-images.githubusercontent.com/62318609/88603268-9ca9b800-d09e-11ea-809c-e4a3aaf06a7b.JPG)

6. Buka app.module.ts dan tambahkan module material desain yang sudah dibuat.

![9](https://user-images.githubusercontent.com/62318609/88603270-9d424e80-d09e-11ea-8531-cd88a0db9e88.JPG)

7. Mengatur routing untuk memudahkan navigasi antar halaman. Buka app-routing.module.ts kemudian import LoginComponent dan PerpustakaanComponent.

![10](https://user-images.githubusercontent.com/62318609/88603275-9f0c1200-d09e-11ea-8682-38804d360b50.JPG)

8. Membuat desain halaman utama dengan membuka file app.component.html, kemudian hapus semua kode yang ada lalu tambahkan sebuah toolbar.

![11](https://user-images.githubusercontent.com/62318609/88603278-a03d3f00-d09e-11ea-83c1-e22c30dc0c6d.JPG)

9. Buka file login.component.html untuk membuat tampilan login, ketikan kode seperti pada gambar.

![12](https://user-images.githubusercontent.com/62318609/88603279-a0d5d580-d09e-11ea-9b2c-07730399fe59.JPG)

10. Buka file login.component.css , kemudian tambahkan perintah seperti gambar untuk mengatur tampilan login.

![13](https://user-images.githubusercontent.com/62318609/88603281-a29f9900-d09e-11ea-8b16-113f116a71b5.JPG)

11. Buka file app.module.ts, kemudian import form module, agar bisa memproses inputan pada form.

![14](https://user-images.githubusercontent.com/62318609/88603282-a3382f80-d09e-11ea-99a6-891c3d746f93.JPG)

12. Buka file login.component.ts kemudian menambahkan data dan fungsi untuk login ke aplikasi perpustakaan.

![15](https://user-images.githubusercontent.com/62318609/88603283-a3d0c600-d09e-11ea-8507-dafb1d4bee80.JPG)

13. Buka file perpustakaan.component.html ketikan kode berikut untuk tampilan dari laman perpustakaan.

![16](https://user-images.githubusercontent.com/62318609/88603285-a4695c80-d09e-11ea-9d45-1efd2f875d4e.JPG)

Kemudian atur CSS-nya

![17](https://user-images.githubusercontent.com/62318609/88603145-72f09100-d09e-11ea-89f3-fe77f79006c8.JPG)

14. Buka kembali Command Prompt untuk membuat Component baru untuk membuat desain dialog dengan perintah ng generate component tambah-alamat. Kemudian secara otomatis file-file yang dibutuhkan akan muncul. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts.

![18](https://user-images.githubusercontent.com/62318609/88603151-7421be00-d09e-11ea-86b3-87bbcc788f6d.JPG)

15. Buka file tambah-alamat.component.html untuk menuliskan perintah menambah buku baru.

![19](https://user-images.githubusercontent.com/62318609/88603154-74ba5480-d09e-11ea-8bed-c3313eb1c935.JPG)

16. Buka app.module.ts dan tambahkan entryComponents kode berikut.

![20](https://user-images.githubusercontent.com/62318609/88603157-7552eb00-d09e-11ea-8e1e-f0fee26ed149.JPG)

17. Kemudian menambahkan perintah untuk menampilkan dialog pada file perpustakaan.component.ts.

![21](https://user-images.githubusercontent.com/62318609/88603158-7552eb00-d09e-11ea-9eaa-beb863eea6a4.JPG)

## BackEnd

18. Download coigniter 4 di https://codeigniter.com/download . Kemudian extract hasil download dan copy folder lalu pindahkan pada xampp/htdocs, ganti nama foldernya menjadi restapi.

![22](https://user-images.githubusercontent.com/62318609/88603159-75eb8180-d09e-11ea-812c-0bfd26b8ee4b.JPG)

19. Untuk menjalankan project codeigniter, buka cmd kemudian masuk ke folder projectnya dan ketikkan perintah php spark serve.

![23](https://user-images.githubusercontent.com/62318609/88603161-771cae80-d09e-11ea-8384-7469438e3bb8.JPG)

20. Buka folder restapi pada teks editor, kemudian buka file env rename menjadi .env lalu mengganti CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = development.

![24](https://user-images.githubusercontent.com/62318609/88603162-771cae80-d09e-11ea-9c16-f383e027cbe7.JPG)

21. Membuat database dengan membuka aplikasi SQLyog. Buat database baru dengan nama perpustakaan. Lalu buat sebuah tabel dengan nama perpustakaan yang memiliki 4 kolom(id[primary key], judul, penulis, tahun).

![25](https://user-images.githubusercontent.com/62318609/88603164-77b54500-d09e-11ea-9a3a-2dc1f1afba6a.JPG)

![26](https://user-images.githubusercontent.com/62318609/88603166-784ddb80-d09e-11ea-95f9-1304b14e95bc.JPG)

22. Buka file .env dan cari bagian database lalu uncomment dan sesuaikan menjadi seperti pada gambar. Isikan sesuai database yang telah dibuat

![27](https://user-images.githubusercontent.com/62318609/88603169-784ddb80-d09e-11ea-8dd0-cdccb823942e.JPG)

23. Buka file restapi untuk membuat model. Pada folder Models silahkan buat file baru dengan nama MPerpus.php kemudian isi dengan kode berikut. getPerpus digunakan untuk mengambil data dari tabel.

![28](https://user-images.githubusercontent.com/62318609/88603171-78e67200-d09e-11ea-8a4c-d21014e46ac9.JPG)

24. Pada folder Controllers buat sebuah file dengan nama Perpus.php. Kemudian sesuaikan kodenya seperti pada gambar.

![29](https://user-images.githubusercontent.com/62318609/88603173-797f0880-d09e-11ea-9c86-3e125f6dd5d6.JPG)

25. Untuk menangani resource control, pada app/config buka file Routes.php kemdudian tambahkan kode berikut ini dibawah $routes->get('/', 'Home::index'); sehingga menjadi seperti gambar.

![30](https://user-images.githubusercontent.com/62318609/88603178-7ab03580-d09e-11ea-92a5-55b2d32f6416.JPG)

26. Buka file Mtodo.php dan tambahkan fungsi untuk menambahkan data.

![31](https://user-images.githubusercontent.com/62318609/88603183-7c79f900-d09e-11ea-8be5-1a517809036a.JPG)

27. Buka controller Perpus.php, kemudian tambahkan fungsi create untuk memanggil fungsi yang ada pada model.

![32](https://user-images.githubusercontent.com/62318609/88603184-7c79f900-d09e-11ea-8371-6d04dc1d60d8.JPG)

28. Lalu masih pada controlle, tambahkan juga fungsi untuk mengedit dan menampilkan data

![33](https://user-images.githubusercontent.com/62318609/88603185-7d128f80-d09e-11ea-8962-8db945229e31.JPG)

29. Buka file MPerpus.php dan tambahkan fungsi untuk meng-update data.

![34](https://user-images.githubusercontent.com/62318609/88603188-7e43bc80-d09e-11ea-8753-6687ac8f555a.JPG)

30. Buka controller Perpus.php, kemudian tambahkan fungsi update.

![35](https://user-images.githubusercontent.com/62318609/88603189-7edc5300-d09e-11ea-9e9f-8ef2d60bd42a.JPG)

31. Buka file MPerpus.php dan tambahkan fungsi untuk menghapus data.

![36](https://user-images.githubusercontent.com/62318609/88603193-800d8000-d09e-11ea-8c1e-b493c1101f2f.JPG)

32. Buka controller Perpus.php, kemudian tambahkan fungsi delete.

![37](https://user-images.githubusercontent.com/62318609/88603197-81d74380-d09e-11ea-98a7-aa01cf94538f.JPG)

33. Untuk mengatur koneksi ke restapi, tambahkan module http client ke dalam app.module.ts.

![39](https://user-images.githubusercontent.com/62318609/88603204-84399d80-d09e-11ea-8fdc-b8eebee3e03c.JPG)

34. Buka cmd, kemudian buat api service pada angular dengan perintah berikut. Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.

![40](https://user-images.githubusercontent.com/62318609/88603209-86036100-d09e-11ea-8702-8bb23360b244.JPG)

35. Buka file api.service.ts tambahkan kodenya seperti pada gambar.

![41](https://user-images.githubusercontent.com/62318609/88603210-869bf780-d09e-11ea-871a-c7f111207215.JPG)

36. Buka file perpustakaan.component.ts dan tambah fungsi getData.

![42](https://user-images.githubusercontent.com/62318609/88603212-87348e00-d09e-11ea-9d37-472fd512329a.JPG)

37. Jalankan aplikasi angular dengan perintah ng s --o kemudian cek konsole dan pada menu network kemudian pilih perpus, gambar dibawah menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.

![43](https://user-images.githubusercontent.com/62318609/88603213-87cd2480-d09e-11ea-9283-c9e0fad7332a.JPG)

38. Buka file perpustakaan.component.html, lalu tambahkan kode seperti pada gambar untuk menampilkan data ke laman perpustakaan.

![44](https://user-images.githubusercontent.com/62318609/88603215-88fe5180-d09e-11ea-841b-50ad40c321cf.JPG)

39. Buka file api.service.ts kemudian tambahkan fungsi simpan() dengan method http post untuk membuat data baru

![45](https://user-images.githubusercontent.com/62318609/88603217-8996e800-d09e-11ea-98e2-3e3b48d2f812.JPG)

40. Lalu buka tambah-data.component.ts, kemudian ketik kode seperti pada gambar.

![46](https://user-images.githubusercontent.com/62318609/88603219-8ac81500-d09e-11ea-8a20-723031b0a38a.JPG)

41. Sekarang buka tambah-data.component.html kemudian tambahkan ngModel pada MatInput dan juga onclick pada button.

![47](https://user-images.githubusercontent.com/62318609/88603222-8b60ab80-d09e-11ea-8632-45e594677292.JPG)

42. Buka file api.service.ts dan tambahkan fungsi ubah untuk megedit data

![48](https://user-images.githubusercontent.com/62318609/88603223-8bf94200-d09e-11ea-8efc-06cb7c55e8ca.JPG)

43. Menambahkan fungsi editPerpus pada file perpustakaan.component.ts untuk memunculkan dialog edit.

![49](https://user-images.githubusercontent.com/62318609/88603225-8c91d880-d09e-11ea-9ed6-5d80efc5de41.JPG)

44. Pada file perpustakaan.component.html tambahkan  click pada button edit seperti ini.

![50](https://user-images.githubusercontent.com/62318609/88603228-8d2a6f00-d09e-11ea-9808-a7c978bb4261.JPG)

45. Buka tambah-data.component.ts dan sesuaikan fungsi insert

![51](https://user-images.githubusercontent.com/62318609/88603231-8ef43280-d09e-11ea-8939-c76708dce915.JPG)

46. Buka file api.service.ts dan tambahkan fungsi hapus

![52](https://user-images.githubusercontent.com/62318609/88603233-90bdf600-d09e-11ea-81cd-fe424ed12176.JPG)

47. Buka file perpustakaan.component.ts tambahkan fungsi hapusTodo dengan parameter id

![53](https://user-images.githubusercontent.com/62318609/88603235-91568c80-d09e-11ea-9c2a-2410eb73077c.JPG)

48. Tambahkan onclick pada button hapus di file perpustakaan.component.html

![54](https://user-images.githubusercontent.com/62318609/88603236-91ef2300-d09e-11ea-8a06-ea1bb5dac0a6.JPG)

### Hasil

![55](https://user-images.githubusercontent.com/62318609/88603238-9287b980-d09e-11ea-845c-7be4f11c3bad.JPG)

![56](https://user-images.githubusercontent.com/62318609/88603239-93b8e680-d09e-11ea-93cb-95e5c866f6ae.JPG)

![57](https://user-images.githubusercontent.com/62318609/88603241-93b8e680-d09e-11ea-96be-feb973b06fa9.JPG)

![58](https://user-images.githubusercontent.com/62318609/88603242-94517d00-d09e-11ea-8376-90e77415e248.JPG)

![59](https://user-images.githubusercontent.com/62318609/88603244-94ea1380-d09e-11ea-8904-ef6553c60291.JPG)

![60](https://user-images.githubusercontent.com/62318609/88603245-9582aa00-d09e-11ea-8f74-2485dd5283b2.JPG)



