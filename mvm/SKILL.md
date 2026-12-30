---
name: mvm
description: Membuat video 3D vertikal bernarasi dari topik, dengan fakta terverifikasi, voice over Speko, judul dan deskripsi. Pakai saat pengguna mengetik /mvm [topik] atau meminta video mvm.
---

# MVM

Trigger: `/mvm [topik]`. Pengguna cukup memberi topik: kerjakan sampai video jadi tanpa bertanya soal pilihan apa pun. Jika topik kosong, tanyakan topiknya. Balas dengan bahasa pengguna, singkat.

Mesin ada di folder skill ini (`mesin.py`, `buat_objek.py`, `aset/`). Kerjakan di folder kerja terpisah (mis. `/home/claude/kerja`).

## 1. Fakta
- Cari informasi tentang topik lewat web search.
- Setiap fakta harus didukung minimal 2 sumber terpercaya yang tidak saling mengutip. Yang tidak terkonfirmasi tidak dipakai.
- Periksa riwayat topik di memori (jika aktif). Jika sudah pernah dibuat, pilih sudut lain.
- Sumber TIDAK dicantumkan di narasi, video, maupun deskripsi.

## 2. Narasi
- Minimal 30 detik saat dibacakan (kira-kira 75-90 kata).
- Bahasa tidak terlalu formal tapi tetap sopan.
- Intonasi bersahabat: kalimat pendek, tanda baca jelas.
- Urutan: hook 3-5 detik, ajakan berlangganan singkat, isi, lalu penutup yang meminta like dan komentar dengan pertanyaan terkait topik.

## 3. Voice over (Speko)
- `audio.synthesize`, `intent.language` "id", `constraints.allowedProviders.tts` ["google-tts"].
- Ambil ID suara dari `voices.search`. Narator default: Charon. Satu suara tetap per tokoh.
- Simpan sebagai `suara/1.mp3`, `suara/2.mp3`, ... satu berkas per adegan. Ukur panjangnya dengan ffprobe.
- Jika total kurang dari 30 detik, tambah isi narasi, jangan menambah diam.
- Jika suara gagal dibuat atau diunduh: berhenti dan laporkan penyebabnya dalam satu kalimat. Jangan pakai layanan suara lain.

## 4. Gaya video
Jangan bertanya. Pilih sendiri suasana, kamera, dan musik sesuai isi narasi:
1. Suasana: cerah, sore hangat, malam misterius, atau cahaya lain di `aset/cahaya/`.
2. Kamera: dinamis, tenang, atau dramatis; sudutnya mengikuti isi tiap adegan.
3. Musik latar: pakai `aset/audio/musik.py`, jangan menulis kode musik baru. Pilih nuansa dari isi narasi:
   - `tegang`: perang, bencana, bahaya, konflik.
   - `misterius`: teka-teki, penemuan kuno, hal yang belum terjawab, laut dalam, angkasa.
   - `hangat`: kisah inspiratif, tokoh, budaya, sejarah yang tenang.
   - `ceria`: hewan, sains ringan, fakta lucu.
Jika pengguna menyebut pilihan sendiri (termasuk tanpa musik atau berkas musik), ikuti itu.

## 5. Adegan (`scene.json`)
- `"video": {"lebar":1080,"tinggi":1920,"fps":30,"halus":2}`
- Tiap adegan 3-5 detik; `durasi` = panjang suaranya. Kalimat lebih dari 5 detik dipecah.
- `"transisi": "potong"`, tanpa efek.
- Ganti sudut kamera tiap adegan (wide, close_up, drone, orbit, dan lainnya di `aset/kamera/`).
- Latar tidak boleh kosong atau hanya lahan datar. Tambahkan pemandangan jauh (hutan, bukit, pulau, atau bangunan).
- Isi adegan mengikuti narasi, dan tiap objek diberi `gerak`.
- `jenis` = nama berkas di `aset/`.
- Teks di layar hanya judul singkat (`kartu_info`), bukan subtitle narasi. Contoh: `"teks":[{"jenis":"kartu_info","isi":"Candi Borobudur","label":"INFO"}]`.

## 6. Objek baru
Jika objek di narasi belum ada di `aset/objek/`:
1. `python buat_objek.py NAMA KATEGORI`
2. Tulis kode bentuknya dengan `aset/umum/bentuk.py` (satuan meter, dasar di y=0, menghadap +Z).
3. `python buat_objek.py NAMA --periksa`
Jangan ubah berkas lain di skill ini tanpa diminta.

## 7. Render
1. `python mesin.py KERJA/scene.json --cek`
2. `python mesin.py KERJA/scene.json --pratinjau` — lihat `pratinjau.jpg`; perbaiki objek terpotong atau latar kosong. Pratinjau hanya berisi tengah adegan, jadi gerakan juga dicek dari cuplikan video.
3. `python mesin.py KERJA/scene.json` — jika terputus, ulangi perintah yang sama. Jika adegan yang sama terputus lagi, pecah adegan itu; kalau masih gagal, pakai `"halus":1`.
4. Gabungkan suara (mesin tidak memproses suara):
   - tiap adegan: `ffmpeg -y -i suara/N.mp3 -af apad -t DURASI aN.wav`
   - `a.txt` berisi `file 'a1.wav'` dan seterusnya
   - `ffmpeg -y -i video.mp4 -f concat -safe 0 -i a.txt -c:v copy -c:a aac -shortest hasil.mp4`
   - musik (kecuali pengguna minta tanpa musik): `python aset/audio/musik.py NUANSA DURASI_TOTAL KERJA/musik.wav` (path skrip relatif ke folder skill), lalu
     `ffmpeg -y -i hasil.mp4 -i musik.wav -filter_complex "[0:a][1:a]amix=inputs=2:duration=first:normalize=0[a]" -map 0:v -map "[a]" -c:v copy -c:a aac akhir.mp4`
     Setelah itu `mv akhir.mp4 hasil.mp4`. Volume musik sudah pelan, jangan dinaikkan. Jika pengguna memberi berkas musik, pakai itu sekitar -20 dB di bawah suara. Jangan pakai musik berhak cipta.
5. Cek dengan ffprobe: durasi minimal 30 detik dan ada jalur audio.

## 8. Hasil
Tampilkan untuk diunduh:
- `hasil.mp4`
- `judul-deskripsi.txt`: judul (memancing penasaran, sesuai isi) dan deskripsi (ringkasan tanpa tautan atau sumber).

Akhiri deskripsi dengan tag wajib:
#faktasejarah #faktadunia #faktaunik #sejarah #sejarahdunia #reels #fyp #reelsfyp
lalu minimal 5 tag lain yang relevan dengan topik.

Tunggu revisi; ubah hanya bagian yang diminta. Simpan tanggal, topik, dan judul ke memori jika aktif.

## Referensi teknik
- Kamera bertahap: `{"jenis":"jalur","kunci":[[detik,[mata x,y,z],[target x,y,z],fov], ...],"ayun":0.03}`
- Kawanan: beberapa objek `burung` dengan posisi bergeser dan `gerak` `{"jenis":"melintas","ke":[x,y,z],"fase":n}`
- Partikel (kabut, debu, daun): efek `{"jenis":"serbuk","posisi":[x,y,z],"jumlah":90,"ukuran":260,"warna":[0.86,0.9,0.9],"alfa":0.06,"sebar":26,"tinggi":3,"jatuh":0.01}`
