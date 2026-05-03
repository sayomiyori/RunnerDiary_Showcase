# Strava integration

OAuth, **webhook-driven** ingestion, **background processing**, **`TrainingDraft`** persistence, and **Telegram** UX for confirmation—**integration architecture only**.

---

## OAuth 2.0 flow (ASCII)

```
User (Web or TMA)                    Backend                    Strava
      |                                 |                          |
      |  "Connect Strava"               |                          |
      |-------------------------------->|                          |
      |                                 | 302 redirect             |
      |<--------------------------------| to Strava /authorize     |
      |                                                          |
      |  user grants scopes                                         |
      |<----------------------------------------------------------|
      |  redirect to app callback                                   |
      |-------------------------------->|                          |
      |                                 |  POST /oauth/token       |
      |                                 |------------------------->|
      |                                 |<-------------------------|
      |                                 | store refresh_token      |
      |                                 | (encrypted at rest)      |
      |  success / close window         |                          |
      |<--------------------------------|                          |
```

**Backend responsibilities**

- **PKCE** or classic **client_secret** flow depending on client type (web vs server-side).
- **Scope minimization:** only request APIs needed for activities and webhooks.
- **Token storage:** refresh token rotation handled on **401** from Strava; never log raw tokens.

---

## Webhook → background job → `TrainingDraft` → Telegram

```
Strava                          Backend API                 Worker              PostgreSQL
  |                                 |                         |                    |
  |  POST /webhooks/strava          |                         |                    |
  |-------------------------------->| verify subscription    |                    |
  |                                 | enqueue job            |                    |
  |  200 OK quickly                 |----------------------->|                    |
  |                                 |                         | fetch activity     |
  |                                 |                         |------------------->|
  |                                 |                         | normalize fields   |
  |                                 |                         | INSERT draft row   |
  |                                 |                         |------------------->|
  |                                 |                         | notify Telegram    |
  |                                 |                         |------------------->|
  |                                 |                         | Bot API sendMessage|
  |                                 |                         | + inline_keyboard  |
```

**Design points**

- **Fast ACK** on webhook: Strava expects prompt **2xx**; heavy work runs **asynchronously**.
- **`TrainingDraft`:** intermediate record decouples **raw vendor payload** from **user-confirmed** training rows.
- **Idempotency:** webhook `object_id` + event type deduped to avoid duplicate drafts.

---

## Telegram notification with inline keyboard

```
+------------------------------------------------+
|  Bot: New activity from Strava                 |
|  [Preview: title, duration, start time...]     |
|                                                |
|  [ Confirm as workout ]  [ Edit ]  [ Discard ] |
+------------------------------------------------+
         inline_keyboard callbacks
                    |
                    v
            callback -> API
            validates Telegram user == draft owner
            applies state transition on draft / training tables
```

**Callback data** is kept **short** (opaque IDs); server resolves draft and **validates** ownership and **TTL** on pending drafts.

---

## User confirmation flow (ASCII)

```
States:  NONE -> DRAFT_PENDING -> CONFIRMED | DISCARDED | EDITING

User taps "Confirm"
        |
        v
Backend loads TrainingDraft by id
        |
        +-- invalid / expired --> answer_callback_query + message to user
        |
        v
Transactional promotion:
        - insert or update canonical Training row
        - mark draft CONFIRMED
        |
        v
Acknowledge in Telegram (toast + optional message edit)
```

**“Edit” path:** opens TMA or deep link to a form; on save, backend merges into draft or replaces draft payload before re-confirmation—implementation detail varies by product iteration, but **draft remains the single gate** before authoritative training rows.

---

## Related reading

- [architecture.md](architecture.md) — dual UX and auth.
- [tech-stack.md](tech-stack.md) — async stack and external APIs.
