# Pendahuluan

Komutasi adalah perubahan bentuk dari sebuah formula untuk menyederhanakan atau memudahkan proses perhitungan. Dalam hal ini komutasi akan fokus pada aktuaria asuransi jiwa.

# Perumusan Formula

![f12]

![f13]

![f14]

![f15]

![f16]

![f17]

# Tabel Komutasi

Penggunaan komutasi dalam aktuaria asuransi jiwa akan menghasilkan suatu tabel komutasi. Tabel komutasi merupakan penggabungan antara [Tabel Mortalita](https://github.com/anotherbeef/cobains/wiki/Fungsi-Survival,-Tabel-Mortalita,-dan-Probabilitas#tabel-mortalita) dan hasil dari komutasi itu sendiri. Tabel komutasi memuat usia dari 0 sampai dengan maksimal dari tabel mortalita atau fungsi survival. Di Indonesia maksimal usia dalam tabel mortalita adalah 111, dengan kata lain probabilitas hidup di indonesia hanya sampai usia 111.

Perlu diperhatikan bahwa isi dari tabel komutasi dipengaruhi oleh kondisi berikut.

*  Jenis kelamin

*  Tingkat bunga/ faktor diskonto

*  Fungsi _survival_/ tabel mortalita

# Contoh Tabel Komutasi

Berikut merupakan contoh dari tabel komutasi dengan ketentuan:

*  Jenis kelamin: **laki-laki**

*  Tingkat bunga: **4.12%**

*  Tabel mortalita: **Tabel Mortalita Indonesia IV 2019**

| ![f1] | ![f2] | ![f3] | Life <br /> (![f4]) | Death <br /> (![f5]) | ![f6]     | ![f7]       | ![f8]        | ![f9]   | ![f10]   | ![f11]     |
| ----- | ----- | ----- | ------------------- | -------------------- | --------- | ----------- | ------------ | ------- | -------- | ---------- |
| 0     | 0.995 | 0.005 | 100000              | 524                  | 100000    | 2385576.709 | 51894605.075 | 503.275 | 5646.169 | 333052.143 |
| 1     | 0.999 | 0.001 | 99476               | 53                   | 95541.546 | 2285576.709 | 49509028.367 | 48.634  | 5142.894 | 327405.974 |
| ...   | ...   | ...   | ...                 | ...                  | ...       | ...         | ...          | ...     | ...      | ...        |
| 110   | 0.408 | 0.592 | 5                   | 3                    | 0.054     | 0.074       | 0.095        | 0.030   | 0.051    | 0.071      |
| 111   | 0     | 1     | 2                   | 2                    | 0.021     | 0.021       | 0.021        | 0.020   | 0.020    | 0.020      |

***

# Daftar Pustaka

[1] Bowers, N.L., et al. 1997. Actuarial Mathematics. USA: The Society of Actuaries


[f1]: https://latex.codecogs.com/svg.image?x
[f2]: https://latex.codecogs.com/svg.image?p_x
[f3]: https://latex.codecogs.com/svg.image?q_x
[f4]: https://latex.codecogs.com/svg.image?l_x
[f5]: https://latex.codecogs.com/svg.image?d_x
[f6]: https://latex.codecogs.com/svg.image?D_x
[f7]: https://latex.codecogs.com/svg.image?N_x
[f8]: https://latex.codecogs.com/svg.image?S_x
[f9]: https://latex.codecogs.com/svg.image?C_x
[f10]: https://latex.codecogs.com/svg.image?M_x
[f11]: https://latex.codecogs.com/svg.image?R_x
[f12]: https://latex.codecogs.com/svg.image?D_x=v^xl_x
[f13]: https://latex.codecogs.com/svg.image?N_x=\sum_{t=0}^{w-x-1}D_x&plus;t
[f14]: https://latex.codecogs.com/svg.image?S_x=\sum_{t=0}^{w-x-1}N_{x&plus;t}
[f15]: https://latex.codecogs.com/svg.image?C_x=v^{x&plus;1}d_x
[f16]: https://latex.codecogs.com/svg.image?M_x=\sum_{t=0}^{\infty}C_{x&plus;t}
[f17]: https://latex.codecogs.com/svg.image?R_x=\sum_{t=0}^{\infty}M_{x&plus;t}
