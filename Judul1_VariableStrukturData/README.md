Program pendataan nama mahasiswa menggunakan list python

Program ini merupakan implementasi sederhana dari sistem manajemen data mahasiswa dengan memanfaatkan struktur data List (Array 1 Dimensi) pada bahasa pemrograman Python. Program ini dirancang untuk membantu pengguna dalam menyimpan, mengelola, serta memantau alokasi memori dari data nama mahasiswa melalui antarmuka menu interaktif.

Melalui program ini, pengguna dapat melakukan beberapa operasi utama, seperti:

Menampilkan Address Array: Melihat alamat memori (memory address) utama dari variabel list yang digunakan.

Menampilkan Address Elemen: Melihat alamat memori spesifik dari setiap indeks di dalam array untuk memahami bagaimana data disimpan secara teknis.

Input Data Mahasiswa: Memasukkan nama-nama mahasiswa secara berurutan ke dalam sistem.

Menampilkan Daftar: Menyajikan kembali seluruh nama mahasiswa yang telah tersimpan dalam daftar yang rapi.


source code

INPUT

![image alt]([<img width="574" height="160" alt="image" src="https://github.com/user-attachments/assets/72a43f01-1c4d-4ef1-9907-a19414d5ab9d" />](https://github.com/muhammaddarma2006-coder/PSD-2026-2515061003/blob/d721bcf9393611b47bb4dfa8bdedddc3862a5bfd/Screenshot%20(2338).png))


penjelasan :Bagian ini adalah fungsi def menu() yang bertugas sebagai antarmuka teks bagi pengguna. Fungsi ini menampilkan lima pilihan instruksi utama, mulai dari menampilkan informasi memori (address) hingga proses input dan tampilan daftar mahasiswa.

![image alt]([<img width="693" height="76" alt="image" src="https://github.com/user-attachments/assets/93f10d87-9f7a-460d-b859-dfd33a3bdad7" />](https://github.com/muhammaddarma2006-coder/PSD-2026-2515061003/blob/d721bcf9393611b47bb4dfa8bdedddc3862a5bfd/Screenshot%20(2339).png))

penjelasan :Di dalam fungsi def main(), program menyiapkan sebuah variabel a yang merupakan List (Array 1 Dimensi) dengan kapasitas 5 elemen kosong [""] * 5. Selain itu, terdapat variabel running = True yang berfungsi sebagai penanda agar program terus berjalan dalam siklus perulangan hingga pengguna memilih untuk keluar.

![image alt]([<img width="526" height="706" alt="image" src="https://github.com/user-attachments/assets/ad83b2ac-21a8-431f-bfff-c0dde25f42cd" />](https://github.com/muhammaddarma2006-coder/PSD-2026-2515061003/blob/d721bcf9393611b47bb4dfa8bdedddc3862a5bfd/Screenshot%20(2340).png))

penjelasan :
Bagian ini mengatur jalannya program menggunakan perulangan while running. Beberapa poin penting di sini adalah:

Validasi (Exception Handling): Menggunakan blok try-except untuk memastikan bahwa jika pengguna memasukkan karakter selain angka pada pilihan menu, program tidak akan berhenti mendadak melainkan memberi peringatan.

Sistem Navigasi: Menggunakan struktur if-elif-else untuk menjalankan fungsi berdasarkan pilihan pengguna, seperti menggunakan id(a) untuk melihat alamat memori atau perulangan for untuk mengisi dan menampilkan nama mahasiswa.


![image alt]([<img width="277" height="73" alt="image" src="https://github.com/user-attachments/assets/9b98cb02-5de5-4a00-a936-d3d0b615ee8e" />](https://github.com/muhammaddarma2006-coder/PSD-2026-2515061003/blob/d721bcf9393611b47bb4dfa8bdedddc3862a5bfd/Screenshot%20(2341).png))

penjelasan : Bagian kodingan if __name__ == "__main__": berfungsi sebagai gerbang utama untuk menjalankan program.

OUTPUT

![image alt]([<img width="483" height="369" alt="image" src="https://github.com/user-attachments/assets/b089dca1-ab79-40e8-9bf9-6630e87713f7" />](https://github.com/muhammaddarma2006-coder/PSD-2026-2515061003/blob/d721bcf9393611b47bb4dfa8bdedddc3862a5bfd/Screenshot%20(2343).png))

penjelasan

opsi satu asalah bagian Menampilkan alamat memori (address) dari variabel array secara keseluruhan menggunakan fungsi id().

opsi dua adalah bagian menampilkan alamat memori dari setiap elemen atau indeks di dalam array. Ini sangat berguna untuk melihat bagaimana Python mengalokasikan letak ruang di memori untuk setiap data mahasiswa.

![image alt]( [<img width="414" height="353" alt="image" src="https://github.com/user-attachments/assets/30571512-7b09-440d-b4bd-f28f73d2120c" />](https://github.com/muhammaddarma2006-coder/PSD-2026-2515061003/blob/d721bcf9393611b47bb4dfa8bdedddc3862a5bfd/Screenshot%20(2344).png))

penjelasan 

opsi tiga adalah bagian Menampilkan data nama 5  mahasiswa secara berurutan. Program menggunakan perulangan untuk menanyakan input nama satu per satu hingga kapasitas array terpenuhi kuota.

![image alt]([<img width="386" height="373" alt="image" src="https://github.com/user-attachments/assets/b0df3f0d-7468-4d17-95be-5382cb5604a2" />](https://github.com/muhammaddarma2006-coder/PSD-2026-2515061003/blob/d721bcf9393611b47bb4dfa8bdedddc3862a5bfd/Screenshot%20(2346).png))

opsi empat adalah bagian dimana pengguna atau si pengembang dapat memilih menu ke-4 untuk melihat daftar mahasiswa yang telah tersimpan. Program akan menampilkan data tersebut dalam bentuk list bernomor (1 sampai 5) secara rapi.

jika program ingin di hentikan pencet opsi lima " program selesai "

link demonstrasi video cara kerja program :

https://youtu.be/Yy3KW-nElBw





