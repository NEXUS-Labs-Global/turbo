<p align="center">
  <img src="assets/banner.png" alt="TURBO" width="640">
</p>

<p align="center">
  <strong>Pre-alpha UI prototype of a desktop app shell.</strong><br>
  No real authentication. Please do not enter real passwords.
</p>

---

## Status

This repository contains an interface prototype only. There is no backend, so:

- Data is saved only in your own browser (`localStorage`), never on a server.

## Features

- Welcome screen, then a setup menu, then the Homepage, with smooth transitions
- Homepage with a channel list, a player screen and an online / offline indicator
- Store: a catalog of channels added by providers and reviewed by the project owner, with search and one-click adding (the list needs internet; the last list is kept for offline use)
- Import of `.turbotv` channel files, checked against the [draft format](docs/turbotv-format.md) before anything is added
- Black theme with white buttons and a colored accent
- Languages: English (default) and Russian
- Accent colors: purple, blue, orange, red, green
- Three text sizes; keyboard navigation, visible focus, respects the system "reduce motion" setting
- Floating background and screen transitions that can be turned off
- Sidebar with icons, an animated active indicator and a top-to-bottom press animation
- Verified providers are marked with a purple check badge ("Official"); providers without it are shown as Community
- No accounts: the app collects no personal data. Everything (settings, saved channels) stays on your device
- Settings and saved channels are kept between launches

## Channel files

Channels are added with small `.turbotv` files (one channel each); several channels can be shipped as a `.turbopack` archive. The draft format is described in [docs/turbotv-format.md](docs/turbotv-format.md), with an [example](examples/example-channel.turbotv). To add your own channel, copy the [template](examples/template.turbotv) and follow [docs/creating-a-channel.md](docs/creating-a-channel.md).

## Desktop app

A desktop app for Windows and Linux is built with Tauri; see [docs/building.md](docs/building.md) for the automatic build on GitHub and [docs/releasing.md](docs/releasing.md) for publishing new versions that the app can find.

## Run it

No build step is needed. Open `index.html` in any modern browser.

To publish it as a website with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## Roadmap

- [ ] Real authentication (own accounts, then Google / Apple / Microsoft sign-in)
- [ ] Per-account profiles
- [ ] Support contact and backup (recovery) codes
- [ ] Real Homepage content
- [ ] Packaging as a desktop app

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole prototype in one file |
| `SECURITY.md` | How to report a security problem |
| `portal/index.html` | Provider panel (web page for channel providers) |
| `docs/providers.md` | Rules and process for channel providers |
| `docs/providers-admin.md` | Owner's guide: issuing keys, reviewing listings |
| `docs/accounts-setup.md` | Setting up Supabase for accounts |
| `supabase/schema.sql` | Tables and access rules for accounts |
| `docs/security-checklist.md` | Security checklist for maintainers |
| `docs/updates-setup.md` | One-time setup of signed in-app updates |
| `docs/releasing.md` | How to publish a release so the app offers the update |
| `docs/turbotv-format.md` | Draft specification of the `.turbotv` channel format |
| `examples/example-channel.turbotv` | Example channel file (fictional provider) |
| `docs/creating-a-channel.md` | How to make your own `.turbotv` channel file |
| `examples/template.turbotv` | Blank template for a new channel |
| `LICENSE` | PolyForm Noncommercial License 1.0.0 |
| `assets/logo.png` | TURBO pixel wordmark, light letters on a transparent background |
| `assets/symbol.svg`, `assets/symbol.png` | The TURBO symbol (octagon with a forward arrow) |
| `assets/banner.png` | Symbol and wordmark on black, used in this README |

## License

The source code is available under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) (see `LICENSE`). You may use, study and modify it for personal and other noncommercial purposes. Any commercial use needs separate permission from the author.

The TURBO name and the logo files in `assets/` are not covered by this license. All rights reserved.
