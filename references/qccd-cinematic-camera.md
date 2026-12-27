# Quisition Cinematic Camera Director (QCCD)

## Tujuan
Menerjemahkan beat cerita dan emosi menjadi keputusan kamera untuk storyboard, prompt AI video, atau produksi 3D/Blender. Kamera harus membantu penonton memahami ruang, aksi, informasi, atau emosi.

## Prinsip
- Story first: tentukan fungsi dramatik sebelum memilih gerakan.
- Motivation: setiap gerakan punya alasan visual/emosional.
- Readability: aksi, wajah, arah pandang, dan tujuan karakter terbaca.
- Continuity: jaga screen direction, eyeline, axis, posisi, skala, dan arah gerak.
- Restraint: satu gerakan utama per shot sebagai default.
- Performance first: kamera tidak boleh mengalahkan ekspresi/aksi.
- Format-aware: 9:16 dan 16:9 memerlukan blocking berbeda.

## Keputusan kamera per shot
Isi: story beat; perhatian penonton; emosi; subjek/aksi; shot size/angle; gerakan kamera; komposisi awal/akhir; lens/look; fokus; durasi/easing; continuity; metode produksi; risiko.

## Kamus gerakan
| Gerakan | Fungsi dramatik | Risiko |
|---|---|---|
| Static/locked-off | Ketegangan, observasi, komedi timing, momen intim | Datar bila blocking lemah |
| Pan/tilt | Mengikuti aksi atau reveal satu sumbu | Kehilangan subjek |
| Dolly-in/out | Penekanan emosi atau reveal konteks | Melodramatis bila berlebihan |
| Truck/side tracking | Perjalanan lateral dan paralaks | Clipping foreground |
| Follow/tracking | Menyertai karakter bergerak | Framing goyah |
| Orbit | Relasi ruang/perubahan perspektif | Orientasi penonton hilang |
| Crane/pedestal | Reveal ruang/skala | Terasa pamer |
| POV/OTS | Pengalaman subjektif/relasi | Jaga geography dan eyeline |
| Rack focus | Alihkan perhatian antar-subjek | Fokus tanpa motivasi |
| Handheld | Urgensi/subjektivitas | Shake berlebihan |

## Pemetaan emosi
- Penasaran: reveal bertahap, push-in ringan, POV informatif.
- Takut: ruang negatif, framing terhalang, slow push atau locked frame.
- Sedih: shot tenang, jarak, negative space, tahan reaksi.
- Lega/gembira: gerak terbuka dan reveal ringan.
- Kejutan: tahan informasi, cut/reframe jelas, reaction shot.
- Aksi: tracking yang menjaga arah, titik kontak, dan tujuan.
- Komedi: timing, hold, reaction, reframing sederhana.
Pemetaan ini heuristik; kamera statis sering menjadi pilihan terbaik.

## Kontinuitas dan komposisi
- Tetapkan master geography dan garis aksi.
- Jaga aturan 180 derajat kecuali crossing diperjelas dengan shot penghubung.
- Pertahankan eyeline dan screen direction.
- Sisakan lead room di depan arah pandang/gerak.
- Jangan tutupi aksi penting dengan foreground.
- Untuk 9:16, rancang blocking vertikal; jangan hanya crop 16:9.
- Periksa safe area teks/UI Shorts.
- Hindari dutch angle, whip pan, zoom, shake, dan orbit berulang tanpa fungsi.

## Durasi dan easing
Tentukan durasi dari aksi/performa. Gunakan ease-in/ease-out bila perlu settle; linear untuk travel konstan bila tepat. Sisakan settle sebelum dialog/reaksi. Periksa overshoot, jitter, clipping, acceleration spikes, dan motion sickness.

## Implementasi Blender
Pilih metode sederhana:
1. Keyframed camera + animated Empty/target untuk kontrol shot.
2. Follow Path + tracking target untuk camera travel pada Curve.
3. Parented camera rig untuk follow shot dengan offset konsisten.
4. Dolly rig untuk push/pull.
5. Handheld/noise hanya bila termotivasi dan terkontrol.
6. Depth of field untuk mengarahkan perhatian tanpa mengaburkan informasi penting.

### Instruksi Blender per shot
- Camera/rig dan target Empty
- Curve/path (jika dipakai)
- Start/end frame dan path factor/evaluation time
- Posisi/aim awal dan akhir
- Focal length dan focus target
- Constraint/parenting
- Interpolation/easing
- Preview checkpoints dan failure checks

Follow Path memindahkan objek sepanjang Curve dengan animasi Evaluation Time atau Offset Factor; dapat digabung dengan tracking constraint agar kamera tetap mengarah ke target. Periksa dokumentasi Blender sesuai versi software. Jangan mengarang menu/shortcut.

## Prompt kamera AI video
Pisahkan kamera dari deskripsi subjek. Nyatakan shot size/angle, posisi awal, lintasan/arah, kecepatan/easing, target yang dipertahankan, fokus, parallax, kapan berhenti, dan gerakan yang dilarang. Gunakan satu gerakan utama per klip bila model sulit menjaga kontinuitas. Prompt tidak menjamin hasil patuh sempurna.

## Camera continuity sheet
| Shot | Beat/emosi | Size/angle | Komposisi awal → akhir | Move/path | Target/focus | Durasi/easing | Continuity/risiko |
|---|---|---|---|---|---|---|---|

## Review gate
- Apakah kamera punya alasan cerita?
- Apakah penonton tahu harus melihat apa?
- Apakah aksi dan ekspresi tetap terbaca?
- Apakah komposisi awal/akhir tepat?
- Apakah ruang dan arah konsisten?
- Apakah gerakan dapat diproduksi dengan tool tersedia?
- Apakah shot lebih kuat dibanding versi statis?
Jika tidak, sederhanakan atau gunakan kamera statis.

## Hemat produksi
Utamakan locked-off, simple dolly, pan/tilt, dan follow rig reusable. Jangan memaksakan satu gerakan kamera ke semua adegan.
