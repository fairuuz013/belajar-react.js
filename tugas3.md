## 3 Konsep virtual dom 

Virtual DOM adalah salinan dari DOM asli yang disimpan di memori. React menggunkan Virtual dom untuk mempercepat proses update tampilan. 


## Cara kerja virtual dom:

1. saat data berubah, React membuat virtual dom baru.

2. React membadingkan Vitrual dom lama dengan yang baru (proses ini di sebut dengan diffing)

3. hanya bagian yang berbeda yang di perbaharui ke dom asil (proses ini disebut reconciliation)

Keuntungan: 
 - Lebih cepat dan efisien daripada mengupdete DOM asli secara langsung 

 - membuat performa aplikasi lebih baik, terutama data sering berubah 

 Anologi:
 Virtual DOM seperti draf rancangan rumah. Kita cek dulu perubahan di draf, baru perbaikan kecil dilakukan ke rumah aslinya. jadi lebih hemat waktu dan tenaga


 