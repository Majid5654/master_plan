# master_plan

# Tugas Praktikum 1

1. Tugas Praktikum 1: Dasar State dengan Model-View
   Selesaikan langkah-langkah praktikum tersebut, lalu dokumentasikan berupa GIF hasil akhir praktikum beserta penjelasannya di file README.md! Jika Anda menemukan ada yang error atau tidak berjalan dengan baik, silakan diperbaiki.

2. Jelaskan maksud dari langkah 4 pada praktikum tersebut! Mengapa dilakukan demikian?

-untuk menyederhanakan dan merapikan manajemen impor model, serta mempersiapkan struktur aplikasi agar tetap bersih dan mudah. Karena tanpa step 4 kita tetap harus tulis

```dart:
import 'package:my_app/models/plan.dart';
import 'package:my_app/models/task.dart';
```

3. Mengapa perlu variabel plan di langkah 6 pada praktikum tersebut? Mengapa dibuat konstanta ?

-plan digunakan untuk menampung data rencana yang aktif di layar.
Nilainya diinisialisasi dengan const Plan() agar halaman punya data awal yang stabil dan efisien sebelum data sesungguhnya dimuat atau dimodifikasi

4. Lakukan capture hasil dari Langkah 9 berupa GIF, kemudian jelaskan apa yang telah Anda buat!

   ![rslt](/IMG/rslt.gif)

5. Apa kegunaan method pada Langkah 11 dan 13 dalam lifecyle state ?

-Langkah 11 (initState) digunakan untuk menyiapkan controller dan menambahkan listener ketika state pertama kali aktif.

Langkah 13 (dispose) digunakan untuk membersihkan controller ketika state sudah tidak dipakai.

Itu adalah bagian penting dari lifecycle StatefulWidget, memastikan aplikasi berjalan efisien dan bebas kebocoran memori

Kumpulkan laporan praktikum Anda berupa link commit atau repository GitHub ke dosen yang telah disepakati !

# Tugas Praktikum 2: InheritedWidget

2.Jelaskan mana yang dimaksud InheritedWidget pada langkah 1 tersebut! Mengapa yang digunakan InheritedNotifier?

-InheritedWidget adalah widget dasar di Flutter yang digunakan untuk mewariskan (mendistribusikan) data ke widget lain di bawahnya dalam tree tanpa harus meneruskan data lewat parameter (constructor).

```dart:
class PlanProvider extends InheritedNotifier<ValueNotifier<Plan>>
```

InheritedNotifier digunakan karena mampu menurunkan data sekaligus memantau perubahan dari objek ValueNotifier<Plan>. Setiap kali data berubah, widget yang bergantung pada PlanProvider akan otomatis diperbarui tanpa perlu pemanggilan setState() secara manual.

3. Jelaskan maksud dari method di langkah 3 pada praktikum tersebut! Mengapa dilakukan demikian?
   -Dua method getter pada langkah 3 digunakan untuk menghitung jumlah tugas yang telah diselesaikan (completedCount) dan menampilkan pesan progres dalam bentuk teks (completenessMessage). Hal ini dilakukan agar logika perhitungan dipisahkan dari tampilan (UI), sehingga kode menjadi lebih rapi, mudah dipelihara, dan dapat digunakan kembali di bagian lain aplikasi

4.Lakukan capture hasil dari Langkah 9 berupa GIF, kemudian jelaskan apa yang telah Anda buat!

![rslt](/IMG/rslt2.gif)

Ketika kita menambah task baru,maka angka dibawah bertambah, jika task sudah di centang, maka 0 of 1

# Tugas Praktikum 3: State di Multiple Screens

2. Berdasarkan Praktikum 3 yang telah Anda lakukan, jelaskan maksud dari gambar diagram berikut ini!
   Diagram tersebut menjelaskan alur perpindahan halaman (screen) dalam aplikasi Flutter berdasarkan Praktikum 3. Pada bagian kiri, ditunjukkan struktur widget dari halaman pertama yaitu PlanCreatorScreen, yang dimulai dari MaterialApp, dilanjutkan PlanProvider sebagai pengelola data, kemudian halaman PlanCreatorScreen yang menggunakan Column untuk menyusun elemen seperti TextField sebagai tempat input data dan Expanded yang berisi ListView untuk menampilkan daftar rencana. Ketika pengguna menekan tombol untuk melanjutkan, aplikasi menggunakan Navigator.push untuk berpindah ke halaman berikutnya, yaitu PlanScreen. Pada diagram kanan diperlihatkan hierarki widget di halaman PlanScreen yang dimulai dari MaterialApp, lalu PlanScreen, kemudian Scaffold sebagai kerangka dasar tampilan, diikuti Column yang menyusun isi halaman. Di dalamnya terdapat Expanded dengan ListView untuk menampilkan daftar rencana yang disimpan, serta SafeArea yang berisi Text agar konten tidak tertutup notch atau area sistem. Secara keseluruhan, diagram ini menggambarkan alur dari proses input rencana oleh pengguna hingga menampilkan hasilnya di halaman baru melalui Navigator.push.
3. Lakukan capture hasil dari Langkah 14 berupa GIF, kemudian jelaskan apa yang telah Anda buat!

![rslt](/IMG/rslt3gif.gif)
