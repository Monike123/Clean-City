# PROJECT_RESTORE — Environment_tech (Clean City)

## 1. Project identity

- **Name:** Environment_tech / Clean City
- **Path:** `C:\Users\Manas\Desktop\Environment_tech`
- **Purpose:** AI-powered waste reporting ecosystem (citizen / authority / worker) — Expo mobile + Vite web + YOLO sentinel
- **Repo:** https://github.com/Monike123/Clean-City.git

## 2. What this project is

| Part | Path | How to run (from project docs) |
|------|------|--------------------------------|
| Monorepo root | `package.json` + workspaces | `npm install` at root ([SETUP.md](SETUP.md)) |
| Mobile | `apps/mobile` | `npm start` or `npx expo start -c` ([RUN_APP.TXT](RUN_APP.TXT)) |
| Web | `apps/web` | `npm run dev` |
| AI sentinel | `apps/ai_sentinel` | activate venv → `python apps\ai_sentinel\sentinel.py` (see RUN_APP.TXT) |
| Shared | `packages/shared` | installed via root npm |
| ML weight | `ML_model/garbage_detect.pt` and `apps/ai_sentinel/models/garbage_detect.pt` | **KEEP** |

Authoritative setup: **SETUP.md**. Authoritative run locations: **RUN_APP.TXT**.

## 3. Current state snapshot

- **Date:** 2026-12-10 — branch `main` — remote Clean-City
- Keep `Environment_tech_Portable.zip`, Supabase docs, SQL migrations

## 4. What was removed

- Root `.venv`, root `node_modules`
- `apps/mobile/node_modules`, `apps/web/node_modules` (and nested mobile copies if present)
- Expo/metro caches `.expo` if present
- Python `__pycache__` under ai_sentinel (not model dirs)

## 5. What was kept

- **`garbage_detect.pt`** (both ML_model and ai_sentinel/models) — never delete
- Source, lockfile `package-lock.json`, docs, `database-migrations/`, assets, zip

## 6. Bring-back steps

```powershell
cd "C:\Users\Manas\Desktop\Environment_tech"
npm ci
# fallback: npm install

# Web
cd apps\web
npm run dev

# Mobile (other terminal)
cd "C:\Users\Manas\Desktop\Environment_tech\apps\mobile"
npx expo start -c

# AI sentinel (other terminal) — recreate Python env for ai_sentinel requirements
cd "C:\Users\Manas\Desktop\Environment_tech"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r apps\ai_sentinel\requirements.txt
# Confirm apps\ai_sentinel\models\garbage_detect.pt exists
python apps\ai_sentinel\sentinel.py
```

## 7. Required secrets / env

- No root `.env.example`. Typical names used on disk/docs: `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY`, `EXPO_PUBLIC_API_BASE_URL`, `EXPO_PUBLIC_GEMINI_API_KEY`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_API_BASE_URL`, and for sentinel `SUPABASE_URL`, `SUPABASE_SERVICE_KEY` (see `apps/ai_sentinel/config.py` and SUPABASE_INTEGRATION_GUIDE.md).
- Also check `apps/mobile/secrets.ts` for local keys — do not commit secrets.
- Prior local `.venv` was Python **3.13.x**; if YOLO/torch wheels fail, recreate the sentinel venv on **3.10–3.12**.

## 8–10. Run / SSD / Verify

- After SSD move: copy whole folder including **`.pt` weights** and zip; then `npm ci` + venv.
- Verify: web loads; Expo QR appears; `garbage_detect.pt` present; sentinel starts without missing-weight errors.
