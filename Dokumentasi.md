# 📘 jQuery.InputRule – Dokumentasi

`jQuery.InputRule` adalah plugin jQuery ringan dan modular yang memungkinkan kamu menerapkan validasi dan transformasi input secara **chaining** dan **reusable**.

---

## 📦 Instalasi

### 1. Tambahkan jQuery dan Plugin

```html
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
<script src="dist/jquery.inputrule.min.js"></script>
```

---

## 🚀 Cara Penggunaan

### Dasar

```js
$('#namaText')
  .InputRuleChain()
  .required()
  .alphabet(true)
  .number(false)
  .maxlength(50)
  .then(function(val) {
    // Do something with validated value
    console.log(val);
  });
```

---

## 🧩 API Reference

### ✅ Rule Functions

| Function              | Tipe Argumen  | Deskripsi                                                                 |
|-----------------------|----------------|---------------------------------------------------------------------------|
| `.required(true)`     | `boolean`       | Input tidak boleh kosong                                                  |
| `.minlength(5)`       | `number`        | Panjang minimal input                                                     |
| `.maxlength(50)`      | `number`        | Panjang maksimal input (juga set atribut `maxlength`)                    |
| `.alphabet(true)`     | `boolean`       | Izinkan huruf A-Z (dan spasi); `false` → blok semua huruf                |
| `.number(true)`       | `boolean`       | Izinkan angka 0-9; `false` → blok semua angka                            |
| `.alphanumeric(true)` | `boolean`       | Izinkan angka dan huruf; override alphabet/number                        |
| `.noSpecialChar(false)`| `boolean`     | `false` = blok karakter simbol (hanya huruf, angka, spasi)               |
| `.email(true)`        | `boolean`       | Format harus email valid                                                  |
| `.regex(/abc/)`       | `RegExp`        | Pola regex kustom (prioritas tertinggi)                                   |
| `.match('#input2')`   | `selector`      | Bandingkan dengan input lain (untuk konfirmasi password, misalnya)       |

---

### 📥 `.then(callback)`

Callback yang dipanggil saat input berhasil divalidasi.

```js
.then(function(validValue) {
  // Lanjutkan logika, seperti mengisi input lain
});
```

---

### 📤 Validasi Manual (Opsional)

```js
const error = $('#namaText')[0].InputRuleChainInstance?.validate();
if (error) alert(error);
```

> (Dukungan instance global bisa ditambahkan pada versi berikutnya)

---

## 🧪 Contoh Kasus

### Nama Lengkap

```js
$('#nama')
  .InputRuleChain()
  .required()
  .alphabet(true)
  .maxlength(50)
  .then(val => {
    $('#namaHidden').val(val.toUpperCase());
  });
```

---

### Nomor RT

```js
$('#rt')
  .InputRuleChain()
  .required()
  .number(true)
  .maxlength(3)
  .then(val => console.log("RT:", val));
```

---

### Email Validasi

```js
$('#email')
  .InputRuleChain()
  .required()
  .email(true)
  .then(val => console.log("Email valid:", val));
```

---

### Password dan Konfirmasi

```js
$('#passwordConfirm')
  .InputRuleChain()
  .match('#password')
  .then(val => console.log("Password cocok"));
```

---

## 📌 Catatan Teknis

- Input akan **dibersihkan otomatis** sesuai rule saat diketik (`input` event).
- Rule seperti `.alphabet()` dan `.number()` tidak akan konflik, karena evaluasi sudah berurutan.
- Prioritas rule: `regex > alphanumeric > alphabet/number > noSpecialChar`

---

## 📄 Lisensi

MIT License  
Bebas digunakan untuk proyek pribadi maupun komersial.