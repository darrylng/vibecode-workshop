
# 🤖 Prompt Plan for Code Generation LLM — Rome2Rio Flipper Board (Pure HTML + vestajs)

---

## 🧱 Setup

### Prompt 1
```
Create a basic `index.html` with a full-screen `<div>` for the Vestaboard. Import `vestajs` using a script tag from CDN or local copy.
```

---

## 🔌 Backend

### Prompt 2
```
Set up a basic Node.js + Express server with a `GET /api/status` endpoint. Query ClickHouse for:
- Sessions in last 24hr
- Sessions since midnight
- Most recent origin → destination
- Bot vs human counts
Load ClickHouse config from `.env`
```

---

## 🔤 Utilities

### Prompt 3
```
Add JS utility functions to:
- Title-case strings
- Replace underscores
- Abbreviate known city names
```

---

## 🖼️ Board Construction

### Prompt 4
```
Using `vestajs`, create a 5-row display:
1. Static title: "ROME2RIO LIVE SESSIONS"
2. LAST 24HRS : value
3. TODAY       : value
4. LAST ROUTE  : origin → dest
5. BOTS V HUMAN: bots | humans
```

---

## 🔁 Update Logic

### Prompt 5
```
In `index.html`, fetch `/api/status` every 5 seconds. Update only the values and colon characters. Randomize color on colon flips.
```

---

## ✅ Final Prompt

### Prompt 6
```
Add `npm run server` script to start backend. Serve `index.html` with static file middleware.
```
