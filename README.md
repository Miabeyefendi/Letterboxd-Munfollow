<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg">
  <img src="./assets/logo.svg" width="120" alt="Letterboxd-Munfollow">
</picture>

# Letterboxd-Munfollow

**Find who does not follow you back on Letterboxd, then unfollow, block or unblock them in bulk. Runs in your browser console, no install, no password.**

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-A78BFA?style=for-the-badge&logo=gnu&logoColor=white)](./LICENSE)
[![Version](https://img.shields.io/github/v/release/Miabeyefendi/Letterboxd-Munfollow?style=for-the-badge&color=F59E0B&label=version)](https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases/latest)
[![Platform](https://img.shields.io/badge/Browser_Console-1E293B?style=for-the-badge&logo=googlechrome&logoColor=white)](#-installation)
[![Status](https://img.shields.io/badge/status-active-22C55E?style=for-the-badge)](#)
[![Author](https://img.shields.io/badge/by-Miabeyefendi-0EA5E9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Miabeyefendi)

**English** · [Türkçe](./docs/locales/README_TR.md) · [Español](./docs/locales/README_ES.md) · [简体中文](./docs/locales/README_ZH.md) · [Русский](./docs/locales/README_RU.md)

[Install](#-installation) · [Features](#-highlights) · [Usage](#-quick-start) · [Config](#️-configuration) · [Changelog](./CHANGELOG.md)

<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/releases/latest">
  <img src="./assets/btn-download.svg" height="52" alt="Download the latest release">
</a>
<a href="./CHANGELOG.md">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-changelog-dark.svg">
    <img src="./assets/btn-changelog.svg" height="52" alt="Changelog">
  </picture>
</a>

</div>

---

## ✨ Highlights

- **Nothing is installed and nothing is shared** - one script, pasted into your own browser console, on a page you are already logged into. No extension, no executable, no password handed to anyone.
- **Five ways to slice your following list** - everyone, not following back, mutuals, fans who follow you without a follow back, and users you have blocked.
- **Bulk unfollow, block, unblock and follow** - pick the rows you want and run the action once.
- **Anti-ban pacing** - randomised delay between actions with a configurable floor and ceiling, plus an automatic pause every N actions for a duration you set.
- **Live statistics** - following, followers, not following back, mutuals, fans, blocked, selected, and a running count of completed actions.
- **Export to TXT** - save the filtered list before you act on it.
- **Interface in three languages** - English, Turkish and Spanish, switched inside the panel.
- **Username auto-detected** - if you are already on a profile page the script fills it in for you.

---

## 📦 Installation

### Requirements

| | |
|---|---|
| Browser | Chrome, Edge or Firefox on desktop |
| Account | A Letterboxd account you are logged into |
| Install | None. This is a single console script. |

![JavaScript](https://img.shields.io/badge/JavaScript-1E293B?style=for-the-badge&logo=javascript&logoColor=A78BFA)
![Letterboxd](https://img.shields.io/badge/Letterboxd-1E293B?style=for-the-badge&logo=letterboxd&logoColor=A78BFA)

### Get the script

Open [`letterboxd-unfollow-check.js`](./src/core/letterboxd-unfollow-check.js) and copy the whole file. That is the entire program.

<details>
<summary><b>Prefer to clone it?</b></summary>

```bash
git clone https://github.com/Miabeyefendi/Letterboxd-Munfollow.git
```

The script has no build step and no dependencies. Open the `.js` file and copy its contents.

</details>

---

## 🚀 Quick Start

1. Go to [letterboxd.com](https://letterboxd.com/) and log in.
2. Open the console. `F12` or `Ctrl + Shift + J` on Chrome and Edge, `Ctrl + Shift + K` on Firefox. On a Mac, `Cmd + Option + J`.
3. Paste the whole script and press Enter.
4. The control panel appears on the page. Press **Start Scan**.

The script refuses to run anywhere other than `letterboxd.com`, so pasting it on the wrong page does nothing.

After the scan you get counts and a user list. Choose a filter, select the rows you want, then run an action. Nothing happens until you confirm.

> **Read the pacing settings before your first bulk run.** The defaults are deliberately slow. Making hundreds of requests quickly is what gets accounts flagged, not the tool itself.

---

## ⚙️ Configuration

Everything is set in the panel, nothing is edited in the file.

| Group | Setting | What it does |
|---|---|---|
| Settings | Username | Whose following list to scan. Filled from the URL when possible. |
| Filters | Filter type | All, not following back, mutuals, fans, blocked |
| Filters | Sort direction | A to Z, or Z to A |
| Anti-Ban | Min delay | Lower bound of the random wait between actions, in seconds |
| Anti-Ban | Max delay | Upper bound of that wait |
| Anti-Ban | Auto pause | Take a break after this many actions |
| Anti-Ban | Pause duration | How long that break lasts, in seconds |

**Pacing, in plain terms.** The script waits a random number of seconds between
`min delay` and `max delay` before each action, then stops entirely for
`pause duration` once it has completed `auto pause` actions. Lowering the delays
does not make the tool better, it makes it look less like a person.

---

## 📖 Documentation

- [**Changelog**](./CHANGELOG.md) - what changed in each release
- [**Contributing**](./CONTRIBUTING.md) - how to send a change
- [**Security**](./SECURITY.md) - how to report a vulnerability privately

---

## ❓ FAQ

<details>
<summary><b>Can this get my account banned?</b></summary>

Any tool that acts faster than a person can be noticed. This one paces itself with randomised delays and scheduled pauses to stay in a human range, but no pacing is a guarantee. Keep the delays generous, work in small batches, and do not run it repeatedly in a short window. You accept the risk, see the Disclaimer.

</details>

<details>
<summary><b>Do I have to give it my password?</b></summary>

No, and it could not use one. The script runs inside a page you have already logged into and uses that session, the same as clicking the buttons yourself. It never sees your credentials and never sends anything to a third party.

</details>

<details>
<summary><b>What is the difference between a mutual and a fan?</b></summary>

A mutual follows you and you follow them. A fan follows you but you do not follow them back. "Not following back" is the reverse: you follow them, they do not follow you.

</details>

<details>
<summary><b>The panel did not appear.</b></summary>

Check that you are on `letterboxd.com` and that the console did not report an error. Some browsers require you to type `allow pasting` in the console once before they accept pasted code.

</details>

<details>
<summary><b>Can I undo a bulk block?</b></summary>

Yes, select the blocked users and use **Unblock Selected**. A block is still the harshest action here, so the script asks for a separate confirmation before running it.

</details>

<details>
<summary><b>It stopped halfway through.</b></summary>

Closing or reloading the tab ends the run. Actions already completed stay completed. Scan again and the list will reflect the new state.

</details>

---

## 🤝 Contributing

Contributions are welcome. Read [CONTRIBUTING.md](./CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) first. By contributing you agree to license your work under the AGPL-3.0.

<div align="center">
<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/issues/new?template=bug_report.yml">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-report-bug-dark.svg">
    <img src="./assets/btn-report-bug.svg" height="52" alt="Report a bug">
  </picture>
</a>
<a href="https://github.com/Miabeyefendi/Letterboxd-Munfollow/stargazers">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/btn-star-dark.svg">
    <img src="./assets/btn-star.svg" height="52" alt="Star this repository">
  </picture>
</a>
</div>

---

## 🛡️ Security

Found a vulnerability? Do not open a public issue. Follow the private process in [SECURITY.md](./SECURITY.md).

---

## 📜 License

Letterboxd-Munfollow is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**, together with the supplemental terms in the [NOTICE](./NOTICE) file. In short:

- You may use, study, modify, redistribute and even make money with this work for free, **as long as** you keep the complete source code available under the AGPL-3.0, including for any hosted, SaaS or network use (AGPL Section 13), and you preserve the author attribution below.
- To use this work in a closed-source or proprietary product, or to run it as a closed SaaS, you need a **separate written commercial license**, which may include a royalty or revenue share. See [NOTICE](./NOTICE), Section 8, and contact me.

### Attribution (required)

Per AGPL-3.0 Section 7(b), the following attribution must be preserved, visibly and unmodified, in any copy, fork or deployment of this project:

> **Miabeyefendi (Mustafa Ihsan Albayrak)** - https://github.com/Miabeyefendi

### Disclaimer

This software is provided "as is", without warranty of any kind. You run it entirely at your own risk and are solely responsible for your own use, including compliance with the terms of service of any third-party platform it interacts with, notably Letterboxd. Letterboxd is not affiliated with or endorsing this project; its name and trademarks belong to their owner. The author accepts no liability for account bans, data loss or any other damages, to the maximum extent permitted by applicable law. Full terms are in the [LICENSE](./LICENSE) and [NOTICE](./NOTICE) files.

---

## 📬 Contact

- GitHub: [@Miabeyefendi](https://github.com/Miabeyefendi)
- For commercial licensing or revenue-sharing enquiries, reach me through my GitHub profile.

<div align="center">
<br/>
<img src="./assets/divider.svg" width="100%" height="3" alt="">
<br/>
<sub>Built by <b><a href="https://github.com/Miabeyefendi">Miabeyefendi</a></b></sub>
</div>
