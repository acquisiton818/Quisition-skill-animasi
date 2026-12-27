# Panduan Animasi Web

- Gunakan CSS transitions/keyframes untuk gerak sederhana.
- Utamakan `transform` dan `opacity` untuk mengurangi layout dan repaint yang mahal.
- Gunakan JavaScript `requestAnimationFrame` untuk gerak yang memerlukan kontrol per-frame; hitung delta time agar gerak tidak bergantung pada refresh rate.
- Hindari loop terus berjalan saat elemen tidak terlihat jika tidak diperlukan.
- Sediakan `prefers-reduced-motion`; jangan menyampaikan informasi hanya melalui gerakan.
- Uji ukuran layar, input keyboard, performa, dan browser target.
- Sertakan instruksi menjalankan contoh serta dependensi.
