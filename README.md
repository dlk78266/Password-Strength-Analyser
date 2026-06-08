# 🔐 Password Strength Checker

A lightweight, privacy-first password strength evaluator that runs entirely in your browser — no server, no tracking, no data ever leaves your device.

## ✨ Features

- **Real-time strength meter** — scores from Very Weak to Very Strong as you type
- **8-point complexity checks** — length, uppercase, lowercase, digits, symbols, common words, repeated characters
- **Entropy & crack time** — estimates bits of entropy and time-to-crack at 10 billion guesses/sec
- **Smart suggestions** — generates stronger alternatives when your password is weak
- **Password history** — saves hashed records locally (via `localStorage`) to warn you against reuse
- **Password generator** — one-click 16-character cryptographically random password
- **Dark mode** — respects your system preference automatically

## 🚀 Getting Started

No build step, no dependencies to install. Just open the file:

```bash
git clone https://github.com/YOUR_USERNAME/password-strength-checker.git
cd password-strength-checker
open index.html   # or double-click the file
```

Or serve it locally:

```bash
npx serve .
# then visit http://localhost:3000
```

## 🌐 Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under *Source*, select **Deploy from a branch → main → / (root)**
4. Click **Save** — your site will be live at `https://YOUR_USERNAME.github.io/password-strength-checker`

## 🔒 Privacy

- All checks run **client-side only** — no network requests are made
- Password history is stored in your browser's `localStorage` as hashed integers — plain-text passwords are never stored
- Clearing your browser data removes all history

## 🛠 How It Works

| Check | Description |
|---|---|
| Length ≥ 8 | Minimum acceptable length |
| Length ≥ 12 | Recommended modern minimum |
| Uppercase | At least one A–Z character |
| Lowercase | At least one a–z character |
| Digit | At least one 0–9 character |
| Special char | At least one non-alphanumeric character |
| Common words | Checks against a list of 22 common passwords |
| No repetition | Flags patterns like `aaa` or `111` |

**Entropy** is calculated as `length × log₂(pool_size)`, where pool size grows with the character sets used.

## 📁 File Structure

```
password-strength-checker/
└── index.html      # Single-file app — HTML, CSS, and JS all included
└── README.md
```

## 📄 License

MIT — free to use, modify, and distribute.
