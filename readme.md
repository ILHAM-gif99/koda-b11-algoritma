# Algoritma

## Memindahkan Air Di Dalam Gelas
**Langkah-Langkah**
1. Mulai
2. Siapkan Gelas Kosong
3. Masukkan gelas berisi kopi ke dalam gelas kosong
4. Masukkan gelas berisi teh ke dalam gelas yg bekas gelas kopi
5. Masukkan Gelas yg berisi Kopi ke dalam Gelas yg berisi Teh sebelumnya
6. Gelas berisi kopi dan teh sudah berpindah tempat
7. Selesai

## Menentukan bilangan ganjil dan genap

### DESKRIPTIF
**Langkah-Langkah**
1. Mulai
2. Masukkan angka
3. Jika sisa angka habis di bagi 2 = 0, maka
4. Tampilkan bilangan genap
5. Jika tidak tampilkan bilangan ganjil
6. Selesai

### FLOWCHART
```mermaid

flowchart LR

A@{ shape: circle, label: "Mulai"}
B@{ shape: lean-l, label: "Angka"}
C@{ shape: diamond, label: "%2 == 0"}
D@{ shape: lean-l, label: "Bilangan Genap"}
E@{ shape: lean-l, label: "Bilangan Ganjil"}
F@{ shape: dbl-circ, label: "Selesai"}

A-->B
B-->C
C-->|Iya|D
C-->|Tidak|E
D & E --> F
```

### PSEUDO CODE

```sh
DECLARE Angka : INTEGER

OUTPUT " Masukkan Angka"
INPUT Angka
IF (Angka MOD 2) = 0 THEN
    OUTPUT Angka, " Bilangan Genap"
ELSE
    OUTPUT Angka, " Bilangan Ganjil"
ENDIF
```

## Menghitung Luas dan Keliling Lingkaran
### DESKRIPTIF
**Langkah-Langkah**
1. Mulai
2. Masukkan jari jari lingkaran
3. Jika jari jari lingkaran sisa hasil bagi dengan 7 adalah 0 maka tentukan phi 22/7
4. jika tidak maka tentukan phi 3,14
4. Kemudian hitung luas lingkaran dengan rumus jari jari lingkaran pangkat 2 di kali nilai phi
5. Tampilkan luas
6. Kemudian hitung keliling lingkaran dengan rumus 2 di kali nilai phi di kali jari jari
7. tampilkan keliling
8. selesai

### FLOWCHART
```mermaid

flowchart LR

A@{ shape: circle, label: "Mulai"}
B@{ shape: lean-l, label: "r"}
C@{ shape: diamond, label: "%7 == 0"}
D@{ shape: rect, label: "phi = 22/7"}
E@{ shape: rect, label: "phi = 3,14"}
F@{ shape: rect, label: "luas = phi x r^2"}
G@{ shape: lean-l, label: "luas"}
H@{ shape: rect, label: "keliling = 2 x phi x r"}
I@{ shape: lean-l, label: "keliling"}
J@{ shape: dbl-circ, label: "Selesai"}

A-->B
B-->C
C-->|Iya|D
C-->|Tidak|E
D & E --> F
F --> G
G --> H
H --> I
I --> J
```

### PSEUDO CODE
```sh
DECLARE r : INTEGER
DECLARE phi : REAL
DECLARE luas : REAL
DECLARE keliling : REAL

OUTPUT " Masukkan Jari-Jari"
INPUT r
IF (r MOD 7) = 0 THEN
    phi <- 22/7
ELSE
    phi <- 3.14
ENDIF
luas <- phi * r * r
keliling <- 2 * phi * r

OUTPUT luas
OUTPUT keliling
```