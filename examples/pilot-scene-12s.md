# Pilot Scene 01 — "Cahaya yang Dilepaskan"

Status: contoh uji konsep dan production design. Bukan file Blender, rig, animasi, atau render yang sudah dibuat. Tavi mengikuti Brand Bible draft dan belum menjadi desain final yang disahkan.

## Tujuan uji
Menguji satu micro-story 3D berdurasi 12 detik yang memerlukan:
- emosi terbaca melalui wajah dan body language;
- rig tubuh/kerangka yang cukup untuk akting;
- environment 3D yang mendukung blocking;
- lighting yang memandu perhatian;
- tiga shot dengan kamera sinematik dan continuity;
- workflow pilot yang masuk akal bagi kreator solo.

**Format utama:** 16:9, 1920×1080, 24 fps, 12 detik (frame 1–288). Adaptasi Shorts 9:16 dibuat dengan re-blocking, bukan sekadar crop.

## 1. Story Gate

### Logline
Saat menemukan kunang-kunang terperangkap di bawah tudung kaca di rumah kaca tua, Tavi yang gemar mengoleksi benda bercahaya harus memilih antara menyimpan cahaya itu untuk dirinya atau membebaskannya.

### Janji emosional
Penasaran → iba → keputusan kecil yang hangat → keajaiban lembut.

### Mesin dramatik
- Protagonis: Tavi, burung fantasi kecil.
- Want: mendapatkan cahaya kunang-kunang untuk koleksinya.
- Need: menghargai makhluk hidup, bukan memperlakukannya sebagai benda koleksi.
- Flaw: cepat menganggap hal menarik sebagai temuan untuk dimiliki.
- Hambatan: kunang-kunang terjebak di bawah tudung kaca yang miring dan retak.
- Stakes: cahaya kunang-kunang melemah; gerakan kasar dapat melukainya.
- Pilihan: Tavi berhenti mengambilnya, lalu mengangkat tepi tudung agar kunang-kunang bisa keluar.
- Payoff: kunang-kunang bebas dan dengan sukarela hinggap sesaat di sayap mekanis Tavi, menerangi wajahnya.

### Beat sheet (12 detik)
| Waktu | Beat | Perubahan dramatik |
|---|---|---|
| 0–3s | Tavi melihat cahaya berdenyut di balik kaca; matanya berbinar dan ia mendekat. | Rasa ingin tahu dan want diperkenalkan. |
| 3–7s | Ia mengulurkan sayap/tangan untuk mengambil tudung, lalu melihat kunang-kunang lemah dan berhenti. | Ia memahami bahwa makhluk itu terperangkap, bukan benda temuan. |
| 7–10s | Tavi mengangkat tepi tudung dengan hati-hati; kunang-kunang terbang keluar. | Pilihan empatik mengubah keadaan. |
| 10–12s | Kunang-kunang hinggap sesaat pada gear sayapnya; Tavi tersenyum kecil, lalu membiarkannya pergi. | Payoff: koneksi tanpa kepemilikan. |

### Story Gate score
| Kriteria | Skor / 2 | Catatan |
|---|---:|---|
| Hook dan premis | 2 | Cahaya berdenyut di bawah kaca terbaca visual. |
| Tujuan protagonis | 2 | Ingin memiliki cahaya untuk koleksi. |
| Konflik/stakes | 1 | Stakes kecil dan intim; perlu terbaca melalui flicker/kelemahan kunang-kunang. |
| Kausalitas/eskalasi | 2 | Mendekat → melihat kondisi → mengubah tindakan → membebaskan. |
| Pilihan protagonis | 2 | Ia memilih melepas, bukan mengambil. |
| Payoff emosional | 2 | Makhluk itu hinggap sukarela sebelum pergi. |
| **Total** | **11/12** | Lulus untuk pilot; stakes perlu diuji dalam animatic. |

## 2. Character performance — Tavi

### Visual lock sementara
- Burung fantasi kecil, tubuh kompak, kepala sedikit besar.
- Teal/biru kehijauan; aksen amber pada mata; satu sayap memiliki mekanisme gear kecil; tas selempang mini.
- Pertahankan proporsi dan ciri khas dari semua shot. Jangan menambahkan aksesori baru di tengah adegan.

