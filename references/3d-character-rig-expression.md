# 3D Character Performance, Facial Expression & Rig Bible

Tujuan: karakter harus bisa berakting, bukan hanya memiliki model yang bagus. Bedakan **modeling**, **rigging**, dan **animation/performance**.

## 1. Character design untuk animasi
Tentukan:
- silhouette yang terbaca dari jauh;
- proporsi dan center of gravity;
- bentuk kepala, torso, tangan/kaki/sayap, ekor;
- joint placement dan batas deformasi;
- bentuk mulut, mata, alis/kelopak, pipi, rahang;
- material dan detail yang tidak mengganggu ekspresi;
- neutral pose, front/side/three-quarter views, scale reference.

Buat model sheet dan expression sheet sebelum detail produksi. Pertahankan rasio kepala/tubuh, warna, aksesori, dan ciri unik antar-shot.

## 2. Skeleton / armature body
Untuk humanoid atau creature, rencanakan hierarchy yang masuk akal:
- root/master control;
- pelvis/hips;
- spine bertingkat dan chest;
- neck/head;
- clavicle/shoulder, upper arm, forearm, wrist/hand/fingers;
- thigh, shin, ankle/foot/toes;
- tail/wing/antenna bila relevan;
- IK/FK controls sesuai kebutuhan animator.

Untuk stylized character, jumlah tulang mengikuti kebutuhan pose, bukan mengejar kompleksitas. Berikan kontrol animator yang mudah dipahami. Pisahkan deformation bones dari animator controls bila rig kompleks.

## 3. Facial rig
Pilih pendekatan sesuai desain dan kemampuan:
- Shape keys/blendshapes untuk bentuk ekspresi dan viseme.
- Bone-based facial rig untuk kontrol kelopak, rahang, alis, dan bagian wajah.
- Hybrid rig untuk kombinasi bentuk dan kontrol.
- Untuk desain sederhana, beberapa shape keys terpilih dapat lebih efisien daripada rig wajah rumit.

Minimum expression library:
- neutral/rest;
- joy;
- sadness;
- anger/frustration;
- fear;
- surprise;
- curiosity;
- disgust/aversion bila sesuai;
- blink, squint, wide eyes;
- mouth open/close dan beberapa viseme untuk dialog.

Ekspresi harus dapat dicampur secara halus. Hindari mengaktifkan semua fitur wajah secara ekstrem sekaligus.

## 4. Acting system
Untuk tiap beat emosi, rancang:
1. thought/intention: apa yang dipikirkan karakter?
2. eye focus: apa yang dilihat?
3. facial change: mata, alis, mulut, rahang.
4. body pose: center of gravity, torso, bahu/sayap, tangan/kaki.
5. gesture: aksi kecil yang punya tujuan.
6. timing: anticipation, hold, reaction, follow-through.
7. silhouette: apakah pose terbaca tanpa detail wajah?

Contoh:
- Penasaran: mata mengunci objek → kepala miring → tubuh condong → jeda mengamati.
- Takut: tatapan mencari jalan keluar → bahu naik/tubuh mundur → gerak tertahan.
- Sedih: pandangan turun → kelopak berat → dada turun → jeda sebelum bergerak.
- Marah: rahang mengencang → alis turun → tubuh condong/menahan → gerak terarah.
- Lega: ketegangan tubuh dilepas → napas/shoulder drop → senyum muncul setelah reaksi.

## 5. Animation workflow
1. Blocking dengan key poses yang jelas.
2. Periksa silhouette, staging, dan line of action.
3. Tambahkan breakdowns dan arcs.
4. Atur timing/spacing.
5. Tambahkan anticipation, overlap, follow-through, secondary action.
6. Polish facial performance dan eye darts.
7. Uji dari wide, medium, close-up.
8. Periksa foot sliding, intersections, deformation, popping, dan pose readability.

Jangan polish wajah sebelum blocking cerita bekerja. Jangan menghidupkan semua bagian tubuh tanpa hierarki aksi.

## 6. Lip sync
- Tentukan dialog/phoneme atau viseme yang dibutuhkan.
- Sinkronkan mulut ke bunyi utama, bukan setiap huruf.
- Jaga jaw opening, lip closure untuk bunyi seperti M/B/P, dan transisi bentuk.
- Ekspresi emosi tetap memimpin; lip sync bukan sekadar mulut membuka-menutup.
- Jika tidak ada dialog, gunakan eye acting dan gesture.

## 7. Rig validation
Checklist:
- [ ] Neutral pose simetris dan nyaman.
- [ ] Joint tidak collapse pada pose ekstrem yang akan dipakai.
- [ ] IK/FK switch tidak menyebabkan pop bila tersedia.
- [ ] Skin weights tidak menarik mesh secara aneh.
- [ ] Mata dapat mengikuti target tanpa menembus socket.
- [ ] Kelopak dan rahang tidak saling menembus.
- [ ] Shape keys tidak merusak volume.
- [ ] Tangan/kaki dapat mencapai prop penting.
- [ ] Silhouette dan ekspresi terbaca di ukuran layar target.
- [ ] Rig cukup sederhana untuk direvisi.

## 8. Output character rig sheet
| Bagian | Desain/struktur | Kontrol | Rentang gerak | Risiko |
|---|---|---|---|---|
| Root/pelvis | | | | |
| Spine/chest | | | | |
| Head/neck | | | | |
| Arms/wings | | | | |
| Legs/feet | | | | |
| Face/eyes | | | | |
| Jaw/mouth | | | | |

Jika tool/versi Blender belum diketahui, jelaskan konsep dan node/control secara umum; jangan mengarang nama tombol atau menu.
