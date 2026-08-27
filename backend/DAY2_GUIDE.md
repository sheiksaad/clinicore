# Clinicore — Day 2 Guide
## Supabase Setup + Schema + DB Connection

---

## Kya karna hai aaj

1. Supabase project banana
2. `.env` mein keys add karna
3. SQL schema run karna (8 tables)
4. Prisma setup karna
5. Seed script chalana (clinic row + owner user)
6. Connection test karna

---

## Step 1 — Supabase Project Banao

1. [supabase.com](https://supabase.com) → **New Project**
2. Name: `clinicore` | Password: strong password rakho (yaad rakhna)
3. Region: Singapore (Pakistan ke liye closest)
4. **Create New Project** click karo — 2 minute wait karo

---

## Step 2 — .env mein Keys Dalo

Supabase project ready hone ke baad:

**Settings → API** se copy karo:
```
SUPABASE_URL=https://xxxxxxxxxxxx.supabase.co
SUPABASE_SERVICE_KEY=eyJ...  (service_role key)
SUPABASE_ANON_KEY=eyJ...     (anon/public key)
```

**Settings → Database → Connection string → URI** se:
```
DATABASE_URL=postgresql://postgres.[ref]:[password]@aws-0-ap-southeast-1.pooler.supabase.com:6543/postgres
```
> ⚠️ URI mein `[YOUR-PASSWORD]` ki jagah apna actual password daalo

**JWT_SECRET** — khud ek strong string banao (min 32 chars):
```
JWT_SECRET=clinicore-super-secret-key-2024-change-in-prod
```

---

## Step 3 — SQL Schema Run Karo

1. Supabase Dashboard → **SQL Editor** → **New Query**
2. `src/db/schema.sql` ka poora content copy karo
3. **RUN** karo

Expected output:
```
table_name
──────────
appointments
calls
clinics
doctors
mood_events
patients
revenue_events
visit_history
```

8 tables — sab honi chahiye.

---

## Step 4 — Prisma Generate Karo

```bash
cd Clinicore/backend
npm install
npm run db:generate
```

> Prisma schema se TypeScript types generate hote hain.
> `@prisma/client` node_modules mein update ho jaata hai.

---

## Step 5 — Seed Script Chalao

```bash
npm run seed
```

Expected output:
```
🚀 Clinicore Day 2 — Seed Script
──────────────────────────────────────────────────

[1/4] Supabase connection test...
   ✅ Supabase connected!

[2/4] Tables verify kar raha hoon...
   ✅ clinics
   ✅ doctors
   ✅ patients
   ✅ appointments
   ✅ calls
   ✅ visit_history
   ✅ mood_events
   ✅ revenue_events

[3/4] Clinic row check/create...
   ✅ Clinic created: Clinicore Demo Clinic
   ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

[4/4] Owner user check/create...
   ✅ Owner user created: owner@clinicore.demo

──────────────────────────────────────────────────
✅ DAY 2 COMPLETE!

📋 Demo Credentials:
   Email    : owner@clinicore.demo
   Password : Clinicore@123
   Clinic ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

📌 .env mein yeh add karo:
   CLINIC_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

**Output mein jo `CLINIC_ID` mile, use `.env` mein add karo!**

---

## Step 6 — Connection Test

```bash
npm run db:test
```

Expected:
```
  Supabase (anon key)...     ✅
  Supabase (service key)...  ✅  (1 clinic(s) in DB)
  Prisma (DATABASE_URL)...   ✅  (1 clinic(s) in DB)

✅ All connections working! Day 2 ready.
```

---

## Step 7 — Server Chalao aur Verify Karo

```bash
npm run dev
```

```bash
# New terminal mein:
curl http://localhost:3000/health
```

Response:
```json
{
  "status": "ok",
  "service": "clinicore-backend",
  "version": "1.0.0",
  "timestamp": "...",
  "environment": "development"
}
```

---

## Common Errors aur Fix

### ❌ "relation 'clinics' does not exist"
→ Step 3 skip ho gaya. SQL Editor mein `schema.sql` run karo.

### ❌ "DATABASE_URL must be a valid Postgres URI"
→ `.env` mein `[YOUR-PASSWORD]` replace nahi kiya. Actual password daalo.

### ❌ "Invalid API key"
→ Supabase service key galat hai. Settings → API → `service_role` wali key use karo (anon nahi).

### ❌ "User already registered"
→ Seed dobara run ki. Normal hai — script existing user detect karta hai. ✅

### ❌ Prisma generate error
→ `npm install` pehle run karo, phir `npm run db:generate`

---

## Day 2 Checklist

- [ ] Supabase project created
- [ ] `.env` mein sab keys filled (SUPABASE_URL, SERVICE_KEY, ANON_KEY, DATABASE_URL, JWT_SECRET)
- [ ] SQL Editor mein `schema.sql` run kiya — 8 tables visible
- [ ] `npm run db:generate` successful
- [ ] `npm run seed` successful — clinic row + owner user created
- [ ] `CLINIC_ID` `.env` mein add kiya
- [ ] `npm run db:test` — sab green
- [ ] `npm run dev` — server port 3000 pe chal raha hai

---

## Kal (Day 3)

Auth middleware + Patient APIs — full CRUD with JWT protection.

`POST /auth/login` → real JWT issue hoga
`GET /patients`, `POST /patients`, `GET /patients/:id` → Prisma queries with `clinic_id` filter
