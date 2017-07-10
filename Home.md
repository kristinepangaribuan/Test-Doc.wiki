# Point System
## Deskripsi Projek
Point system sekarang ini digunakan sebagai tempat penyimpanan setiap poin dari user yang dimiliki oleh setiap masing-masing user pada sistem Woman Talk, Bolalob, dan Opini. Point System masih diimplementasikan di Woman Talk dimana point system akan diimplementasikan pada banyak sistem. Point system yang sudah diimplementasikan pada Woman Talk masih berbentuk API(SDK), sehingga aplikasi point yang ada pada Woman Talk berkomunikasi antar backend.
## Business Process
### Mengelola User
#### Procedure
Prosedur dalam pengelolaan data pada sistem poin yaitu:
1. Admin dari point system mendaftarkan client(sistem woman talk, opini, dan bolalob) agar client dapat mengakses poin tersebut. 
2. Admin mendapatkan Access Key(username) dan Secret Key(password), kemudian username dan password tersebut akan dikirim ke user secara manual, misalnya nge-share langsung, face to face, ataupun melalui email.

Berikut Modeling dari Proses Bisnis Mengelola User :
![bp-login](https://user-images.githubusercontent.com/29851320/28000810-7244112e-6552-11e7-8d6e-16faca5f7d0d.JPG)
### Menyimpan Poin

