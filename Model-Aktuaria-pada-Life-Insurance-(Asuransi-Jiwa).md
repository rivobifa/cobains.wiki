# Pendahuluan

Menurut Artika (2018:129) Asuransi jiwa itu terdiri dari beberapa jenis, di antaranya _Pure Endowment_ (Endowment Murni), _Term Life Insurance_ (Asuransi Jiwa Berjangka), _Whole Life Insurance_ (Asuransi Jiwa Seumur Hidup), dan _Endowment Insurance_ (Asuransi Dwiguna).

# _Pure Endowment_ (Endowment Murni)

_Pure Endowment_ merupakan salah satu jenis asuransi jiwa yang menyediakan jaminan pembayaran pada akhir tahun ![f2] apabila peserta masih hidup. Kontrak asuransi _Pure Endowment_ adalah suatu kontrak yang akan membayar manfaat hanya kepada mereka yang tetap hidup sampai periode tertentu, mereka yang tidak dapat hidup sampai periode tertentu tersebut, tidak menerima apa – apa (Morton, 1995:56).

Nilai sekarang atau _Actuary Present Value (APV)_ dari _Pure Endowment_ pada usia ![f1] dari sebuah _Pure Endowment_ dengan ![f2] tahun sebesar 1 dilambangkan dengan ![f6] dan dapat ditulis dengan

![f7]

