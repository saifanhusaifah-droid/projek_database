MariaDB [(none)]> create database perpustakaan;
Query OK, 1 row affected (0.002 sec)

MariaDB [(none)]> use perpustakaan;
Database changed
MariaDB [perpustakaan]> CREATE TABLE anggota (
    ->     id_anggota INT AUTO_INCREMENT PRIMARY KEY,
    ->     nama VARCHAR(100),
    ->     alamat VARCHAR(150),
    ->     tanggal_gabung DATE
    -> );
Query OK, 0 rows affected (0.027 sec)

MariaDB [perpustakaan]> CREATE TABLE buku (
    ->     id_buku INT AUTO_INCREMENT PRIMARY KEY,
    ->     judul VARCHAR(150),
    ->     pengarang VARCHAR(100),
    ->     tahun_terbit INT,
    ->     stok INT
    -> );
Query OK, 0 rows affected (0.032 sec)

MariaDB [perpustakaan]> CREATE TABLE peminjaman (
    ->     id_peminjaman INT AUTO_INCREMENT PRIMARY KEY,
    ->     id_anggota INT,
    ->     id_buku INT,
    ->     tanggal_pinjam DATE,
    ->     tanggal_kembali DATE,
    ->     FOREIGN KEY (id_anggota) REFERENCES anggota(id_anggota),
    ->     FOREIGN KEY (id_buku) REFERENCES buku(id_buku)
    -> );
Query OK, 0 rows affected (0.030 sec)

MariaDB [perpustakaan]> INSERT INTO anggota (nama, alamat, tanggal_gabung) VALUES
    -> ('Andi', 'Jakarta', '2023-01-10'),
    -> ('Budi', 'Bandung', '2023-02-15'),
    -> ('Citra', 'Surabaya', '2023-03-20'),
    -> ('Dewi', 'Makassar', '2023-04-10'),
    -> ('Eka', 'Medan', '2023-05-12'),
    -> ('Fajar', 'Yogyakarta', '2023-06-08'),
    -> ('Gita', 'Palembang', '2023-07-18'),
    -> ('Hani', 'Bali', '2023-08-25'),
    -> ('Indra', 'Pontianak', '2023-09-05'),
    -> ('Joko', 'Malang', '2023-10-12'),
    -> ('Kiki', 'Semarang', '2023-11-01'),
    -> ('Lina', 'Padang', '2023-11-10'),
    -> ('Mira', 'Manado', '2023-12-01'),
    -> ('Nina', 'Kupang', '2024-01-09'),
    -> ('Oka', 'Banjarmasin', '2024-02-14');
Query OK, 15 rows affected (0.009 sec)
Records: 15  Duplicates: 0  Warnings: 0

MariaDB [perpustakaan]> INSERT INTO buku (judul, pengarang, tahun_terbit, stok) VALUES
    -> ('Pemrograman Web', 'Ahmad Fauzi', 2020, 5),
    -> ('Basis Data', 'Siti Rahma', 2019, 7),
    -> ('Algoritma dan Struktur Data', 'Rudi Hartono', 2021, 10),
    -> ('Jaringan Komputer', 'Bambang', 2018, 3),
    -> ('Sistem Operasi', 'Teguh Santoso', 2022, 6),
    -> ('Kecerdasan Buatan', 'Lina Mulyani', 2021, 8),
    -> ('Desain UI/UX', 'Cahya Putri', 2023, 4),
    -> ('Etika Profesi', 'Dwi Nugroho', 2019, 12),
    -> ('Teknologi Informasi', 'Andi Syah', 2020, 9),
    -> ('Manajemen Proyek TI', 'Rina Dewi', 2023, 5),
    -> ('Analisis Data', 'Surya Dharma', 2022, 6),
    -> ('Keamanan Jaringan', 'Ayu Kurnia', 2021, 7),
    -> ('Pemrograman Java', 'Bayu Hidayat', 2020, 8),
    -> ('Pemrograman Python', 'Rika Sari', 2022, 10),
    -> ('Internet of Things', 'Zainal Arifin', 2023, 4);
Query OK, 15 rows affected (0.023 sec)
Records: 15  Duplicates: 0  Warnings: 0

