# FINDINGS

Senior quality review of the PurpleForest repository (Flask + vanilla JS). Top-5 findings sorted by risk. This is the summary; the full list follows below.

## Top 5 by risk

| # | Where (file:function) | What's wrong | Level | How to fix |
|---|---|---|---|---|
| 1 | `backend/main.py:main` | `app.run(host="0.0.0.0", port="3000", debug=True)` — Werkzeug debug mode enables the interactive debugger, which allows arbitrary code execution on the server if the PIN is known or bypassed. It listens on all interfaces. | 🔴 critical | Never run Flask's dev server in production; read `debug` from ENV with a `False` default; deploy via gunicorn/uwsgi behind a reverse proxy. |
| 2 | `backend/data/users.py:scrypt` | Parameters `n=8, r=8, p=1` are ~3 orders of magnitude weaker than the OWASP minimum (n=2^17). A leak of `password_scrypt + password_salt` enables an offline GPU brute force in seconds. | 🔴 critical | Raise to `n=2**17, r=8, p=1` (or argon2id); store parameters alongside the hash; migrate existing passwords on next login. |
| 3 | `backend/main.py:main` (CORS) | `origins="*"` combined with `supports_credentials=True` violates the CORS spec; in practice it either gets rejected by the browser or (via Flask-CORS origin-echoing) leaks cookies/JWTs to any origin. | 🔴 critical | Strict ENV-driven origin allow-list; drop `credentials: "include"` on the front end if using `Authorization: Bearer`. |
| 4 | `front-end/components/bloom.mjs:_formatHashtags` + `createBloom` | User content is wrapped in `<a>` via string interpolation (`` `<a href="/hashtag/${match.slice(1)}">${match}</a>` ``), then parsed with `DOMParser` and injected via `replaceChildren`. Any `<script>` in content reaches the DOM as HTML. The hashtag name is not escaped inside `href`. | 🔴 critical | Parse text manually, build `<a>` via `document.createElement`, set `textContent`/`setAttribute` — no `parseFromString`. |
| 5 | `backend/data/blooms.py:add_bloom` | `bloom_id = int(now.timestamp() * 1000000)` — the client generates the ID from time and inserts it into a column that's already `BIGSERIAL`. Two blooms in the same microsecond → `IntegrityError` (UNIQUE PK); the ID is predictable; time is captured twice (separately for `id` and `send_timestamp`) — drift. | 🟡 medium | Drop the manual `bloom_id`, let the DB fill `BIGSERIAL` and return it via `RETURNING id`; remove the duplicate `datetime.now()`. |

## Full list by category

### HOTSPOTS
- `backend/endpoints.py:home_timeline` — N+1: one query per followed user, plus one for own blooms, then sorting in Python. Should be a single SQL query with `WHERE sender_id IN (...) OR sender_id = self` and `LIMIT`. 🟡 medium.
- `front-end/lib/api.mjs:_apiRequest` — bloated function: URL building, headers, content-type branching, status checking, one-off 401/403 handling, global error dialog. Split into `buildUrl`, `parseResponse`, `handleAuthFailure`. 🟢 cosmetic.
- `front-end/components/profile.mjs:createProfile` — mixes concerns: DOM building, listener registration, "who to follow" rendering, button hiding. Separate them. 🟢 cosmetic.

### EDGE CASES
- `front-end/components/profile.mjs:createProfile` — `whoToFollow.length` with no guard; if the field is `undefined` (as it is on first load) → TypeError. 🟡 medium. Use `(whoToFollow ?? []).length`.
- `front-end/components/bloom-form.mjs:handleTyping` — `counter.textContent` without a `counter` null check; if the template lacks `[data-counter]` → TypeError. 🟢 cosmetic.
- `backend/endpoints.py:verify_request_fields` — `request.json` can be `None` (missing Content-Type) → `'NoneType' is not subscriptable`. Also `type(x) != expected_type` rejects subclasses. 🟡 medium. Use `request.get_json(silent=True) or {}` and `isinstance`.
- `backend/data/blooms.py:add_bloom` — hashtags are parsed via `split(" ")`; "#x\n#y" yields a single token; an empty `#` with no text gets saved as an empty hashtag row. 🟢 cosmetic.
- `backend/endpoints.py:other_profile` — `all_blooms.reverse()` after SQL has already sorted `DESC` → the final list ends up in ascending order. Hidden ordering bug. 🟡 medium.
- `backend/data/users.py:User.check_password` — `bytes` equality via `==` is not constant-time; theoretically leaks via timing. 🟡 medium. Replace with `hmac.compare_digest`.

