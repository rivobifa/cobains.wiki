# Bagaimana Cara Kerja Sistem?

Berikut merupakan gambaran dari alur kerja sistem aplikasi _website_ [cobains.id](https://cobains.id) .

<img width="500" alt="Workflow cobains.id" src="https://user-images.githubusercontent.com/69102360/170720607-6594e50e-0c79-4109-b2ea-ce44dac3762e.png">

(_Open new tab_ untuk melihat gambar lebih detail).

# _User Input_

_User input_ akan dibagi menjadi dua, yaitu:

1. **_Basic input mode_** adalah mode input dasar yang bisa dilakukan oleh user.

2. **_Advanced input mode_** adalah mode input lanjutan yang bisa dilakukan oleh user. Mode ini hadir karena input telah memiliki standar atau telah ditetapkan oleh suatu organisasi dan diakui ketetapannya oleh regulator.

Berikut merupakan tabel dari kriteria input.

| No. | Nama Input                        | Mode     | _Required_ | _Dependence_ | Jenis Input | Pilihan <br />(Jika Ada) |
| :-: | ---                               | :---:    | :---:      | ---        |---          | ---                      |
| 1.  | Jenis kelamin                     | _Basic_    | ✓          |            | Pilihan     | - Laki-laki <br /> - Perempuan |
| 2.  | Usia                              | _Basic_    | ✓          |            | Angka       |  |
| 3.  | Jenis produk                      | _Basic_    | ✓          |            | Pilihan     | - _Pure Endowment_ <br /> - _Term Life Insurance_ <br /> - _Whole Life Insurance_ <br /> - _Endowment Insurance_ |
| 4.  | Periode pertanggungan             | _Basic_    | ✓          | No. 3      | Angka       |  |
| 5.  | Jenis perhitungan                 | _Basic_    | ✓          |            | Pilihan     | - Hitung premi neto <br /> - Hitung jumlah manfaat |
| 6.  | - Jumlah manfaat <br /> - jumlah premi neto | Basic    | ✓          | No. 5      | Angka       |  |
| 7.  | Fitur cicilan                     | _Basic_    |            | No. 5       | _Checklist_ | _on_ / _off_ |
| 8.  | Periode cicilan                   | _Advanced_ |            | No. 4       | Angka       |  |
| 9.  | Tingkat bunga                     | _Advanced_ |            | BI7DRR      | Angka       |  |
| 10. | Waktu pembayaran manfaat          | _Advanced_ |            | No. 3       | Pilihan     | - _The end of the year of death_ <br /> - _The moment of death_|
| 11. | Tabel mortalita                   | _Advanced_ |            | - TMI 4 <br /> - TMI 3    |  |  |
| 12. | Jenis anuitas                     | _Advanced_ |            |             | Pilihan     | - _Annuity due_ <br /> - _Ordinary Annuity_ |

***

# Daftar Pustaka

[1] [cobains.id | insurance tools and literature](https://cobains.id)