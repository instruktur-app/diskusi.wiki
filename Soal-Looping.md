# 1
```js
// Mengembalikan urutan bilangan, dan mengetahui apakah bilangan genap/ganjil

// Masukan jumlah bilangan yang ingin dicek, iterasi dari angka 1
const counter = 30;

for (var x = 1; x <= counter; x++) {
    if (x % 2 === 0) {
        console.log(x + " adalah bilangan genap");   
    } else {
        console.log(x + " adalah bilangan ganjil");
    }
}
```

# 2
```js
// Mengembalikan pola * yang menambah di setiap barisnya
//
// contoh: 
// baris = 5
// hasil:
// *
// **
// ***
// ****
// *****


// Masukan jumlah baris
const n = 5;

let stars = "";
for (let i = 1; i <= n; i++) {
  for (let j = 0; j < i; j++) {
    stars += "*";
  }
  stars += "\n";
}
console.log(stars);
```

# 3
```js
// Mengembalikan urutan bilangan, dan mengetahui bilangan kelipatan 3 dan kelipatan 5
// contoh:
// baris = 5
// hasil:
// 1
// 2
// 3 merupakan kelipatan 3
// 4
// 5 merupakan kelipatan 5
//
// catatam: ingat, 15 merupakan kelipatan 3 dan 5.


// Masukan jumlah bilangan yang ingin dicek, iterasi dari angka 1
const counter = 5;

for (let i = 1; i <= counter; i++) {
  if (i % 3 === 0 && i % 5 === 0) {
    console.log( i + " merupakan kelipatan 3 dan 5");
  } else if (i % 3 === 0 ) {
    console.log(i + " merupakan kelipatan 3");
  } else if (i % 5 === 0) {
    console.log(i + " merupakan kelipatan 5" );
  } else {
    console.log(i);
  }
}
```

# 4
```js
// Mengembalikan pola * yang menurun di setiap barisnya
//
// contoh: 
// baris = 5
// hasil:
// *****
// ****
// ***
// **
// *

// Masukan jumlah baris
const n = 5;

//beginanswer
let stars = "";
for (let i = 0; i < n; i++) {
  for (let k = 0; k < n - i; k++) {
    stars += "*";
  }
  stars += "\n";
}
console.log(stars);
```