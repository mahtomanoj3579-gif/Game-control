# Game Control (admin panel)

Admin app for **Car Racing**. Login: password + username, then manage players:
give / remove token, ban (days or permanent, with a reason), unban, delete.

## Setup (once)
1. Firebase console → Realtime Database → create it → copy the URL (`https://xxxx-default-rtdb.firebaseio.com`).
2. Rules tab → paste `database.rules.json` → Publish.
3. Project settings → Service accounts → Database secrets → copy the secret (this is the **ADMIN KEY**; never put it in the game).
4. Open this app → login → ⚙ → paste Database URL + Admin key → SAVE & CONNECT.
5. In the game repo set `const DB_URL` in `js/gate.js` to the same URL and rebuild.

Players sign in with any email + password (saved as a salted hash, never plain text), then need a token from this panel.