### Expression & acting beats
| Beat | Mata/alis/kelopak | Beak/mulut | Pose tubuh/sayap |
|---|---|---|---|
| Penasaran | Pupil mengunci cahaya; kelopak terbuka; alis/feather brow naik | Paruh sedikit terbuka | Kepala miring, torso condong, sayap sedikit maju |
| Menyadari bahaya | Tatapan melembut dan fokus pada kunang-kunang | Paruh menutup perlahan | Gerak berhenti; sayap tertahan di udara |
| Hati-hati | Mata mengikuti posisi tepi kaca | Paruh rapat, konsentrasi | Lutut/kaki menekuk; satu sayap mengangkat kaca perlahan |
| Lega/ajaib | Mata mengikuti kunang-kunang; kelopak naik lembut | Senyum kecil melalui bentuk paruh | Bahu/sayap turun; kepala mengikuti cahaya; tubuh rileks |

Jangan membuat ekspresi berubah seketika. Gunakan anticipation, hold, eye dart, dan reaction beat.

## 3. Skeleton / rig plan

### Minimum viable armature
- ROOT: kontrol global karakter.
- BODY/PELVIS: pusat berat dan squash/stretch terbatas.
- SPINE_01, CHEST, NECK, HEAD: orientasi tubuh, kepala miring, dan reaksi.
- WING_L / WING_R: pangkal, tengah, ujung sayap; tambah control untuk bulu utama bila diperlukan.
- GEAR_WING: parent ke bagian sayap yang tepat; gerak kecil mekanis, bukan berputar terus-menerus.
- LEG_L/R, FOOT_L/R, TOE controls: tumpuan saat mengangkat tudung.
- TAIL: satu atau dua tulang untuk follow-through.
- EYE_TARGET_L/R atau kontrol gaze; eye aim tidak boleh membuat bola mata keluar dari socket.

### Facial rig
Gunakan hybrid sederhana:
- Shape keys: brow up/down, upper lid open/close, squint, beak open, beak smile/soft, cheek/feather puff bila bentuk mendukung.
- Kontrol tulang untuk head tilt dan eye aim.
- Tidak perlu viseme kompleks karena adegan tanpa dialog.
- Blink hanya bila punya fungsi; jangan menutup mata saat tindakan presisi.

### Rig test wajib
Uji pose penasaran, berhenti mendadak, reach, lift, dan relaxed smile. Periksa deformasi bahu/sayap, kaki menapak, gear tidak menembus mesh, dan silhouette terbaca.

## 4. Environment — rumah kaca tua setelah hujan

### Layout
- Set kecil: lantai batu basah, satu bangku/planter, tanaman rambat, jendela kaca tinggi, tudung kaca miring di foreground-middle.
- Tavi masuk dari screen-left dan bergerak ke kanan menuju tudung.
- Kunang-kunang berada dekat lantai pada center-right.
- Sisakan ruang negatif di atas tudung sebagai jalur terbang kunang-kunang.
- Background: jendela berembun dan bentuk tanaman out-of-focus; hindari detail ramai di belakang wajah Tavi.
- Props wajib: tudung kaca retak tetapi aman secara visual, beberapa daun basah, kunang-kunang. Props lain opsional.

### Material/look
- Batu: roughness menengah-tinggi dengan puddle lokal; hindari lantai seperti cermin.
- Kaca: transparan dengan roughness/imperfection ringan; pastikan siluet kunang-kunang tetap terbaca.
- Daun: roughness natural, sedikit wet highlights.
- Logam gear Tavi: metal kusam, bukan chrome.
- Udara: haze tipis hanya di backlight; jangan mengaburkan karakter.

## 5. Cinematic lighting plan

### Motivasi sumber
- **Key:** cahaya bulan biru lembut melalui jendela belakang-kiri; membentuk volume dan memberi arah.
- **Fill:** pantulan lembut dari lantai/batu, rendah agar suasana malam tetap terasa.
- **Rim:** strip backlight dingin dari jendela untuk memisahkan siluet Tavi dari tanaman.
- **Practical:** kunang-kunang amber sebagai sumber kecil yang terlihat; glow-nya memberi aksen pada paruh, mata, dan gear saat dekat.
- **Environment/world:** biru gelap netral, cukup untuk mempertahankan detail shadow.

