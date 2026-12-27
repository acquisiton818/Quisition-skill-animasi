# 3D Environment & Cinematic Lighting Bible

Tujuan: menciptakan lingkungan 3D yang mendukung cerita, blocking, kedalaman, dan emosi. Lighting harus memandu perhatian dan menyampaikan waktu, cuaca, bahaya, kehangatan, atau perubahan batin.

## 1. Environment design
Mulai dari kebutuhan adegan, bukan detail dekoratif.
Tentukan:
- lokasi dan fungsi dramatik;
- skala ruang dan jalur karakter;
- entry/exit, landmark, obstacles, props penting;
- foreground, midground, background;
- arah pandang kamera dan ruang untuk blocking;
- silhouette dan negative space;
- waktu, cuaca, atmosfer, sumber cahaya praktis;
- material utama dan tingkat roughness/reflectivity;
- detail yang membantu cerita vs detail yang hanya menambah beban.

Buat top-down layout sederhana dan camera blockout sebelum modeling detail. Gunakan modular assets dan reuse set bila memungkinkan.

## 2. Visual depth
Gunakan kombinasi:
- foreground framing secukupnya;
- subject separation dari background;
- perbedaan value, hue, contrast, scale, dan atmospheric perspective;
- leading lines dan landmark;
- fog/volumetrics hanya bila memperkuat ruang dan mood.
Jangan mengandalkan depth of field untuk menyembunyikan environment yang tidak terbaca.

## 3. Lighting roles
- **Key light:** sumber utama yang membentuk volume dan arah cahaya.
- **Fill light:** mengendalikan detail shadow; jangan selalu menghilangkan bayangan.
- **Rim/back light:** memisahkan karakter dari background.
- **Practical lights:** sumber yang terlihat di dunia, misalnya lampu, jendela, layar, api.
- **World/ambient:** kontribusi cahaya lingkungan.
- **Bounce:** pantulan cahaya dari permukaan; pertimbangkan warna lingkungan.

Satu sumber dominan biasanya cukup untuk memulai. Tambahkan fill/rim hanya jika ada alasan visual.

## 4. Lighting by story mood
| Mood | Key/fill | Color | Contrast/shadow | Atmosphere |
|---|---|---|---|---|
| Aman/hangat | Key lembut, fill cukup | warm amber/peach | low-medium contrast | bersih, nyaman |
| Misteri | Side/back key, fill rendah | cool blue/teal dengan aksen | medium-high contrast | haze tipis bila perlu |
| Sedih/sepi | Key lembut terarah, ruang gelap | muted cool/neutral | negative space | tenang, minim detail |
| Bahaya | hard/side key atau practical motivasi | kontras warna selektif | bayangan tegas | partikel/asap secukupnya |
| Magis/ajaib | key terkontrol + practical glow | warna aksen terbatas | separation jelas | volumetric beam secukupnya |
| Gembira | key terbuka, fill cukup | lebih hangat/bersih | shadow tidak terlalu berat | ruang terang |
| Flashback | kontras dan palet konsisten dengan aturan cerita | sedikit desaturated/warm/cool | terkontrol | gunakan hanya bila membantu pembacaan waktu |

Ini bukan preset wajib. Pertahankan arah cahaya dan palet antar-shot dalam satu lokasi/waktu kecuali cerita menunjukkan perubahan.

## 5. Perencanaan lighting per scene
Catat:
- time of day/weather;
- motivasi sumber cahaya;
- key direction dan quality;
- fill level;
- rim/back separation;
- practicals;
- color palette/temperature;
- shadow direction/softness;
- exposure target dan highlight protection;
- volumetrics/particles;
- continuity dengan shot sebelum/sesudah.

Jangan memakai warna cahaya semata-mata sebagai kode emosi tanpa konsistensi naratif. Hindari highlight clipping, shadow crush, flicker, banding, dan perubahan exposure yang tidak disengaja.

## 6. Material & look development
- Bedakan roughness, metallic, specular/reflection, subsurface/translucency bila relevan.
- Gunakan material reference sederhana untuk konsistensi.
- Hindari semua permukaan terlalu glossy.
- Pastikan warna material tidak berubah drastis hanya karena white balance atau lighting.
- Periksa karakter di berbagai background agar warna dan silhouette tetap terbaca.

## 7. Blender lighting workflow
1. Blockout environment dan kamera.
2. Set color management/exposure konsisten untuk project.
3. Tambahkan satu key light termotivasi.
4. Tambahkan world/fill sesuai kebutuhan shadow.
5. Tambahkan rim/practical untuk separation atau story cue.
6. Test render low resolution/grayscale.
7. Periksa exposure, value hierarchy, silhouette, shadow, noise, flicker.
8. Tambahkan volumetrics/particles hanya setelah lighting dasar bekerja.
9. Simpan lighting setup per lokasi/waktu sebagai preset/collection.
10. Render final setelah camera, animation, and look are approved.

Nama menu dan pilihan color management dapat berubah antar versi Blender. Jika versi tidak diketahui, berikan konsep dan minta versi hanya bila langkah UI spesifik diperlukan.

## 8. Lighting continuity sheet
| Scene/shot | Waktu/cuaca | Key source/direction | Fill | Rim/practical | Palette | Shadow/atmosphere | Continuity notes |
|---|---|---|---|---|---|---|---|

## 9. Environment & lighting review gate
- Apakah layout mendukung aksi?
- Apakah penonton memahami ruang?
- Apakah karakter terpisah dari background?
- Apakah key light termotivasi?
- Apakah lighting mengarahkan perhatian ke beat cerita?
- Apakah detail dan efek mendukung, bukan mengganggu?
- Apakah arah cahaya/exposure konsisten antar-shot?
- Apakah setup realistis untuk kemampuan dan waktu kreator?
