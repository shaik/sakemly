# Sakemly – PWA Share Target Spec (Cursor-ready)

Author: Shai Kfir  
Status: Approved for implementation  
Platforms: Android (v1), iOS-ready (web + Shortcut fallback)  
Cloud: Google Cloud Platform (GCP)

---

## 0. Goal

Build a **Progressive Web App (PWA)** called **Sakemly** that appears as a **Share Target** on Android.
Users share an article from Chrome → the app opens → generates a **Hebrew gist**.

The project is split into **two steps**:
1. **POC** – Share Target that echoes received data.
2. **Full App** – Auth, quotas, summarization, settings, backend.

---

## 1. Step 1 – POC: Share Target "Echo" App

### 1.1 Purpose
Validate:
- PWA installability
- Android Share Target integration
- Correct reception of shared data (URL / selected text)

### 1.2 Scope
- No backend
- No authentication
- No storage
- Frontend only

### 1.3 User Flow
1. User opens article in Chrome (Android)
2. Tap **Share**
3. Select **Sakemly**
4. App opens and displays the shared data (echo)

### 1.4 Routes
- `/` – Home + install instructions
- `/share` – Share entry point (GET)

### 1.5 Manifest requirements
`manifest.webmanifest` must include:

- `display: "standalone"`
- Icons (192x192 minimum)
- `share_target` (GET for POC only):

```json
{
  "share_target": {
    "action": "/share",
    "method": "GET",
    "enctype": "application/x-www-form-urlencoded",
    "params": {
      "title": "title",
      "text": "text",
      "url": "url"
    }
  }
}
```

