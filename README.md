# Fiza & Afridi — Wedding Invitation

Live: https://jubin-ts.github.io/Afridi-weds-Fiza/

Animated web invitation for Muhammed Afridi & Fiza Parveen, 18 January 2027, 11:00 AM.

## Files
- `index.html` — the whole invitation (one self-contained page)
- `music.mp3` — background song (trimmed to start from 0:07, loops; starts when the envelope is opened)
- `og-image.jpg` — preview image shown when the link is shared on WhatsApp / social media

## Quick edits (inside `index.html`)
- **WhatsApp number for wishes:** search for `const WHATSAPP = ""` and put the number with country code, digits only, e.g. `"919876543210"`.
- **Real couple photo:** upload `couple.jpg` to the repo, then replace the `<svg class="il" …>…</svg>` block in the "THE COUPLE" section with
  `<img src="couple.jpg" alt="Afridi and Fiza">`
- **Link preview:** after GitHub Pages is live, change `content="og-image.jpg"` in the `og:image` tag to the full URL,
  e.g. `https://USERNAME.github.io/REPO/og-image.jpg` (WhatsApp needs the full address).

## Hosting on GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → Branch: `main` / root → Save.
The invitation will be live at `https://USERNAME.github.io/REPO/`.
