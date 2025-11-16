**Aplikasi Resep Masakan**

**1. Deskripsi Aplikasi**

Aplikasi Resep Masakan adalah aplikasi sederhana berbasis Java Swing yang digunakan untuk mencatat, melihat, dan mengelola berbagai resep makanan. Pengguna dapat menambahkan resep baru, mengubah resep yang sudah ada, dan menghapus resep yang tidak diperlukan. Aplikasi ini dibuat menggunakan konsep pemrograman berorientasi objek (OOP) serta memanfaatkan komponen GUI seperti JFrame, JPanel, JList, JTextArea, dan JButton.

Aplikasi ini sangat ringan dan dirancang agar mudah digunakan.

**2. Fitur Utama**

1. **Menampilkan daftar resep** dalam bentuk JList.
2. **Menambah resep baru** berupa judul dan isi resep.
3. **Mengubah resep yang dipilih** pada daftar.
4. **Menghapus resep yang tidak diperlukan**.
5. **Menampilkan isi resep secara otomatis** saat dipilih.
6. **Dilengkapi beberapa resep bawaan**, seperti:

   * Nasi Goreng Sederhana
   * Ayam Goreng Krispi
   * Telur Dadar Sayur

**3. Teknologi yang Digunakan**

* **Java**
* **Java Swing / GUI**
* **NetBeans IDE**
* **Konsep OOP (Class, Constructor, Getter, Setter, Polymorphism sederhana melalui JList)**
**4. Struktur Project**

src/
 ├── model/
 │     └── Resep.java       → Class model penyimpanan data resep
 ├── ui/
 │     └── MainFrame.java   → Tampilan utama aplikasi (GUI)
 └── Main.java              → File yang menjalankan aplikasi

 
Cara Menginstall dan Menjalankan Aplikasi

Import Project ke NetBeans

1. Buka NetBeans.
2. Klik **File > Open Project**.
3. Pilih folder project **AplikasiResepMasakan**.
4. Klik **Open**.

Jalankan Aplikasi

1. Klik kanan file **Main.java**.
2. Pilih **Run File** atau tekan **Shift + F6**.
3. Aplikasi GUI akan muncul.

---
Cara Menggunakan Aplikasi

Menambah Resep

* Masukkan **judul** di TextField.
* Masukkan **isi resep** di TextArea.
* Klik tombol **Tambah**.
* Resep akan muncul pada daftar sebelah kiri.

Mengubah Resep

* Klik salah satu resep pada JList.
* Edit judul atau isi resep.
* Klik tombol **Ubah**.
* Perubahan akan langsung tersimpan.

Menghapus Resep

* Pilih resep yang ingin dihapus.
* Klik tombol **Hapus**.

---
Komponen GUI yang Digunakan

* `JFrame` – sebagai window utama
* `JPanel` – layout panel kiri dan kanan
* `JList` – menampilkan daftar resep
* `JTextField` – input judul resep
* `JTextArea` – input isi resep
* `JButton` – tombol aksi (Tambah, Ubah, Hapus)
* `DefaultListModel` – penyimpanan list dinamis

---

Konsep OOP yang Diterapkan

Encapsulation

Atribut `nama` dan `isi` pada class **Resep** dibuat private dan diakses melalui getter–setter.

Constructor

Digunakan untuk membuat objek baru resep dengan data awal.

Object

Setiap resep yang ditambahkan adalah sebuah objek baru dari class Resep.

toString()

Digunakan untuk mengatur agar JList hanya menampilkan **judul** resep, bukan alamat memory.

---

Contoh Resep Bawaan dalam Aplikasi

Aplikasi berisi beberapa contoh resep awal:

1. Nasi Goreng Sederhana

Berisi bahan dan langkah memasak nasi goreng.

2. Ayam Goreng Krispi

Resep ayam goreng renyah yang mudah dibuat.

3. Telur Dadar Sayur

Resep telur dadar dengan campuran sayuran.

---

10. Lisensi**

Aplikasi ini dibuat untuk keperluan tugas UTS dan bebas digunakan untuk pembelajaran.

