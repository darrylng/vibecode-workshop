
# 🤖 Prompt Plan for Code Generation LLM — Rome2Rio Flipper Board (React + vestajs)

---

## 🧱 Setup

### Prompt 1
```
Create a React app in the `client/` directory. Install and configure the `vestajs` library. Make the board fill the browser window and set character size so it fits ~40–50 columns across.
```

---

## 🔌 Backend API

### Prompt 2
```
Set up a Node.js backend in `server/` using Express. Add a `GET /api/status` route that returns:
- Sessions in last 24 hours
- Sessions since midnight (Melbourne)
- Last session origin → destination
- Bot vs human counts
Use `dotenv` to load secrets from `.env`
```

---

## 🔤 Utilities

### Prompt 3
```
Create utility functions to:
- Convert city names to title case
- Replace underscores
- Abbreviate common city names
```

---

## 🖼️ Frontend Layout

### Prompt 4
```
Use `vestajs` to define a 5-row layout:
1. Static title: "ROME2RIO LIVE SESSIONS"
2. LAST 24HRS : value
3. TODAY       : value
4. LAST ROUTE  : origin → dest
5. BOTS V HUMAN: bots | humans
```

---

## 🔁 Animation Behavior

### Prompt 5
```
Every 5 seconds:
- Call `/api/status`
- Update the board
- Flip values and colons only
- Use randomized flip color for colon characters
```

---

## ✅ Final Prompt

### Prompt 6
```
Wrap the full stack with scripts:
- `npm run start:client`
- `npm run start:server`
- Optional: `npm run tunnel` to expose via ngrok
```
