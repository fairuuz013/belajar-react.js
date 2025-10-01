## Perbedaan JSX dengan HTML

JSX(JavaScript XML) adalah ekstensi JavaScript yang di gunakan di React. bentuk nya mirip HTML, tetapi ounya kemampuan tambahan, seperti mentisipkan ekspresi JavaCript.

sedangkan HTML (HyperText Markup Language) adalah bahasa markup standar untuk membuat stuktur halaman web, bersifat statis dan tidak bisa langsung mengeksekusi logi JavaCript di dalam tag. 

## perbedaan utama:

1. JSX bisa menyispkan ekspresi JavaCript dengan {}

2. JSX menggunakan atribut khusus, misal nya className (bukan class),
htmlFor (bukan for).

3. HTML hanya markup statis, sedangkan JSX bisa dinamis karena langsung terhubung dengan data JavaCript

## CONTOH:
HTML biasa

<h1 class="title">Halo Dunia</h1>


JSX di React

const name = "Fairuuz";
<h1 className="title">Halo {name}</h1>


👉 Bedanya, di JSX kita bisa menampilkan variabel name langsung dengan {}.