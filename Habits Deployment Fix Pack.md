# Habit Coach — Deployment Fix Pack

The issue that broke your deploys: Windows PowerShell 5.1's `Out-File -Encoding utf8` adds an invisible **UTF-8 BOM** (`﻿`) to the first line of every file it writes. Python tolerates it; Vercel's TOML parser does not. Fix = rewrite the affected files with `[IO.File]::WriteAllText` (pure UTF-8, no BOM) and remove the pyproject.toml entirely.

## File: api/index.py (DELETE the old one, recreate)

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"status": "Habit Coach alive"}
```

## File: requirements.txt (full replacement)

```
uagents
openai
python-dotenv
fastapi
```

## File: .gitignore (create new)

```
.env
__pycache__/
*.pyc
.venv/
```

## File: pyproject.toml — DELETE IT

`api/index.py` is auto-detected by Vercel. The toml is redundant and was the source of the BOM parse error.

---

## One-command fix (paste this whole block into PowerShell)

```powershell
cd C:\Users\hari3\OneDrive\Documents\Codes\Habits\files

git rm pyproject.toml -f 2>$null

$apiCode = @'
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"status": "Habit Coach alive"}
'@
New-Item -ItemType Directory -Force -Path api | Out-Null
[IO.File]::WriteAllText("$PWD\api\index.py", $apiCode)

$deps = @"
uagents
openai
python-dotenv
fastapi
"@
[IO.File]::WriteAllText("$PWD\requirements.txt", $deps)

$gi = @"
.env
__pycache__/
*.pyc
.venv/
"@
[IO.File]::WriteAllText("$PWD\.gitignore", $gi)

git add .
git commit -m "Fix BOM encoding, remove pyproject.toml, add gitignore"
git push origin main
```

Then: Vercel auto-redeploys on push → Build Logs should show pip install → "Ready" (~1–2 min).

## Parallel safety net (zero-failure option)

GitHub Pages for the static site — repo Settings → Pages → Source: **Deploy from a branch** → Branch: `main` → folder `/(root)` → Save. Live at `https://hari3747om-bit.github.io/Habits/` in ~1 min, nothing to build or break.
