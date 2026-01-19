
# ✅ Rome2Rio Flipper Board — TODO Checklist (Pure HTML + vestajs)

---

## 📦 Setup

- [ ] Create root directory
- [ ] Add `index.html` and `script.js`
- [ ] Install backend: Node.js, Express, dotenv, clickhouse-connect
- [ ] Configure `.env`

---

## 🔌 Backend

- [ ] Load env vars with dotenv
- [ ] Connect to ClickHouse
- [ ] Query:
  - [ ] Sessions in last 24hr
  - [ ] Sessions since midnight
  - [ ] Latest route (origin → destination)
  - [ ] Bot vs human
- [ ] Return formatted JSON from `/api/status`

---

## 🔤 Frontend

- [ ] Import `vestajs` in `index.html`
- [ ] Render static layout (5 rows)
- [ ] Populate:
  - [ ] ROME2RIO LIVE SESSIONS
  - [ ] LAST 24HRS : value
  - [ ] TODAY       : value
  - [ ] LAST ROUTE  : origin → dest
  - [ ] BOTS V HUMAN: bots | humans

---

## 🔁 Animation

- [ ] Poll backend every 5s
- [ ] Flip values + colon only
- [ ] Randomize colon card color

---

## ✅ Final Steps

- [ ] Serve index.html statically with backend
- [ ] Manual test all rows + styling
- [ ] Add README for setup
- [ ] Add ngrok tunnel (optional)
