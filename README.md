# Knowledge Management System (KMS)

KMS dirancang agar pengunjung bisa mencari jawaban di pusat bantuan atau widget situs. Jika artikel belum menjawab pertanyaan, pengunjung bisa menghubungi agen tanpa harus menjelaskan ulang apa yang sudah dibaca. Agen melihat konteks artikel tersebut di kotak masuk bersama.

Repo ini berisi **rancangan pilot**, bukan aplikasi yang bisa dijalankan. Integrasi WhatsApp dan Instagram masih direncanakan sebagai kanal menuju kotak masuk yang sama.

## Panduan dokumen

- [Kebutuhan produk](KMS-PRD.md) — mulai di sini untuk memahami siapa yang menggunakan KMS, masalah yang ingin diselesaikan, dan batas cakupan pilot.
- [Rencana MVP](KMS-MVP-PLAN.md) — pilihan teknologi, pembagian tanggung jawab antarlayanan, dan urutan implementasi.
- [Persyaratan teknis dan kriteria rilis](KMS-TECHNICAL-REQUIREMENTS.md) — pemeriksaan sebelum pilot, termasuk isolasi data antar-tenant dan verifikasi pengiriman pesan.
- [Spesifikasi OpenAPI 3.1](openapi.yaml) — acuan kontrak HTTP `/v1` untuk endpoint, parameter, serta skema permintaan dan respons.
- [Panduan respons API](KMS-API-RESPONSES.md) — contoh membaca respons sukses, menangani galat berdasarkan kode, dan menggunakan paginasi kursor.
- [Internal Knowledge Base — Notulensi RAG](KMS-INTERNAL-KB.md) — spesifikasi modul RAG notulensi internal ber-ACL divisi (`integer[]` GIN), API key server-to-server, dan riwayat chat sinkron 1:1.
