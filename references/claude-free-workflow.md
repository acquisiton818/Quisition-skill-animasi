# Claude Free — Workflow Hemat Konteks untuk Quisition Skill

## Kompatibilitas
Custom Skills tersedia untuk pengguna Claude Free, tetapi fitur ini memerlukan Code execution and file creation/Create and edit files aktif. Ketersediaan dan label menu dapat berubah; ikuti UI Claude saat ini. Skill tidak membuka fitur berbayar, tidak menambah jatah penggunaan, dan tidak menjamin model dapat melakukan render 3D.

## Cara menyiapkan
1. Aktifkan Settings → Capabilities → Code execution and file creation (atau label Create and edit files).
2. Buka Customize → Skills atau halaman Skills sesuai tampilan akun.
3. Pilih upload custom skill dan unggah ZIP skill yang memiliki folder skill serta SKILL.md di dalamnya.
4. Aktifkan skill setelah upload.
5. Uji dengan satu prompt cerita singkat sebelum memulai proyek panjang.

## Cara memakai hemat konteks
- Satu permintaan = satu tahap kerja.
- Mulai dengan "Gunakan Quisition Skill. Kerjakan Gate 1 saja; jangan buat prompt visual dulu."
- Setelah story lulus, lanjut "Kerjakan Gate 2 dan 3 berdasarkan kanon berikut."
- Minta Claude membaca hanya referensi yang diperlukan untuk tahap itu.
- Simpan ringkasan kanon, karakter, lokasi, dan keputusan proyek di file lokal; tempel ringkasannya ke chat baru bila perlu.
- Hindari meminta seluruh naskah, storyboard 80 shot, prompt, SEO, dan tutorial Blender sekaligus.
- Minta tabel/format ringkas untuk shot list, lalu perluas hanya shot yang akan diproduksi.
- Buat satu scene/shot pilot untuk menguji style, rig, lighting, dan kamera sebelum produksi seluruh episode.

## Prompt hemat
### Tahap cerita
"Gunakan Quisition Skill. Baca referensi storytelling saja. Buat 3 logline berbeda, pilih yang paling kuat dengan alasan, lalu kerjakan Story Gate. Jangan buat visual prompt."

### Tahap karakter
"Gunakan cerita yang sudah disetujui. Baca referensi character rig. Buat character bible, expression sheet, skeleton/armature plan, dan acting beats. Tandai keputusan provisional."

### Tahap lingkungan
"Baca referensi 3D environment lighting. Rancang satu lokasi utama, layout, material, key/fill/rim/practical lighting, dan lighting continuity. Prioritaskan reuse dan render sederhana."

### Tahap kamera
"Baca QCCD. Buat storyboard 8–12 shot untuk adegan ini, camera continuity sheet, dan satu instruksi Blender yang dapat diuji. Jangan menambahkan gerakan kamera yang tidak punya motivasi cerita."

### Tahap produksi
"Buat hanya pilot scene 10–15 detik: asset minimum, rig minimum, blocking, lighting, camera, render test, dan QA. Tunjukkan urutan kerja yang bisa saya lakukan manual."

## Handoff note untuk chat baru
Akhiri sesi panjang dengan:
- Project title and format:
- Approved logline:
- Story beats:
- Canon character design:
- Rig/expression plan:
- Environment/layout:
- Lighting palette/setup:
- Camera grammar:
- Decisions approved:
- Open questions:
- Next exact task:

## Batas
Claude dapat merancang, menjelaskan, menulis prompt, dan memberi langkah teknis. Tanpa Blender/tool yang benar-benar tersedia, ia tidak otomatis membuat armature, menggerakkan karakter, menyalakan lampu di scene, merender, atau mengunggah. Jatah penggunaan Claude Free dapat berubah dan tidak dapat ditingkatkan oleh Skill. Simpan checkpoint agar pekerjaan dapat dilanjutkan setelah batas penggunaan tercapai.
