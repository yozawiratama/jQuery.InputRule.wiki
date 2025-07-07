# 📘 Validasi di jQuery.InputRule

Plugin `jQuery.InputRule` menyediakan sistem validasi input yang ringan, fleksibel, dan dapat dikustomisasi sepenuhnya. Validasi dilakukan secara **realtime saat input**, dan dapat dikombinasikan dengan feedback visual atau error handler manual.

---

## 🎯 Tujuan Validasi

1. **Validasi Data** – menghasilkan error message sebagai `string` yang bisa diproses oleh developer.
2. **Validasi Visual** – memberikan umpan balik visual ke user (warna merah, pesan error).

---

## ⚙️ Daftar Aturan Validasi yang Didukung

| Rule               | Deskripsi                                                                 |
|--------------------|---------------------------------------------------------------------------|
| `.required()`      | Wajib diisi (tidak boleh kosong setelah `trim`)                           |
| `.minlength(n)`    | Karakter minimal                                                          |
| `.maxlength(n)`    | Karakter maksimal (juga diset sebagai `maxlength` HTML)                   |
| `.alphabet(true)`  | Izinkan huruf A-Z dan spasi (blok simbol dan angka)                       |
| `.number(true)`    | Izinkan angka 0–9 (blok huruf dan simbol)                                 |
| `.alphanumeric(true)`| Izinkan huruf dan angka                                                 |
| `.noSpecialChar(false)`| Blok simbol jika diset ke `false`                                     |
| `.regex(/pattern/)`| Validasi dengan pola regex custom                                         |
| `.email(true)`     | Harus format email yang valid                                             |
| `.match('#input')` | Harus cocok dengan input lain (misal: konfirmasi password)                |
| `.trim(true)`      | Auto-trim input sebelum divalidasi                                        |

---

## ✅ Fungsi Validasi Manual

```js
const error = $('#myInput')[0].InputRuleChainInstance?.validate();
if (error) {
  alert(error);
}
```

> `validate(val)` juga dipanggil otomatis dalam `.then()` setiap kali user mengetik.

---

## ✨ Visual Feedback: 3 Cara

### 1. **Custom dengan `.onInvalid()` dan `.onValid()`**

```js
$('#email')
  .InputRuleChain()
  .required()
  .email(true)
  .onInvalid((el, msg) => {
    $(el).addClass('is-invalid');
    $(el).next('.invalid-feedback').text(msg).show();
  })
  .onValid((el) => {
    $(el).removeClass('is-invalid');
    $(el).next('.invalid-feedback').hide();
  })
  .then((val) => console.log("OK:", val));
```

### 2. **Default: `.useDefaultErrorView()`**

```js
$('#username')
  .InputRuleChain()
  .required()
  .minlength(4)
  .useDefaultErrorView()
  .then(val => console.log("Valid username:", val));
```

#### Default behavior:
- Tambahkan class `.input-error`
- Tambahkan/munculkan `<div class="input-error-message">` setelah input

Tambahkan CSS:
```css
.input-error {
  border-color: #dc3545 !important;
}
.input-error-message {
  color: #dc3545;
  font-size: 0.875rem;
  margin-top: 0.25rem;
  display: none;
}
```

### 3. **Tanpa Tampilan Visual**
> Abaikan `.onInvalid()` dan `.useDefaultErrorView()` → error hanya bisa diambil manual lewat `validate()`.

---

## 🧪 Validasi Berlapis (Prioritas)

Urutan validasi:

1. `required`
2. `minlength`
3. `maxlength`
4. `regex`
5. `email`
6. `match`

---

## 🧱 Integrasi Form & Submit

Jika ingin memvalidasi seluruh form sebelum submit:

```js
const inputs = ['#email', '#username', '#password'];
let errorList = [];

inputs.forEach(id => {
  const input = $(id)[0];
  const error = input.InputRuleChainInstance?.validate();
  if (error) errorList.push(error);
});

if (errorList.length > 0) {
  alert("Terdapat kesalahan:\n" + errorList.join('\n'));
} else {
  // Lanjut submit
}
```

> Pada versi selanjutnya, akan tersedia `.validateNow()` atau `.validateAll()` untuk mempermudah proses ini.

---

## 📄 Lisensi

MIT License