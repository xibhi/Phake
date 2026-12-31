# Phake

<p align="center">
  <img src="public/icons/icon128.png" width="96" alt="Phake icon">
</p>

A Chrome extension that generates fake identities, fills web forms, creates disposable inboxes and keeps generated credentials in an encrypted vault.

Everything runs inside your browser. There is no Phake server and no analytics. The only outgoing requests go to GuerrillaMail when you use a disposable inbox, and to GitHub once an hour to check for a new version.

[Website](https://phake.pages.dev) · [Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md)

## Features

- Detects form fields on page load and watches for forms added later with `MutationObserver`
- Generates matching names, usernames, emails, phones, addresses, companies, dates of birth, IDs and test cards for 15 countries
- Writes values through the native input setter and dispatches `input`, `change` and `blur` events so React, Vue and Angular pick them up
- Opens as a draggable floating panel inside a closed Shadow DOM, so scripts on the page cannot read or change it
- Creates disposable GuerrillaMail inboxes and reads incoming messages inside the panel
- Encrypts filled credentials locally with AES-256-GCM and PBKDF2-SHA256, protected by a master password and a one-time recovery key
- Exports and imports encrypted `.phake` backups tied to the recovery key
- Switches between Comfortable and Compact density and locks the vault after an idle timeout

## Install

Requires Node.js `^18.0.0 || ^20.0.0 || >=22.0.0`.

```sh
git clone https://github.com/xibhi/Phake.git
cd Phake
npm install
npm run build
```

Then in Chrome:

1. Open `chrome://extensions` and turn on **Developer mode**.
2. Click **Load unpacked** and select the `dist/` folder.

Reload the extension from `chrome://extensions` after each rebuild.

## Usage

Open the floating panel with `Alt+Shift+K`, by clicking the toolbar icon, or by right-clicking any page and choosing **Open Phake here**. Drag the header to move it around the page. Pressing `Esc` blurs an active text field first, closes an open modal next, and hides the panel last.

The panel has four tabs:

| Tab | What it does |
| --- | --- |
| Filler | Shows detected fields on the current page, lets you edit generated values, and fills the form |
| Vault | Stores encrypted credentials from filled forms; unlock with your master password or recover with your recovery key |
| Inbox | Creates and manages disposable GuerrillaMail inboxes and displays received mail |
| Settings | Density (`Comfortable` / `Compact`), default country, auto-lock timeout, password change, recovery key view, `.phake` export/import, wipe data and update check |

## Countries

United States (`US`), United Kingdom (`GB`), India (`IN`), Germany (`DE`), France (`FR`), Japan (`JP`), Canada (`CA`), Australia (`AU`), Brazil (`BR`), Italy (`IT`), Spain (`ES`), Netherlands (`NL`), Sweden (`SE`), Switzerland (`CH`), Singapore (`SG`).

## Where your data lives

```
chrome.storage.local      encrypted vault, mailboxes, settings and update-check cache
chrome.storage.session    master password for the active session, cleared when the browser restarts
*.phake                   encrypted backup files you choose to export
```

Two things leave the browser:

- **Disposable email:** requests are proxied through the background service worker to `https://api.guerrillamail.com/ajax.php` so page CSP and CORS rules do not block them.
- **Update check:** the background worker checks GitHub Releases for `xibhi/Phake` (falling back to `package.json`), at most once an hour. It never downloads or applies updates; clicking an available update only opens the repo in a new tab.

Phake never reads or overwrites your browser's saved passwords. Field detection reports field types and CSS selectors to the panel, not existing input values.

## How the vault works

- Keys are derived with PBKDF2-SHA256 at 100,000 iterations and a random 16-byte salt per vault.
- Vault entries are encrypted with AES-256-GCM using a fresh 12-byte IV per encryption.
- The vault keeps two separately encrypted copies of its data: one keyed by your master password and one keyed by a 24-character Secret Recovery Key (`XXXX-XXXX-XXXX-XXXX-XXXX-XXXX`) shown once during setup.
- `.phake` backup exports are encrypted with AES-256-GCM keyed by the recovery key, with an HMAC used only to recognize the file format quickly.
- Auto-lock can be set to `1`, `5`, `15`, `30` minutes or `Never`. `Never` still locks when the browser restarts, because session storage is cleared.

## Good to know

- If you lose both the master password and the Secret Recovery Key, the vault cannot be recovered. There is no backdoor.
- The background CORS proxy only forwards URLs starting with `https://api.guerrillamail.com/ajax.php`; it refuses arbitrary URLs.
- Generated card numbers are placeholder values matching `4532 #### #### ####`, not Luhn-checked numbers.
- The security pass covering the proxy, closed Shadow DOM, HTML sanitization, import size limits, constant-time comparisons and password generation was done internally, not by an independent auditor.
- There is no CI pipeline or automated release flow yet.

## Development

```sh
npm install
npm run dev          # vite
npm run test         # vitest run
npm run test:watch   # vitest, watch mode
npm run build        # tsc && vite build
npm run preview      # vite preview
```

Tests cover `manifest.ts`, `detector.ts`, `crypto.ts`, `generator.ts`, `version-check.ts` and vault-fill store behavior. There are no end-to-end tests for `filler.ts` or the floating overlay yet.

## More

- [ARCHITECTURE.md](ARCHITECTURE.md): the three extension contexts, data flow, vault design, proxy limits and known tradeoffs
- [CONTRIBUTING.md](CONTRIBUTING.md): setup, conventions and where help is needed

## License

MIT, See [LICENSE](LICENSE).
