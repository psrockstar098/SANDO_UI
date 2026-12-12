<p align="center">
  <strong>SANDO UI</strong>
</p>

# SANDO UI — chat frontend for the Sando assistant

SANDO UI is the web frontend for Sando: streaming chat with A2UI
components rendered live from the model, session memory, and
knowledge tools. Monochrome only — black, white, and neutral.

[![Next.js 16](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org)
[![React 19](https://img.shields.io/badge/React-19-blue.svg)](https://react.dev)

## Features

- [x] **Streaming chat** — token stream with A2UI component rendering
- [x] **A2UI catalog** — own monochrome components, no basic-catalog styles
- [x] **Session tools** — memory, export/import, knowledge endpoints proxied
- [x] **Auth** — Keycloak (`keycloak-js` + admin client)
- [x] **Pages** — chat, plan, help, A2UI test page

## Quick Start

```sh
git clone https://github.com/psrockstar098/SANDO_UI
cd SANDO_UI
npm install
npm run dev
```

Open http://localhost:3000.

## Architecture

| Part | Job |
|---|---|
| `app/chat/` | chat page |
| `app/api/` | proxy to SANDO backend (session, memory, knowledge) |
| `components/chat/A2UIAnswer.tsx` | A2UI rendering, monochrome |
| `docs/a2ui.md` | A2UI contract |

Backend: [sando](https://github.com/psrockstar098/sando) ·
Voice: [sando-audio](https://github.com/psrockstar098/sando-audio)

## Design rules

- Monochrome only: black, white, `neutral-*`, `currentColor`.
- Geist font, Tailwind CSS 4, shadcn components.
- See [AGENTS.md](AGENTS.md) before writing code — this Next.js
  version has breaking changes vs older releases.

## Honest limits

- Needs the SANDO backend + Keycloak running; not standalone.
- No public deployment linked yet.

## Community & Support

- GitHub Issues — best for bugs

## License

See repository.
