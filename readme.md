## **ALGORITMA**

### Memindahkan air di dalam gelas

1. **Deskriptif**
    1. Mulai
    2. Siapkan gelas C yang kosong
    3. Pindahkan air di gelas A ke gelas C
    4. kemudian pindahkan air di gelas B ke gelas A
    5. lalu pindahkan air di gelas C ke gelas B
    6. Air yang didalam gelas sudah tertukar
    7. selesai

2. **Flowchart**
```mermaid

flowchart LR

s@{ shape: sm-circ, label: "start"}
p@{ shape: hex, label: "gelas C"}
p2@{ shape: rect, label: "A ke C" }
p3@{ shape: rect, label: "B ke A" }
p4@{ shape: rect, label: "C ke B" }
s2@{ shape: framed-circle, label: "stop" }

s-->p-->p2-->p3-->p4-->s2


```

3. **Pseudo-code**

```sh
DECLARE a : STRING
DECLARE b : STRING
DECLARE c : STRING

    c <- a
    a <- b
    b <- c
    OUTPUT "Gelas a setelah ditukar: ", a
    OUTPUT "Gelas b setelah ditukar: ", b

```
---

### Menentukan bilangan ganjil atau genap

1. **Deskriptif**
    1. Mulai.
    2. siapkan angka yang ingin ditentukan misalnya angka 1-10.
    3. lakukanlah operasi pembagian angka dibagi dengan 2
    4. jika hasil dari pembagian tersebut bulat maka itu genap
    5. jika hasil dari pembagian tersebut tidak bulat maka itu ganjil
    6. angka sudah berhasil ditentukan
    7. selesai

2. **Flowchart**

```mermaid

flowchart LR

s@{ shape: sm-circ, label: "start"}
i@{ shape: lean-r, label: "angka" }
p@{ shape: diamond, label: "angka % 2 = 0" }
o@{ shape: lean-r, label: "ganjil" }
o2@{ shape: lean-r, label: "genap" }
s2@{ shape: framed-circle, label: "stop" }

s --> i --> p
p --ya-->o2 --> s2
p --tidak-->o --> s2

```

3. **Pseudocode**

```sh
DECLARE angka : INTEGER
    INPUT angka
    IF angka MOD 2 = 0 THEN
        OUTPUT "Angka adalah genap"
    ELSE
        OUTPUT "Angka adalah ganjil"
    ENDIF
```
---

### Menghitung luas dan keliling lingkaran

1. **Deskriptif**
    1. mulai
    2. inputkan angka sebagai jari jari lingkaran
    3. jika nilai jari jari kelipatan 7 maka gunakan 22 per 7 untuk nilai pi
    4. jika tidak maka gunakan 3.14 untuk nilai pi
    5. hitung luas dengan rumus pi dikali jari jari dikali jari jari
    6. hitung keliling dengan rumus 2 dikali pi dikali jari jari
    7. tampilkan hasil dari perhitungan luas
    8. tampilkan hasil dari perhitungan keliling
    9. selesai

2. **Flowchart**

```mermaid

flowchart LR

s@{ shape: sm-circ, label: "start" }
i@{ shape: lean-r, label: "r" }
p@{ shape: diamond, label: "r % 7 = 0" }
i2@{ shape: rect, label: "phi = 22/7" }
i3@{ shape: rect, label: "phi = 3.14" }
p2@{ shape: rect, label: "luas = phi * r * r" }
p3@{ shape: rect, label: "keliling = 2 * phi * r" }
o1@{ shape: lean-r, label: "luas" }
o2@{ shape: lean-r, label: "keliling" }
s2@{ shape: framed-circle, label: "stop" }

s-->i-->p
p--ya-->i2
p--tidak-->i3
i2-->p2
i3-->p2
p2-->p3
p3-->o1
o1-->o2
o2-->s2

```

3. **Pseudocode**

```sh
DECLARE r : INTEGER
DECLARE luas : REAL
DECLARE keliling : REAL  
DECLARE phi : REAL

    INPUT r
    IF r MOD 7 = 0 THEN
        phi <- 22 / 7
    ELSE
        phi <- 3.14
    ENDIF
        luas <- phi * r * r
        keliling <- 2 * phi * r
        OUTPUT luas
        OUTPUT keliling
```
