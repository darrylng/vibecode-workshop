
# ✅ Rome2Rio Flipper Board — TODO Checklist (React + vestajs)

---

## 📦 Setup

- [ ] Create `client/` and `server/` directories
- [ ] Init `npm` in both
- [ ] Install dependencies:
  - `client/`: React, vestajs
  - `server/`: Express, dotenv, clickhouse-connect

---

## 🔌 Backend

- [ ] Load .env config
- [ ] Connect to ClickHouse
- [ ] Query:
  - [ ] Sessions in last 24hr
  - [ ] Sessions since midnight
  - [ ] Latest route (origin → destination)
  - [ ] Bot vs human
- [ ] Format and return JSON

---

## 🔤 Utilities

- [ ] Format city names (title case, clean, abbreviate)

---

## 🖼️ Frontend Layout

- [ ] Add vestajs display to fill screen
- [ ] Set to ~40–50 columns width
- [ ] Display:
  - [ ] ROME2RIO LIVE SESSIONS (static)
  - [ ] LAST 24HRS : value
  - [ ] TODAY       : value
  - [ ] LAST ROUTE  : origin → dest
  - [ ] BOTS V HUMAN: bots | humans

---

## 🔁 Data + Animation

- [ ] Call API every 5s
- [ ] Flip only values + colon
- [ ] Use randomized color flip for colon

---

## ✅ Final Steps

- [ ] Manual test with long city names
- [ ] Add README with setup
- [ ] Add optional ngrok tunnel
