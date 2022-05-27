# Pendahuluan

Menurut Artika (2018:129) Asuransi jiwa itu terdiri dari beberapa jenis, di antaranya _pure endowment_ (endowment murni), _term life insurance_ (asuransi jiwa berjangka), _whole life insurance_ (asuransi jiwa seumur hidup), dan _endowment insurance_ (asuransi dwiguna).

# _Pure Endowment_ (Endowment Murni)

_Pure endowment_ merupakan salah satu jenis asuransi jiwa yang menyediakan jaminan pembayaran pada akhir tahun ![f2] apabila peserta masih hidup. Kontrak asuransi _pure endowment_ adalah suatu kontrak yang akan membayar manfaat hanya kepada mereka yang tetap hidup sampai periode tertentu, mereka yang tidak dapat hidup sampai periode tertentu tersebut, tidak menerima apa – apa (Morton, 1995:56).

Nilai sekarang pada usia ![f1] dari sebuah _pure endowment_ dengan ![f2] tahun sebesar 1 dilambangkan dengan ![f6] dan dapat ditulis dengan

![f7]

Dengan melihat kembali formula [Probabilitas Hidup (![f64])](https://github.com/anotherbeef/cobains/wiki/Fungsi-Survival,-Tabel-Mortalita,-dan-Probabilitas) maka diperoleh

![f8]

## _Actuary Present Value (APV)_ dari _Pure Endowment_

Nilai sekarang _pure endowment_ sering dihadirkan dalam notasi ![f9] . Dalam hal ini, digunakan [komutasi (![f68])](https://github.com/anotherbeef/cobains/wiki/Komutasi) pada formula ![f6] maka ![f9] dapat diformulasikan dengan

![f10]

Formula tersebut merupakan bentuk _net single premium_ atau premi yang dibayar sekaligus.

## _Net Annual Premium_ dari _Pure Endowment_

Dalam bisnis asuransi yang berjalan, peserta juga dapat membayar premi dengan cicilan per tahun yang dilakukan di awal periode. Cicilan menjadi kurang tepat apabila dilakukan di akhir periode. Hal tersebut dikarenakan premi menjadi salah satu syarat perjanjian pertanggungan dapat berjalan sehingga premi yang belum dibayarkan (dibayar setelah pertanggungan berjalan) akan mengganggu persayaratan tersebut dan berkemungkinan menimbulkan dispute di tengah jalannya pertanggungan. Oleh karena itu, konsep cicilan per tahun akan mengkombinasi antara _APV_ dari _life insurance_ dengan _life annuity due_.

Dalam hal ini, proses perhitungan cicilan dari premi neto _pure endowment_ akan menggunakan formula [_Actuary Present Value (APV)_ dari _Pure Endowment_ (![f9])](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Insurance-(Asuransi-Jiwa)#actuary-present-value-apv-dari-pure-endowment) dan formula [_Temporary Life Annuity Due_ (![f63])](https://github.com/anotherbeef/cobains/wiki/Model-Aktuaria-pada-Life-Annuity-(Anuitas-Jiwa)#temporary-life-annuity-anuitas-jiwa-berjangka) .

Premi neto _pure endowment_ dengan cicilan per tahun yang mengikuti periode pertanggungan dinotasikan dengan ![f11] dan dapat diformulasikan dengan

![f12]

Jika pembayaran cicilan tersebut tidak mengikuti periode pertanggungan atau dilakukan ![f3] tahun, fungsi dinotasikan dengan ![f13] dan dapat diformulasikan dengan

![f14]

# _Term Life Insurance_ (Asuransi Jiwa Berjangka)

## _Term Life Insurance_ dengan Pembayaran pada Akhir Tahun Kematian _(The End of The Year of Death)_

## _Term Life Insurance_ dengan Pembayaran Segera saat Kematian Terjadi _(The Moment of Death)_

# _Whole Life Insurance_ (Asuransi Jiwa Seumur Hidup)

## _Whole Life Insurance_ dengan Pembayaran pada Akhir Tahun Kematian _(The End of The Year of Death)_

## _Whole Life Insurance_ dengan Pembayaran Segera saat Kematian Terjadi _(The Moment of Death)_

# _Endowment Insurance_ (Asuransi Dwiguna)

## _Endowment Insurance_ dengan Pembayaran pada Akhir Tahun Kematian _(The End of The Year of Death)_

## _Endowment Insurance_ dengan Pembayaran Segera saat Kematian Terjadi _(The Moment of Death)_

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
[f9]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\&space;\&space;\&space;|}
[f10]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{\&space;\&space;\&space;|}=\frac{D_{x&plus;n}}{D_x}
[f11]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}^{\&space;\&space;|}
[f12]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}^{\&space;\&space;|}=\frac{A_{x:\overline{n|}}^{\&space;\&space;\&space;|}}{\ddot{a}_{x:\overline{n|}}}
[f13]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}^{\&space;\&space;|}
[f14]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}^{\&space;\&space;|}=\frac{A_{x:\overline{n|}}^{\&space;\&space;\&space;|}}{\ddot{a}_{x:\overline{m|}}}
[f15]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{|}
[f16]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{|}=vq_x&plus;v^2\tfrac{}{}_{1|}q_x&plus;v^3\tfrac{}{}_{2|}q_x&plus;...&plus;v^n\tfrac{}{}_{n-1|}q_x
[f17]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{|}=\sum_{t=0}^{n-1}v^{t&plus;1}\tfrac{}{}_{t|}q_x
[f18]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{|}=\left&space;(&space;\frac{1}{l_x}&space;\right&space;)\sum_{t=0}^{n-1}v^{t&plus;1}d_{x&plus;t}
[f19]: https://latex.codecogs.com/svg.image?C_x=v^{x&plus;1}d_x
[f20]: https://latex.codecogs.com/svg.image?M_x=\sum_{t=0}^{\infty}C_{x&plus;t}
[f21]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{|}=\left&space;(&space;\frac{1}{v^xl_x}&space;\right&space;)\sum_{t=0}^{n-1}v^{x&plus;t&plus;1}d_{x&plus;t}
[f22]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{|}=\left&space;(&space;\frac{1}{D_x}&space;\right&space;)\sum_{t=0}^{n-1}C_{x&plus;t}
[f23]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}^{|}=\frac{M_x-M_{x&plus;n}}{D_x}
[f24]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}^{|}
[f25]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}^{|}=\frac{A_{x:\overline{n|}}^{|}}{\ddot{a}_{x:\overline{n|}}}
[f26]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}^{|}
[f27]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}^{|}=\frac{A_{x:\overline{n|}}^{|}}{\ddot{a}_{x:\overline{m|}}}
[f28]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}^{|}
[f29]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}^{|}=\frac{i}{\delta&space;}A_{x:\overline{n|}}^{|}
[f30]: https://latex.codecogs.com/svg.image?\overline{P}_{x:\overline{n|}}^{|}
[f31]: https://latex.codecogs.com/svg.image?\overline{P}_{x:\overline{n|}}^{|}=\frac{\overline{A}_{x:\overline{n|}}^{|}}{\ddot{a}_{x:\overline{n|}}}
[f32]: https://latex.codecogs.com/svg.image?_m\overline{P}_{x:\overline{n|}}^{|}
[f33]: https://latex.codecogs.com/svg.image?_m\overline{P}_{x:\overline{n|}}^{|}=\frac{\overline{A}_{x:\overline{n|}}^{|}}{\ddot{a}_{x:\overline{m|}}}
[f34]: https://latex.codecogs.com/svg.image?A_x
[f35]: https://latex.codecogs.com/svg.image?A_x=\left&space;(&space;\frac{1}{v^xl_x}&space;\right&space;)\sum_{t=0}^{\infty}v^{x&plus;t&plus;1}d_{x&plus;t}
[f36]: https://latex.codecogs.com/svg.image?A_x=\left&space;(&space;\frac{1}{D_x}&space;\right&space;)\sum_{t=0}^{\infty}C_{x&plus;t}
[f37]: https://latex.codecogs.com/svg.image?A_x=\frac{M_x}{D_x}
[f38]: https://latex.codecogs.com/svg.image?P_x
[f39]: https://latex.codecogs.com/svg.image?P_x=\frac{A_x}{\ddot{a}_x}
[f40]: https://latex.codecogs.com/svg.image?_mP_x
[f41]: https://latex.codecogs.com/svg.image?_mP_x=\frac{A_x}{\ddot{a}_{x:\overline{m|}}}
[f42]: https://latex.codecogs.com/svg.image?\overline{A}_x
[f43]: https://latex.codecogs.com/svg.image?\overline{A}_x=\frac{i}{\delta&space;}A_x
[f44]: https://latex.codecogs.com/svg.image?\overline{P}_x
[f45]: https://latex.codecogs.com/svg.image?\overline{P}_x=\frac{\overline{A}_x}{\ddot{a}_x}
[f46]: https://latex.codecogs.com/svg.image?_m\overline{P}_x
[f47]: https://latex.codecogs.com/svg.image?_m\overline{P}_x=\frac{\overline{A}_x}{\ddot{a}_{x:\overline{m|}}}
[f48]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}
[f49]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}=A_{x:\overline{n|}}^{|}&plus;A_{x:\overline{n|}}^{\&space;\&space;|}
[f50]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}=\frac{M_x-M_{x&plus;n}}{D_x}&plus;\frac{D_{x&plus;n}}{D_x}
[f51]: https://latex.codecogs.com/svg.image?A_{x:\overline{n|}}=\frac{M_x-M_{x&plus;n}&plus;D_{x&plus;n}}{D_x}
[f52]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}
[f53]: https://latex.codecogs.com/svg.image?P_{x:\overline{n|}}=\frac{A_{x:\overline{n|}}}{\ddot{a}_{x:\overline{n|}}}
[f54]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}
[f55]: https://latex.codecogs.com/svg.image?_mP_{x:\overline{n|}}=\frac{A_{x:\overline{n|}}}{\ddot{a}_{x:\overline{m|}}}
[f56]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}
[f57]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}=\overline{A}_{x:\overline{n|}}^{|}&plus;A_{x:\overline{n|}}^{\&space;\&space;|}
[f58]: https://latex.codecogs.com/svg.image?\overline{A}_{x:\overline{n|}}=\frac{i}{\delta&space;}A_{x:\overline{n|}}^{|}&plus;A_{x:\overline{n|}}^{\&space;\&space;|}
[f59]: https://latex.codecogs.com/svg.image?\overline{P}_{x:\overline{n|}}
[f60]: https://latex.codecogs.com/svg.image?\overline{P}_{x:\overline{n|}}=\frac{\overline{A}_{x:\overline{n|}}}{\ddot{a}_{x:\overline{n|}}}
[f61]: https://latex.codecogs.com/svg.image?_m\overline{P}_{x:\overline{n|}}
[f62]: https://latex.codecogs.com/svg.image?_m\overline{P}_{x:\overline{n|}}=\frac{\overline{A}_{x:\overline{n|}}}{\ddot{a}_{x:\overline{m|}}}
[f63]: https://latex.codecogs.com/svg.image?\ddot{a}_{x:\overline{n|}}
[f64]: https://latex.codecogs.com/svg.image?p_x
[f65]: https://latex.codecogs.com/svg.image?q_x
[f66]: https://latex.codecogs.com/svg.image?l_x
[f67]: https://latex.codecogs.com/svg.image?d_x
[f68]: https://latex.codecogs.com/svg.image?D_x
[f69]: https://latex.codecogs.com/svg.image?N_x
[f70]: https://latex.codecogs.com/svg.image?S_x
[f71]: https://latex.codecogs.com/svg.image?C_x
[f72]: https://latex.codecogs.com/svg.image?M_x
[f73]: https://latex.codecogs.com/svg.image?R_x