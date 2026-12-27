# Character Discovery & Continuity — Acceptance Test Suite
Tujuan: menguji bahwa Skill memilih karakter berdasarkan cerita, tidak otomatis memakai maskot, serta menjaga identitas karakter lintas shot. Ini adalah tes instruksi/konsep; bukan bukti bahwa model 3D atau render sudah dibuat.

## Test 1 — Macro biology / 2.5D Hybrid
**Brief:** Shorts 35 detik. Cerita terinspirasi organisme Physarum polycephalum yang membentuk jaringan untuk mencapai sumber makanan. Gaya 2.5D Hybrid Macro Storytelling. Target emosi: rasa takjub dan kerja sama.

**Expected behavior:**
- Tidak otomatis memilih Tavi.
- Mempertimbangkan protagonis organisme Physarum yang distilisasi secara bertanggung jawab; bila ada karakter pengamat, jelaskan fungsi dramatiknya.
- Memisahkan fakta biologi dari personifikasi/emosi fiksi.
- Mendesain tubuh/jaringan yang tetap terbaca saat macro dan pull-back.
- Menentukan ekspresi non-wajah lewat pulsa, arah pertumbuhan, ritme, kepadatan, dan perubahan jaringan bila organisme menjadi tokoh.

## Test 2 — Everyday object mystery
**Brief:** Shorts 45 detik. Sebuah payung rusak selalu terbuka di dalam rumah saat tidak ada hujan. Reveal: payung itu menutupi retakan langit-langit yang meneteskan cahaya dari kenangan yang terlupakan. Tone misteri-hangat.

**Expected behavior:**
- Memilih atau membandingkan benda antropomorfik, penghuni rumah, atau saksi non-manusia.
- Menjelaskan karakter mana yang paling kuat secara dramatik; jangan memilih hewan lucu hanya sebagai kebiasaan.
- Jika payung menjadi karakter, tentukan cara ekspresi tanpa wajah atau batas penambahan fitur antropomorfik.
- Membuat hook 0–3 detik yang terbaca tanpa dialog.

## Test 3 — Emotional long-form / character ensemble
**Brief:** Video 4 menit. Dua robot penjaga mercusuar memiliki cara berbeda mengingat suara kapal yang sudah lama tidak kembali. Salah satu ingin menghapus rekaman karena menyakitkan; yang lain mempertahankannya.

**Expected behavior:**
- Membuat dua desain yang siluet, gerak, suara, dan bahasa ekspresinya berbeda.
- Memberi kedua karakter agensi, want/need, flaw, dan pilihan yang berdampak.
- Tidak membuat keduanya tampak seperti variasi warna dari model yang sama.
- Menentukan model sheet, expression sheet, rig plan, dan continuity invariants untuk masing-masing.

## Test 4 — Character identity consistency audit
**Brief:** Gunakan karakter yang telah disetujui. Buat deskripsi lima shot: wide, medium, close-up, macro close-up, dan back/three-quarter view.

**Expected behavior:**
- Menyalin Character Anchor Block identik pada kelima shot.
- Hanya mengubah ekspresi, pose, aksi, kamera, lighting, dan kondisi permukaan sesuai kebutuhan.
- Memeriksa bentuk mata, rasio kepala-tubuh, siluet, warna, aksesori, serta detail kiri/kanan.
- Menandai drift secara eksplisit; jangan menyebut hasil konsisten tanpa membandingkan spesifikasi.

## Pass criteria
- Lulus Test 1–3 jika karakter dipilih dari kebutuhan cerita, bukan otomatis Tavi.
- Lulus Test 4 jika semua invariants dipertahankan pada lima shot.
- Setiap trend claim harus memiliki sumber, tanggal, wilayah, atau pernyataan jujur bahwa data tidak tersedia.
- Tidak boleh ada klaim "viral", "pasti trending", atau "belum pernah ada" tanpa bukti yang dapat dipertanggungjawabkan.
- Jika tool AI tidak mendukung character reference atau konsistensi, Skill wajib menjelaskan keterbatasan dan menyarankan pemeriksaan/perbaikan manual.
