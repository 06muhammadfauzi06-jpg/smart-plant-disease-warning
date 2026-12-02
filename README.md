# Simulasi Smart Plant Disease Warning (tanpa hardware)

Dashboard simulasi berbasis HTML, CSS, dan JavaScript. Tidak memerlukan ESP32, sensor, instalasi aplikasi, atau backend. Cukup buka `index.html` di browser.

## Menjalankan
1. Unduh/clone repository.
2. Buka `index.html` di Chrome, Firefox, atau Edge.
3. Geser slider suhu, kelembapan udara, kelembapan media tanam, dan kebasahan daun.
4. Gunakan tombol **Kondisi normal** dan **Kondisi lembap** untuk demonstrasi cepat.

## Deploy ke GitHub Pages
1. Buat repository GitHub baru, misalnya `simulasi-smart-plant-disease-warning`.
2. Upload seluruh file pada repository ini ke folder root.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu proses selesai. GitHub akan menampilkan URL Pages pada halaman Settings → Pages.

## Aturan skor contoh
- RH ≥ 85%: +35
- Kebasahan daun ≥ 60%: +35
- Suhu 24–32 °C: +15
- Media tanam ≥ 80%: +15
- 0–29 normal, 30–59 waspada, 60–100 risiko tinggi.

**Catatan ilmiah:** simulasi ini hanya memperkirakan risiko berdasarkan kondisi lingkungan. Ini bukan alat identifikasi patogen atau diagnosis penyakit. Ambang dan bobot harus divalidasi dengan data pengamatan bibit kelapa di lapangan.