### Perkembangan lighting
- Shot 1: ruangan dominan cool blue; titik amber kecil menjadi hook.
- Shot 2: saat Tavi mendekat, amber glow sedikit menghangatkan mata/paruh; jangan menaikkan exposure seluruh frame.
- Shot 3: saat kunang-kunang bebas, amber bergerak pada gear dan wajah; background tetap cool. Kontras warna menyampaikan payoff.

### Lighting continuity
Jangan mengubah arah moon key antar-shot. Animasi glow kunang-kunang halus dan terkontrol; hindari flicker cepat. Lindungi highlight kaca dan titik cahaya agar tidak clipping. Buat grayscale/value pass untuk memastikan Tavi dan kunang-kunang terbaca.

## 6. Storyboard & cinematic camera

**Master geography:** jendela di belakang-kiri; tudung kaca di center-right; Tavi bergerak kiri ke kanan; kunang-kunang tetap di bawah tudung hingga Shot 3. Semua shot berada pada sisi sumbu aksi yang sama.

| Shot | Time / frames | Framing & lens | Aksi/performance | Kamera |
|---|---|---|---|---|
| 01 | 0–3s / 1–72 | Wide 35mm | Tavi masuk frame; cahaya amber berdenyut di bawah tudung. | Slow dolly-in 20–30 cm, sedikit turun untuk menemukan sumber cahaya. |
| 02 | 3–7s / 73–168 | Medium close-up 65mm | Tavi condong ingin mengambil, melihat kunang-kunang lemah, lalu berhenti. | Push-in halus 5–8 cm; settle saat ekspresi berubah. |
| 03 | 7–12s / 169–288 | Medium 50mm | Tavi mengangkat kaca; kunang-kunang keluar dan hinggap di gear; Tavi melepasnya. | Gentle lateral follow/pan kecil mengikuti cahaya, berhenti saat kunang-kunang hinggap. |

### Camera motivation
- Shot 01: dolly-in mengundang penonton masuk ke misteri.
- Shot 02: push-in menekankan perubahan niat Tavi, bukan sekadar close-up cantik.
- Shot 03: follow singkat mengarahkan mata pada kebebasan kunang-kunang; berhenti untuk memberi ruang payoff.
- Hindari orbit 360°, whip pan, handheld shake, dan gerakan kamera ganda yang tidak diperlukan.

### Blender camera setup
- Project: 24 fps, frames 1–288.
- Buat tiga kamera terpisah atau satu kamera dengan keyframed cuts; gunakan tiga kamera untuk kontrol sederhana.
- Buat Empty bernama CAM_TARGET per shot. Gunakan Track To/Damped Track sesuai orientasi rig yang dipilih dan uji local axis kamera.
- Shot 01: camera dolly rig pada rail/Bezier Curve sederhana; target Empty di tudung/kunang-kunang. Jika memakai Follow Path, animasikan Offset Factor 0.05 → 0.22 pada frame 1–72 dengan easing lembut, atau gunakan Evaluation Time sesuai setup Curve. Ikuti target dengan tracking constraint.
- Shot 02: kamera parent ke dolly Empty; keyframe maju 5–8 cm pada frame 73–168. Fokus pada mata Tavi saat ekspresi berubah.
- Shot 03: kamera medium dengan pan/tracking ringan; keyframe target dari kunang-kunang ke gear Tavi dan tahan pada frame 260–288.
- Gunakan ease-in/ease-out hanya pada awal/akhir gerak; jangan overshoot.
- Periksa framing pada frame awal, tengah, akhir; periksa kamera tidak menembus daun, tudung, atau karakter.
- Jika Follow Path dipakai, pastikan orientasi local axis benar dan tracking target tidak menyebabkan roll. Referensi Blender: https://docs.blender.org/manual/en/5.1/animation/constraints/relationship/follow_path.html

