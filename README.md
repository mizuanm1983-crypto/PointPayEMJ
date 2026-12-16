# PointPay

PointPay ialah aplikasi web yang membantu ibu bapa mengurus tugasan harian anak. Anak boleh hantar bukti tugasan, kumpul mata selepas semakan ibu bapa dan tebus ganjaran seperti masa skrin tambahan.

**[Buka demo PointPay](https://pointpay-demo.web.app/)**

Demo boleh dibuka terus dalam pelayar telefon atau komputer tanpa pemasangan.

## Apa yang boleh dicuba?

- **Utama** — Pilih profil Adam atau Sara, lihat baki mata dan pilih tugasan harian atau bonus.
- **Hantar Bukti Tugasan** — Pilih gambar sendiri atau guna bukti contoh untuk mencuba aliran demo.
- **Admin** — Semak bukti, luluskan tugasan atau minta anak buat semula.
- **Tebus** — Gunakan mata untuk menebus ganjaran. Contohnya, Screen Time 30 Minit berharga 30 mata.
- **Rekod** — Lihat mata yang masuk, bonus dan penebusan.

## Cara cuba demo

1. Pilih profil **Adam** pada skrin Utama.
2. Di bawah **Tugasan Bonus**, tekan **Mula Tugas** pada **Cuci dan Keringkan Baju**.
3. Pilih **Guna bukti contoh**, kemudian tekan **Hantar Bukti**.
4. Buka **Admin** dan tekan **Lulus** pada tugasan yang sama. Adam menerima **20 mata bonus**.
5. Buka **Rekod** untuk lihat bonus itu. Jika mahu, pergi ke **Tebus** dan cuba tebus **Screen Time 30 Minit**.

## Tentang versi ini

PointPay masih di peringkat prototaip. Demo menggunakan profil contoh dan menyimpan perubahan dalam pelayar yang sama. Gunakan satu peranti untuk mencuba keseluruhan aliran kerana data belum diselaraskan antara peranti.

Kod aplikasi berada dalam [index.html](./index.html). Demo dihoskan menggunakan Firebase Hosting.


## Proses pembangunan dari mula

1. **Idea dan keperluan (PRD).** Kami tetapkan cara anak menyiapkan tugasan, menghantar bukti, mendapat mata selepas semakan ibu bapa dan menebus ganjaran. Skop prototaip meliputi lima skrin: Utama, Hantar Bukti Tugasan, Tebus, Rekod dan Admin.
2. **Reka bentuk.** Kami hasilkan dan semak papan visual lima skrin, kemudian pilih Option B: tema indigo gelap, kad baki zamrud, maskot PointPay serta avatar Adam dan Sara. Semakan ini menetapkan label tugasan, kedudukan mata dan ikon ganjaran.
3. **Percubaan alat.** Kami cuba Google Stitch untuk mockup dan Google AI Studio untuk binaan awal. Selepas semakan hasil, kami teruskan dengan membina prototaip dalam kod menggunakan Codex, berpandukan PRD dan visual rujukan.
4. **Bina prototaip interaktif.** Kami bina paparan dan logik dalam satu fail HTML dengan CSS dan JavaScript. Prototaip menyokong pertukaran profil, penghantaran bukti, kelulusan atau permintaan ulang, penebusan dan rekod transaksi. Kami turut tambah tugasan bonus dengan kad kuning-oren untuk kedua-dua profil.
5. **Uji aliran.** Kami semak baki permulaan Adam (145 mata) dan Sara (120 mata), pengasingan data profil, kelulusan sekali sahaja, pengiraan baki selepas penebusan dan rekod bonus. Kami juga semak paparan profil serta tugasan bonus pada laman yang diterbitkan.
6. **Simpan kod di GitHub.** Kod prototaip dimasukkan ke branch `main` sebagai `index.html`. README menerangkan projek dan cara mencuba demo.
7. **Terbitkan demo di Firebase Hosting.** Kami sediakan halaman masuk dan konfigurasi hosting, muat naik pakej melalui Cloud Shell, jalankan deployment ke projek `pointpay-demo`, kemudian buka pautan untuk mengesahkan laman boleh diakses. [Buka demo PointPay](https://pointpay-demo.web.app/).
