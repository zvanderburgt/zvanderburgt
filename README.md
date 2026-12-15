# Zachary VanderBurgt

**Full-stack developer in Elmira, Ontario.** C#/.NET and TypeScript/React, 5+ years building
software a business actually runs on — requirements, architecture, frontend, backend, SQL Server,
deploy, and then the bug report from the person using it.

[**Portfolio**](https://zvanderburgt.netlify.app/) · [Email](mailto:zvanderburgt@gmail.com) · [LinkedIn](https://www.linkedin.com/in/zachary-vanderburgt) · [LAXDB](https://laxdb.netlify.app) · [Breadcrumb](https://breadcrumbapp.netlify.app)

---

## Built in public

<p align="center">
  <img src="https://raw.githubusercontent.com/zvanderburgt/laxdb/main/docs/screenshots/scorebook-home.png" width="470" alt="LAXDB home page in the Scorebook design">
  <img src="https://raw.githubusercontent.com/zvanderburgt/breadcrumb/main/docs/screenshots/list-phone.png" width="185" alt="Breadcrumb shopping list on a phone">
</p>

### [LAXDB](https://laxdb.netlify.app) — the lacrosse player database · [code](https://github.com/zvanderburgt/laxdb)

**49,000+ players, one merged career each.** Lacrosse has no Elite Prospects: a college player's
stats live on a school athletics page, his summer box season on a league site running different
software, his pro career behind a league API, and the record book in PDFs. LAXDB joins them into a
single profile — position-aware stat columns, a game log reassembled from official box scores,
comparable players by z-score inside the position group, a peer rank, and 126 seasons of
record-book context. React + TypeScript on a Postgres/Supabase backend. No synthetic stat lines:
where a source doesn't publish a field, the page hides it or labels the gap.

### [Breadcrumb](https://breadcrumbapp.netlify.app) — a grocery list that learns your store · [code](https://github.com/zvanderburgt/breadcrumb)

Check-off order is the input. Each trip strengthens relationships between consecutive items,
discounts bulk check-offs (clearing the list at the till isn't a route), and the next list comes
back sorted along the path you actually walk — no aisle editor, no store setup. Five ways in: type,
dictate, photograph a handwritten list, scan a barcode, paste a recipe. Offline-first PWA, and two
phones can share one list through a Google Sheet you own, with per-field merge, version vectors and
deletion tombstones so a removed item can't ghost back in on the next sync.

### [Ghost Hand](https://github.com/zvanderburgt/ghost-hand) — Windows gesture control · [code](https://github.com/zvanderburgt/ghost-hand)

Cursor, media keys, macros, soundboard, per-app volume and per-app profiles from 21 hand landmarks
on an Intel RealSense camera, living in the system tray with a live view of what the classifier
thinks. Python, MediaPipe, PyInstaller: a portable `GhostHand-0.6.0-win64.zip`, nothing installed,
no admin rights. It also runs against a synthetic hand when there's no camera, which is how most of
it was built.

## What I do at work

Five years at an electrical wholesaler, the last two as a software developer, where the users are
the pricing desk, the drivers and the branches:

- **Vendor pricing ETL** — files from 10+ vendors across CSV, Excel and fixed-width layouts, with a
  reusable mapping engine so a new vendor layout is configured rather than coded, and pre-import
  validation against JD Edwards so bad prices are stopped *before* the ERP rather than after.
  50,000-item bulk path, live preview before commit.
- **Ticket and workflow platform** — 20+ configurable ticket types across four departments for 200+
  users, built on a step engine where a transition cannot skip its validations; core developer from
  the first database design through the company-wide launch.
- **Driver delivery PWA** — replaced the licensed forms app on the drivers' phones with an
  offline-first Blazor WebAssembly app: signature, photos and piece counts against JDE order lines,
  validated before any network call so a dropped signal can't lose a delivery in progress.
- **Recognition portal** — two Azure OpenAI features (document extraction that fills the submission
  form, and a writing assistant), with a human reviewing everything before it posts.

## Stack

| | |
| --- | --- |
| Languages | C#, TypeScript, JavaScript, SQL, Python |
| Frontend | React, Angular, Blazor, TanStack Query, Tailwind CSS |
| Backend | ASP.NET Core, .NET 8, EF Core, Dapper, SignalR, Serilog, OpenAPI |
| Data | SQL Server (indexing, query tuning), Postgres / Supabase |
| Cloud | Azure App Service, Functions, Blob Storage, Key Vault, Azure OpenAI, Entra ID |
| Tooling | Git, Azure DevOps, GitHub, Netlify, Copilot |

## How I work

- **Ship it, then own it.** The interesting defects arrive after go-live, from the person using the thing.
- **Make the wrong state unreachable, not rare.** Validate at the step, not in a comment.
- **Offline first wherever the network isn't guaranteed.** A driver in a basement warehouse has no signal.
- **Say what the data doesn't.** Where a source is silent, label the gap instead of filling it.

## Contact

Elmira, Ontario — open to full-stack roles in the Waterloo region or remote.

[zvanderburgt@gmail.com](mailto:zvanderburgt@gmail.com) · [LinkedIn](https://www.linkedin.com/in/zachary-vanderburgt)
