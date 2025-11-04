# master_plan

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
