# Adam Hultman

Software engineer in Vancouver. I build web and mobile products, applied AI tools, and audio software.

At [Kopperfield](https://www.kopperfield.com/), I take product work from investigation through release, with ownership across reliability, performance, and billing. Before that I built publishing tools and automation at Assembly Digital Media.

## Things you can run

MCP servers and tools, all runnable from GitHub with one `npx` command, or in Claude Code as plugins:

```
claude plugin marketplace add ACHultman/claude-plugins
claude plugin install receipts@achultman
```

- **[mcp-pedant](https://github.com/ACHultman/mcp-pedant)**: a code review for your MCP server from someone who has read the spec. Connects as a client, probes carefully, and cites the spec for every finding or admits it is my opinion. [Try it in your browser](https://achultman.github.io/mcp-pedant/); the audit runs on your machine and no server of mine sees the URL.
- **[mcp-stickler](https://github.com/ACHultman/mcp-stickler)**: a policy proxy for MCP servers. Read-only mode, allow and deny lists, argument guards and an audit log between any client and any stdio server. The threat model spends as long on what it does not stop as on what it does.
- **[careful-mcp-server](https://github.com/ACHultman/careful-mcp-server)**: a starter for a TypeScript MCP server that passes that review on the first commit. One command, a project you can read in ten minutes, and a page explaining why each piece is there.
- **[receipts-mcp](https://github.com/ACHultman/receipts-mcp)**: a prediction ledger for you and your AI. Log a forecast with a probability, resolve it later, get a calibration scorecard. I built it because I have been wrong at 90% confidence often enough to want the exact figure.
- **[Blame](https://github.com/ACHultman/Blame)**: works out who to yell at. Give it a domain, IP, email, or URL and it finds the registrar, hosting network, and abuse contacts over RDAP, then helps draft a report an abuse desk might read. It started as a shell script in 2022.
- **[too-loud](https://github.com/ACHultman/too-loud)**: how loud is this file, and what does that level do to your ears. BS.1770 loudness measured from scratch and checked against the EBU's synthetic conformance cases, plus NIOSH and OSHA dose arithmetic.
- **[make-the-ferry](https://github.com/ACHultman/make-the-ferry)**: BC ferry schedules, and when you have to leave the house. It cannot tell you whether the 3:00 is full. It is always full.

Also:

- **[pr-qa-copilot](https://github.com/ACHultman/pr-qa-copilot)**: a GitHub Action that runs browser journeys and runtime checks against a pull request's preview deployment and comments the result. I tried it on my own site first.
- **[wanderlust](https://github.com/ACHultman/wanderlust)**: a 2023 recreation of OpenAI's DevDay demo, where a chat drives a map. The API it was built on was retired in 2026, so I rebuilt it, which is its own lesson in building on betas.
- **[earbud](https://github.com/ACHultman/earbud)**: a C++/JUCE plugin prototype that meters headphone SPL and tracks noise dose inside a DAW.
- [hultman.dev](https://hultman.dev) is itself an MCP server. Point a client at `https://hultman.dev/api/mcp` and ask it about my work. It has been told not to call me a ninja.

## Independent products

Through **Perspective Labs Inc.** I'm developing three products. All are in development.

- **Tenurel**: property intelligence that combines listing extraction, calculations, and AI-assisted document analysis into reports with supporting evidence.
- **Parallax Studio**: an AI video application with asynchronous GPU jobs, progress tracking, media storage, and usage accounting.
- **Earbud**: a C++/JUCE audio plugin prototype for calibrated level metering and listening-exposure estimates. [Source](https://github.com/ACHultman/earbud).

[Selected work](https://hultman.dev/work) · [Writing](https://hultman.dev/blog)

## Technical work

TypeScript, React, Next.js, Python, Django, React Native, PostgreSQL, AWS, C++, and JUCE.

My [personal site](https://github.com/ACHultman/achultman-web) is built with Next.js and a Notion publishing workflow, with tests for content access, security boundaries, accessibility, and mobile behavior.

## Background

Software Engineering graduate of the University of Victoria, specializing in cybersecurity and privacy. Co-founded VikeSec and previously served as Technical Lead at VikeLabs.

## Get in touch

[hultman.dev](https://hultman.dev) · [LinkedIn](https://www.linkedin.com/in/adam-hultman/)
