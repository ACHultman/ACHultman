# Adam Hultman

Software engineer in Vancouver. Web, applied AI, and audio.

## Three things to try

**[mcp-pedant](https://github.com/ACHultman/mcp-pedant)** reviews an MCP server and cites the spec for every finding. [Paste a server URL into the playground](https://achultman.github.io/mcp-pedant/). The audit runs in your browser.

**[claude-plugins](https://github.com/ACHultman/claude-plugins)** installs my MCP servers in Claude Code, one plugin per server.

```sh
claude plugin marketplace add ACHultman/claude-plugins
claude plugin install pedant@achultman
```

**[careful-mcp-server](https://github.com/ACHultman/careful-mcp-server)** writes a TypeScript MCP server that passes that review. npm 12 needs `--allow-git=root` after `-y`.

```sh
npx -y github:ACHultman/careful-mcp-server#v0.1.1 my-server
```

## Review and safety

- **[mcp-pedant](https://github.com/ACHultman/mcp-pedant)**: reviews an MCP server as a client and cites the spec for every finding, or admits the finding is my opinion. [Try it](https://achultman.github.io/mcp-pedant/).
- **[mcp-stickler](https://github.com/ACHultman/mcp-stickler)**: a policy proxy between any client and any stdio MCP server, with a read-only mode, allow and deny lists, argument guards and an audit log.
- **[careful-mcp-server](https://github.com/ACHultman/careful-mcp-server)**: a starter that writes a TypeScript MCP server you can read in ten minutes, with a page explaining why each piece is there.

## Privacy and data

- **[howunique](https://github.com/ACHultman/howunique)**: a Rust tool that reads a CSV or Parquet file and says what share of its rows are one of a kind, which columns do the damage, and what it would cost to fix. [Try it](https://achultman.github.io/howunique/).
- **[right-of-access](https://github.com/ACHultman/right-of-access)**: writes a request for your personal information under four Canadian privacy laws and counts the last day they have to answer. No lawyer has reviewed it. [Try it](https://achultman.github.io/right-of-access/).
- **[noise-baseline](https://github.com/ACHultman/noise-baseline)**: what Vancouver's 3-1-1 data can and cannot say about noise, given that it counts complaints and nobody measured a sound. [Try it](https://achultman.github.io/noise-baseline/).
- **[before-consent](https://github.com/ACHultman/before-consent)**: records what a web page sends, stores and loads before you touch the consent banner, and what changes after you reject. On real sites it mostly gets blocked: of 16 home pages I tried, 8 could be audited at all and 1 gave a verified rejection. Its consent-platform adapters are proven only on my own imitations, and its bundled tracker list is CC BY-NC-SA. [See a report](https://achultman.github.io/before-consent/).

## Things for Vancouver

- **[make-the-ferry](https://github.com/ACHultman/make-the-ferry)**: BC ferry schedules and when you have to leave the house, from the published schedule feed, which is sometimes wrong. Check the sailing with BC Ferries. [Try it](https://achultman.github.io/make-the-ferry/).
- **[permits-nearby](https://github.com/ACHultman/permits-nearby)**: building permits issued, council rezoning votes and non-market housing near a Vancouver address, all of it after the decision, because that is what the city publishes. [Try it](https://achultman.github.io/permits-nearby/).
- **[noise-log](https://github.com/ACHultman/noise-log)**: a phone web app for keeping a timestamped record of a noise problem, kept on the phone. I have not yet run it on a real one. [Try it](https://achultman.github.io/noise-log/).

## Audio

- **[too-loud](https://github.com/ACHultman/too-loud)**: measures how loud an audio file is, with BS.1770 written from scratch and checked against the EBU's conformance cases, and does NIOSH and OSHA dose arithmetic. [Try it](https://achultman.github.io/too-loud/).
- **[noise-kind](https://github.com/ACHultman/noise-kind)**: a 246 kB model that runs in the browser and labels two seconds of sound as construction, music, traffic, dog, voices, alarm, aircraft or other. It is weak on construction, mostly stops working through a simulated wall, and has never been tested on a real phone. [Try it](https://achultman.github.io/noise-kind/).
- **[earbud](https://github.com/ACHultman/earbud)**: a C++/JUCE plugin prototype that meters headphone SPL and tracks noise dose inside a DAW. The release has a macOS installer, which is not signed or notarized.

## The rest

- **[receipts-mcp](https://github.com/ACHultman/receipts-mcp)**: a prediction ledger for you and your AI, where a forecast is logged with a probability, resolved later, and scored for calibration.
- **[Blame](https://github.com/ACHultman/Blame)**: give it a domain, IP, email or URL and it finds the registrar, hosting network and abuse contacts over RDAP, then drafts a report an abuse desk might read. [Try it](https://achultman.github.io/Blame/).
- **[use-by](https://github.com/ACHultman/use-by)**: one local list of things that expire, from domains and TLS certificates to a lease, as a CLI, an MCP server, a localhost dashboard and a GitHub Action.
- **[wanderlust](https://github.com/ACHultman/wanderlust)**: a chat that drives a map, a 2023 recreation of OpenAI's DevDay demo that I rebuilt after the API under it was retired in 2026. [Try it](https://wanderlust.hultman.dev).
- **[pr-qa-copilot](https://github.com/ACHultman/pr-qa-copilot)**: a GitHub Action that runs browser journeys and runtime checks against a pull request's preview deployment and comments the result.

## The site

[hultman.dev](https://hultman.dev) has [selected work](https://hultman.dev/work) and [writing](https://hultman.dev/blog). It is itself an MCP server: point a client at `https://hultman.dev/api/mcp` and ask it about my work. It has been told not to call me a ninja. The source is [achultman-web](https://github.com/ACHultman/achultman-web): Next.js and a Notion publishing workflow, with tests for content access, security boundaries, accessibility, and mobile behavior.

## In development

Through **Perspective Labs Inc.** I'm developing three products. All are in development. Earbud is above. The other two:

- **Tenurel**: property intelligence that combines listing extraction, calculations, and AI-assisted document analysis into reports with supporting evidence.
- **Parallax Studio**: an AI video application with asynchronous GPU jobs, progress tracking, media storage, and usage accounting.

## Background

At [Kopperfield](https://www.kopperfield.com/), I take product work from investigation through release, with ownership across reliability, performance, and billing. Before that I built publishing tools and automation at Assembly Digital Media.

Software Engineering graduate of the University of Victoria, specializing in cybersecurity and privacy. Co-founded VikeSec and previously served as Technical Lead at VikeLabs.

TypeScript, React, Next.js, Python, Django, React Native, PostgreSQL, AWS, C++, and JUCE.

[hultman.dev](https://hultman.dev) · [LinkedIn](https://www.linkedin.com/in/adam-hultman/)
