# Bagaimana Cara Kerja Sistem?

Berikut merupakan gambaran dari alur kerja sistem aplikasi _website_ [cobains.id](https://cobains.id) .

<img width="500" alt="Workflow cobains.id" src="https://user-images.githubusercontent.com/69102360/170720607-6594e50e-0c79-4109-b2ea-ce44dac3762e.png">

(_Open new tab_ untuk melihat gambar lebih detail).

# _User Input_

_User input_ akan dibagi menjadi dua, yaitu:

1. _Basic input mode_ adalah mode input dasar yang bisa dilakukan oleh user.

2. _Advanced input mode_ adalah mode input lanjutan yang bisa dilakukan oleh user. Mode ini hadir karena input telah memiliki standar atau telah ditetapkan oleh suatu organisasi dan diakui ketetapannya oleh regulator.

Berikut merupakan tabel dari kriteria input.

| No. | Nama Input                        | Mode     | _Required_ | Dependence | Jenis Input | Pilihan <br />(Jika Ada) |
| :-: | ---                               | :---:    | :---:      | ---        |---          | ---                      |
| 1.  | Jenis kelamin                     | Basic    | ✓          |  |  |  |
| 2.  | Usia                              | Basic    | ✓          |  |  |  |
| 3.  | Jenis produk                      | Basic    | ✓          |  |  |  |
| 4.  | Periode pertanggungan             | Basic    | ✓          | No. 3 |  |  |
| 5.  | Jenis perhitungan                 | Basic    | ✓          |  |  |  |
| 6.  | Jumlah manfaat/ jumlah premi neto | Basic    | ✓          | No. 5 |  |  |
| 7.  | Fitur cicilan                     | Basic    |            | No. 5 |  |  |
| 8.  | Periode cicilan                   | Advanced |            | No. 4 |  |  |
| 9.  | Tingkat Bunga                     | Advanced |            | BI7DRR |  |  |
| 10. | Waktu Pembayaran Manfaat          | Advanced |            | No. 3 |  |  |
| 11. | Tabel Mortalita                   | Advanced |            | - TMI 4 <br /> - TMI 3 |  |  |
| 12. | Jenis Anuitas                     | Advanced |            |  |  |  |


***

# Daftar Pustaka

[1] [cobains.id | insurance tools and literature](https://cobains.id)