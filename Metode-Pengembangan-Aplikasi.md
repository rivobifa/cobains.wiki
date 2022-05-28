# Pendahuluan

Pressman (2009:26) menggambarkan metode dalam pengembangan aplikasi _website_ seperti pada gambar berikut.

<img width="500" alt="Metode Pengembangan Aplikasi Website" src="https://user-images.githubusercontent.com/69102360/170718658-d0306438-6a4f-40e9-ba34-334a72d7bda9.png">

(_Open new tab_ untuk melihat gambar lebih detail).

Berikut merupakan penjelasan dari langkah-langkah pada gambar atau _flow process_ tersebut.

# _Communication_ dan _Planning_

Pada tahap ini dilakukan _brainstorming_ atas formulasi, tujuan, pertimbangan risiko, penjadwalan serta rencana monitoring dengan menggunakan teknologi _brainstorming_ seperti [Miro](https://miro.com/), Microsoft Visio, dan Microsoft Excel. Tahap ini menghasilkan suatu pemikiran yang jelas tentang persiapan untuk tahapan selanjutnya.

# _Modeling_

Tahap ini mengahasilkan gambaran produk setelah selesai dibangun. Hasil tersebut kemudian digunakan digunakan sebagai acuan dalam proses _coding_.

## _Analysis_

Pada tahap ini dilakukan analisis terhadap skema aplikasi website yang mencakup cara kerja sistem seperti yang ada pada [Bagaimana Cara Kerja Sistem?](https://github.com/anotherbeef/cobains/wiki/Workflow-cobains.id#bagaimana-cara-kerja-sistem) dan skenario _user experience_. Teknologi yang digunakan pada tahap ini adalah teknologi _brainstorming_ seperti [Miro](https://miro.com/), Microsoft Visio, dan Microsoft Excel.

## _Design_

Pada tahap ini dilakukan perancangan desain _(interface)_ dari aplikasi _website_. Teknologi yang digunakan pada tahap ini adalah teknologi desain _interface_ seperti [Figma](https://figma.com/) dan [Adobe XD](https://www.adobe.com/sea/products/xd.html).

# _Construction_

## _Coding_

Proses _coding_ tidak dapat ditampilkan dalam dokumentasi ini dikarenakan efisiensi penulisan. Namun, dokumentasi program tetap dapat diakses oleh publik pada laman https://github.com/anotherbeef/cobains .

## _Testing_

Uji coba dibagi menjadi tiga tahap. Tahapan tersebut adalah membuat batasan dalam uji coba, kemudian melakukan perhitungan menggunakan metode manual yang dibantu dengan prototype dari _software_ Microsoft Excel, setelah itu dilanjutkan penerapannya pada _prototype_ aplikasi _website_. Hal ini diperlukan untuk menyamakan hasil perhitungan sehingga _website_ sesuai dengan apa yang direncanakan sebelumnya.

### Batasan Uji Coba

| No. | Jenis Input              | Nilai Input                                                                                                      |
| --- | ---                      | ---                                                                                                              |
| 1.  | Jenis kelamin            | Laki-laki                                                                                                        |
| 2.  | Usia                     | 25 tahun                                                                                                         |
| 3.  | Jenis produk             | - _Pure Endowment_ <br /> - _Term Life Insurance_ <br /> - _Whole Life Insurance_ <br /> - _Endowment Insurance_ |
| 4.  | Periode pertanggungan    | 10 tahun                                                                                                         |
| 5.  | Waktu pembayaran manfaat | _The Moment of Death_                                                                                            |
| 6.  | Jenis perhitungan        | Hitung jumlah manfaat                                                                                            |
| 7.  | Premi cicilan neto       | Rp100,000/ tahun                                                                                                 |
| 8.  | Fitur cicilan            | Aktif                                                                                                            |
| 9.  | Periode cicilan premi    | 5 tahun                                                                                                          |
| 10. | Tingkat bunga            | 4.40% berdasarkan rataan 36 bulan BI7DRR <br />(dihitung mundur dari 20 Januari 2022)                            |
| 11. | Tabel mortalita          | Tabel Mortalita IV tahun 2019                                                                                    |
| 12. | Jenis anuitas            | _Annuity Due_                                                                                                      |

*Radix (k) = 100,000 orang.

### Deskripsi Hasil dengan Perhitungan Manual yang Dibantu dengan _Protoype_ Microsoft Excel

Perhitungan manual dilakukan seperti yang dilakukan pada bagian menghitung [_Pure Rate_](https://github.com/anotherbeef/cobains/wiki/Workflow-cobains.id#8-menghitung-pure-rate) dengan ketentuan seperti pada bagian [Batasan Uji Coba](https://github.com/anotherbeef/cobains/wiki/Metode-Pengembangan-Aplikasi#batasan-uji-coba). Dimulai dari menghitung anuitas hingga _rate_ premi itu sendiri. Hasil dari perhitungan manual kemudian ditabulasi seperti pada tabel di bawah ini.

| Jenis Produk           | Premi Cicilan Neto _(default)_ | Premi Tunggal Neto | Jumlah Manfaat |
| ---                    | ---                            | ---                | ---            |
| _Pure Endowment_       | Rp100,000                      | Rp459,138.84       | 711,176.94     |
| _Term Life Insurance_  | Rp100,000                      | Rp459,138.84       | 78,896,442.74  |
| _Whole Life Insurance_ | Rp100,000                      | Rp459,138.84       | 3,886,085.91   |
| _Endowment Insurance_  | Rp100,000                      | Rp459,138.84       | 704,823.62     |

### Deskripsi Hasil dengan Penerapan pada _Prototype_ Aplikasi _Website_

1. Kunjungi laman https://cobains.id/
2. _Click_ menu [Kalkulator Asuransi](https://cobains.id/kalkulator-asuransi)
3. _Click_ tombol MULAI SEKARANG
4. Pada halaman [Kalkulator Neto Asuransi Jiwa](https://cobains.id/kalkulator-asuransi/jiwa/input), _user_ dapat menginput sesuai yang dibutuhkan. _Click_ tombol TAMPILKAN OPSI LANJUTAN untuk mengaktifkan _advanced input mode_.
5. Masukan _value_ sesuai Batasan Uji Coba
6. Pada halaman [Hasil](https://cobains.id/kalkulator-asuransi/jiwa/hasil), sistem akan menampilkan data di tiap _section_.
7. Hasil catatan dari setiap produk akan ditabulasi dan diperoleh seperti tabel berikut.

| Jenis Produk           | Premi Cicilan Neto _(default)_ | Premi Tunggal Neto | Jumlah Manfaat |
| ---                    | ---                            | ---                | ---            |
| _Pure Endowment_       | Rp100,000                      | Rp459,138.84       | 711,176.94     |
| _Term Life Insurance_  | Rp100,000                      | Rp459,138.84       | 78,896,442.74  |
| _Whole Life Insurance_ | Rp100,000                      | Rp459,138.84       | 3,886,085.91   |
| _Endowment Insurance_  | Rp100,000                      | Rp459,138.84       | 704,823.62     |

Setelah uji coba selesai maka dilakukan pencocokan data ringkasan asumsi aktuaria asuransi jiwa dengan metode manual dan aplikasi _website_. Hasil pencocokan menunjukan kedua data memiliki nilai yang sama. Hal tersebut mengartikan bahwa _prototype_ aplikasi _website_ **telah mampu** melakukan proses pembuatan asumsi aktuaria asuransi jiwa sendiri walaupun dalam bentuk neto.

# _Deployment_

Dalam hal ini _deployment_ akan menggunakan _hosting_ pada server karena jenis aplikasi berupa _website_. Teknologi yang digunakan adalah _git repository_ dan _hosting_. Setelah semua siap maka aplikasi _website_ dapat diakses secara _online_ di mana pun dan kapan pun (selama tidak terdapat gangguan) melalui laman https://cobains.id/ . Evaluasi atau _feedback_ dari aplikasi _website_ ini dilakukan dengan kuisioner terhadap 25 responden dengan hasil seperti pada tabel berikut.

| Pertanyaan | Kesimpulan | Hasil |
| ---        | ---        | ---   |
| 1. Menurut kamu, topik apa yang menjadi perhatian utama _website_ tersebut? <br />_(Multiple choice)_ | Pilihan terbanyak ada pada “Kalkulator Asuransi”. | _Website_ telah berhasil menampilkan konten yang relevan dengan “Kalkulator Asuransi”. |
| 2. Menurut kamu, apa yang ingin disampaikan/ diberikan/ disajikan oleh _website_ tersebut? <br />_(Short text)_ | Jawaban terkonsentrasi pada frase asuransi, asuransi jiwa, dan premi | _Website_ telah berhasil menyampaikan maksud dan tujuannya yaitu seputar aktuaria, asuransi jiwa, dan premi |
| 3. Seberapa mudah kamu mencari apa yang kamu butuhkan? <br />_(Opinion scale)_ | Dari skala 0 (sangat sulit) sampai 10 (sangat mudah), sebanyak 68% responden beropini dengan skala > 5. | _Website_ telah berhasil menyajikan data dengan tampilan yang mudah ditemukan. |
| 4. Secara umum, apakah _website_ mudah digunakan? <br />_(Opinion scale)_ | Dari skala 0 (sangat sulit) sampai 10 (sangat mudah), sebanyak 88% responden beropini dengan skala > 5. | _Website_ telah berhasil membuat alur pengalaman _(experience)_ yang mudah dipahami. |
| 5. Seberapa menarik _interface_ tersebut? <br />_(Rating)_ | Dari rating bintang 0 (tidak menarik) sampai 5 (menarik), sebanyak 88% responden beropini dengan skala > 3. | _Website_ telah berhasil menampilkan tampilan yang cukup menarik. |
| 6. Seberapa ingin kamu membagikan _website_ [cobains.id](https://cobains.id/) kepada teman-temanmu? <br />_(Opinion scale)_ | Dari skala 0 (sangat sulit) sampai 10 (sangat mudah), sebanyak 88% responden beropini dengan skala > 5. | _Website_ telah berhasil membuat pengalaman dan manfaat yang baik sehingga berpotensi memudahkan dalam menjangkau target dengan bantuan user. |
| 7. Ada saran untuk kami? <br />_(Short text)_ | Jawaban bervariasi. | Terdapat banyak saran yang menjadi inovasi untuk kedepannya. |

***

# Daftar Pustaka

[1] [cobains.id | insurance tools and literature](https://cobains.id)

[2] Pressman, Roger S, David Lowe. (2009). Web Engineering: A Practitioner's Approach. New York: Mcgraw-hill Companies, Inc.