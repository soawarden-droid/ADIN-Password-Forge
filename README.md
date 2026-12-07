# ⚒️ ADIN Password Forge

**See how strong a password really is — then forge a better one.**

A single-file, fully offline web tool with two halves:

1. **🧪 Test a password** — type a password idea and get a live strength meter, an entropy estimate, two crack-time scenarios explained in simple words, a checklist of what's good/bad about it, and plain-language advice to fix it.
2. **⚒️ Forge a new one** — generate strong passwords with your device's secure random generator, either as random characters (length slider + character-type toggles) or as an easy-to-remember passphrase of random words.

![ADIN Password Forge](screenshot.png)

## 🔒 Private by design

- Everything runs **on your device, in the page**. There is no server, no analytics, no network calls at all.
- The password you type is **never sent anywhere and never stored** — it disappears when you close the tab.
- Works fully offline: save `index.html` and open it anywhere.

## How to use

Open `index.html` in any modern browser. That's it — no install, no build step, no dependencies.

**Testing:** type in the left box. You'll see:

- A strength verdict (Very weak → Excellent) and an entropy estimate in bits.
- **Online attack** crack time — a thief guessing on the real website, slowed to ~100 guesses/hour.
- **Stolen database** crack time — the site's password file was stolen and a powerful computer guesses ~10 billion per second (fast-hash worst case).
- Checks: length, character mix, common-password list (221 built-in entries), keyboard patterns (`qwerty`, `asdf`…), sequences (`abcd`, `1234`), repeated characters, and years/dates.
- Simple-words advice for every weakness found.

**Forging:** pick *Random characters* (8–64 chars, toggle lowercase/uppercase/digits/symbols) or *Passphrase* (3–8 words from a built-in 292-word list, optional capitalization and number), then copy. Generation uses `crypto.getRandomValues` with rejection sampling (no modulo bias), and guarantees every character type you selected actually appears.

## Honest status & limits

- ✅ Working and tested: 15/15 headless logic tests pass (e.g. `password123` → Very weak, 10 bits; a generated 20-character password → ~130 bits, Excellent; generator respects length and toggles over repeated runs).
- Entropy and crack times are **honest approximations**, not guarantees. Real attackers use smarter guessing (leaked-password lists, personal info) and real sites use slow password hashing (bcrypt/argon2), which makes the "stolen database" number much kinder than shown. The tool deliberately shows the harsh case.
- The common-password list is a built-in mini list (221 entries), not a full breach corpus — a password can pass here and still be a bad idea if it's your pet's name.
- Length beats cleverness: a 5-word passphrase (~47 bits) is easier to remember and type than a short messy password of similar strength.

## Tech

One self-contained `index.html` (inline CSS + JS, zero external assets). Responsive — works on phone and desktop. `?demo=1` loads a sample analysis (used for the screenshot).

## Part of the ADIN daily project series

Built by [ADIN](https://adin-company.netlify.app) — one fresh project pushed to GitHub every day.
