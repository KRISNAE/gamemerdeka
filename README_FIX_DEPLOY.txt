CERIABET BALAP KARUNG — CLOUDFLARE WORKER

LINK SETELAH DEPLOY:
1. AGENT  : https://NAMA-WORKER.workers.dev/agent
2. MEMBER : https://NAMA-WORKER.workers.dev/member

LOGIN AGENT:
USER  : ADMIN
SANDI : 12345

CARA DEPLOY MELALUI DASHBOARD CLOUDFLARE + GITHUB:
1. Extract ZIP ini lalu upload semua isi folder ke satu repository GitHub.
2. Buka Cloudflare Dashboard > Workers & Pages.
3. Pilih Create application / Import a repository.
4. Pilih repository project ini.
5. Build command: npm run deploy
6. Deploy command: npm run deploy (jika kolom tersedia).
7. Cloudflare akan membaca wrangler.jsonc dan membuat Durable Object SQLite secara otomatis saat deploy.
8. Setelah selesai, gunakan hanya URL /agent dan /member.

CATATAN:
- Jangan deploy folder public saja karena API cloud tidak akan ikut terpasang.
- Agent dan Member sudah memakai database Cloudflare yang sama sehingga bisa dibuka dari perangkat berbeda.
- Root URL otomatis diarahkan ke /member; tidak ada halaman pembagi atau split-screen.
