
# 🛠️ Rome2Rio Flipper Board — Developer Specification (React + vestajs)

## 🎯 Purpose
Build a full-screen web app that mimics a physical Vestaboard using [`vestajs`](https://github.com/nihaocami/vestajs). The app displays four live session metrics from ClickHouse in a stylized flipper interface with a large character grid (approx. 40–50 columns wide). Only values animate; titles are fixed. The colon between labels and values will flip with randomized colors for visual flair.

---

## 🧱 Stack

- **Frontend:** React with `vestajs`
- **Backend:** Node.js + Express
- **Database:** ClickHouse
- **Env config:** `.env` using `dotenv`
- **Timezone:** Australia/Melbourne
- **Deployment:** Runs locally, optionally shared with ngrok

---

## 🔐 .env Configuration

```env
CLICKHOUSE_URL=http://your-clickhouse-host:8123
CLICKHOUSE_TABLE=sessions
CLICKHOUSE_USER=your_username
CLICKHOUSE_PASS=your_password
```

---

## 🔢 Metrics Displayed (5 rows)

Displayed using a simulated Vestaboard filling the browser screen:

1. **ROME2RIO LIVE SESSIONS** (Title row, static)
2. **LAST 24HRS : 1234567**
3. **TODAY       : 987654**
4. **LAST ROUTE  : Paris → London**
5. **BOTS V HUMAN: 123 | 456**

- Only the **values and colons** flip every 5 seconds
- Colon characters animate with randomized color flip cards for added flair

---

## 📊 Data Notes

- Use **Australia/Melbourne** timezone
- Include both active and completed sessions
- Format:
  - Title-case
  - Replace underscores
  - Abbreviate known long cities
- Space-efficient metric labels:
  - “LAST 24HRS”
  - “TODAY”
  - “LAST ROUTE”
  - “BOTS V HUMAN”

---

## 💻 UI/Design Notes

- **Full browser screen coverage**
- **Character grid width:** ~40–50 columns
- **Large characters**
- Colon characters flip with randomized card color
- Uses styling/layout of [`vestajs`](https://github.com/nihaocami/vestajs)

---

## ✅ Feature Summary

| Feature                    | Included |
|---------------------------|----------|
| React + vestajs           | ✅        |
| Full-screen board         | ✅        |
| 40–50 column width        | ✅        |
| Flipping colon + values   | ✅        |
| Static titles             | ✅        |
| Melbourne timezone        | ✅        |
