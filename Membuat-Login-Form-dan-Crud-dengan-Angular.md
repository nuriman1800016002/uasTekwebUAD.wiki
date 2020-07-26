1. Membuat halaman baru yaitu, login dan register di angular dengan perintah **ng g c auth/login**, **ng g c auth/register**.
kita satukan dalam folder auth.

![loginregister](https://user-images.githubusercontent.com/62323154/88478557-a08ceb80-cf73-11ea-86e0-64f43891ff43.PNG)

2. Langkah selanjutnya yaitu melakukan navigasi atau routing dari aplikasi angular yang berfungsi untuk menciptakan url baru yang nanti akan mengarahkan ke komponen tertentu. pengaturan routing semuanya dilakukan di app-routing.module.ts.
![navigasi](https://user-images.githubusercontent.com/62323154/88478693-9a4b3f00-cf74-11ea-99f5-233549406ab8.PNG)

3. Memberikan router outlet pada app.component.html. fungsinya sama seperti app routing.
![utlet](https://user-images.githubusercontent.com/62323154/88478750-03cb4d80-cf75-11ea-9454-6b50d8df3349.PNG)

4. Membuat module baru admin dan halaman baru yaitu dashboard dan alamat.Kita satukan dashboard dan alamat pada folder admin.

![admin](https://user-images.githubusercontent.com/62323154/88478937-3c1f5b80-cf76-11ea-90c0-e63dd2f56765.PNG)

5. Membuat tampilan login pada login.component.html kemudian arahkan halaman login ke dashboard dengan perintah routerLink.
![login](https://user-images.githubusercontent.com/62323154/88479022-a3d5a680-cf76-11ea-8325-dc788043aa1b.PNG)

6. Lakukan hal serupa pada tampilan register.
7. kemudian mengatur layouting dan tema agar tampilan login dan dashboard lebih menarik.
![tampilan login](https://user-images.githubusercontent.com/62323154/88479173-69b8d480-cf77-11ea-884e-b731167c0230.PNG)
![dashboard](https://user-images.githubusercontent.com/62323154/88479210-a2f14480-cf77-11ea-86a3-0e1fb38573ae.PNG)
![buku alamat](https://user-images.githubusercontent.com/62323154/88479213-a8e72580-cf77-11ea-8e50-6135a59a8de8.PNG)
