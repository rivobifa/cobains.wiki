# Bagaimana Cara Kerja Sistem?

Berikut merupakan gambaran dari alur kerja sistem aplikasi _website_ [cobains.id](https://cobains.id) .

<img width="500" alt="Workflow cobains.id" src="https://user-images.githubusercontent.com/69102360/170720607-6594e50e-0c79-4109-b2ea-ce44dac3762e.png">

(_Open new tab_ untuk melihat gambar lebih detail).

Berikut merupakan penjelasan dari langkah-langkah pada gambar atau workflow tersebut.

## 1. Mendapatkan Input dari _User_

Terdapat dua input yang akan ditangkap sistem. Input tersebut dijelaskan di bagian [_User Input_](https://github.com/anotherbeef/cobains/wiki/Workflow-cobains.id#user-input).

## 2. Menghitung Faktor Diskonto

[Faktor diskonto (![f1])](https://github.com/anotherbeef/cobains/wiki/Tingkat-Bunga#faktor-diskonto) digunakan untuk menghitung nilai sekarang dari suatu pembayaran. Formula yang digunakan adalah

![f2]

## 3. Menganalisa Nilai Tabel Mortalita

Nilai dari [Tabel mortalita](https://github.com/anotherbeef/cobains/wiki/Fungsi-Survival,-Tabel-Mortalita,-dan-Probabilitas#tabel-mortalita) yaitu ![f3], ![f4], ![f5], dan ![f6] diperoleh dengan formula

![f3] = berdasarkan pengamatan/ Tabel Mortalita

![f7]

![f8]

![f9]

## 4-5. Menganalisa dan Melakukan Tabulasi Komutasi

[Komutasi](https://github.com/anotherbeef/cobains/wiki/Komutasi) digunakan untuk menyederhanakan perhitungan dengan notasi yang digunakan adalah ![f10], ![f11], ![f12], dan ![f13] . Formula yang digunakan adalah

![f14]

![f15]

![f16]

![f17]

## 6. Melakukan _Index and Match_

Mengidentifikasi nilai input, kemudian mencocokan dengan _database_ yang ada. Jika kesesuaian data bernilai benar, proses dapat dilanjutkan ke tahap berikutnya. Jika salah, proses akan mencari kesesuaian data hingga bernilai benar.

## 7. Menghitung _Force of Interest_

[Force of Interest (![f18])](https://github.com/anotherbeef/cobains/wiki/Tingkat-Bunga#force-of-interest) digunakan untuk mendapatkan _pure rate_ yang pembayaran manfaatnya segera saat kematian terjadi _(the moment of death)_. Formula yang digunakan adalah

![f19]

## 8. Menghitung _Pure Rate_

### Menghitung Anuitas

Anuitas yang digunakan adalah _Temporary Life Annuity_ karena memiliki kebebasan dalam menginput periode. Jenis anuitas yang menjadi fokus _default_ adalah Annuity Due karena pembayaran premi asuransi dilakukan di awal periode. Namun, _user_ tetap dapat mengubahnya pada _advance input mode_. Anuitas diperoleh dengan formula:

* _Temporary Life Annuity Due_ <br /><br /> ![f20]

* _Temporary Life Annuity (Ordinary)_ <br /><br /> ![f21]

Untuk membedakan periode cicilan dan periode pertanggungan maka notasi periode cicilan akan diubah menjadi ![f22] dan periode pertanggungan tetap dengan notasi ![f23]. Jika user menginginkn periode cicilan yang nilainya sama dengan periode pertanggungan maka dapat membuat persamaan ![f24].

### Menghitung _Single Pure Rate_

_Single Pure Rate_ diperoleh dari _Actuarial Present Value_ yaitu pembayaran premi sekaligus.

* **_Single Pure Rate_ dari _Pure Endowment_** <br /><br /> ![f25]

* **_Single Pure Rate_ dari _Term Life Insurance_**

  * Pembayaran manfaat pada akhir tahun kematian _(the end of the year of death)_ <br /><br /> ![f26]

  * Pembayaran manfaat segera saat kematian terjadi _(the moment of death)_ <br /><br /> ![f27]

* **_Single Pure Rate_ dari _Whole Life Insurance_**

  * Pembayaran manfaat pada akhir tahun kematian _(the end of the year of death)_ <br /><br /> ![f28]

  * Pembayaran manfaat segera saat kematian terjadi _(the moment of death)_ <br /><br /> ![f29]

* **_Single Pure Rate_ dari _Endowment Insurance_**

  * Pembayaran manfaat pada akhir tahun kematian _(the end of the year of death)_ <br /><br /> ![f30]

  * Pembayaran manfaat segera saat kematian terjadi _(the moment of death)_ <br /><br /> ![f31]

### Menghitung _Annual Pure Rate_

_Annual Pure Rate_ adalah _rate_ untuk pembayaran premi yang dilakukan dengan cicilan tiap tahunnya.

* **_Annual Pure Rate_ dari _Pure Endowment_** <br /><br /> ![f32]

* **_Annual Pure Rate_ dari _Term Life Insurance_**

  * Pembayaran manfaat pada akhir tahun kematian _(the end of the year of death)_ <br /><br /> ![f33]

  * Pembayaran manfaat segera saat kematian terjadi _(the moment of death)_ <br /><br /> ![f34]

* **_Annual Pure Rate_ dari _Whole Life Insurance_**

  * Pembayaran manfaat pada akhir tahun kematian _(the end of the year of death)_ <br /><br /> ![f35]

  * Pembayaran manfaat segera saat kematian terjadi _(the moment of death)_ <br /><br /> ![f36]

* **_Annual Pure Rate_ dari _Endowment Insurance_**

  * Pembayaran manfaat pada akhir tahun kematian _(the end of the year of death)_ <br /><br /> ![f37]

  * Pembayaran manfaat segera saat kematian terjadi _(the moment of death)_ <br /><br /> ![f38]

## 9. Menampilkan _Output_

### Mendapatkan Premi Neto

1. **Premi tunggal neto** <br /><br /> ![f39]

2. **Premi tahunan neto** <br /><br /> ![f40]

### Mendapatkan Jumlah Manfaat

1. **Jumlah manfaat berdasarkan premi tunggal neto** <br /><br /> ![f41]

2. **Jumlah manfaat berdasarkan premi tahunan neto** <br /><br /> ![f42]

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


[f1]: https://latex.codecogs.com/svg.image?v
[f2]: https://latex.codecogs.com/svg.image?v=\frac{1}{1&plus;i}&space;
[f3]: https://latex.codecogs.com/svg.image?q_x
[f4]: https://latex.codecogs.com/svg.image?p_x
[f5]: https://latex.codecogs.com/svg.image?l_x
[f6]: https://latex.codecogs.com/svg.image?d_x
[f7]: https://latex.codecogs.com/svg.image?p_x=1-q_x
[f8]: https://latex.codecogs.com/svg.image?l_x=l_{x-1}-d_{x-1}
[f9]: https://latex.codecogs.com/svg.image?d_x=l_xq_x
[f10]: https://latex.codecogs.com/svg.image?D_x
[f11]: https://latex.codecogs.com/svg.image?N_x
[f12]: https://latex.codecogs.com/svg.image?C_x
[f13]: https://latex.codecogs.com/svg.image?M_x
[f14]: https://latex.codecogs.com/svg.image?D_x=v^xl_x
[f15]: https://latex.codecogs.com/svg.image?N_x=\sum_{t=0}^{w-x-1}D_x&plus;t
[f16]: https://latex.codecogs.com/svg.image?C_x=v^{x&plus;1}d_x
[f17]: https://latex.codecogs.com/svg.image?M_x=\sum_{t=0}^{\infty}C_{x&plus;t}
[f18]: https://latex.codecogs.com/svg.image?\delta
[f19]: https://latex.codecogs.com/svg.image?\delta=\ln(1&plus;i)
[f20]: https://latex.codecogs.com/svg.image?\ddot{a}_{x:\overline{n|}}=\frac{N_x-N_{x&plus;n}}{D_x}
[f21]: https://latex.codecogs.com/svg.image?a_{x:\overline{n|}}=\frac{N_{x&plus;1}-N_{x&plus;1&plus;n}}{D_x}
[f22]: https://latex.codecogs.com/svg.image?m
[f23]: https://latex.codecogs.com/svg.image?n
[f24]: https://latex.codecogs.com/svg.image?m=n
[f25]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}\tfrac{}{}|}=\frac{D_{x&plus;n}}{D_x}
[f26]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}|}=\frac{M_x-M_{x&plus;n}}{D_x}
[f27]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}^{\tfrac{}{}|}=\frac{i}{\delta&space;}A_{x:\overline{n|}}^{\tfrac{}{}|}
[f28]: https://latex.codecogs.com/svg.image?A_x=\frac{M_x}{D_x}
[f29]: https://latex.codecogs.com/svg.image?\overline{A}_x=\frac{i}{\delta&space;}A_x
[f30]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}=\frac{M_x-M_{x&plus;n}&plus;D_{x&plus;n}}{D_x}
[f31]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}=\frac{i}{\delta&space;}A_{x:\overline{n|}}^{\tfrac{}{}|}&plus;A_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}\tfrac{}{}|}
[f32]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}|}=\frac{A_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}\tfrac{}{}|}}{\ddot{a}_{x:\overline{m|}}}
[f33]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}^{|}=\frac{A_{x:\overline{n|}}^{\tfrac{}{}|}}{\ddot{a}_{x:\overline{m|}}}
[f34]: https://latex.codecogs.com/svg.image?_m\overline{P}_{x:\overline{n|}}^{\tfrac{}{}|}=\frac{\overline{A}_{x:\overline{n|}}^{\tfrac{}{}|}}{\ddot{a}_{x:\overline{m|}}}
[f35]: https://latex.codecogs.com/svg.image?_mP_x=\frac{A_x}{\ddot{a}_{x:\overline{m|}}}
[f36]: https://latex.codecogs.com/svg.image?_m\overline{P}_x=\frac{\overline{A}_x}{\ddot{a}_{x:\overline{m|}}}
[f37]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}=\frac{A_{x:\overline{n|}}}{\ddot{a}_{x:\overline{m|}}}
[f38]: https://latex.codecogs.com/svg.image?_m\overline{P}_{x:\overline{n|}}=\frac{\overline{A}_{x:\overline{n|}}}{\ddot{a}_{x:\overline{m|}}}
[f61]: https://latex.codecogs.com/svg.image?\ddot{a}_{x:\overline{n|}}
[f39]: https://latex.codecogs.com/svg.image?\textup{Net&space;Single&space;Premium}&space;=&space;\textup{Benefit}&space;\times&space;\textup{Single&space;Pure&space;Rate}
[f40]: https://latex.codecogs.com/svg.image?\textup{Net&space;Annual&space;Premium}&space;=&space;\textup{Benefit}&space;\times&space;\textup{Annual&space;Pure&space;Rate}
[f41]: https://latex.codecogs.com/svg.image?\textup{Benefit}&space;=&space;\frac{\textup{Net&space;Single&space;Premium}}{\textup{Single&space;Pure&space;Rate}}
[f42]: https://latex.codecogs.com/svg.image?\textup{Benefit}&space;=&space;\frac{\textup{Net&space;Annual&space;Premium}}{\textup{Annual&space;Pure&space;Rate}}