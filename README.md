# Hulir

Hulir menelusuri selisih harga pangan dari hulu (produsen) ke hilir (pedagang besar, pasar tradisional, pasar modern), per komoditas dan per provinsi.

Pertanyaan intinya: harga di tingkat produsen Rp X, di pasar Rp Y. Selisihnya ada di mata rantai mana, di provinsi mana paling lebar, dan kapan melebar?

Catatan: angka di sini adalah **selisih harga**, bukan keuntungan pedagang. Selisih itu juga memuat biaya angkut, penyusutan, dan sampel pedagang yang berbeda di tiap jenis pasar.

## Sumber data

PIHPS Nasional, Bank Indonesia: https://www.bi.go.id/hargapangan
Data diambil secukupnya dengan jeda antar-permintaan. Hak cipta data ada pada Bank Indonesia.

## Stack

Python (requests, pandas), PostgreSQL di Neon (psycopg), SQL, pytest, GitHub Actions, Streamlit.

## Status

Dalam pengerjaan. Rencana kerja ada di tab Issues.

## Rahasia

Connection string database disimpan di file .env lokal (tidak masuk repo). Buat file `.env` di folder proyek berisi satu baris `DATABASE_URL=` diikuti connection string dari Neon. File itu tidak masuk repo (ada di `.gitignore`).
