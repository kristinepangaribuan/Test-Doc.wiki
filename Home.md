                                                               # Point System
***

## Deskripsi Projek
Point system sekarang ini digunakan sebagai tempat penyimpanan setiap poin dari user yang dimiliki oleh setiap masing-masing user pada sistem Woman Talk, Bolalob, dan Opini. Point System masih diimplementasikan di Woman Talk. Point system yang sudah diimplementasikan pada Woman Talk masih berbentuk API(SDK), sehingga aplikasi point yang ada pada Woman Talk berkomunikasi antar backend.
## Business Process
### Mengelola User
Penambahan user dilakukan oleh admin dari Point System dimana penambahan tersebut akan dilaporkan oleh sistem klien kepada admin Point System. 
Prosedur dalam pengelolaan data pada sistem poin yaitu:
1. Admin dari point system mendaftarkan client(sistem woman talk, opini, dan bolalob) agar client dapat mengakses poin tersebut. 
2. Admin mendapatkan Access Key(username) dan Secret Key(password), kemudian username dan password tersebut akan dikirim ke user secara manual melalui email.
3. User me-request access token 
4. Client melanjutkan request access token kepada admin
5. Admin mengirim access token
6. User mengakses fitur point dengan access token

Berikut Modeling dari Proses Bisnis Mengelola User :
![bp-login](https://user-images.githubusercontent.com/29851320/28000810-7244112e-6552-11e7-8d6e-16faca5f7d0d.JPG)

### Menyimpan Poin
Proses ini dilakukan oleh _client system_ untuk menyimpan poin yang dimiliki oleh _user_. _User_ mendapatkan poin dari berbagai aktivitas yang dilakukan pada aplikasi yang disediakan _client_. Aktivitas tersebut dapat berupa memberi _like_, _comment_, membagikan informasi yang diberikan aplikasi, dan lain-lain. Aktivitas yang dilakukan user pada aplikasi akan menghasilkan poin yang diberikan oleh _client system_. Jumlah poin yang diberikan sesuai dengan ketentuan yang diberikan _client system_. Pemberian poin kepada _user_ dapat dikatakan juga sebagai _reward_ kepada _user_. _Reward_ tersebut akan dilaporkan _client system_ kepada _point system_ agar _point system_ menyimpan _reward_ tersebut. _Point system_ akan menyimpan _reward_ tersebut sesuai dengan _user_ yang memilikinya. Berikut adalah proses bisnis dari menyimpan poin _user_:
![rewarded](https://user-images.githubusercontent.com/29851320/28000842-a9b8453a-6552-11e7-97e7-35887cf6e0c5.jpg)