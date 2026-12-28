# VersionBell

[VersionBell](https://versionbell.com) watches the software you run, and tells you when a vulnerability affects the version you have: how urgent it is, and which version fixes it. It works from the list of what is installed on your computers, phones, websites, servers and devices. It does not scan them from outside, and it changes nothing on them.

**[Check something now](https://versionbell.com/check)**, without an account · [Open an account](https://versionbell.com/sign-up) · [Read the guide](https://versionbell.com/guide)

VersionBell is free for one system, with one email a week, and one at once when something is urgent. [Plans for more](https://versionbell.com/pricing) start at €9 a month, VAT excluded.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="/profile/week-dark.png">
    <img src="/profile/week-light.png" alt="Of the 4,926 flaws made public in one week of December 2026, one needs an update today: Drupal 11.4.14 on www.example.com, to 11.4.15. On the laptop, the phone, the router and the storage beside it there is nothing to install today.">
  </picture>
</p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="/profile/updates-dark.png">
    <img src="/profile/updates-light.png" alt="The updates of an example organization in VersionBell, the most urgent first: Drupal today, Roundcube and jquery this week, then what can wait.">
  </picture>
</p>

## What runs on your side

You can read each of these programs before you run it.

| Program | What it does |
|---|---|
| [Collector](https://github.com/versionbell/versionbell-collector) | Reads which software a Linux server, a Windows computer or a Mac runs, and sends the list every day. |
| [GitHub Action](https://github.com/versionbell/versionbell-action) | Sends the lock files of a repository, and can stop a release that needs an urgent update. |
| [MCP server](https://github.com/versionbell/versionbell-mcp) | Lets the AI assistant you already use read the list, keep it up to date, and guide you through the updates. |
| [Bridge](https://github.com/versionbell/versionbell-bridge) | Starts the coding agent you already use for each vulnerability that you send it, next to your code, and reports how it went. |
| [Website plugin](https://github.com/versionbell/versionbell-wordpress) | Tells VersionBell what a site is made with, from inside the site. |

What each one sends, and what it never does, is written on its page and in [the guide](https://versionbell.com/guide/what-we-read). What VersionBell knows about your systems is kept in Nuremberg, Germany.

---

VersionBell is a [Dynevia](https://dynevia.com/en/) product. Dynamic Solutions S.r.l., the name on the licences, is the company that runs it ([imprint](https://versionbell.com/imprint)). If you find a security problem, please [write to us](https://versionbell.com/security#disclosure). VersionBell is also on [LinkedIn](https://www.linkedin.com/company/versionbell).
