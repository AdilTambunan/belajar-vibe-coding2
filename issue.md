# Fitur: Registrasi User Baru

## Deskripsi Tugas
Tugas ini bertujuan untuk mengimplementasikan fitur registrasi user baru pada backend. Implementasi ini akan melibatkan pembaruan skema database, pembuatan _service layer_ untuk logika bisnis (termasuk hashing password), dan pembuatan _route_ untuk menangani HTTP request.

## Persyaratan (Requirements)

### 1. Skema Database (Drizzle ORM)
Tabel `users` harus diperbarui/dibuat dengan spesifikasi kolom berikut:
- `id`: Integer, Primary Key, Auto Increment
- `name`: Varchar(255), Not Null
- `email`: Varchar(255), Not Null, Unique
- `password`: Varchar(255), Not Null (Harus menyimpan hasil hash dari Bcrypt)
- `created_at`: Timestamp, Default: Current Timestamp

### 2. API Endpoint
- **Method:** `POST`
- **Path:** `/api/users`
- **Request Body:**
  ```json
  {
      "name" : "Adil",
      "email" : "adil@localhost",
      "password" : "rahasia"
  }
  ```
- **Response (Sukses):**
  Status HTTP: `200 OK` (atau `201 Created`)
  ```json
  {
      "data" : "OK"
  }
  ```
- **Response (Error - Email sudah ada):**
  Status HTTP: `400 Bad Request`
  ```json
  {
      "error" : "email sudah terdaftar"
  }
  ```

### 3. Struktur Direktori dan File
Pastikan kode dipisahkan ke dalam struktur berikut di dalam folder `src/`:
- `src/routes/`: Berisi file routing ElysiaJS (contoh: `users-route.ts`). File ini bertanggung jawab untuk mendefinisikan endpoint dan memproses HTTP request/response.
- `src/services/`: Berisi logika bisnis (contoh: `users-service.ts`). File ini bertanggung jawab untuk mengecek email di database, melakukan hash password, dan menyimpan data user ke tabel.

---

## Langkah-langkah Implementasi (Step-by-Step Guide)

Harap ikuti tahapan berikut secara berurutan:

### Tahap 1: Perbarui Skema Database
1. Buka file `src/db/schema.ts`.
2. Pastikan tabel `users` memiliki struktur kolom sesuai dengan persyaratan di atas. Tambahkan kolom `password` menggunakan `varchar('password', { length: 255 }).notNull()`.
3. Jalankan command migrasi Drizzle untuk membuat file migrasi baru:
   ```bash
   bun run db:generate
   ```
4. Jalankan command untuk mem-push skema ke database MySQL:
   ```bash
   bun run db:push
   ```

### Tahap 2: Buat Service (Logika Bisnis)
1. Karena kita menggunakan Bun, hashing bisa langsung memanfaatkan modul internal `Bun.password` yang mendukung algoritma bcrypt. Atau, Anda juga boleh menginstall `bcrypt` secara manual (`bun add bcrypt` & `bun add -d @types/bcrypt`).
2. Buat folder `src/services/` jika belum ada.
3. Buat file `src/services/users-service.ts`.
4. Di dalam file ini, buat dan ekspor sebuah fungsi (contoh: `registerUser(payload)`).
5. Logika di dalam fungsi `registerUser`:
   - Lakukan query ke database menggunakan Drizzle (`db.select()`) untuk mencari user dengan email yang sesuai dari payload.
   - Jika email ditemukan, lemparkan pesan error (contoh: `throw new Error("email sudah terdaftar")`).
   - Jika email belum ada, lakukan hash pada password dari payload.
   - Lakukan perintah `INSERT` ke tabel `users` menggunakan Drizzle dengan data `name`, `email`, dan `password` (yang sudah di-hash).

### Tahap 3: Buat Route (Endpoint API)
1. Buat folder `src/routes/` jika belum ada.
2. Buat file `src/routes/users-route.ts`.
3. Di dalam file ini, definisikan instance ElysiaJS baru yang memiliki method `POST /api/users`.
4. Di dalam _handler_ route tersebut:
   - Ambil tipe data `name`, `email`, dan `password` dari parameter `body`.
   - Gunakan blok `try-catch`.
   - Di dalam blok `try`, panggil fungsi `registerUser` dari `users-service.ts` dengan mengirimkan body. Jika berhasil, return JSON `{"data": "OK"}`.
   - Di dalam blok `catch`, cek error-nya. Jika error berpesan "email sudah terdaftar", atur status code menjadi `400` dan return JSON `{"error": "email sudah terdaftar"}`.

### Tahap 4: Hubungkan Route ke Aplikasi Utama
1. Buka file `src/index.ts` utama.
2. Import file route dari `src/routes/users-route.ts`.
3. Gunakan method `.use()` dari Elysia untuk mendaftarkan route tersebut agar menyatu dengan aplikasi utama.

### Tahap 5: Verifikasi dan Pengujian
1. Jalankan server lokal:
   ```bash
   bun run dev
   ```
2. Coba kirim POST request ke `http://localhost:3000/api/users` menggunakan cURL, Postman, atau ekstensi REST Client.
3. Pastikan pengujian meliputi:
   - Registrasi pertama sukses (mengembalikan `{"data": "OK"}`).
   - Registrasi kedua dengan email yang sama ditolak (mengembalikan `{"error": "email sudah terdaftar"}`).
   - Cek isi database secara manual untuk memastikan password tersimpan sebagai string acak hasil hash (bukan _plain text_).
