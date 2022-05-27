# Fungsi _Survival_

Fungsi _survival_ merupakan fungsi digunakan sebagai perkiraan formula
yang memberikan asumsi nilai kemungkinan hidup seseorang hingga usia
tertentu. Fungsi _survival_ yang mendekati dengan kondisi sebenarnya diperoleh dari proses yang cukup rumit. Jordan (1991:4) menyatakan bahwa sulit untuk menemukan ekspresi matematika, yang melibatkan sejumlah parameter kecil, yang akan cocok dengan kurva fungsi secara dekat di seluruh rentangnya.

Oleh karena itu, fungsi _survival_ ditabulasikan tiap nilai usia dalam tahun hingga fungsi menghasilkan nilai probabilitas bahwa tidak ada lagi populasi yang hidup. Proses statistika yang panjang akan menunjukkan perkiraan jumlah dan kapan (usia) orang umumnya meninggal. Hasil kompilasi statistika ini akan menjadi tabel mortalita yang menggambarkan laju kematian setiap usia. Menurut Futami (1993:31-69), penggunaan tingkat mortalita yang didasarkan oleh tabel kehidupan disebut perkiraan tingkat mortalita. Tabel kehidupan dapat berupa tabel penduduk atau tabel pengalaman. Tabel penduduk diperoleh dari observasi mengenai mati atau hidup seluruh penduduk dalam periode tertentu, sedangkan tabel pengalaman diperoleh dari data pemegang polis seluruh perusahaan asuransi jiwa dalam periode tertentu.

# Tabel Mortalita

Dalam hal ini, Asosisasi Asuransi Jiwa Indonesia (AAJI) telah mempublikasikan tabel mortalita secara berkala sejak tahun 1993 dengan tabel mortalita yang terbaru adalah yang dipublikasikan tahun 2019 yaitu Tabel Mortalita IV. Dalam pengembangan tabel mortalita terdapat notasi yang dapat dijelaskan dalam tabel berikut.

| Notasi | Penjelasan                                                    | Formula/ Sumber                           |
| :---:  | ---                                                           | ---                                       |
| ![f1]  | Usia                                                          | Berdasarkan pengamatan                    |
| ![f2]  | Probabilitas seseorang meninggal pada usia <br /> ![f6] tahun | Berdasarkan pengamatan, atau <br /> ![f7] |
| ![f3]  | Probabilitas seseorang hidup pada usia <br /> ![f6] tahun     | ![f8] , atau <br /> ![f9]                 |
| ![f4]  | Jumlah orang yang hidup pada usia <br /> ![f6] tahun          | ![f10] , atau <br /> ![f11]               |
| ![f5]  | Jumlah orang yang meninggal pada usia <br /> ![f6] tahun      | ![f12] , atau <br /> ![f13]               |

# Probabilitas Hidup dan Mati

Jordan (1991:9) menyatakan bahwa terdapat perluasan dari formula dasar
yang ada pada tabel mortalita seperti yang ada pada tabel notasi di atas. Formula tersebut dapat dijabarkan sebagai berikut.

1. Probabilitas seseorang berusia ![f1] akan bertahan hidup sampai usia ![f14] dinotasikan dengan ![f15] dan dapat diformulasikan dengan <br /> <br /> ![f16]

2. Probabilitas seseorang berusia ![f1] akan mati dalam ![f17] tahun atau dengan kata lain mati pada rentang usia ![f18] dinotasikan dengan ![f19] dan dapat diformulasikan dengan <br /> <br /> ![f20]

3. Probabilitas seseorang berusia ![f1] akan bertahan hidup dalam ![f17] tahun kemudian mati dalam ![f23] tahun atau dengan kata lain mati pada rentang usia ![f24] dinotasikan dengan ![f25] dan dapat diformulasikan dengan <br /> <br /> ![f26] <br /> <br /> ![f27] <br /> <br /> Apabila rentang kematian terjadi pada usia ![f28], fungsi dinotasikan dengan ![f29] dan dapat diformulasikan dengan <br /> <br /> ![f30]

***

# Daftar Pustaka

[1] Futami, Takashi. 1993. _Matematika Asuransi Jiwa Bagian I_. Tokyo: Incorporated Foundation Oriental Life Insurance Cultural Development Center.

[2] Jordan, C.W. 1991. Society of Actuaries’ Textbook on Life Contingencies Second Edition. Chicago: The Society of Actuaries.


[f1]: https://latex.codecogs.com/svg.image?x
[f2]: https://latex.codecogs.com/svg.image?q_x
[f3]: https://latex.codecogs.com/svg.image?p_x
[f4]: https://latex.codecogs.com/svg.image?l_x
[f5]: https://latex.codecogs.com/svg.image?d_x
[f6]: https://latex.codecogs.com/svg.image?x<...\leq(x&plus;1)
[f7]: https://latex.codecogs.com/svg.image?q_x=\frac{d_x}{l_x}
[f8]: https://latex.codecogs.com/svg.image?p_x=1-q_x
[f9]: https://latex.codecogs.com/svg.image?p_x=\frac{l_{x&plus;1}}{l_x}
[f10]: https://latex.codecogs.com/svg.image?l_x=l_{x-1}-d_{x-1}
[f11]: https://latex.codecogs.com/svg.image?l_0=k=\textup{radix}
[f12]: https://latex.codecogs.com/svg.image?d_x=l_xq_x
[f13]: https://latex.codecogs.com/svg.image?d_x=l_x-l_{x&plus;1}
[f14]: https://latex.codecogs.com/svg.image?x&plus;n
[f15]: https://latex.codecogs.com/svg.image?_np_x
[f16]: https://latex.codecogs.com/svg.image?_np_x=\frac{l_{x&plus;n}}{l_x}
[f17]: https://latex.codecogs.com/svg.image?n
[f18]: https://latex.codecogs.com/svg.image?x<...\leq(x&plus;n)
[f19]: https://latex.codecogs.com/svg.image?_nq_x
[f20]: https://latex.codecogs.com/svg.image?_nq_x=1-_np_x
[f21]: https://latex.codecogs.com/svg.image?_nq_x=\frac{l_x-l_{x&plus;n}}{l_x}
[f22]: https://latex.codecogs.com/svg.image?_nq_x=\left&space;(&space;\frac{l}{l_x}&space;\right&space;)\sum_{x}^{x&plus;n-1}d_x
[f23]: https://latex.codecogs.com/svg.image?n&plus;1
[f24]: https://latex.codecogs.com/svg.image?(x&plus;n)<...\leq(x&plus;n&plus;1)
[f25]: https://latex.codecogs.com/svg.image?_{n|}q_x
[f26]: https://latex.codecogs.com/svg.image?_{n|}q_x=\frac{d_{x&plus;n}}{l_x}
[f27]: https://latex.codecogs.com/svg.image?_{n|}q_x=\frac{l_{x&plus;n}-l_{x&plus;n&plus;1}}{l_x}
[f28]: https://latex.codecogs.com/svg.image?(x&plus;n)<...\leq(x&plus;n&plus;m)
[f29]: https://latex.codecogs.com/svg.image?_{n|m}q_x
[f30]: https://latex.codecogs.com/svg.image?_{n|m}q_x=\frac{l_{x&plus;n}-l_{x&plus;n&plus;m}}{l_x}