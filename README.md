<div align="center">

<img src="desktop/assets/icon-app.png" alt="Shabang logo" width="96">

# Shabang

**Tab autocomplete for your whole Mac.**

Built at Hack the North 2026

</div>

Shabang reads the app in front of you, works out the thing you're most likely to do next, and draws it as a ghost right where it belongs: a value in a form field, a reply in the message box, a cursor on the button you're about to click. Press a key to take it, or keep typing and it gets out of the way.

https://github.com/user-attachments/assets/0343cb0f-0de3-44c3-8e12-cd39b1baa1cc

<details>
<summary>More demos: filling a LinkedIn form, booking on OpenTable</summary>

https://github.com/user-attachments/assets/905ff6c4-3ff1-406e-9f81-8935da790976

https://github.com/user-attachments/assets/3923607a-5f73-4069-8db2-ab3a2276db76

</details>

## How it works

```mermaid
flowchart LR
    A[App in front] --> B[Read its<br>accessibility tree]
    B --> C[Rank the likely<br>next actions]
    C --> D[Draw the ghost]
    D --> E{You}
    E -->|accept| F[Do it, then check it worked]
    E -->|dismiss or type over| G[Remember that]
    F --> G
    G --> C
```

1. **Read the screen.** A native Objective-C menu-bar app reads the frontmost app through the macOS Accessibility API, so the same code works in a browser, Messages or Spotify. There are no per-site scripts.
2. **Pick, don't write.** Ranking runs on your Mac. For a form, a local server sends every field to the model in one request, and the model picks which of your saved facts goes where. A text model is only used when something actually has to be written, like a reply.
3. **Act carefully.** Shabang checks that each write landed. It never presses send, submit, pay or delete, and it skips passwords and card fields.
4. **Learn from a no.** Accepting or ignoring a ghost updates a local memory of what you tend to do. If Sentry is turned on, it only gets counts and timings, never what you typed.

## Some things we learned

- **Calibrated confidence matters more than a bigger model.** On our 12-field sample application, TypeSafe's Jev mapped every field correctly at a median of 266 ms. gpt-4o-mini took 986 ms and its picks didn't match the expected facts, at a steady 0.70 confidence. ([benchmark](docs/media/bench-providers.md), 8 runs each)
- **Tab is a bad universal accept key.** Too many apps already use it. Shabang only takes Tab for the field you're typing in; everything else is a tap of right Command. ([why not right Option](docs/accept-key.md))
- **Chromium lies about clicks.** In browsers and Electron apps, an accessibility "press" can report success and do nothing, so Shabang sends a real click there instead.

## Run it

You need macOS 13+, Node 22, pnpm 10 and the Xcode Command Line Tools.

```bash
git clone https://github.com/pravinl23/shabang.git
cd shabang
./install.sh
```

The installer builds the app, puts it in `~/Applications` and walks you through the Accessibility permission. Then start the server:

```bash
pnpm --filter @shabang/server dev
```

It runs without any API keys using a simple keyword matcher. Add keys to `.env` (see `.env.example`) for the real models. The [setup guide](docs/setup.md) covers the rest.

## Tests

```bash
pnpm test          # shared, server and demo: 2,580 tests
pnpm desktop:test  # native app, macOS only
```

None of them need a key or touch a real website.

## Layout

| | |
| --- | --- |
| [`desktop/`](desktop/README.md) | the Mac app: reading the screen, drawing ghosts, writing back |
| `shared/` | ranking, field matching, memory and safety rules, in TypeScript |
| `server/` | local service that talks to the models |
| `demo/` | fake sites for testing safely |
| [`terminal/`](terminal/README.md) | the same idea for zsh |
| [`docs/`](docs/README.md) | how each part works and why |

## Team

[Pravin Lohani](https://github.com/pravinl23), Samir Sarwar and Tahseen Rayhan.
