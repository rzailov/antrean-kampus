Profil Mahasiswa Taufik3
Nama: [Muhammad Taufik Ridani]
Peran: [anggota]
Hal yang ingin dipelajari: Git branching dan kolaborasi DevOps.

Di era pengembangan perangkat lunak modern, praktik terbaik Git branching dan kolaborasi DevOps berpusat pada kecepatan integrasi, otomasi, dan keamanan. Alih-alih mempertahankan branch berumur panjang seperti pada GitFlow tradisional, tim masa kini lebih mengandalkan GitHub Flow atau Trunk-Based Development, di mana developer bekerja pada branch singkat berumur kurang dari 1–2 hari dan menggabungkan fitur yang belum rampung ke main di balik feature flag untuk menghindari merge conflict besar. Agar main selalu stabil dan siap rilis kapan saja, branch utama wajib dikunci dengan branch protection serta didukung merge queue, sementara setiap Pull Request berukuran kecil disaring terlebih dahulu oleh pipeline CI/CD otomatis—mulai dari linter, pengujian otomatis, hingga pemindaian keamanan dan secret—sebelum masuk ke tahap code review manusia. Dengan menerapkan Squash & Merge berbasis Conventional Commits untuk menjaga histori tetap rapi serta pendekatan GitOps yang mengelola kode aplikasi maupun infrastruktur melalui Pull Request yang diaudit, kolaborasi tim menjadi jauh lebih cepat, aman, dan mudah dipulihkan saat terjadi insiden.

Strategi percabangan tim kami adalah GitHub Flow.
