# Quisition Skill Animasi — 3D Storytelling Studio

Skill Claude yang difokuskan pada storytelling animasi 3D untuk YouTube Shorts dan video panjang.

## Fokus utama
- Story development dengan gerbang mutu sebelum prompt visual.
- Unexpected Story Engine: hook tiga detik, ide tak lazim, dan pengungkapan bertahap.
- Character Discovery: cerita memilih jenis karakter; trend-fit research YouTube tanpa meniru IP.
- Character Identity Lock: konsistensi siluet, proporsi, wajah, ekspresi, warna, rig, suara, dan gesture lintas shot/episode.
- Karakter 3D ekspresif: facial expressions, body language, skeleton/armature, rig controls, acting, lip sync.
- Environment 3D: layout, staging, material, depth, atmospheric design.
- Cinematic lighting: key/fill/rim/practical, mood, shadow, exposure, continuity.
- Cinematic camera: shot design, camera rig, tracking, dolly, orbit, crane, Follow Path, continuity.
- Pipeline Blender/manual dan AI-assisted dengan batas kemampuan yang jujur.
- Workflow modular dan hemat konteks untuk Claude Free.

## Prinsip kerja
**Cerita matang → karakter dan dunia → environment/lighting → storyboard/kamera → produksi → QA → YouTube.**
Jangan membuat prompt visual sebelum Story Gate lulus.

## Struktur
```text
SKILL.md
references/
  youtube-storytelling.md
  story-maturity-gate.md
  unexpected-story-engine.md
  character-discovery-trend-lock.md
  3d-character-rig-expression.md
  3d-environment-lighting.md
  qccd-cinematic-camera.md
  storyboard-shotlist.md
  quisition-brand-bible.md
  claude-free-workflow.md
  youtube-publishing-checklist.md
```

## Claude Free
Custom Skills tersedia pada Free dengan syarat Code execution and file creation aktif. Ikuti panduan di `references/claude-free-workflow.md`. Skill tidak menambah usage limit dan tidak membuat Claude otomatis menjalankan Blender atau render.

## Prompt uji
- "Gunakan Quisition Skill. Kerjakan Story Gate saja. Jangan buat prompt visual."
- "Buat karakter orisinal yang paling cocok untuk cerita ini; lakukan trend-fit scan dan Character Identity Lock."
- "Uji konsistensi karakter ini pada 5 shot berbeda; laporkan setiap identity drift."
- "Rancang Tavi dengan expression sheet dan skeleton/armature plan."
- "Buat environment 3D dan lighting plan untuk adegan misteri."
- "Buat storyboard dan QCCD camera sheet untuk adegan emosional."
- "Buat pilot scene 10 detik dengan workflow Blender yang realistis."

## Batas kemampuan
Skill memberi pengetahuan, struktur, prompt, dan instruksi. Pembuatan model, rig, animasi, render, editing, dan upload memerlukan Blender atau tool lain yang benar-benar dijalankan. Identitas Quisition Stories/Tavi masih konsep draft sampai disetujui.
