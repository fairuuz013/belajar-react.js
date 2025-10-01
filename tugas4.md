## perbedaan spa vs mpa 
 
 - single page application (SPA)
 - memuat satu html utama 
 - navigasi antar halaman dengan javacript tanpa reload penuh.
 - contoh: gmail, facebook, aplikasi React/angular/vue 

 ## kelebihan:
 1. navigasi lebih cepat karena reload lebih penuh. 
 2. user experience lebih halus, mirip aplikasi dekstop 

 ## kekurangan:
1. SEO lebih sulit, karena konten sering dirender di sisi client.
2. waktu loading awal lebih lama karena resourse besar di-load di awal.


## multi page application (MPA)

-setiap halaman memiliki file html terpisah.
- navigasi antar halaman berarti reload penuh dari server.
- contoh: website berita, e-comnmerce. klasik (misal nya olx lama, detik.com).

## kelebihan 
1. seo lebih baik, karena setiap hamalan punya URL & konten sendiri

2. Cocok untuk aplikasi besar untuk banyak fitur berbeda 

## kekurangan:
1. navigasi lebih lambat karana selalu reload halaman

2. pengelolaan front-end bisa lebih kompleks jika interaksi user tinggi. 

Kesimpulan

Hari ini belajar cara membuat proyek React baru (CRA/Vite).

JSX ≠ HTML → JSX bisa gabung logika JavaScript langsung di dalam markup.

Virtual DOM membuat React lebih cepat dengan hanya mengupdate bagian yang berubah.

SPA vs MPA punya kelebihan & kekurangan masing-masing: SPA lebih cepat & interaktif, MPA lebih ramah SEO dan cocok untuk web besar.




![alt text](<Screenshot from 2025-10-01 21-24-27.png>)