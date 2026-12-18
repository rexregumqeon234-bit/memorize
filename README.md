# 💛 Kenangan Kelas Kita — Panduan Setup

Web app ini punya 4 fitur utama:
1. **Rencana Liburan** — voting destinasi liburan (villa / pantai / gunung / pilihan sendiri)
2. **Album Kelas** — galeri foto (5 foto bawaan sudah terpasang) yang bisa discroll, diklik untuk zoom, dan ditambah foto baru (maks 10MB, otomatis dikompres)
3. **Pesan Anonim** — kirim/baca pesan rahasia. Setiap orang **membuat kode pribadinya sendiri**.
4. **Pesan Penutup** — kalimat penutup bahasa Inggris non-formal

File penting:
| File | Fungsi |
| --- | --- |
| `index.html` | Aplikasi utama (yang dibagikan ke teman sekelas) |
| `photos/` | Folder berisi 5 foto bawaan album |

> `codes.html` & `codes.js` sudah **dihapus** — tidak ada lagi kode yang dibuat & dikirim oleh admin.

---

## 🔐 Kode Pribadi (Buat Sendiri)

Setiap teman **memilih kode rahasianya sendiri**, bukan ditentukan oleh admin. Karena itu:

- ✅ Admin **tidak pernah tahu** kode siapa pun.
- ✅ Tidak perlu kirim kode lewat WhatsApp.
- ✅ Yang tersimpan di database hanyalah **hash** (hasil acak), bukan kode aslinya.

**Cara kerjanya:**
1. Saat pertama kali mau membaca pesan, teman memilih namanya lalu **membuat kode pribadi** (min. 4 karakter) di halaman "Lihat Pesan".
2. Kode di-hash (SHA-256) lalu disimpan di database. Kode aslinya tidak pernah keluar dari HP-nya.
3. Setelah itu, untuk membaca pesan: pilih nama → masukkan kode → cocok → semua pesannya muncul.
4. Saat mengirim pesan anonim, pengirim cukup pilih nama tujuan + tulis pesan (tidak butuh kode).

> **Catatan jujur:** kode memang di-hash sehingga admin tidak bisa melihat kodenya. Namun **isi pesan** tetap tersimpan sebagai teks biasa di database, jadi secara teknis pemilik akun Firebase masih bisa membacanya lewat console. Untuk sekelas teman, ini cukup — yang penting kamu bisa jujur: *"aku tidak tahu kode kalian"*. Kalau mau isi pesan juga dienkripsi (admin tidak bisa baca sama sekali), itu bisa ditambahkan, tapi lebih kompleks.

---

## ⚠️ Info Penting: TIDAK pakai Firebase Storage

Sejak **3 Februari 2026**, Firebase Storage wajib pakai **Blaze (billing / kartu kredit)** dan tidak bisa di paket gratis (Spark). Karena itu, aplikasi ini **tidak memakai Storage**.

Foto yang di-upload teman akan **dikompres otomatis di browser** lalu disimpan langsung ke **Firestore** (database). Hasilnya: **tetap gratis 100%, tanpa kartu kredit.** 👍

---

## 🚀 Langkah 1 — Buat Project Firebase

1. Buka **https://console.firebase.google.com** lalu login.
2. Klik **Add project** → beri nama (misal `kenangan-kelas-kita`) → Analytics boleh off → **Create project**.

## 🌐 Langkah 2 — Daftarkan Web App

1. Klik ikon **`</>`** (Web).
2. Isi nickname (bebas) → **Register app**.
3. **Copy** blok `firebaseConfig` yang muncul.
4. Buka `index.html`, cari `const firebaseConfig = { ... }`, lalu **ganti isinya** dengan milikmu, simpan.

> Setelah `apiKey` tidak lagi berisi `PASTE_...`, aplikasi aktif.

## 🗄️ Langkah 3 — Database (Firestore)

1. Di panel kiri, klik **"Databases & Storage"** → **Firestore Database** → **Create database**.
   - *(Tidak menemukannya? Ketik "Firestore" di kolom pencarian pojok kiri atas.)*
2. Pilih lokasi terdekat (misal `asia-southeast2`).
3. Pilih **Production mode** (bukan test mode) lalu **Create**.
4. Setelah dibuat, buka tab **Rules** dan ganti isinya dengan:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