## 7. Animation timing detail
- 1–24: Tavi melangkah masuk dan berhenti saat melihat cahaya.
- 25–48: eye dart ke cahaya; kepala miring; tubuh condong.
- 49–72: sayap maju perlahan, anticipation sebelum menyentuh tudung.
- 73–108: reach; mata menyempit fokus.
- 109–132: melihat kunang-kunang lemah; gerak sayap berhenti; kepala turun sedikit.
- 133–168: hold/reaction; keputusan empatik terbaca.
- 169–216: angkat tudung perlahan; follow-through kecil pada sayap dan tas.
- 217–240: kunang-kunang terbang keluar dengan arc lembut.
- 241–264: hinggap pada gear; glow memantul ke wajah.
- 265–288: senyum kecil, bahu/sayap rileks; tahan pose akhir.

## 8. Audio
- Ambience: greenhouse malam, hujan menetes jauh, angin sangat lembut.
- Foley: langkah kecil di batu basah, gesekan daun, bunyi kaca ringan saat diangkat.
- SFX: dengung kunang-kunang sangat halus; jangan seperti efek listrik.
- Musik: satu pad/piano note hangat yang masuk setelah Tavi memutuskan melepaskan. Beri ruang hening saat ekspresi berubah.
- Tanpa dialog; cerita harus tetap jelas dalam keadaan mute.

## 9. Asset & solo-creator feasibility
### Wajib
Tavi (model + rig), tudung kaca, kunang-kunang, lantai, jendela, beberapa tanaman, 3 kamera/rig, 4–5 light sources sederhana.

### Reuse
Satu greenhouse dapat dipakai ulang sebagai lokasi serial; tanaman modular; tudung kaca dan firefly reusable sebagai prop/asset; rig Tavi dipakai lintas episode.

### Sederhanakan
- Gunakan satu set kecil, bukan greenhouse luas.
- Gunakan satu kunang-kunang dengan emissive material dan point light kecil.
- Tidak perlu simulasi sayap kompleks atau kaca pecah.
- Gunakan fake bounce/reflection jika render berat.
- Prioritaskan blocking dan ekspresi sebelum detail tanaman/partikel.

## 10. QA pilot
- [ ] Penonton memahami Tavi ingin mengambil cahaya.
- [ ] Kondisi kunang-kunang yang lemah terbaca tanpa dialog.
- [ ] Perubahan ekspresi tidak mendadak.
- [ ] Pilihan Tavi menjadi aksi nyata: ia membuka tudung dan membiarkan kunang-kunang pergi.
- [ ] Rig mampu reach/lift tanpa deformasi buruk.
- [ ] Silhouette dan eye line terbaca di semua shot.
- [ ] Cahaya kunang-kunang menjadi titik perhatian, tidak overexposed.
- [ ] Arah moon key dan screen direction konsisten.
- [ ] Kamera punya motivasi dan tidak mengganggu acting.
- [ ] Total durasi tepat 12 detik.
- [ ] Adegan tetap dapat dipahami tanpa audio.
- [ ] Tidak ada render/rig yang diklaim selesai sebelum diuji di Blender.

## 11. Adaptasi Shorts 9:16
Jangan crop master 16:9 begitu saja:
- Pindahkan Tavi ke lower-center/left, tudung ke lower-right, dan jalur kunang-kunang ke upper-center.
- Pertahankan ruang vertikal untuk jalur terbang dan glow.
- Ubah blocking kamera dan focal length seperlunya agar Tavi, tudung, dan kunang-kunang tetap terbaca.
- Periksa safe area UI YouTube Shorts dan hindari detail penting di tepi.
- Uji ulang close-up dan shot akhir; jangan biarkan mata atau kunang-kunang tertutup overlay UI.

## 12. Test result / next iteration
Status: **design pass only**. Belum diuji melalui animatic atau render.
Tes berikutnya:
1. Buat animatic timing 12 detik dengan placeholder.
2. Render blocking pass grayscale untuk tiga kamera.
3. Uji 5 pose rig utama.
4. Render lighting test low samples untuk tiga mood beats.
5. Tinjau apakah penonton memahami perubahan niat Tavi tanpa dialog.
6. Revisi jika firefly stakes atau pilihan karakter tidak terbaca.
