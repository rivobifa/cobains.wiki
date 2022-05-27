# Pendahuluan

_Life annuity_ adalah serial pembayaran yang dibuat secara kontinu atau pada selang yang sama (bulanan, triwulanan, semesteran atau tahunan) kepada seseorang sepanjang individu tersebut hidup (Bowers, 1997:133). Anuitas dapat menjadi solusi apabila peserta menginginkan pembayaran premi tidak dilakukan secara sekaligus, melainkan dengan cicilan per tahun, per semester, per triwulan, atau per bulan. Anuitas juga dapat diterapkan pada jumlah manfaat sehingga pembayarannya juga tidak dilakukan sekaligus.

Berdasarkan lama pembayaran, anuitas dapat dibagi menjadi pembayaran secara terbatas atau dilakukan selamanya (seumur hidup). Berdasarkan waktu pembayaran, anuitas dapat dibagi menjadi pembayaran pada awal periode _(annuity due)_ atau pada akhir periode _(annuity immediate)_.

# _Whole Life Annuity_ (Anuitas Jiwa Seumur Hidup)

Sebuah _life annuity_ sebesar 1 dibayarkan setiap tahun yang dimulai pada akhir tahun jika peserta hidup dan berlanjut sepanjang hidupnya hingga ia meninggal. Anuitas seperti ini disebut sebagai _whole life annuity_, dinotasikan dengan ![f1] dan dapat ditulis sebagai

![f2]

![f3]

Dengan melihat kembali formula [Probabilitas Hidup dan Mati](https://github.com/anotherbeef/cobains/wiki/Fungsi-Survival,-Tabel-Mortalita,-dan-Probabilitas#probabilitas-hidup-dan-mati) maka diperoleh

![f4]

Perhitungan aritmatika menjadi kurang efisien jika dikerjakan secara langsung. Oleh karena itu, akan digunakan komutasi untuk menyederhanakan perhitungan dan memudahkan dalam proses tabulasi. Dalam hal ini, akan didefinisikan

![f5]

![f6]

Selanjutnya, ![f1] dapat diformulasikan dengan

![f7]

![f8]

![f9]

![f10]

Ketika pembayaran ![f1] dimulai pada awal periode, anuitas disebut sebagai _whole life annuity due_ yang dinotasikan dengan ![f11] . Perbedaan antara ![f1] dengan ![f11] hanya terletak pada waktu awal pembayaran dimana ![f1] dimulai dari ![f12] , sedangkan ![f11] dimulai dari ![f13] . Oleh karena itu ![f11] dapat diformulasikan dengan

![f14]

# _Temporary Life Annuity_ (Anuitas Jiwa Berjangka)

Sebuah _life annuity_ sebesar 1 dibayarkan setiap tahun selama peserta hidup yang dimulai pada akhir tahun dan terbatas pada jangka waktu tertentu. Anuitas seperti ini disebut sebagai _temporary life annuity_ dan dinotasikan dengan ![f15] . _Temporary life annuity_ merupakan [_whole life annuity_](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#whole-life-annuity-anuitas-jiwa-seumur-hidup) yang jangka waktu pembayarannya tidak dilakukan sepanjang hidup, melainkan terbatas pada jangka waktu tertentu. Oleh karena itu formula _temporary life annuity_ mirip seperti formula pada [_whole life annuity_](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#whole-life-annuity-anuitas-jiwa-seumur-hidup), hanya saja batas periode pembayaran dari tak hingga diubah menjadi ![f16] sehingga ![f15] dan dapat ditulis sebagai

![f17]

Dengan menggunakan langkah yang sama dengan [_whole life annuity_](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#whole-life-annuity-anuitas-jiwa-seumur-hidup) serta penggunaan [komutasi](https://github.com/anotherbeef/cobains/wiki/Komutasi) maka ![f15] dapat diformulasikan dengan

![f18]

![f19]

Ketika pembayaran ![f15] dimulai pada awal periode, anuitas disebut sebagai _temporary life annuity due_ yang dinotasikan dengan ![f20] . Perbedaan antara ![f15] dengan ![f20] hanya terletak pada waktu awal pembayaran dimana ![f15] dimulai dari ![f12] , sedangkan ![f20] dimulai dari ![f13] . Oleh karena itu ![f20] dapat diformulasikan dengan

![f21]

***

# Daftar Pustaka

[1] Bowers, N.L., et al. 1997. Actuarial Mathematics. USA: The Society of Actuaries


[f1]: https://latex.codecogs.com/svg.image?a_x
[f2]: https://latex.codecogs.com/svg.image?a_x=vp_x&plus;v^2\tfrac{}{}_2p_x&plus;v^3\tfrac{}{}_3p_x&plus;...
[f3]: https://latex.codecogs.com/svg.image?a_x=\sum_{t=1}^{w-x-1}v^t\tfrac{}{}_tp_x
[f4]: https://latex.codecogs.com/svg.image?a_x=\sum_{t=1}^{w-x-1}v^t\frac{l_{x&plus;t}}{l_x}
[f5]: https://latex.codecogs.com/svg.image?D_x=v^xl_x
[f6]: https://latex.codecogs.com/svg.image?N_x=\sum_{t=0}^{w-x-1}D_x&plus;t
[f7]: https://latex.codecogs.com/svg.image?a_x=\sum_{t=1}^{w-x-1}\frac{v^{x&plus;t}}{v^x}\frac{l_{x&plus;t}}{l_x}
[f8]: https://latex.codecogs.com/svg.image?a_x=\frac{1}{v^xl_x}\sum_{t=1}^{w-x-1}v^{x&plus;t}l_{x&plus;t}
[f9]: https://latex.codecogs.com/svg.image?a_x=\frac{1}{D_x}\sum_{t=1}^{w-x-1}D_{x&plus;t}
[f10]: https://latex.codecogs.com/svg.image?a_x=\frac{N_{x&plus;1}}{D_x}
[f11]: https://latex.codecogs.com/svg.image?\ddot{a}_x
[f12]: https://latex.codecogs.com/svg.image?t=1
[f13]: https://latex.codecogs.com/svg.image?t=0
[f14]: https://latex.codecogs.com/svg.image?\ddot{a}=\frac{N_x}{D_x}
[f15]: https://latex.codecogs.com/svg.image?a_{x:\overline{n|}}
[f16]: https://latex.codecogs.com/svg.image?n
[f17]: https://latex.codecogs.com/svg.image?a_{x:\overline{n|}}=vp_x&plus;v^2\tfrac{}{}_2p_x&plus;v^3\tfrac{}{}_3p_x&plus;...&plus;v^n\tfrac{}{}_np_x
[f18]: https://latex.codecogs.com/svg.image?a_{x:\overline{n|}}=\frac{1}{D_x}\sum_{t=1}^{n}D_{x&plus;t}
[f19]: https://latex.codecogs.com/svg.image?a_{x:\overline{n|}}=\frac{N_{x&plus;1}-N_{x&plus;1&plus;n}}{D_x}
[f20]: https://latex.codecogs.com/svg.image?\ddot{a}_{x:\overline{n|}}
[f21]: https://latex.codecogs.com/svg.image?\ddot{a}_{x:\overline{n|}}=\frac{N_x-N_{x&plus;n}}{D_x}