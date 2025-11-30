# Pert 3 - MVC Architecture Implementation

## Deskripsi Proyek
Proyek ini adalah implementasi aplikasi manajemen data mahasiswa menggunakan arsitektur Model-View-Controller (MVC) dalam bahasa Java. Proyek ini dikembangkan sebagai bagian dari tugas Rekayasa Perangkat Lunak (RPL) Pertemuan ke-3.

## Fitur Utama
- **Model-View-Controller (MVC)**: Implementasi clean architecture dengan pemisahan concern
- **Database Integration**: Koneksi ke MySQL untuk persistensi data
- **CRUD Operations**: Operasi Create, Read, Update, Delete untuk data mahasiswa
- **Data Model**: Model mahasiswa dengan atribut NPM, nama, semester, dan IPK

## Struktur Proyek
```
src/
├── main/java/com/mycompany/pert3_51422185/
│   ├── Pert3_51422185.java (Entry Point)
│   ├── model/
│   │   ├── ModelMahasiswa.java (Data Model)
│   │   └── MahasiswaDAO.java (Database Access Object)
│   ├── view/
│   │   └── MahasiswaView.java (User Interface)
│   └── contoller/
│       └── MahasiswaController.java (Business Logic)
└── test/java/ (Unit Tests)
```

## Teknologi yang Digunakan
- **Java 24**: Bahasa pemrograman
- **Apache Maven**: Build tool dan dependency management
- **MySQL**: Database management system
- **MySQL Connector/J 8.0.33**: JDBC driver untuk MySQL

## Komponen Utama

### ModelMahasiswa (Model)
Merepresentasikan data mahasiswa dengan atribut:
- `id`: Identifier unik
- `npm`: Nomor Pokok Mahasiswa
- `nama`: Nama lengkap mahasiswa
- `semester`: Semester mahasiswa
- `ipk`: Indeks Prestasi Kumulatif

### MahasiswaDAO (Data Access Object)
Menangani semua operasi database untuk mahasiswa:
- Read data dari database
- Write data ke database
- Update data mahasiswa
- Delete data mahasiswa

### MahasiswaView (View)
Menampilkan interface kepada pengguna untuk:
- Input data mahasiswa
- Display daftar mahasiswa
- Mengelola tampilan aplikasi

### MahasiswaController (Controller)
Mengontrol logika bisnis dan menghubungkan View dengan Model:
- Memproses input dari user
- Mengakses data melalui DAO
- Mengirim data ke View untuk ditampilkan

## Prasyarat
- Java Development Kit (JDK) 24 atau lebih tinggi
- Apache Maven 3.6 atau lebih tinggi
- MySQL Server
- IDE (NetBeans, IntelliJ IDEA, atau Eclipse)

## Setup dan Instalasi

### 1. Clone Repository
```bash
git clone https://github.com/BillyNabil/Pert-3-RPL.git
cd Pert-3-RPL
```

### 2. Database Configuration
Sesuaikan konfigurasi database di `MahasiswaDAO.java`:
```java
String url = "jdbc:mysql://localhost:3306/nama_database";
String user = "root";
String password = "password_anda";
```

### 3. Build Proyek
```bash
mvn clean package
```

### 4. Jalankan Aplikasi
```bash
mvn exec:java
```

## Cara Penggunaan

1. **Memulai Aplikasi**: Jalankan aplikasi melalui IDE atau terminal
2. **Input Data**: Masukkan data mahasiswa melalui view
3. **Operasi CRUD**: 
   - Tambah mahasiswa baru
   - Lihat daftar mahasiswa
   - Update data mahasiswa
   - Hapus mahasiswa

## Kontribusi
Proyek ini adalah tugas akademik. Kontribusi dapat dilakukan melalui pull request dengan deskripsi yang jelas.

## Author
**Billy Nabil** (ID: 51422185)

## Lisensi
Proyek ini didistribusikan di bawah lisensi MIT.

## Catatan
Ini adalah implementasi tugas Rekayasa Perangkat Lunak Pertemuan ke-3 yang mendemonstrasikan pemahaman tentang:
- Arsitektur MVC
- Database design dan integration
- Object-Oriented Programming (OOP)
- Separation of Concerns
- Clean Code Principles
