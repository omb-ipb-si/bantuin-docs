# Bantuin KMS — Product, Architecture & OpenAPI v0.6.0 Documentation

**Bantuin** adalah platform Pusat Bantuan, Widget Livechat terisolasi, Shared Inbox omnichannel (Widget, WhatsApp via HyperMeow, Instagram DM, Email continuity), **AI Workflows** visual, **Direktori Kontak & Device Fingerprinting**, dan **Bantuin Vault** (basis pengetahuan & notulensi internal ber-ACL divisi) dalam arsitektur multi-tenant dengan PostgreSQL RLS.

Implementasi kode produksi berada di dua repositori pendamping:
- **Backend (`bantuin-backend`):** Go 1.27 + Fuego + Fx + pgx v5 + PostgreSQL (pgvector + RLS) + Valkey + Centrifugo + sidecar `wa-hypermeow` + S3/Cloudflare R2 SigV4 object storage (207 operasi OpenAPI v0.6.1, rate limiter bertingkat, SMTP Auth/TLS, OIDC PKCE & SAML 2.0 XMLDSig SP, WebAuthn Passkeys, TOTP 2FA, Email Continuity Plugin dengan verifikasi DNS domain pengirim, distroless `Dockerfile` & `compose.prod.yaml`).
- **Frontend (`bantuin-frontend`):** SolidJS + TypeScript + Vite + Tailwind CSS v4 (desain sistem Crisp/Chatwoot dengan Light/Dark mode, skeleton 1:1, Tiptap WYSIWYG + upload gambar R2, Widget & async `launcher.js` terisolasi <3 KB gzip dengan mode tanya email `none`/`optional`/`force`, Platform Console `/platform`, PnP Plugins `/plugins`, Onboarding `/onboarding`, Kontak `/contacts`, Vault `/vault`, serta halaman legal `/terms` & `/privacy`, `Dockerfile` Nginx non-root).
- **Database Container (`postgres-containers`):** Image CloudNativePG LTS (PostgreSQL 16/17/18 Debian Trixie) dengan `pgvector` dan `pg_cron` terpasang siap pakai via `ClusterImageCatalog`.

## Panduan dokumen

- [Kebutuhan produk](KMS-PRD.md) — sasaran pengguna, batas produk, dan pola alur yang diadopsi dari Crisp, Tako, dan Chatwoot.
- [Rencana MVP & Arsitektur Stack](KMS-MVP-PLAN.md) — pilihan teknologi, pembagian layanan, status implementasi modul produksi, dan kriteria rilis.
- [Persyaratan teknis dan kriteria rilis](KMS-TECHNICAL-REQUIREMENTS.md) — isolasi multi-tenant, kontrak adapter kanal, arsitektur Hybrid RAG 3-tingkat, keamanan, dan pemeriksaan operasional.
- [Spesifikasi OpenAPI 3.1 (`v0.6.1`, 207 operasi)](openapi.yaml) — acuan tunggal kontrak HTTP `/v1` yang disinkronkan ke `bantuin-backend/api/openapi.yaml` dan `bantuin-frontend/openapi/openapi.yaml`.
- [Panduan respons API](KMS-API-RESPONSES.md) — format amplop JSON (`message`/`data`/`meta`), kode galat terstruktur (termasuk alur step-up `403 VERIFICATION_REQUIRED`), dan paginasi kursor.
- [Bantuin Vault (`internal-kb`) — Enterprise Notulensi RAG](KMS-INTERNAL-KB.md) — spesifikasi modul RAG notulensi internal ber-ACL divisi (`integer[]` GIN), API key server-to-server, dan riwayat chat sinkron 1:1.
