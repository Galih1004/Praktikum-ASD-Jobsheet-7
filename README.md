1. Perbedaan tampilDataSearch dan tampilPosisi
──────────────────────────────────────────────
• tampilPosisi(double x, int pos)
  Hanya menampilkan INDEKS / POSISI tempat data ditemukan
  di dalam array.

• tampilDataSearch(double x, int pos)
  Menampilkan DETAIL DATA MAHASISWA (nim, nama, kelas, ipk)
  yang ada pada indeks tersebut.

2. Fungsi break pada kode sequential search
────────────────────────────────────────────
Kode:
    if (listMhs[j].ipk == cari) {
        posisi = j;
        break;
    }
 
Perintah break berfungsi untuk MENGHENTIKAN perulangan for
segera setelah data yang dicari ditemukan pertama kali.
Tanpa break, loop akan terus berjalan hingga elemen terakhir
meskipun data sudah ketemu, yang berarti pemborosan waktu
komputasi.

3. Fungsi variabel pos (indeks hasil pencarian)
────────────────────────────────────────────────
  - Mengetahui apakah data ditemukan (pos != -1) atau tidak (pos == -1).
  - Mengakses elemen array listMhs[pos] guna menampilkan
    detail data mahasiswa yang sesuai.
 
4. Jika terdapat lebih dari satu data dengan nilai IPK sama
────────────────────────────────────────────────────────────
Program akan menampilkan DATA PERTAMA yang ditemukan
(indeks terkecil / paling kiri), karena begitu kecocokan
pertama dijumpai, variabel posisi langsung diisi dan perintah
break langsung menghentikan loop.
 
5. Yang terjadi jika break dihapus
────────────────────────────────────
Jika break dihapus, perulangan akan terus berjalan sampai
elemen terakhir array meskipun data sudah ditemukan lebih awal.
Akibatnya, jika ada lebih dari satu mahasiswa dengan IPK yang
sama, variabel posisi akan selalu diperbarui ke indeks yang
TERAKHIR cocok (bukan yang pertama).
 
─────────────────────────────────────────────────────────────
 – BINARY SEARCH
─────────────────────────────────────────────────────────────
 
1. Proses DIVIDE pada kode program
────────────────────────────────────
Proses divide (membagi) dilakukan pada baris:
 
    mid = (left + right) / 2;
 
Baris ini membagi rentang pencarian menjadi dua bagian:
bagian kiri  [left  … mid-1] dan bagian kanan [mid+1 … right].
 
2. Proses CONQUER pada kode program
─────────────────────────────────────
Proses conquer (menyelesaikan sub-masalah) terdapat pada
tiga cabang if-else berikut:
 
    if (cari == listMhs[mid].ipk) {
        return mid;                                   // ← ditemukan
    } else if (listMhs[mid].ipk > cari) {
        return findBinarySearch(cari, left, mid-1);   // ← cari kiri
    } else {
        return findBinarySearch(cari, mid+1, right);  // ← cari kanan
    }
 
3. Fungsi left, right, dan mid
────────────────────────────────
• left  : indeks paling KIRI (awal) dari rentang pencarian saat ini.
• right : indeks paling KANAN (akhir) dari rentang pencarian saat ini.
• mid   : indeks TENGAH hasil perhitungan (left + right) / 2.
 
4. Jika data IPK tidak diinputkan secara urut
──────────────────────────────────────────────
Program masih dapat DIJALANKAN (tidak error/crash), tetapi
HASILNYA BISA SALAH / TIDAK AKURAT. Binary search mengasumsikan
data sudah terurut (ascending). Jika data tidak urut, proses
pembagian rentang menjadi tidak valid sehingga algoritma bisa
"melewati" elemen yang seharusnya cocok dan mengembalikan -1
(tidak ditemukan) meskipun data sebenarnya ada.
 
5. IPK diinputkan dari terbesar ke terkecil (DESC), cari 3.2
──────────────────────────────────────────────────────────────
Contoh array (indeks 0-4): [3.8, 3.7, 3.5, 3.4, 3.2]
 
Dengan kode binary search ASC yang ada:
  Iterasi 1: mid=2, listMhs[2].ipk=3.5 > 3.2 → cari kiri [0,1]
  Iterasi 2: mid=0, listMhs[0].ipk=3.8 > 3.2 → cari kiri [0,-1]
  right < left → return -1  ← SALAH, padahal 3.2 ada di indeks 4
 
Perbaikan – arah pencarian menjadi DESC:
 
    public int findBinarySearchDesc(double cari, int left, int right) {
        int mid;
        if (right >= left) {
            mid = (left + right) / 2;
            if (cari == listMhs[mid].ipk) {
                return mid;
            } else if (listMhs[mid].ipk < cari) {
                // nilai tengah lebih kecil → target ada di KIRI (nilai lebih besar)
                return findBinarySearchDesc(cari, left, mid - 1);
            } else {
                // nilai tengah lebih besar → target ada di KANAN (nilai lebih kecil)
                return findBinarySearchDesc(cari, mid + 1, right);
            }
        }
        return -1;
    }
 
Dengan metode ini, pencarian 3.2 pada array [3.8,3.7,3.5,3.4,3.2]
akan berhasil mengembalikan indeks 4.
 
6. Binary search menentukan data tidak ditemukan
─────────────────────────────────────────────────
Binary search menentukan data tidak ditemukan melalui kondisi
basis rekursi:
 
    if (right >= left) { ... }
    return -1;
 
7. Modifikasi: Input Mahasiswa
──────────────────────────────────────────────
Sudah.