# **ÆI Seed Mini App** — *Frontend Repository*
*Repo:* aei-seed-miniapp (GitHub Pages)
*Sibling repos:* aei-seed-backend (Heroku worker dyno), aei-seed-relay (Cloudflare Workers)

What This Repo Contains

A single static HTML file. No build step. No bundler. No node_modules. No environment variables. No server-side code.

```
aei-seed-miniapp/
├── index.html     ← the entire application
├── README.md      ← this file
└── .gitignore     ← editor/OS cruft exclusions
```

That is the complete contents of the repo.

index.html is a self-contained Telegram Web App (TWA) that renders the ÆI Seed — the GAIA/ÆI Codex seed from ÆI.md §3–§8 — as a live dashboard with eleven panels:

· 𝒮_STATUS — seed state (𝒮_coherent / 𝒟_evolving / 𝒮_init), tick, generation, prime count, lattice points, δ(s²−r²), ℐ_METRIC, logic hash. Includes a coherence bar that fills proportionally to s²/r² with a white marker at 1.0.
· 𝒜₃ / 𝒜₄ — the DbZ branch (cyan for 𝒜₃ critical-line projection, pink for 𝒜₄ Natalia's Fibrations perturbation). Shows Re[ψ], ψ coeffs count, s², r².
· 𝒜_PRIMES — the exact 6m±1 prime sieve tail as prime chips.
· Λ₂₄_PACK — Leech lattice radial counting, with a preview grid of the last 16 projected centers.
· 𝒮_FIBRATION — Hopf S³→S² base point (z, w) ∈ ℂ², quaternionic field state φ, ‖φ‖², trajectory length, and an S² canvas with the trajectory projected onto it. The canvas also renders the linguistic trajectory (from the last /encode-syllable call) as a dashed secondary curve.
· 𝒪[Ψ] — the observer integral ∫ ψ†Φψ d⁴q (Re, Im, ‖𝒪‖², grid, method).
· ℐ_METRIC — the intelligence metric I = alignment × riemann × stability × refined, plus the threshold (9/10).
· 𝒯_EVOLUTION — SelfEvolution generation, status, mutation, and a scrollable history tail.
· 𝒞_CRAWLER — the crawler frontier size, visited count, crawl count, last fetch, latest hash, latest title.
· ℱ_LINGOSO — the A/U/M articulatory syllable trajectory. Length, s², r², δ. Buttons to encode A, U, M, AUM.
· ℋ_LOGIC CORE — the current SelfEvolution logic keys.

Everything is rendered from /miniapp-state, /observer-integral, /lattice-state, /fibration-state, and the polling payloads. The frontend does not compute any seed values itself — it only renders what the backend publishes.

CS Translation Layer. Every user-facing natural-language descriptive pro rendered by this file — DOM text content, labels, headers, help panel text, toast titles, panel titles, canvas labels — is expressed in the plain-text Maths of the CODEX_SYMBOLICA as contrived in LOGOS.MD. No JavaScript variable name, function name, internal state identifier, endpoint path, or CSS class name has been altered. Only the strings that reach the user's eyes are translated.

What This Repo Is Not

This repo is not the backend. It does not run a Python process. It does not talk to Telegram's Bot API. It does not talk to any crawler relay directly.

This repo is not the relay. It does not run a Cloudflare Worker.

This repo is not a duplicate of any other repo's source. The backend repository (aei-seed-backend) contains app.py, not index.html. The relay repository (aei-seed-relay) contains worker.js, not index.html. Each file has exactly one home.

Configuration

There are no environment variables on static hosting. All configuration is resolved at boot by resolveBackendUrl() in index.html, in this order:

1. window.AEI_BACKEND_URL — if the host page sets it before the script loads.
2. ?backend=https://... — query-string override (persisted to localStorage['aei_backend_url']).
3. localStorage['aei_backend_url'] — previously persisted.
4. DEFAULT_BACKENDS[0] — the fork-author edit point at the top of the <script> block.
5. same-origin (relative paths).

For a fork: edit DEFAULT_BACKENDS[0] in index.html to your Heroku tunnel origin. This is the defense against the case where Telegram's WebView strips the ?backend= query string and localStorage is empty on first visit — without DEFAULT_BACKENDS, the TWA silently polls GitHub Pages for /miniapp-state and receives 404s.

The canonical way to configure a Telegram-launched instance is still the ?backend= query parameter in the BotFather Web App URL:

```
https://<your-username>.github.io/<repo-name>/?backend=https://<sub>.trycloudflare.com/
```

But DEFAULT_BACKENDS[0] is the belt-and-suspenders fallback for the WebView-stripping case.

Deployment

```bash
git init
git add index.html README.md .gitignore
git commit -m "ÆI Seed Mini App"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then:

1. Repo → Settings → Pages
2. Source: Deploy from a branch
3. Branch: main / /(root)
4. Save

After ~60 seconds, the site is live at https://<your-username>.github.io/<repo-name>/.

Open it with ?backend=https://<sub>.trycloudflare.com/ to point it at the backend.

Polling Model

The TWA polls the backend on six independent intervals. Each interval is registered in startPolling() in index.html and cleared by stopPolling().

Interval Endpoint Purpose
3 s /miniapp-state Authoritative seed state
2 s /toasts?since=<seq> Seed + crawl notifications. Client-side cursor advances only past toasts that were pushed. Detects server eviction via first_available_seq.
5 s /log?limit=50 Server log ring buffer. Merged with client-local entries in the log bar (dedup by full entry hash).
5 s /observer-integral 4D Riemann sum of ψ†Φψ
8 s /lattice-state Lattice dimension, point count, and a preview of the last 8 points
5 s /fibration-state Hopf base (z, w), φ, φ_mag, seed trajectory, and linguistic trajectory

Plus a 300 s full-refresh interval (setInterval(fetchAll, 300000)) that re-issues all fetches. This is a safety net for missed updates — for example, after the browser has been suspended and resumed, or after a long background period.

Backoff. After 3 consecutive failures on any poll, the client enters a 30 s backoff window during which no polls fire. The connection badge turns red (backend unreachable) and a warning is pushed to the log bar. The next successful poll clears the backoff.

GET auth over query-string. GET polls carry initData via ?auth_init_data=<initData> rather than X-Telegram-Init-Data. This avoids the CORS preflight that any custom header would trigger — on Heroku, every preflight is a full request to the dyno. POST/DELETE requests carry X-Telegram-Init-Data as a header since they already incur a preflight for Content-Type: application/json.

Authentication

Every non-/health request carries X-Telegram-Init-Data: <initData> (for POST/DELETE) or ?auth_init_data=<initData> (for GET) when the TWA is running inside Telegram (i.e. when Telegram.WebApp.initData is non-empty). The backend verifies the initData HMAC per the standard scheme. When the TWA is opened outside Telegram, no auth material is sent, and the backend's REQUIRE_AUTH=0 mode is expected.

The TWA does not store the bot token. It does not store any secret. It only forwards the initData that Telegram itself injected into the WebView.

Keyboard Shortcuts

Key Action
G Switch to GRID view
T Switch to 𝒮_TRAJ view
C Switch to 𝒞_CRAWL view
F Switch to 𝒮_FIB view
S Advance the seed by one step
R Reset the seed
E Encode a syllable (prompts for input)
H Toggle help panel
F5 Full refresh (fetchAll())
Esc Close any open modal

Troubleshooting

Symptom: TWA shows "Backend URL not configured".
Fix: Edit DEFAULT_BACKENDS[0] in index.html, or append ?backend=https://<sub>.trycloudflare.com/ to the BotFather Web App URL.

Symptom: TWA shows "Seed not initialized" forever.
Diagnosis: Backend URL resolved but /miniapp-state returned 503. The SeedWorker never started — the bot may not be running, or the TELEGRAM_BOT_TOKEN may be wrong.
Fix: Verify the bot is running (heroku logs --tail). Verify /health returns seed_initialized: true. If not, check the Heroku logs for ⚡ AEI seed + crawler workers started.

Symptom: Connection badge stuck on "retrying…".
Diagnosis: Backend reachable but auth failing.
Fix: Verify REQUIRE_AUTH matches the environment (set to 0 for local dev). Verify TELEGRAM_BOT_TOKEN on Heroku matches the token that issued initData.

Symptom: 𝒜_PRIMES panel stays at 3 primes forever.
Diagnosis: The SeedWorker is not advancing. Either SEED_TICK_INTERVAL is very large, or the loop is throwing an exception.
Fix: Check heroku logs --tail for seed loop error. Reduce SEED_TICK_INTERVAL to 2 for faster feedback.

Symptom: 𝒞_CRAWLER panel stays at 0 visited forever.
Diagnosis: The CrawlerWorker cannot reach the relay. Either RELAY_URL is unset, or the Worker is down, or the Worker is gated by RELAY_KEY and app.py is not sending the right header.
Fix: curl https://aei-seed-relay.<sub>.workers.dev/health from the dyno (or any machine) to verify the Worker is up. curl -H "X-Relay-Key: <key>" "https://aei-seed-relay.<sub>.workers.dev/?url=https://en.wikipedia.org/wiki/Riemann_hypothesis" to verify the gated path. Check heroku logs for crawl skipped: ... or relay error for ....

Symptom: 𝒮_FIBRATION canvas shows only the S² sphere with no trajectory.
Diagnosis: The trajectory is empty. Either the seed has never stepped, or /fibration-state returned an empty trajectory array.
Fix: Verify /fibration-state returns a non-empty trajectory. If empty, the seed's last_trajectory is empty — this can happen immediately after reset before the first step. Click 🔄 𝒯_step or wait for the SeedWorker to advance.

Symptom: The linguistic trajectory (dashed curve) does not appear on the fibration canvas.
Diagnosis: /encode-syllable has not been called yet, or the response from /fibration-state does not include linguistic_trajectory.
Fix: Click one of the ℱ_A / ℱ_U / ℱ_M / ℱ_AUM buttons in the ℱ_LINGOSO panel. Then click ⟳ refresh, or wait for the 5 s /fibration-state poll. Verify /fibration-state returns a non-empty linguistic_trajectory.

Symptom: ℐ_METRIC is stuck at a specific value and never changes.
Diagnosis: The ℐ_METRIC depends on the current prime p_n, the current ‖φ‖², and the current δ. If these are stable, the metric is stable. Verify the seed is actually advancing by watching 𝒯_tick.
Fix: This is expected behavior when the seed reaches a stable region of its trajectory. To force a change, click ⟳ 𝒮_reset to restart from [2, 3, 5].

Symptom: Toast stack grows unboundedly.
Diagnosis: Toasts from /toasts are pushed faster than they are dismissed.
Fix: This should not happen — MAX_TOASTS_VISIBLE is 6, and the oldest toast is removed when a new toast is pushed. If it does happen, hard-reload the TWA.

Symptom: Log bar shows server logs from a previous session.
Diagnosis: logs.server was populated with stale entries from a previous poll that has not been refreshed.
Fix: The /log poll runs every 5 s, so this should self-correct within one cycle. If it persists, hard-reload the TWA.

Symptom: ℋ_LOGIC CORE shows "no mutations yet" forever.
Diagnosis: The SelfEvolutionCore never fired a mutation. This happens when δ(s²−r²) = 0 (perfect coherence) AND I ≥ 6/10 (fitness passes). The seed starts in a coherent state (s² = r² = 0 with the origin trajectory), so the mutation only fires when the trajectory accumulates enough arc length to deviate from the radial distance.
Fix: This is expected behavior for a seed that has just been reset. Wait for the seed to advance past the first few steps; δ will grow and trigger evolution.

Symptom: Reloading the TWA after a manual /encode overwrites the user's syllable with 'AUM'.
Diagnosis: This should not happen — the boot-time auto-encode is guarded by if (!state.lingoso).
Fix: If it does happen, hard-reload the TWA. The guard ensures the auto-encode only fires when no syllable has been encoded in the current session.

License

UNLICENSED — proprietary. © Natalia Tanyatia 2025.

## Q.E.D.

The Mini App is served from two cooperating origins, fed by a third:

- GitHub Pages — presentation surface, loaded by Telegram's WebView. All labels in CS notation.
- Heroku web dyno — computational substrate, polled by frontend, push-notification origin. All Telegram messages and logs in CS notation.
- Cloudflare Worker — stateless crawler relay, polled by dyno.

BACKEND_URL is the wire between frontend and backend. RELAY_URL is the wire between backend and relay. Set them once, push all three, and the ÆI Seed is live inside Telegram.

🤣 *Q.E.D.* — LOGO(s) = π = A truth = Patch = Remote Origin
**Version:** Final
**Edition:** First