MariaDB [perpustakaan]> INSERT INTO peminjaman (id_anggota, id_buku, tanggal_pinjam, tanggal_kembali) VALUES
    -> (1, 1, '2024-05-01', '2024-05-07'),
    -> (2, 2, '2024-05-03', '2024-05-10'),
    -> (3, 3, '2024-05-05', '2024-05-12'),
    -> (4, 4, '2024-05-06', '2024-05-13'),
    -> (5, 5, '2024-05-07', '2024-05-14'),
    -> (6, 6, '2024-05-08', '2024-05-15'),
    -> (7, 7, '2024-05-09', '2024-05-16'),
    -> (8, 8, '2024-05-10', '2024-05-17'),
    -> (9, 9, '2024-05-11', '2024-05-18'),
    -> (10, 10, '2024-05-12', '2024-05-19'),
    -> (11, 11, '2024-05-13', '2024-05-20'),
    -> (12, 12, '2024-05-14', '2024-05-21'),
    -> (13, 13, '2024-05-15', '2024-05-22'),
    -> (14, 14, '2024-05-16', '2024-05-23'),
    -> (15, 15, '2024-05-17', '2024-05-24');
Query OK, 15 rows affected (0.021 sec)
Records: 15  Duplicates: 0  Warnings: 0

MariaDB [perpustakaan]> select * from anggota;
+------------+-------+-------------+----------------+
| id_anggota | nama  | alamat      | tanggal_gabung |
+------------+-------+-------------+----------------+
|          1 | Andi  | Jakarta     | 2023-01-10     |
|          2 | Budi  | Bandung     | 2023-02-15     |
|          3 | Citra | Surabaya    | 2023-03-20     |
|          4 | Dewi  | Makassar    | 2023-04-10     |
|          5 | Eka   | Medan       | 2023-05-12     |
|          6 | Fajar | Yogyakarta  | 2023-06-08     |
|          7 | Gita  | Palembang   | 2023-07-18     |
|          8 | Hani  | Bali        | 2023-08-25     |
|          9 | Indra | Pontianak   | 2023-09-05     |
|         10 | Joko  | Malang      | 2023-10-12     |
|         11 | Kiki  | Semarang    | 2023-11-01     |
|         12 | Lina  | Padang      | 2023-11-10     |
|         13 | Mira  | Manado      | 2023-12-01     |
|         14 | Nina  | Kupang      | 2024-01-09     |
|         15 | Oka   | Banjarmasin | 2024-02-14     |
+------------+-------+-------------+----------------+
15 rows in set (0.019 sec)

MariaDB [perpustakaan]> select * from buku;
+---------+-----------------------------+---------------+--------------+------+
| id_buku | judul                       | pengarang     | tahun_terbit | stok |
+---------+-----------------------------+---------------+--------------+------+
|       1 | Pemrograman Web             | Ahmad Fauzi   |         2020 |    5 |
|       2 | Basis Data                  | Siti Rahma    |         2019 |    7 |
|       3 | Algoritma dan Struktur Data | Rudi Hartono  |         2021 |   10 |
|       4 | Jaringan Komputer           | Bambang       |         2018 |    3 |
|       5 | Sistem Operasi              | Teguh Santoso |         2022 |    6 |
|       6 | Kecerdasan Buatan           | Lina Mulyani  |         2021 |    8 |
|       7 | Desain UI/UX                | Cahya Putri   |         2023 |    4 |
|       8 | Etika Profesi               | Dwi Nugroho   |         2019 |   12 |
|       9 | Teknologi Informasi         | Andi Syah     |         2020 |    9 |
|      10 | Manajemen Proyek TI         | Rina Dewi     |         2023 |    5 |
|      11 | Analisis Data               | Surya Dharma  |         2022 |    6 |
|      12 | Keamanan Jaringan           | Ayu Kurnia    |         2021 |    7 |
|      13 | Pemrograman Java            | Bayu Hidayat  |         2020 |    8 |
|      14 | Pemrograman Python          | Rika Sari     |         2022 |   10 |
|      15 | Internet of Things          | Zainal Arifin |         2023 |    4 |
+---------+-----------------------------+---------------+--------------+------+
15 rows in set (0.001 sec)