### OUTDATED / RISKY DEPS
- `Flask-CORS==5.0.1` — 5.x had CVEs in origin/regex handling (CVE-2024-1681, CVE-2024-6221). Verify the version includes the fixes, otherwise → 6.x. 🟡 medium.
- `requests==2.32.3` — newer patch releases ship cert-handling fixes; not critical, but worth bumping. 🟢 cosmetic.
- `cryptography==44.0.1` — behind the current major; check the advisory list. 🟢 cosmetic.
- `front-end/package.json` → `@playwright/test ^1.41.2`, `@types/node ^20.x` — a couple of majors behind; not security, but stale Node types. 🟢 cosmetic.

### HARDCODED VALUES
- `front-end/lib/api.mjs:_apiRequest` — `const baseUrl = "http://localhost:3000"` hardcoded in source. Production build is broken. 🔴 critical for deployment. Move it to a build-time constant/config.
- `backend/main.py:main` — `port="3000"` as a string (Flask expects int), `0.0.0.0` host hardcoded, `expires_delta=timedelta(days=1)` duplicated across `login`/`register`. 🟢 cosmetic.
- `backend/populate.py:post` — `http://127.0.0.1:3000` hardcoded in every call. 🟢 cosmetic.
- `backend/endpoints.py` — `MINIMUM_PASSWORD_LENGTH = 5` (weak policy). 🟡 medium.
- `backend/data/users.py:generate_salt` — 10-char salt from a 62-char alphabet (~59 bits of entropy) generated via `random.SystemRandom`. Use `os.urandom(16)`. 🟡 medium.
- `front-end/components/error.mjs` — `_STATUS_MESSAGES` plus a joke 418. Harmless, but clutter. 🟢 cosmetic.

### DEAD CODE / BROKEN PATHS
- `front-end/lib/api.mjs:unfollowUser` — calls `/unfollow/${username}`, but no such route exists in `backend/main.py`. Either dead code or an unfinished feature. 🟡 medium.
- `front-end/components/signup.mjs:handleSignup` — `// TODO check passwords match here` is still open; a user can submit any password without confirmation. 🟡 medium.
- `backend/data/blooms.py:Bloom.sender: User` — in practice a `str` (username) is stored there. False typing. Change to `sender: str` or actually carry a `User` object. 🟢 cosmetic.
- `backend/data/follows.py:get_inverse_followed_usernames` — the docstring says the opposite of what the function does. 🟢 cosmetic.
- `front-end/components/profile.mjs` — `whoToFollowContainer.innerText = ""` in the `else` branch: wipes the container instead of hiding it. 🟢 cosmetic.

## Below Top 5, not in the table

- 🔴 `backend/main.py:main` — `JWT_SECRET_KEY` is read from ENV, but without it the process crashes with a bare `KeyError`. Fail-fast is fine, but explicit diagnostics and a `len(secret) >= 32` check would be better.
- 🟡 `backend/endpoints.py:login` — returns `403 Forbidden` on a bad password; the convention is `401 Unauthorized`.
- 🟡 `front-end/lib/state.mjs` — the JWT is stored in `localStorage` → XSS = session hijack. Given the critical XSS in #4 above, this doubles the risk. Switch to an `httpOnly` cookie.
- 🟢 `backend/endpoints.py:home_timeline` — the `blooms` variable inside the comprehension shadows the imported module; works in Py3 (own scope) but reads ambiguously.
