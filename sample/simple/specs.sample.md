
# 🛠️ Rome2Rio Flipper Board — Developer Specification (Pure HTML + vestajs)

## 🎯 Purpose
Build a single-page web app using a plain `index.html` file that mimics a Vestaboard using the [`vestajs`](https://github.com/nihaocami/vestajs) library. The board displays four live session metrics from ClickHouse in a flipper interface. Data updates every 5 seconds. Only the **values and colon characters** flip.

---

## 🧱 Stack

- **Frontend:** Pure HTML + JS + `vestajs`
- **Backend:** Node.js + Express
- **Database:** ClickHouse
- **Environment Config:** `.env` with `dotenv`
- **Timezone:** Australia/Melbourne
- **Deployment:** Run locally, share via ngrok if needed

---

## 🔐 .env Configuration

```env
CLICKHOUSE_URL=http://your-clickhouse-host:8123
CLICKHOUSE_TABLE=sessions
CLICKHOUSE_USER=your_username
CLICKHOUSE_PASS=your_password
```

---

## 🔢 Display Format (5 rows, ~40–50 columns)

```
ROME2RIO LIVE SESSIONS
LAST 24HRS : 1234567
TODAY       : 987654
LAST ROUTE  : Paris → London
BOTS V HUMAN: 123 | 456
```

- Titles are static text
- Values and colons flip every 5 seconds
- Colon characters flip with random color effects

---

## 📊 Data Notes

- Includes both active and ended sessions
- Query fields:
  - Sessions in last 24h
  - Sessions since midnight
  - Last session origin → destination
  - Bot vs human count
- Timezone: Australia/Melbourne
- Format cities using title case, underscore cleanup, and abbreviation

---

## 🖼️ UI/Design Notes

- Full browser window layout
- Large characters, 40–50 columns wide
- Implemented entirely in `index.html` using CDN or local JS
- Uses `vestajs` styling/layout and flip logic

---

## ✅ Feature Summary

| Feature                    | Included |
|---------------------------|----------|
| index.html + vestajs      | ✅        |
| No React or bundler       | ✅        |
| Full-screen Vestaboard    | ✅        |
| 5s refresh                | ✅        |
| Randomized colon flip     | ✅        |
| Static labels             | ✅        |