MariaDB [perpustakaan]> select * from peminjaman;
+---------------+------------+---------+----------------+-----------------+
| id_peminjaman | id_anggota | id_buku | tanggal_pinjam | tanggal_kembali |
+---------------+------------+---------+----------------+-----------------+
|             1 |          1 |       1 | 2024-05-01     | 2024-05-07      |
|             2 |          2 |       2 | 2024-05-03     | 2024-05-10      |
|             3 |          3 |       3 | 2024-05-05     | 2024-05-12      |
|             4 |          4 |       4 | 2024-05-06     | 2024-05-13      |
|             5 |          5 |       5 | 2024-05-07     | 2024-05-14      |
|             6 |          6 |       6 | 2024-05-08     | 2024-05-15      |
|             7 |          7 |       7 | 2024-05-09     | 2024-05-16      |
|             8 |          8 |       8 | 2024-05-10     | 2024-05-17      |
|             9 |          9 |       9 | 2024-05-11     | 2024-05-18      |
|            10 |         10 |      10 | 2024-05-12     | 2024-05-19      |
|            11 |         11 |      11 | 2024-05-13     | 2024-05-20      |
|            12 |         12 |      12 | 2024-05-14     | 2024-05-21      |
|            13 |         13 |      13 | 2024-05-15     | 2024-05-22      |
|            14 |         14 |      14 | 2024-05-16     | 2024-05-23      |
|            15 |         15 |      15 | 2024-05-17     | 2024-05-24      |
+---------------+------------+---------+----------------+-----------------+
15 rows in set (0.001 sec)

MariaDB [perpustakaan]> SELECT * FROM anggota
    -> WHERE tanggal_gabung BETWEEN '2023-02-01' AND '2023-08-31';
+------------+-------+------------+----------------+
| id_anggota | nama  | alamat     | tanggal_gabung |
+------------+-------+------------+----------------+
|          2 | Budi  | Bandung    | 2023-02-15     |
|          3 | Citra | Surabaya   | 2023-03-20     |
|          4 | Dewi  | Makassar   | 2023-04-10     |
|          5 | Eka   | Medan      | 2023-05-12     |
|          6 | Fajar | Yogyakarta | 2023-06-08     |
|          7 | Gita  | Palembang  | 2023-07-18     |
|          8 | Hani  | Bali       | 2023-08-25     |
+------------+-------+------------+----------------+
7 rows in set (0.049 sec)

MariaDB [perpustakaan]> SELECT * FROM buku
    -> WHERE tahun_terbit BETWEEN 2020 AND 2022;
+---------+-----------------------------+---------------+--------------+------+
| id_buku | judul                       | pengarang     | tahun_terbit | stok |
+---------+-----------------------------+---------------+--------------+------+
|       1 | Pemrograman Web             | Ahmad Fauzi   |         2020 |    5 |
|       3 | Algoritma dan Struktur Data | Rudi Hartono  |         2021 |   10 |
|       5 | Sistem Operasi              | Teguh Santoso |         2022 |    6 |
|       6 | Kecerdasan Buatan           | Lina Mulyani  |         2021 |    8 |
|       9 | Teknologi Informasi         | Andi Syah     |         2020 |    9 |
|      11 | Analisis Data               | Surya Dharma  |         2022 |    6 |
|      12 | Keamanan Jaringan           | Ayu Kurnia    |         2021 |    7 |
|      13 | Pemrograman Java            | Bayu Hidayat  |         2020 |    8 |
|      14 | Pemrograman Python          | Rika Sari     |         2022 |   10 |
+---------+-----------------------------+---------------+--------------+------+
9 rows in set (0.017 sec)

MariaDB [perpustakaan]> SELECT * FROM peminjaman
    -> WHERE tanggal_pinjam BETWEEN '2024-05-05' AND '2024-05-10';
+---------------+------------+---------+----------------+-----------------+
| id_peminjaman | id_anggota | id_buku | tanggal_pinjam | tanggal_kembali |
+---------------+------------+---------+----------------+-----------------+
|             3 |          3 |       3 | 2024-05-05     | 2024-05-12      |
|             4 |          4 |       4 | 2024-05-06     | 2024-05-13      |
|             5 |          5 |       5 | 2024-05-07     | 2024-05-14      |
|             6 |          6 |       6 | 2024-05-08     | 2024-05-15      |
|             7 |          7 |       7 | 2024-05-09     | 2024-05-16      |
|             8 |          8 |       8 | 2024-05-10     | 2024-05-17      |
+---------------+------------+---------+----------------+-----------------+
6 rows in set (0.002 sec)
# projek_database
