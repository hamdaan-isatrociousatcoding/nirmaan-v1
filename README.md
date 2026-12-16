[README.md](https://github.com/user-attachments/files/36436462/README.md)
# Nirmaan (निर्माण) – Split Project

This project is divided into two folders:

```
├── 1/   Backend  (API server, database, payments)
└── 2/   Frontend (web app + Android app)
```

---

## Folder 1 – Backend

Node.js + TypeScript API (Express, Prisma, Zod), plus the Supabase database and payment functions.

```
1/
├── src/         API code (api, auth, services, repositories, middleware, ai, voice, tools, utils)
├── prisma/      schema.prisma and seed.ts
├── tests/       Backend tests (Vitest)
├── supabase/    SQL migrations (001–006) and edge functions
│                (create-order, capture-payment, refund-payment, razorpay-webhook, demo-responder)
├── docs/        DB.md, DEMO.md, PAYMENTS.md
├── Dockerfile
├── package.json
└── tsconfig.json
```

### Run it

```bash
cd 1
npm install
npm run prisma:generate
npm run prisma:migrate     # set up the database
npm run prisma:seed        # optional sample data
npm run dev                # start in watch mode
```

Other commands: `npm run build`, `npm start`, `npm test`.

Create a `.env` file in `1/` with your database URL, JWT secret and other keys before starting.

---

## Folder 2 – Frontend

Vanilla JS single-page app built with Vite, wrapped for Android with Capacitor.

```
2/
├── index.html
├── pages/  components/  core/  services/  css/  js/  data/
├── public/  assets/  qr/       Static files, logo, QR codes
├── android/                    Capacitor Android project
├── scripts/                    Icon, QR and data generators
├── tests/                      Frontend tests
├── .github/workflows/          CI and APK build
├── capacitor.config.ts
├── vercel.json  netlify.toml   Deploy config
├── package.json
└── README.md                   Original project README (architecture, features)
```

### Run it

```bash
cd 2
npm install
npm run dev        # local dev server
npm run build      # production build into dist/
npm test
```

Requires Node `^20.19.0 || >=22.12.0` (see `.nvmrc`).

---

## Notes

- The app talks to Supabase (auth, database, storage, realtime) and Razorpay for payments.
  Folder 1 holds everything on the server side; folder 2 is what users see.
- Four older duplicate folders from the original zip (`github_upload_part1`,
  `github_upload_part2`, `nirmaan1`, `nirmaan2`) were left out because they were
  partial copies of the same code.
