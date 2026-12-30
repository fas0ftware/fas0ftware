# FA Software

**Software built in public, one project at a time.**

I build practical software: automation, data tools, bots, network and security utilities, and web. Every project here is a real, working piece of a growing portfolio, and I document the process as I go.

---

## What I build

| Area | What it means |
|---|---|
| **Automation** | Scripts and tools that remove repetitive work (reports, file handling, scheduled jobs) |
| **Data** | Collecting, storing and presenting data so it is easy to understand |
| **Bots** | Assistants and notifiers that run on their own |
| **Network & security tools** | Monitoring, scanning and alerting, built defensively |
| **Web** | Clean, fast sites and dashboards (a side service, not the only one) |

## Projects

31 open-source projects, grouped by what they are for. Details and pictures are in each repository.

### Security and network

| Project | What it does | Stack | Version |
|---|---|---|---|
| [**Lynceus**](https://github.com/fas0ftware/lynceus) | Watches the home network: every device, new ones, risky ports, and how to fix them | Python, Scapy, SQLite, Flask, Docker | 2.7 |
| [**Janus**](https://github.com/fas0ftware/janus) | TCP and UDP port scanner in C, with service, version and TLS certificate checks | C11, POSIX, pthreads | 1.11 |
| [**Maze**](https://github.com/fas0ftware/maze) | Honeypot with a C engine that wastes an attacker's time and logs every move | C, libsodium, Python, Flask | 0.3.1 |
| [**Pythia**](https://github.com/fas0ftware/pythia) | DNS filter for the whole home network: block lists and your own rules | Python (stdlib only), asyncio | 0.5 |
| [**Aegis**](https://github.com/fas0ftware/aegis) | Security check for a Linux laptop in plain words, with the commands that fix it | Python (stdlib only) | 0.4 |
| [**Themis**](https://github.com/fas0ftware/themis) | Watches the system journal: failed logins, strange USB devices, new services and ports | Python (stdlib only), journalctl, ss, SQLite | 0.4 |

### For small businesses

| Project | What it does | Stack | Version |
|---|---|---|---|
| [**Arachne**](https://github.com/fas0ftware/arachne) | The website of a small business from one text file, in several languages, without JavaScript | Python (stdlib only) | 0.2 |
| [**Aletheia**](https://github.com/fas0ftware/aletheia) | Checks a website and says what to fix: links, search engines, accessibility, security, speed | Python (stdlib only) | 0.3 |
| [**Echo**](https://github.com/fas0ftware/echo) | Telegram bot that answers questions and books appointments, day and night | Python (stdlib only), SQLite | 0.2 |

### Data and markets

| Project | What it does | Stack | Version |
|---|---|---|---|
| [**Demeter**](https://github.com/fas0ftware/demeter) | Rows of a website or a JSON API into Excel, from a short recipe, and what changed since | Python (stdlib only) | 0.3 |
| [**Harmonia**](https://github.com/fas0ftware/harmonia) | Many Excel and CSV files into one clean table, with conflicts written down | Python (stdlib only) | 0.2 |
| [**Clio**](https://github.com/fas0ftware/clio) | One CSV or Excel file in, one readable report with charts out | Python (stdlib only) | 0.3 |
| [**Orion**](https://github.com/fas0ftware/Project_Orion) | Price-drop alerts on Telegram for any shop page | Python, BeautifulSoup | 2.1 |
| [**Heimdall**](https://github.com/fas0ftware/Project_Heimdall) | Stock dashboard: RSI, MACD, risk, lump sum against monthly investing | Python, Streamlit, Plotly | 2.0 |
| [**Hugnin**](https://github.com/fas0ftware/Project_Hugnin) | RSI scanner for 109 stocks and cryptos, with a Telegram alert bot | Python, yfinance | 3.1 |

### Files and computer

| Project | What it does | Stack | Version |
|---|---|---|---|
| [**Mnemosyne**](https://github.com/fas0ftware/mnemosyne) | Encrypted, deduplicating backups that test their own restores | Rust, RustCrypto, zstd | 0.5 |
| [**Eunomia**](https://github.com/fas0ftware/eunomia) | Sorts files into folders by simple rules; shows the plan first, and undo takes it back | Python (stdlib only) | 0.2 |
| [**Charon**](https://github.com/fas0ftware/charon) | Files between laptop and phone over your own network: a QR code and a one-time link | Rust, rustls, ring | 0.6 |
| [**Hestia**](https://github.com/fas0ftware/hestia) | Laptop health: disk, heat, battery, memory and failed services | Rust | 0.8 |

### Assistants and control

| Project | What it does | Stack | Version |
|---|---|---|---|
| [**Galatea**](https://github.com/fas0ftware/galatea) | Your AI agents at work in a small office, and an assistant you can talk to | Python, canvas, three.js, Claude API | 0.12 |
| [**Daedalus**](https://github.com/fas0ftware/daedalus) | Coding assistant: Claude writes Python and runs it in a locked-down Docker sandbox | Python, Claude API, Docker | 0.2 |
| [**JUDA**](https://github.com/fas0ftware/JUDA) | Smart-home assistant with Turkish commands, roles, scenes and schedules | Python (stdlib only) | 0.2.2 |
| [**Olympos**](https://github.com/fas0ftware/olympos) | One page for every project and home system: CI, backups, network, health | Python (stdlib only), GitHub GraphQL | 0.10 |
| [**Iris**](https://github.com/fas0ftware/iris) | One inbox for the notifications of every tool, with quiet hours and a morning digest | Python (stdlib only) | 0.7 |
| [**Ratatoskr**](https://github.com/fas0ftware/Project_Ratatoskr) | WhatsApp Web messages from the browser or the command line, with preview and schedule | Python, Selenium | 2.1 |

### Daily life

| Project | What it does | Stack | Version |
|---|---|---|---|
| [**Mentor**](https://github.com/fas0ftware/mentor) | Android app that tells you what to do next: schedule, reminders, study plan | TypeScript, React Native, Expo | 0.9 |
| [**Ariadne**](https://github.com/fas0ftware/ariadne) | Android app that scores your day with hourly check-ins, streaks and insights | React Native, Expo, TypeScript | 1.1.1 |
| [**Chronos**](https://github.com/fas0ftware/chronos) | A diary of your commits: streaks, weekly goal, heatmap | Python (stdlib only) | 0.6 |

### Media and fun

| Project | What it does | Stack | Version |
|---|---|---|---|
| [**Zarathustra**](https://github.com/fas0ftware/Zarathustra_TTS) | Text-to-speech studio for long scripts: 300+ voices and timed subtitles | Python, Edge-TTS | 2.1 |
| [**Enigma**](https://github.com/fas0ftware/Project-Enigma) | QR codes for Wi-Fi, contacts and links, with a logo and a contrast check | Python, CustomTkinter | 2.0 |
| [**Dionysus**](https://github.com/fas0ftware/Project_Dionysus) | The live weather of a city as a mood and a playlist | Python, Streamlit | 2.0 |

Every repository has tests, CI with security scanning (bandit, pip-audit / npm audit / cargo audit, sanitizers for C) and the latest results as images in its README.

**In the pipeline:** an automated quote-video channel (Prometheus produces, Hermes publishes).

## Tech I work with

`Python` · `Rust` · `C` · `TypeScript` · `React Native` · `Flask` · `Streamlit` · `SQLite` · `Docker` · `ffmpeg` · `GitHub Actions` · `Git`

I build with AI assistance and focus on understanding what the code does, how the parts connect and why it is designed that way.

## Build in public: *Coding Until Noticed*

A short-video series where I show real coding progress, from first commit to working project. New posts and videos are on:

- Instagram: [@fa.software](https://instagram.com/fa.software)

## Work with me

Open to small projects and collaborations, especially automation, data tools and network utilities.

- Email: anil.hyperborea@gmail.com
- Website: [fas0ftware.github.io/FA_Software_web](https://fas0ftware.github.io/FA_Software_web/)

---

<sub>Every project here follows one rule: it has to run, and it has to be explained.</sub>
