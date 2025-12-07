# Praktikum Mobile Tugas 6 Pertemuan 8

**Nama:** Khansa Nur Khalisah <br>
**NIM:** H1D023106 <br>
**Shift:** B/E <br>

---
## Dokumentasi
- Form Data
<img src="https://github.com/sasaaa1504/H1D023106_KhansaNurKhalisah_Pertemuan8_PraktikumPemob/blob/main/docs/form.png" alt="form" width="300px">

- Tampil Data
<img src="https://github.com/sasaaa1504/H1D023106_KhansaNurKhalisah_Pertemuan8_PraktikumPemob/blob/main/docs/tampil.png" alt="tampil" width="300px">

- Row Widget
<img src="https://github.com/sasaaa1504/H1D023106_KhansaNurKhalisah_Pertemuan8_PraktikumPemob/blob/main/docs/row.png" alt="row" width="300px">

- Column Widget
<img src="https://github.com/sasaaa1504/H1D023106_KhansaNurKhalisah_Pertemuan8_PraktikumPemob/blob/main/docs/column.png" alt="column" width="300px">

- Hello World
<img src="https://github.com/sasaaa1504/H1D023106_KhansaNurKhalisah_Pertemuan8_PraktikumPemob/blob/main/docs/hello.png" alt="hello" width="300px">

Aplikasi Flutter untuk menampilkan data mahasiswa dengan perhitungan umur otomatis.

## Fitur Aplikasi

- Form input data mahasiswa (Nama, NIM, Tahun Lahir)
- Validasi input form
- Perhitungan umur otomatis
- Navigasi antar halaman dengan passing data

## Proses Passing Data dari Form ke Tampilan Data

### 1. **Konsep Dasar**

Passing data di Flutter menggunakan mekanisme **constructor parameters** yang dikirim melalui navigator saat berpindah halaman.

### 2. **Langkah-langkah Detail**

#### **Step 1: Membuat Controller di Form**

Di file [`form_data.dart`](lib/ui/form_data.dart), kita menggunakan `TextEditingController` untuk menangkap input user:

```dart
final _namaController = TextEditingController();
final _nimController = TextEditingController();
final _tahunLahirController = TextEditingController();
```

**Penjelasan:**
- `TextEditingController` berfungsi untuk mengambil dan mengelola text dari `TextFormField`
- Setiap field memiliki controller sendiri untuk mengakses nilainya

#### **Step 2: Mengirim Data Melalui Navigator**

Ketika tombol Submit ditekan, data dikirim ke halaman `TampilData`:

```dart
void _submitForm() {
  if (_formKey.currentState!.validate()) {
    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => TampilData(
          nama: _namaController.text,
          nim: _nimController.text,
          tahunLahir: int.parse(_tahunLahirController.text),
        ),
      ),
    );
  }
}
```

**Penjelasan:**
- `Navigator.push()` digunakan untuk berpindah ke halaman baru
- `MaterialPageRoute` membuat route untuk halaman tujuan
- Data dikirim melalui **constructor parameters** widget `TampilData`
- `_namaController.text` mengambil nilai text dari controller
- `int.parse()` mengkonversi string tahun lahir menjadi integer

#### **Step 3: Menerima Data di Halaman Tujuan**

Di file [`tampil_data.dart`](lib/ui/tampil_data.dart), data diterima melalui constructor:

```dart
class TampilData extends StatelessWidget {
  final String nama;
  final String nim;
  final int tahunLahir;

  const TampilData({
    super.key,
    required this.nama,
    required this.nim,
    required this.tahunLahir,
  });
```

**Penjelasan:**
- Parameter `required` memastikan data harus dikirim saat widget dibuat
- Data disimpan sebagai **final properties** yang bisa diakses di seluruh widget
- Type data harus sesuai (String untuk nama/nim, int untuk tahunLahir)

#### **Step 4: Mengolah dan Menampilkan Data**

Data yang diterima kemudian diolah dan ditampilkan:

```dart
int _hitungUmur() {
  int tahunSekarang = DateTime.now().year;
  return tahunSekarang - tahunLahir;
}

@override
Widget build(BuildContext context) {
  int umur = _hitungUmur();
  
  return Text(
    'Nama saya $nama, NIM $nim, dan umur saya adalah $umur tahun',
  );
}
```

**Penjelasan:**
- Fungsi `_hitungUmur()` menghitung umur dari tahun lahir
- `DateTime.now().year` mendapatkan tahun saat ini
- String interpolation `$nama`, `$nim`, `$umur` digunakan untuk menampilkan data
- Data ditampilkan dalam format yang sudah ditentukan


## Cara Menjalankan

```bash
flutter run
```

## Struktur File

```
lib/
├── main.dart              # Entry point aplikasi
└── ui/
    ├── form_data.dart     # Form input data
    └── tampil_data.dart   # Halaman tampil data
```