5. Klik **Publish**.

**Selesai! Tidak ada langkah lain.** Semua fitur (pesan, foto, voting, kode pribadi) cukup pakai Firestore.

---

## 🕐 Supaya Bisa Dibuka Selama 1 Tahun (penting!)

**1. Hosting (tempat web diupload) — tidak pernah kedaluwarsa.**
Pakai hosting gratis yang permanen (Netlify/Vercel/GitHub Pages). Situs gratis ini **tidak ada masa berlaku** — selama akun tidak dihapus, web tetap online bertahun-tahun.

**2. Database (Firebase) — atur rules-nya agar tidak "mati" di 30 hari.**
Jangan pakai *"test mode"* (kedaluwarsa 30 hari). Pakai **Production mode + rules `allow read, write: if true;`** seperti di Langkah 3, yang **tidak pernah kedaluwarsa**.

> **Catatan biaya:** pakai **Spark plan (gratis)**, tanpa kartu kredit. Kuota gratis Firestore sangat cukup untuk 20 orang selama 1 tahun.

---

## 🚀 Panduan Upload ke Netlify (langkah demi langkah)

**1. Siapkan folder** — pastikan folder `Default Project` berisi `index.html` dan folder `photos/` (5 foto).

**2. Daftar** — buka https://app.netlify.com → **Sign up** → pilih **Email** (atau Google/GitHub) → verifikasi lewat email.

**3. Upload** — buka https://app.netlify.com/drop → **seret seluruh folder `Default Project`** ke halaman itu (bukan file satu per satu) → tunggu "Uploading → Deploying → live".

**4. Ambil link** — muncul link `https://xxxx.netlify.app` → klik untuk tes website.

**5. Jadikan publik (penting!)** — app baru di Netlify otomatis **private** (orang lain diminta login). Di halaman app kamu cari tombol **"Make public"** dan klik. Atau: **Manage → Your app → Who can see it → Public**.

**6. Ganti nama link (opsional)** — **Manage → Your app → Name and address** → ganti nama → Save. Link jadi `https://nama.netlify.app`.

**7. Update nanti (link tetap sama)** — Netlify versi baru tidak lagi punya kotak drag-and-drop di halaman Deploys. Caranya:
   - Buat **ZIP** isi folder (Ctrl+A → klik kanan → Compress to ZIP).
   - Buka app → tab **Agent** → tombol **"+"** → **"Upload a new version"** → pilih ZIP → tunggu "Published".
   - (Alternatif: tab **Preview** → **"Drop new files"** → pilih ZIP → Publish new version.)
   - Jangan pakai `netlify.com/drop` atau "Drop files to deploy" karena itu membuat situs baru (link berbeda).

---

## ❓ Troubleshooting

| Masalah | Solusi |
| --- | --- |
| "Database belum dikonfigurasi" | `apiKey` di `index.html` masih `PASTE_...`. Ganti dengan config asli, simpan, upload ulang. |
| Teman diminta login Netlify | App masih **private**. Klik **Make public** (atau Manage → Your app → Who can see it → Public). |
| Tidak bisa kirim pesan/foto | Pastikan Firestore aktif, dan rules-nya sudah di-publish seperti di Langkah 3. |
| Foto bawaan tidak muncul | Pastikan folder `photos/` ikut ter-upload ke Netlify. |
| Foto baru gagal upload | Ukuran file ≤ 10MB dan format gambar (JPG/PNG/WEBP). Foto otomatis dikompres. |
| Kode tidak cocok | Pastikan nama dipilih benar & kode huruf besar semua (input otomatis uppercase). |
| Lupa kode | Tidak bisa di-reset otomatis (demi privasi). Admin bisa hapus datanya di console Firestore (`users`) agar orang itu bisa bikin kode baru. |

---

## 📝 Catatan Keamanan (jujur)

Karena ini web murni HTML/JS tanpa login:
- Kode pribadi **di-hash**, jadi admin tidak bisa melihat kode asli siapa pun. 👍
- Namun **isi pesan** masih tersimpan polos di Firestore, jadi pemilik akun Firebase secara teknis bisa membacanya lewat console. Untuk sekelas teman ini cukup (admin cukup berjanji tidak membuka). Kalau mau isi pesan dienkripsi penuh, perlu tambahan yang lebih kompleks.