Dengan melihat kembali formula [Probabilitas Hidup (![f64])](https://github.com/anotherbeef/cobains/wiki/Fungsi-Survival,-Tabel-Mortalita,-dan-Probabilitas) maka diperoleh

![f8]

Nilai sekarang _Pure Endowment_ sering dihadirkan dalam notasi ![f9] . Dalam hal ini, digunakan [Komutasi (![f70])](https://github.com/anotherbeef/cobains/wiki/Komutasi) pada formula ![f6] maka ![f9] dapat diformulasikan dengan

![f10]

Formula tersebut merupakan bentuk _net single premium_ atau premi yang dibayar sekaligus.

Dalam bisnis asuransi yang berjalan, peserta juga dapat membayar premi dengan cicilan per tahun yang dilakukan di awal periode. Cicilan menjadi kurang tepat apabila dilakukan di akhir periode. Hal tersebut dikarenakan premi menjadi salah satu syarat perjanjian pertanggungan dapat berjalan sehingga premi yang belum dibayarkan (dibayar setelah pertanggungan berjalan) akan mengganggu persayaratan tersebut dan berkemungkinan menimbulkan dispute di tengah jalannya pertanggungan. Oleh karena itu, konsep cicilan per tahun akan mengkombinasi antara _APV_ dari _life insurance_ dengan _life annuity due_.

Premi neto _Pure Endowment_ dengan cicilan per tahun yang mengikuti periode pertanggungan dinotasikan dengan ![f11] . Dalam hal ini, proses perhitungan cicilan dari premi neto _Pure Endowment_ akan menggunakan formula ![f9] dan formula [_Temporary Life Annuity Due_ (![f61])](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#temporary-life-annuity-anuitas-jiwa-berjangka) sehingga dapat diformulasikan dengan

![f12]

Jika pembayaran cicilan tersebut tidak mengikuti periode pertanggungan atau dilakukan ![f3] tahun, fungsi dinotasikan dengan ![f13] dan dapat diformulasikan dengan

![f14]

# _Term Life Insurance_ (Asuransi Jiwa Berjangka)

Sebuah asuransi yang memberikan pembayaran jumlah manfaat hanya jika kematian terjadi dalam waktu terbatas disebut sebagai _Term Life Insurance_. Asuransi berjangka merupakan suatu bentuk pertanggungan yang mempunyai jangka waktu tertentu (Abbas Salim, 2007:34). Misalnya jangka waktunya 5 tahun, 10 tahun dan seterusnya.

## _Term Life Insurance_ dengan Pembayaran pada Akhir Tahun Kematian _(The End of The Year of Death)_

Nilai sekarang atau _Actuary Present Value (APV)_ dari _Term Life Insurance_ dinotasikan dengan ![f15] untuk memberikan pembayaran sebesar 1 dengan ![f2] tahun pada usia ![f1] yang dibayarkan pada akhir tahun kematian menyatakan kematian akan terjadi dalam satu tahun tertentu sehingga pembayaran perlu dikalikan dengan nilai sekarang. Nilai ini dapat ditulis sebagai

![f16]

![f17]

Dengan melihat kembai formula [Probabilitas Mati (![f65])](https://github.com/anotherbeef/cobains/wiki/Fungsi-Survival,-Tabel-Mortalita,-dan-Probabilitas) maka diperoleh

![f18]

[Komutasi](https://github.com/anotherbeef/cobains/wiki/Komutasi) akan digunakan untuk menyederhanakan perhitungan. Dalam hal ini, digunakan [Komutasi (![f70], ![f73], dan ![f74])](https://github.com/anotherbeef/cobains/wiki/Komutasi).

Selanjutnya, ![f15] dapat diformulasikan dengan

![f19]

![f20]

![f21]

Premi neto _Term Life Insurance (The End of The Year of Death)_ dapat dibayar dengan cicilan per tahun yang mengikuti periode pertanggungan yang dinotasikan dengan ![f22] . Dalam hal ini, proses perhitungan akan menggunakan formula ![f15] dan formula [_Temporary Life Annuity Due_ (![f61])](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#temporary-life-annuity-anuitas-jiwa-berjangka) sehingga dapat diformulasikan dengan

![f23]

Jika pembayaran cicilan tersebut tidak mengikuti periode pertanggungan atau dilakukan ![f3] tahun, fungsi dinotasikan dengan ![f24] dan dapat diformulasikan dengan

![f25]

## _Term Life Insurance_ dengan Pembayaran Segera saat Kematian Terjadi _(The Moment of Death)_

Pada kenyataannya peserta mungkin saja menginginkan pembayaran jumlah manfaat tidak dilakukan pada akhir tahun kematian, melainkan segera saat kematian terjadi. Nilai sekarang _Term Life Insurance_ yang memberikan pembayaran sebesar 1 dengan ![f2] tahun pada usia ![f1] yang dibayarkan segera dinotasikan dengan ![f26] . Jordan (1991:71) menyatakan bahwa terdapat hubungan antara pembayaran jumlah manfaat segera saat kematian terjadi dengan pembayaran jumlah manfaat pada akhir tahun kematian. Hubungan tersebut dapat diformulasikan dengan

![f27]

Premi neto _Term Life Insurance (The Moment of Death)_ dapat dibayar dengan cicilan per tahun yang mengikuti periode pertanggungan yang dinotasikan dengan ![f28] . Dalam hal ini, proses perhitungan akan menggunakan formula ![f26] dan [_Temporary Life Annuity Due_ (![f61])](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#temporary-life-annuity-anuitas-jiwa-berjangka) sehingga dapat diformulasikan dengan

![f29]

Jika pembayaran cicilan tersebut tidak mengikuti periode pertanggungan atau dilakukan ![f3] tahun, fungsi dinotasikan dengan ![f30] dan dapat
diformulasikan dengan

![f31]

# _Whole Life Insurance_ (Asuransi Jiwa Seumur Hidup)

Polis asuransi seumur hidup menyatakan bahwa klaim kematian akan dibayar kapan saja kematian itu terjadi (Sudarto, 1976:62). _Whole Life Insurance_ merupakan [_Term Life Insurance_](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Insurance-(Asuransi-Jiwa)#term-life-insurance-asuransi-jiwa-berjangka) dengan jangka waktu hingga peserta meninggal karena jumlah manfaat akan diberikan kapan saja kematian terjadi.

## _Whole Life Insurance_ dengan Pembayaran pada Akhir Tahun Kematian _(The End of The Year of Death)_

Dalam hal tabel mortalita merupakan gambaran probabilitas kematian suatu daerah maka batas jangka waktu akan diperpanjang sampai akhir tabel mortalita, dengan kata lain asumsi seseorang hidup paling lama adalah hingga usia pada akhir tabel mortalita. Hal tersebut akan menyebabkan nilai ![f2] pada formula [_Term Life Insurance_](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Insurance-(Asuransi-Jiwa)#term-life-insurance-asuransi-jiwa-berjangka) menjadi ![f4] sehingga tercipta _Whole Life Insurance_. Nilai sekarang _Whole Life Insurance_ dengan pembayaran dilakukan pada akhir tahun kematian dinotasikan dengan ![f32] dan dapat ditulis dengan

![f33]

Simbol atau tanda ![f76] digunakan untuk ![f5] .

Dalam hal ini, digunakan [Komutasi (![f70], ![f73], dan ![f74])](https://github.com/anotherbeef/cobains/wiki/Komutasi) sehingga ![f32] dapat diformulasikan dengan

![f34]

![f35]

Premi neto _Whole Life Insurance (The End of The Year of Death)_ dapat dibayar dengan cicilan per tahun yang mengikuti periode pertanggungan atau cicilan per tahun seumur hidup yang dinotasikan dengan ![f36]. Dalam hal ini, proses perhitungan akan menggunakan formula ![f32] dan [_Whole Life Annuity Due_ (![f77])](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#whole-life-annuity-anuitas-jiwa-seumur-hidup) sehingga dapat diformulasikan dengan

![f37]

Jika pembayaran cicilan tersebut tidak mengikuti periode pertanggungan atau dilakukan ![f3] tahun, fungsi dinotasikan dengan ![f38] dan dapat diformulasikan dengan

![f39]

## _Whole Life Insurance_ dengan Pembayaran Segera saat Kematian Terjadi _(The Moment of Death)_

Nilai sekarang _Whole Life Insurance_ yang dibayar segera saat kematian terjadi dinotasikan dengan ![f32]. Dickson (2009:94) menyatakan bahwa terdapat hubungan antara _Whole Life Insurance_ yang pembayarannya dilakukan segera dengan pembayaran yang dilakukan pada akhir tahun kematian sehingga ![f32] dapat diformulasikan dengan

![f41]

Premi neto _Whole Life Insurance (The Moment of Death)_ dapat dibayar dengan cicilan per tahun yang mengikuti periode pertanggungan atau cicilan per tahun seumur hidup yang dinotasikan dengan ![f42]. Dalam hal ini, proses perhitungan akan menggunakan formula ![f40] dan [_Whole Life Annuity Due_ (![f77])](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#whole-life-annuity-anuitas-jiwa-seumur-hidup) sehingga dapat diformulasikan dengan

![f43]

Jika pembayaran cicilan tersebut tidak mengikuti periode pertanggungan atau dilakukan ![f3] tahun, fungsi dinotasikan dengan ![f44] dan dapat diformulasikan dengan

![f45]

# _Endowment Insurance_ (Asuransi Dwiguna)

Menurut Futami (1993:88) asuransi dwiguna adalah suatu jenis asuransi yang merupakan gabungan dari asuransi [_Pure Endowment_](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Insurance-(Asuransi-Jiwa)#pure-endowment-endowment-murni) dan [asuransi berjangka](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Insurance-(Asuransi-Jiwa)#term-life-insurance-asuransi-jiwa-berjangka) yang berarti dalam maupun saat berakhirnya masa pertanggungan kepada pemegang polis, baik meninggal maupun bertahan hidup akan dibayar uang pertanggungan. Kontrak asuransi _endowment_ menyediakan manfaat pasti, apakah tertanggung masih hidup sampai habis kontrak ataukah ia meninggal sebelum itu (Morton, 1995:57).

## _Endowment Insurance_ dengan Pembayaran pada Akhir Tahun Kematian _(The End of The Year of Death)_

Nilai sekarang dari _Endowment Insurance_ yang memberikan pembayaran sebesar 1 pada akhir tahun kematian dengan syarat peserta meninggal dalam ![f2] tahun atau masih hidup pada akhir tahun ke-![f2] dinotasikan dengan ![f46] . Produk tersebut merupakan kombinasi dari [_Term Life Insurance_](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Insurance-(Asuransi-Jiwa)#term-life-insurance-asuransi-jiwa-berjangka) yang memberikan manfaat jika peserta meninggal dan [_Pure Endowment_](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Insurance-(Asuransi-Jiwa)#pure-endowment-endowment-murni) yang memberikan manfaat jika peserta masih hidup. Oleh karena itu, ![f46] dapat ditulis sebagai

![f47]

Dalam hal ini, digunakan [Komutasi (![f70], ![f73], dan ![f74])](https://github.com/anotherbeef/cobains/wiki/Komutasi) sehingga ![f46] dapat diformulasikan dengan

![f48]

![f49]

Premi neto _Endowment Insurance (The End of The Year of Death)_ dapat dibayar dengan cicilan per tahun yang mengikuti periode pertanggungan yang dinotasikan dengan ![f50] Dalam hal ini, proses perhitungan akan menggunakan formula ![f46] dan [_Temporary Life Annuity Due_ (![f61])](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#temporary-life-annuity-anuitas-jiwa-berjangka) sehingga dapat diformulasikan dengan

![f51]

Jika pembayaran cicilan tersebut tidak mengikuti periode pertanggungan atau dilakukan ![f3] tahun, fungsi dinotasikan dengan ![f52] dan dapat diformulasikan dengan

![f53]

## _Endowment Insurance_ dengan Pembayaran Segera saat Kematian Terjadi _(The Moment of Death)_

Nilai sekarang _Endowment Insurance_ yang dibayar segera saat kematian terjadi dinotasikan dengan ![f54] . Dickson (2009:89) menyatakan bahwa terdapat ekspresi yang mirip antara _Endowment Insurance_ yang pembayarannya dilakukan segera dengan pembayaran yang dilakukan pada akhir tahun kematian sehingga ![f54] dapat diperoleh dengan

![f55]

Dengan melihat kembali formula ![f26] maka ![f54] dapat diformulasikan dengan

![f56]

Premi neto _Endowment Insurance (The Moment of Death)_ dapat dibayar dengan cicilan per tahun yang mengikuti periode pertanggungan yang dinotasikan dengan ![f57] Dalam hal ini, proses perhitungan akan menggunakan formula ![f46] dan [_Temporary Life Annuity Due_ (![f61])](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#temporary-life-annuity-anuitas-jiwa-berjangka) sehingga dapat diformulasikan dengan

![f58]

Jika pembayaran cicilan tersebut tidak mengikuti periode pertanggungan atau dilakukan ![f3] tahun, fungsi dinotasikan dengan ![f59] dan dapat diformulasikan dengan

![f60]

***

# Daftar Pustaka

[1] Artika, Purnaba, dan Lesmana. 2018. Penentuan Premi Asuransi Jiwa Berjangka Menggunakan Model Vasicek Dan Model Cox-Ingersoll-Ross (CIR). Journal of Mathematics and Its Applications. 17(2):129-139. https://doi.org/10.29244/jmap.17.2.129-139 .

[2] Dickson, Hardy, dan Waters. 2009. Actuarial Mathematics for Life Contingent Risks. New York: Cambridge University Press.

[3] Futami, Takashi. 1993. Matematika Asuransi Jiwa Bagian I. Tokyo: Incorporated Foundation Oriental Life Insurance Cultural Development Center.

[4] Jordan, C.W. 1991. Society of Actuaries’ Textbook on Life Contingencies Second Edition. Chicago: The Society of Actuaries.

[5] Morton, Gene A. 1995. Dasar-Dasar Asuransi Jiwa dan Asuransi Kesehatan. Jakarta: Yayasan Dharma Bumiputera.

[6] Salim, Abbas. 2007. Asuransi dan Manajemen Risiko. Jakarta: Raja Grafindo Persada.

[7] Sudarto, J. 1976. Dasar - Dasar Ilmu Pasti Asuransi Jiwa. Jakarta: BUMIPUTERA 1912.


[f1]: https://latex.codecogs.com/svg.image?x
[f2]: https://latex.codecogs.com/svg.image?n
[f3]: https://latex.codecogs.com/svg.image?m
[f4]: https://latex.codecogs.com/svg.image?w-x
[f5]: https://latex.codecogs.com/svg.image?w-x-1
[f6]: https://latex.codecogs.com/svg.image?_nE_x
[f7]: https://latex.codecogs.com/svg.image?_nE_x=v^n\tfrac{}{}_np_x
[f8]: https://latex.codecogs.com/svg.image?_nE_x=\frac{v^nl_{x&plus;n}}{l_x}
[f9]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}\tfrac{}{}|}
[f10]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}\tfrac{}{}|}=\frac{D_{x&plus;n}}{D_x}
[f11]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}|}
[f12]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}|}=\frac{A_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}\tfrac{}{}|}}{\ddot{a}_{x:\overline{n|}}}
[f13]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}|}
[f14]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}|}=\frac{A_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}\tfrac{}{}|}}{\ddot{a}_{x:\overline{m|}}}
[f15]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}|}
[f16]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}|}=vq_x&plus;v^2\tfrac{}{}_{1|}q_x&plus;v^3\tfrac{}{}_{2|}q_x&plus;...&plus;v^n\tfrac{}{}_{n-1|}q_x
[f17]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}|}=\sum_{t=0}^{n-1}v^{t&plus;1}\tfrac{}{}_{t|}q_x
[f18]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}|}=\left&space;(&space;\frac{1}{l_x}&space;\right&space;)\sum_{t=0}^{n-1}v^{t&plus;1}d_{x&plus;t}
[f19]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}|}=\left&space;(&space;\frac{1}{v^xl_x}&space;\right&space;)\sum_{t=0}^{n-1}v^{x&plus;t&plus;1}d_{x&plus;t}
[f20]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}|}=\left&space;(&space;\frac{1}{D_x}&space;\right&space;)\sum_{t=0}^{n-1}C_{x&plus;t}
[f21]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\tfrac{}{}|}=\frac{M_x-M_{x&plus;n}}{D_x}
[f22]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}^{|}
[f23]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}^{|}=\frac{A_{x:\overline{n|}}^{\tfrac{}{}|}}{\ddot{a}_{x:\overline{n|}}}
[f24]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}^{|}
[f25]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}^{|}=\frac{A_{x:\overline{n|}}^{\tfrac{}{}|}}{\ddot{a}_{x:\overline{m|}}}
[f26]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}^{\tfrac{}{}|}
[f27]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}^{\tfrac{}{}|}=\frac{i}{\delta&space;}A_{x:\overline{n|}}^{\tfrac{}{}|}
[f28]: https://latex.codecogs.com/svg.image?\overline{P}_{x:\overline{n|}}^{\tfrac{}{}|}
[f29]: https://latex.codecogs.com/svg.image?\overline{P}_{x:\overline{n|}}^{\tfrac{}{}|}=\frac{\overline{A}_{x:\overline{n|}}^{\tfrac{}{}|}}{\ddot{a}_{x:\overline{n|}}}
[f30]: https://latex.codecogs.com/svg.image?_m\overline{P}_{x:\overline{n|}}^{\tfrac{}{}|}
[f31]: https://latex.codecogs.com/svg.image?_m\overline{P}_{x:\overline{n|}}^{\tfrac{}{}|}=\frac{\overline{A}_{x:\overline{n|}}^{\tfrac{}{}|}}{\ddot{a}_{x:\overline{m|}}}
[f32]: https://latex.codecogs.com/svg.image?A_x
[f33]: https://latex.codecogs.com/svg.image?A_x=\left&space;(&space;\frac{1}{v^xl_x}&space;\right&space;)\sum_{t=0}^{\infty}v^{x&plus;t&plus;1}d_{x&plus;t}
[f34]: https://latex.codecogs.com/svg.image?A_x=\left&space;(&space;\frac{1}{D_x}&space;\right&space;)\sum_{t=0}^{\infty}C_{x&plus;t}
[f35]: https://latex.codecogs.com/svg.image?A_x=\frac{M_x}{D_x}
[f36]: https://latex.codecogs.com/svg.image?P_x
[f37]: https://latex.codecogs.com/svg.image?P_x=\frac{A_x}{\ddot{a}_x}
[f38]: https://latex.codecogs.com/svg.image?_mP_x
[f39]: https://latex.codecogs.com/svg.image?_mP_x=\frac{A_x}{\ddot{a}_{x:\overline{m|}}}
[f40]: https://latex.codecogs.com/svg.image?\overline{A}_x
[f41]: https://latex.codecogs.com/svg.image?\overline{A}_x=\frac{i}{\delta&space;}A_x
[f42]: https://latex.codecogs.com/svg.image?\overline{P}_x
[f43]: https://latex.codecogs.com/svg.image?\overline{P}_x=\frac{\overline{A}_x}{\ddot{a}_x}
[f44]: https://latex.codecogs.com/svg.image?_m\overline{P}_x
[f45]: https://latex.codecogs.com/svg.image?_m\overline{P}_x=\frac{\overline{A}_x}{\ddot{a}_{x:\overline{m|}}}
[f46]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}
[f47]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}=A_{x:\overline{n|}}^{\tfrac{}{}|}&plus;A_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}\tfrac{}{}|}
[f48]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}=\frac{M_x-M_{x&plus;n}}{D_x}&plus;\frac{D_{x&plus;n}}{D_x}
[f49]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}=\frac{M_x-M_{x&plus;n}&plus;D_{x&plus;n}}{D_x}
[f50]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}
[f51]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}=\frac{A_{x:\overline{n|}}}{\ddot{a}_{x:\overline{n|}}}
[f52]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}
[f53]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}=\frac{A_{x:\overline{n|}}}{\ddot{a}_{x:\overline{m|}}}
[f54]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}
[f55]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}=\overline{A}_{x:\overline{n|}}^{\tfrac{}{}|}&plus;A_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}\tfrac{}{}|}
[f56]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}=\frac{i}{\delta&space;}A_{x:\overline{n|}}^{\tfrac{}{}|}&plus;A_{x:\overline{n|}}^{\tfrac{}{}\tfrac{}{}\tfrac{}{}\tfrac{}{}|}
[f57]: https://latex.codecogs.com/svg.image?\overline{P}_{x:\overline{n|}}
[f58]: https://latex.codecogs.com/svg.image?\overline{P}_{x:\overline{n|}}=\frac{\overline{A}_{x:\overline{n|}}}{\ddot{a}_{x:\overline{n|}}}
[f59]: https://latex.codecogs.com/svg.image?_m\overline{P}_{x:\overline{n|}}
[f60]: https://latex.codecogs.com/svg.image?_m\overline{P}_{x:\overline{n|}}=\frac{\overline{A}_{x:\overline{n|}}}{\ddot{a}_{x:\overline{m|}}}
[f61]: https://latex.codecogs.com/svg.image?\ddot{a}_{x:\overline{n|}}
[f62]: https://latex.codecogs.com/svg.image?p_x
[f63]: https://latex.codecogs.com/svg.image?_np_x
[f64]: https://latex.codecogs.com/svg.image?_nq_x
[f65]: https://latex.codecogs.com/svg.image?_{n|}q_x
[f66]: https://latex.codecogs.com/svg.image?_{n|m}q_x
[f67]: https://latex.codecogs.com/svg.image?q_x
[f68]: https://latex.codecogs.com/svg.image?l_x
[f69]: https://latex.codecogs.com/svg.image?d_x
[f70]: https://latex.codecogs.com/svg.image?D_x
[f71]: https://latex.codecogs.com/svg.image?N_x
[f72]: https://latex.codecogs.com/svg.image?S_x
[f73]: https://latex.codecogs.com/svg.image?C_x
[f74]: https://latex.codecogs.com/svg.image?M_x
[f75]: https://latex.codecogs.com/svg.image?R_x
[f76]: https://latex.codecogs.com/svg.image?\infty
[f77]: https://latex.codecogs.com/svg.image?\ddot{a}_x