<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-profile-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-profile-light.svg" />
  <img alt="U1 Business. Built for what's next." src="./assets/banner-profile-dark.svg" width="100%" />
</picture>

**U1 Business** is an Australian software studio based in Victoria, building business systems, privacy-conscious AI tools and custom websites.

Our public repositories showcase work in development. Production readiness is assessed separately for each project.

## Public projects

<table>
  <tr>
    <td width="50%"><a href="https://github.com/U1-AU/u1-ai-workspace"><img src="./assets/u1-ai.webp" alt="U1 AI home screen with local and cloud models in orbit above a chat box" /></a></td>
    <td width="50%">
      <h3><a href="https://github.com/U1-AU/u1-ai-workspace">U1 AI</a></h3>
      <p>An AI workspace for your Mac. Chat, write code and compare models, using free ones on your computer or your own API keys.</p>
      <p><strong>In development — private beta target</strong> · TypeScript, Electron, Ollama</p>
      <p><a href="https://github.com/U1-AU/u1-ai-workspace#install">Install from source</a> · <a href="https://github.com/U1-AU/u1-ai-workspace/actions">Build evidence</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/U1-AU/lifelog-care"><img src="./assets/lifelog.webp" alt="LifeLog Today screen with feeds, sleep and nappies for a fictional newborn" /></a></td>
    <td width="50%">
      <h3><a href="https://github.com/U1-AU/lifelog-care">LifeLog</a></h3>
      <p>A private pregnancy, baby and family-care tracker for Australian families. Open source under the MIT licence.</p>
      <p><strong>Local prototype, not for medical use</strong> · React, Node.js, SQLite</p>
      <p><a href="https://github.com/U1-AU/lifelog-care#try-it">Try the fictional-data preview</a> · <a href="https://github.com/U1-AU/lifelog-care/blob/main/docs/release-validation.md">Release requirements</a></p>
    </td>
  </tr>
</table>

## What we build

- **Websites and portals:** custom sites, online bookings and customer enquiries
- **Business systems:** invoicing, payments and day-to-day admin
- **Automation and AI:** less repetitive work, with you in control of your data

## Development standards

- Clear local setup and reproducible verification.
- Explicit privacy, safety and release boundaries.
- Practical interfaces and maintainable code.

<sub>All screenshots use fictional demo data. Client work and private repositories stay private.</sub>

## Project updates

GitHub is the source of truth. Commit completed and verified work to the relevant branch and open or update its pull request. The [Discord workflow](.github/workflows/discord-sync.yml) sends default-branch pushes, PR updates, issue events and releases to the dedicated project channel. Configure `DISCORD_WEBHOOK_PROJECT` in [repository Actions secrets](https://github.com/U1-AU/U1-AU/settings/secrets/actions), never in source code, then use the workflow's manual connection check after merging. Until the webhook is configured and delivery verified, notification status is unconfirmed. No server-wide mirror is configured.
