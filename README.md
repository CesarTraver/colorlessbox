<div align="center">

<a href="https://www.colorlessbox.net">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="ColorlessBox — build, analyse and share Pokémon TCG decks" src="assets/banner-light.png" width="100%">
  </picture>
</a>

<br><br>

<a href="https://www.colorlessbox.net">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/cta-dark.png">
    <img alt="Visit colorlessbox.net" src="assets/cta-light.png" width="300">
  </picture>
</a>

<br><br>

![Next.js](https://img.shields.io/badge/Next.js_16-0d1117?style=for-the-badge&logo=nextdotjs&logoColor=1dbe75)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core_10-0d1117?style=for-the-badge&logo=dotnet&logoColor=1dbe75)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-0d1117?style=for-the-badge&logo=postgresql&logoColor=1dbe75)
![Docker](https://img.shields.io/badge/Docker-0d1117?style=for-the-badge&logo=docker&logoColor=1dbe75)
![Status](https://img.shields.io/badge/status-live_in_production-1dbe75?style=for-the-badge&labelColor=0d1117)

</div>

**ColorlessBox** is a free web app for Pokémon TCG players. You can search every card, build a deck while legality is checked live, see the maths behind your opening hand, track your collection with real prices and log your tournaments. It is available in 13 languages.

I designed, built and run it on my own. I do the product, design, frontend, backend and infrastructure myself, and it serves real players every day.

> [!NOTE]
> This repository is a **showcase**. The source code is private. To see the real thing, go to **[colorlessbox.net](https://www.colorlessbox.net)**. You don't need an account to browse decks and cards.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/section-tour-dark.png">
  <img alt="01 — Take the tour" src="assets/section-tour-light.png" width="100%">
</picture>

<br><br>

<img alt="ColorlessBox home page" src="assets/shot-home.png" width="100%">

<br>

**The deck view.** Cards are grouped by category, with Cardmarket and TCGplayer prices per card. There is also an opening-hand simulator and a sticky bar that shows the card count, legality and the deck's total price while you edit.

<img alt="Deck view with card list and opening hand simulator" src="assets/shot-deck.png" width="100%">

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Deck analysis.</b> Mulligan odds, the chance of drawing a given card by turn N, prize-card odds and the deck's composition.
      <br><br>
      <img alt="Deck analysis tab" src="assets/shot-analysis.png" width="100%">
    </td>
    <td width="50%" valign="top">
      <b>Most played cards.</b> A ranking built from every public deck on the site and recalculated automatically every week.
      <br><br>
      <img alt="Most played cards ranking" src="assets/shot-top-cards.png" width="100%">
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="45%" valign="top">
      <b>Dark mode.</b> Every colour is a design token, so both themes come from the same components.
      <br><br>
      <img alt="Deck view in dark mode" src="assets/shot-dark.png" width="100%">
    </td>
    <td width="55%" valign="top">
      <b>Mobile first.</b> The home page, the deck builder and Cardle, the daily card-guessing game.
      <br><br>
      <img alt="ColorlessBox on mobile" src="assets/shot-mobile.png" width="100%">
    </td>
  </tr>
</table>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/section-features-dark.png">
  <img alt="02 — What it does" src="assets/section-features-light.png" width="100%">
</picture>

<br><br>

| Feature | What you get |
|---|---|
| **Card search** | 21,000+ cards with full-text search, filters by type, set and format, and card text in 13 languages |
| **Deck builder** | Standard and Expanded legality checked live, including reprints, plus community formats with their own banlists |
| **Deck analysis** | Mulligan odds, chance of drawing a card by turn N, prize-card odds and an opening-hand simulator |
| **Sharing** | Short share links, a PNG export for social media, a printable tournament decklist PDF, proxy printing and a Pokémon TCG Live export |
| **Collection** | Collection and wishlist tracking with Cardmarket and TCGplayer prices |
| **Tournaments** | A round-by-round tournament log with opponents' decks and notes |
| **Community** | Profiles, follows, likes, favourites, comments and notifications, with moderation and reporting tools |
| **Cardle** | A daily guess-the-card game with streaks, the same card for everyone worldwide |
| **i18n** | 13 languages: every language the TCG is officially printed in |

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/section-stack-dark.png">
  <img alt="03 — Under the hood" src="assets/section-stack-light.png" width="100%">
</picture>

<br><br>

A monorepo with a **Next.js** frontend and an **ASP.NET Core** API that follows Clean Architecture. Everything is self-hosted on a single VPS with Docker Compose.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'IBM Plex Mono, ui-monospace, monospace','primaryColor':'#f7f7f8','primaryTextColor':'#111214','primaryBorderColor':'#111214','lineColor':'#1dbe75','clusterBkg':'#e9eaec','clusterBorder':'#111214','edgeLabelBackground':'#f7f7f8','tertiaryColor':'#e9eaec'}}}%%
flowchart TB
    U(["👤 Player"]) --> CF["Cloudflare<br/>CDN · WAF"]
    CF --> CA

    subgraph VPS["VPS · Docker Compose"]
        CA["Caddy<br/>reverse proxy · TLS"]
        CA --> WEB["Next.js 16<br/>App Router · React 19"]
        CA --> API["ASP.NET Core 10<br/>REST API"]
        WEB -- "server-side fetch" --> API
        API --> DB[("PostgreSQL 17")]
    end
    classDef brand fill:#1dbe75,stroke:#111214,color:#0a0a0a,stroke-width:2px
    class WEB,API brand

    API -- "card sync" --> TCG["TCGdex"]
    API -- "prices" --> MKT["Cardmarket · TCGplayer"]
    GH["GitHub Actions"] -- "CI → deploy on push" --> VPS
    GH -- "scheduled jobs" --> API
```

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'IBM Plex Mono, ui-monospace, monospace','primaryColor':'#f7f7f8','primaryTextColor':'#111214','primaryBorderColor':'#111214','lineColor':'#1dbe75','clusterBkg':'#e9eaec','clusterBorder':'#111214','edgeLabelBackground':'#f7f7f8','tertiaryColor':'#e9eaec'}}}%%
flowchart LR
    API["Api<br/>endpoints · auth · middleware"] --> APP["Application<br/>commands · queries · handlers"]
    INF["Infrastructure<br/>EF Core · PDF/image · email · HTTP clients"] --> APP
    APP --> DOM["Domain<br/>entities · rules"]
    classDef brand fill:#1dbe75,stroke:#111214,color:#0a0a0a,stroke-width:2px
    class DOM brand
```

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 16 (App Router, Server Components), React 19, TypeScript, Tailwind CSS 4, next-intl, Auth.js |
| **Backend** | .NET 10, ASP.NET Core, Clean Architecture with a custom CQRS dispatcher, EF Core, QuestPDF, SkiaSharp |
| **Data** | PostgreSQL 17 with full-text search and GIN indexes over `jsonb`, and EF Core code-first migrations |
| **Auth** | Google and Discord OAuth plus email/password (BCrypt, email verification, password reset) |
| **Infra** | Docker Compose, Caddy, Cloudflare, GitHub Actions CI/CD, Sentry, automated encrypted backups |
| **Quality** | 487 backend tests (xUnit) and frontend unit tests; accessibility work aimed at WCAG 2.1 AA |

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/section-highlights-dark.png">
  <img alt="04 — Engineering notes" src="assets/section-highlights-light.png" width="100%">
</picture>

<br><br>

A few decisions I'm happy with:

- **A home-grown CQRS dispatcher instead of MediatR.** When MediatR moved to a paid licence, I replaced it with a small dispatcher of my own. Commands and queries keep the same shape, and nothing depends on a third party.
- **Share images that never cut a card off.** The deck PNG is rendered with QuestPDF on a page of continuous height. A 60-card deck with 40 unique cards always comes out as a single image, never paginated.
- **Translations that fall back in steps.** Card text is synced per language from TCGdex. If a field is missing in the user's language, it falls back to English. If an image is missing, it is taken from any other language that has it, so a card never shows up blank.
- **Moderation that a brigade can't abuse.** Reports can hide content automatically, but only a human moderator's action counts towards a ban. Coordinated fake reports can hide a post, but they can never ban someone. Every action can be undone.
- **i18n without breaking links.** The language lives in a cookie, not in the URL, so every deck or collection link that has already been shared keeps working in all 13 languages.
- **Search in Postgres, not Elasticsearch.** Full-text search plus GIN indexes over `jsonb` cover card search across 21k+ cards, with no extra service to run.
- **Boring, cheap, owned infrastructure.** The site moved from Vercel, Render and Supabase to a single VPS: Docker Compose, Caddy for TLS, Cloudflare in front, deploys on every push to `main`, scheduled jobs for card sync and stats, and automated off-site backups.

<br>

<div align="center">

<a href="https://www.colorlessbox.net">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/cta-dark.png">
    <img alt="Visit colorlessbox.net" src="assets/cta-light.png" width="300">
  </picture>
</a>

<br><br>

<sub>
Built by <a href="https://github.com/CesarTraver">César Traver</a> · Logo by Alexandra Blasco Robles · Card data from <a href="https://tcgdex.dev">TCGdex</a>, prices from Cardmarket and TCGplayer
<br><br>
Pokémon and Pokémon character names are trademarks of Nintendo, Creatures Inc. and GAME FREAK inc.
ColorlessBox is an independent fan project and is not produced, sponsored, endorsed or affiliated with Nintendo, Creatures Inc., GAME FREAK inc. or The Pokémon Company.
</sub>

</div>