> **Note:** Step 2 switches to POST. See [Section 2.11](#211-share-target-post-upgrade).

### 1.6 `/share` behavior
- Parse query parameters
- Render:
  - Raw query string
  - Parsed fields:
    - title
    - text
    - url
  - Timestamp
  - Optional debug info (user agent)

### 1.7 Acceptance Criteria
- App appears in Android Share sheet after install
- Sharing any URL opens the app
- URL/text are displayed correctly
- Clear error if no usable input

---

## 2. Step 2 – Full App Implementation

---

## 2.1 Architecture (GCP)

### Recommended stack
- **Frontend:** Vite + React + TypeScript
- **Firebase Hosting** – PWA hosting (HTTPS)
- **Firebase Authentication** – Google OAuth + email magic link
- **Cloud Run** – Backend API (Node.js / TypeScript)
- **Firestore** – Allowlist, settings, quotas
- **Vertex AI (Gemini)** – LLM for summarization

No external API keys required for the LLM — Gemini is accessed via Vertex AI with native GCP IAM.
No secrets are exposed to the client.

### UI language
- App chrome (buttons, labels, navigation): **English**
- Summarization output: **Hebrew**
- Input: **any language** (including Hebrew)
- RTL layout applied to Hebrew output sections only

---

## 2.2 Authentication & Access Control

### Auth methods
- Google Sign-In
- Email magic link

### Access policy
- **Invite-only**
- Only users in allowlist may use the API

### Allowlist
Firestore collection: `allowlist`

Document ID: normalized email  
Fields:
```json
{
  "enabled": true,
  "role": "admin | user",
  "createdAt": "timestamp",
  "notes": "optional"
}
```

### Admin users
- shai.kfir@gmail.com
- shaik@wix.com

Backend must:
- Verify Firebase ID token
- Check allowlist
- Reject non-allowed users with 403

---

## 2.3 Quotas & Abuse Protection

### Rules
- Quota type: **requests per day**
- Regular users: **10/day**
- Admins: **unlimited**
- Exceeded quota → hard block until next day
- **Day boundary: UTC** (`YYYY-MM-DD` in UTC)

### Implementation
Firestore:
`usage/{uid}/days/{YYYY-MM-DD}`

```json
{
  "count": 7,
  "updatedAt": "timestamp"
}
```

Use Firestore transaction:
- Increment
- Reject if >= limit (i.e., 10th request succeeds, 11th is blocked)
- Only call LLM after successful increment

### Additional protections
- Max input size: 60 KB
- API rate limiting (per IP + per user)
- Timeouts and retries
- URL fetch security (see [Section 2.5](#25-url-fetch-security-ssrf-mitigation))

---

## 2.4 Input Handling

### Accepted inputs
- URL (most common)
- Selected text (if user highlights and shares text)
- Optional title

### Rules
1. If `text` length >= **text threshold** (default 500 chars, configurable in settings) → summarize text directly
2. Else if `url` exists → fetch + extract article (see [Section 2.6](#26-article-extraction))
3. If extraction too short / paywall:
   - Return error instructing user to **share selected text**

No paywall hacking.

---

## 2.5 URL Fetch Security (SSRF Mitigation)

The backend fetches arbitrary user-provided URLs. The following rules **must** be enforced:

### Allowed schemes
- `http`, `https` only
- Reject: `file://`, `ftp://`, `gopher://`, `data:`, `blob:`, `chrome:`, `intent:`, and all others

### DNS resolution & IP blocking
After DNS resolution, reject if the resolved IP falls in:
- Loopback: `127.0.0.0/8`, `::1`
- Link-local: `169.254.0.0/16`, `fe80::/10`
- Private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
- Unique local IPv6: `fc00::/7`
- Cloud metadata endpoints: `169.254.169.254` and common cloud metadata hostnames

### Redirect policy
- Max **3** redirects
- Re-validate destination URL/IP on each hop

### Response limits
- Max download size: **5 MB** hard cap
- Connect timeout: **5 seconds**
- Total read timeout: **15 seconds**
- Content-type allowlist for parsing: `text/html`, `application/xhtml+xml`

### Other
- Do not forward any user-supplied headers or cookies
- Strip `Referer` on outbound requests

---

## 2.6 Article Extraction

### Tiered extraction strategy

**Tier 1 — Readability**
- Fetch HTML from URL (subject to SSRF rules in Section 2.5)
- Parse with `@mozilla/readability`
- If extracted text length >= **minimum extraction threshold** (800 chars): use it

**Tier 2 — Metadata fallback**
- If Readability fails or returns too little text:
  - Extract from `<article>` elements
  - Extract OpenGraph metadata (`og:description`)
  - Extract `schema.org` structured data (`application/ld+json`)
- Concatenate and use if total length >= minimum extraction threshold

**Tier 3 — Graceful failure**
- If still insufficient (paywall, JS-rendered SPA, empty page):
  - Return HTTP 422 with message instructing user to **share selected text instead**

### Extraction rules
- Strip navigation, boilerplate, scripts, styles
- Preserve article title if available
- Final extracted content is truncated to max input size (60 KB) before sending to LLM

---

## 2.7 Summarization Output

### Default format
- Short Hebrew paragraph (key point)
- Up to **6 bullets** (configurable)
- Neutral Hebrew tone

### Optional extras (user-selectable)
- TL;DR (1 line)
- Key quotes/snippets (bounded)

---

## 2.8 Prompt Template

### System instruction (base)
```
You are a professional summarizer. Summarize the following article in Hebrew.
Be neutral, factual, and concise. Do not hallucinate — if something is
unclear, say so. Do not include information not present in the source text.
```

### Output format mapping

| Setting               | Prompt addition                                                              |
|----------------------|------------------------------------------------------------------------------|
| `format: paragraph_and_bullets` | "Write a short paragraph summarizing the key point, followed by up to {maxBullets} bullet points." |
| `format: bullets_only`          | "Write up to {maxBullets} bullet points summarizing the key points."         |
| `format: paragraph_only`        | "Write a concise paragraph summarizing the article."                         |

### Toggle mapping

| Toggle             | When `true`, append to prompt                                                |
|-------------------|------------------------------------------------------------------------------|
| `numbers`         | "Prioritize and highlight numbers, metrics, dates, and quantitative data."    |
| `conclusions`     | "Emphasize conclusions, implications, and takeaways."                         |
| `prosCons`        | "If applicable, include explicit pros and cons (יתרונות/חסרונות)."            |

### Extras mapping

| Extra    | When `true`, append to prompt                                                         |
|----------|--------------------------------------------------------------------------------------|
| `tldr`   | "Begin with a single-line TL;DR summary before the main output."                      |
| `quotes` | "Include up to 2 short verbatim quotes from the original text, in the original language." |

### Hard caps
- Max output tokens: 1024
- Max bullets: capped by `maxBullets` setting (upper bound: 10)
- Max quote length: 200 chars each
- User settings **cannot** override safety constraints

---

## 2.9 Settings Page (Per User)

### Important security rule
- No free-form prompt input
- Only constrained, predefined options

### Settings (v1)
- Output format:
  - paragraph + bullets (default)
  - bullets only
  - paragraph only
- Max bullets (range: 1–10, default 6)
- Text threshold (range: 200–2000 chars, default 500) — determines when shared text is summarized directly vs. URL extraction
- Font size (UI only)
- Toggles:
  - Focus on numbers / metrics
  - Focus on conclusions
  - Include pros/cons
- Output extras:
  - Include TL;DR
  - Include key quotes

### Storage
Firestore:
`users/{uid}`

```json
{
  "settings": {
    "format": "paragraph_and_bullets",
    "maxBullets": 6,
    "textThreshold": 500,
    "fontSize": 18,
    "toggles": {
      "numbers": true,
      "conclusions": true,
      "prosCons": false
    },
    "extras": {
      "tldr": false,
      "quotes": false
    }
  }
}
```

Backend applies all non-UI settings (`fontSize` is client-only).

---

## 2.10 Privacy & Retention

- Do not store full article text on server
- Do not store gist history on server

### Local history (v1)
Store the last **20** gists locally using IndexedDB.

Schema per entry:
```json
{
  "id": "uuid",
  "timestamp": "ISO 8601",
  "title": "article title or empty",
  "sourceUrl": "original URL",
  "paragraphHe": "...",
  "bulletsHe": ["..."],
  "tldrHe": "... or null",
  "quotesHe": ["... or empty"]
}
```

UI:
- `/history` route — list of recent gists (newest first)
- Tap to view full gist
- **Clear all** button
- Auto-evict oldest entries beyond 20

No "delete my data" server-side flow required for v1.

---

## 2.11 Share Target POST Upgrade

In Step 2, the manifest `share_target` switches from GET to POST:

```json
{
  "share_target": {
    "action": "/share",
    "method": "POST",
    "enctype": "multipart/form-data",
    "params": {
      "title": "title",
      "text": "text",
      "url": "url"
    }
  }
}
```

**Rationale:** POST avoids leaking shared URLs/text into server logs, browser history, and referrer headers. Shared text can be long, exceeding safe URL lengths.

The `/share` route reads fields from the POST form body instead of query parameters.

---

## 2.12 Share-to-Auth Redirect Flow

When an unauthenticated user triggers a share:

1. `/share` receives the POST payload
2. App detects user is **not authenticated**
3. Store the share payload in `sessionStorage` (key: `pendingShare`)
4. Redirect to `/` with `?next=share`
5. User signs in (Google or magic link)
6. On auth success, app checks for `next=share` + `pendingShare` in sessionStorage
7. Replays the `/api/gist` call with the stored payload
8. Navigates to `/result` with the response

### Safeguards
- Stored payload TTL: **10 minutes** — clear if unused
- Clear `pendingShare` immediately after use
- Do not persist share payload beyond sessionStorage

---

## 2.13 Backend API

### Auth
All endpoints require:
```
Authorization: Bearer <Firebase ID Token>
```

### POST `/api/gist`
Request:
```json
{
  "url": "https://example.com/article",
  "text": "optional selected text",
  "title": "optional"
}
```

Success response:
```json
{
  "requestId": "uuid",
  "timestamp": "ISO 8601",
  "sourceUrl": "...",
  "output": {
    "paragraphHe": "...",
    "bulletsHe": ["...", "..."]
  },
  "extras": {
    "tldrHe": "...",
    "quotesHe": ["..."]
  }
}
```

Errors:
- 401 – invalid auth
- 403 – not allowlisted
- 429 – quota exceeded
- 422 – insufficient content / paywall
- 500 – internal error (safe message)

### GET `/api/settings`
Returns merged defaults + user overrides

### PUT `/api/settings`
Validates bounds and updates Firestore

### GET `/api/quota`
Returns remaining quota for the current day:
```json
{
  "used": 7,
  "limit": 10,
  "remaining": 3,
  "resetsAt": "YYYY-MM-DDT00:00:00Z"
}
```
Admins receive `"limit": null, "remaining": null` (unlimited).

---

## 2.14 Frontend Routes

- `/` – Home + sign-in + install hint
- `/share` – Share entry (POST) + loading spinner + API call
- `/result` – Display gist + actions
- `/settings` – Preferences UI
- `/history` – Local recent gists
- `/admin` – Allowlist management (admin only, see [Section 2.16](#216-admin-ui-optional))

### Result actions
- Copy gist
- Share gist (via Web Share API)
- Open original article
- Save to local history (auto, unless user disables)

---

## 2.15 Service Worker & Offline

### Caching strategy
- **Cache-first** for static assets (app shell, JS, CSS, icons)
- **Network-only** for API calls (`/api/*`)
- **Offline fallback page** if navigating while offline

### Offline share behavior
- If share is invoked while offline, show a message: *"You're offline. Please try again when connected."*
- No offline queueing in v1

### Tooling
- Use `vite-plugin-pwa` with Workbox for service worker generation

---

## 2.16 Admin UI (optional, if timeline allows)

Minimal admin page for allowlist management.

- Route: `/admin`
- Visible only for `role: admin`
- Features:
  - List allowlist entries
  - Add user by email
  - Toggle `enabled`
  - Set role (`user` / `admin`)
  - Show audit fields (`createdAt`, `updatedAt`)

If not implemented in v1, manage allowlist via Firebase Console directly.

---

## 2.17 Deployment & Environments

### Environments
- **dev** – development and testing
- **prod** – production

### Infrastructure per environment
- Separate Firebase projects (or separate Hosting targets within one project)
- Separate Cloud Run services
- Separate Firestore databases (or collections prefixed by env)
- Secrets per environment in Secret Manager

### Deploy process
- Manual deploy via `gcloud` / `firebase deploy` for v1
- Optional: GitHub Actions CI/CD pipeline (future)
- Firebase Hosting preview channels for PR previews (nice to have)

### Domain
- TBD (Firebase default `*.web.app` for v1, custom domain later)

---

## 2.18 Monitoring & Error Tracking

### Structured logging
Cloud Run logs in JSON format. Each request log includes:
- `requestId`
- `uid`
- `urlHash` (SHA-256 of source URL — no raw URLs in logs)
- `outcome` (success / extraction_fail / paywall / llm_error / quota_exceeded)
- `latencyMs`
- `extractionLengthChars`
- `quotaStatus` (used / limit)

### Error reporting
- Enable **Cloud Error Reporting** for unhandled exceptions
- Alert on elevated error rates

### Key metrics to track
- `extraction_fail_rate`
- `paywall_suspected_rate`
- `llm_error_rate`
- `quota_exceeded_rate`
- `p95_latency`

### Privacy
- No full URLs in logs (use hash)
- No article content in logs
- No user PII beyond UID

---

## 2.19 iOS Support Strategy

### Reality
- iOS does NOT support PWA Share Targets reliably

### v1 approach
- Web app fully works on iOS when opened directly
- Provide **iOS Shortcut**:
  - Appears in Share sheet
  - Forwards URL/text to `/share`

### Later (optional)
- Minimal native iOS wrapper + Share Extension

---

## 3. Non-goals (v1)

- No public signup
- No billing
- No analytics beyond structured logs (Section 2.18)
- No prompt free-text editing
- No offline queueing
- No server-side gist history

---

End of document.
