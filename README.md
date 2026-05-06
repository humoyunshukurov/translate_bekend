# FillBlank – Backend

Node.js · Express · TypeScript · PostgreSQL

## Setup

```bash
cp .env.example .env
# .env ichida to'ldiring:
# DATABASE_URL=postgres://user:pass@host:5432/fillblank
# CORS_ORIGIN=http://your-frontend-url
# PORT=4000

npm install
npm run db:migrate    # PostgreSQL schemani yaratadi
npm run dev           # http://localhost:4000
npm run build
npm start
```

## API Endpoints
| Method | URL | Description |
|--------|-----|-------------|
| GET | /api/topics | Barcha mavzular |
| GET | /api/topics/:slug | Bitta mavzu |
| GET | /api/topics/:slug/exercises | Mavzu mashqlari |
| GET | /api/exercises/:id | Bitta mashq |
| POST | /api/exercises/:id/validate | Javobni tekshirish |
| GET | /health | Server holati |

## Stack
- **Express** + TypeScript
- **PostgreSQL** (pg driver)
- **Smart Validator**: Levenshtein distance + Metaphone phonetic
