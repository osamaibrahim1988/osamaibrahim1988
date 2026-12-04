# Osama Ibrahim

**Founder-engineer: Laravel, data, AI agents**

I build and run [The Test Advantage](https://osamaibrahim1988.github.io/work/test-advantage/), a Digital SAT and ACT-style prep platform with 350,000+ users in 2026 (GA4). I started it in 2021 and wrote most of its software, on PHP 7.4 and an older server, while paying students use it. Paying customers since 2026.

I also lead AI coding agents on client builds. Each agent works on its own branch with a narrow brief; I review every change and merge only when the full suite passes.

---

## The business

| | |
|---|---|
| Building since | 2021 |
| Paying customers since | 2026 |
| Users in 2026 | 350,000+ (GA4, Jan 1 to Dec 3) |
| Growth on 2025 | 2.5x (GA4: 142,913 to 353,897) |
| Countries, last 90 days | 190+ (GA4) |

## Featured work

Each case study covers the limits I worked under, the option I turned down, what broke, and the numbers with their source.

| Project | The problem | What happened | Stack |
|---|---|---|---|
| [Churn Saver](https://osamaibrahim1988.github.io/work/churn-saver/) | Churnkey costs about $300 a month, and nobody had ever been asked why they cancelled | Own cancel flow with capped, rule-based offers, pause, card recovery and win-back; 256-check harness; every uploaded file checksum-verified | Laravel, Stripe |
| [Adaptive tests and band ladder](https://osamaibrahim1988.github.io/work/adaptive-tests/) | One score does not tell a student what to do next | 7-band scale anchored on 1,876 College Board items, fitted on 322 adaptive tests; unfinished tests dropped because they skewed low scores | Laravel, Python |
| [Business MCP server](https://osamaibrahim1988.github.io/work/mcp-server/) | One person runs an admin panel of about 1,150 routes | 200+ tools for an AI assistant, behind dry runs, row limits and approval tokens | PHP, MCP |
| [SEO and speed](https://osamaibrahim1988.github.io/work/seo-speed/) | PHP ran as CGI with no OPcache and no server backups | Origin first byte from about 0.45 s to 0.22 s, phone first paint on posts from about 4 s to 2 s, daily backups | PHP-FPM, OPcache, IndexNow |
| [Mr. O AI tutor](https://osamaibrahim1988.github.io/work/ai-tutor/) | Students get stuck when no tutor is online | Explains the why, marks the screen, offers a similar question; the answer key stays on the server | Laravel, DeepSeek, text to speech |
| [WhatsApp AI agent](https://osamaibrahim1988.github.io/work/whatsapp-agent/) | Parents message at all hours | Answers from a facts base, goes quiet when the owner replies; server-side memory after the AI used its memory tool in 4 of 200 runs | Laravel, WhatsApp Cloud API |
| [Pricing page builder](https://osamaibrahim1988.github.io/work/pricing-builder/) | Every price change needed a developer | Block pages and A/B tests by country; country pricing live since Aug 2026 | Laravel, PostHog |
| [Tutor portal and progress reports](https://osamaibrahim1988.github.io/work/tutor-portal/) | Tutors tracked homework in chats and sheets | Live monitor for 30 students; reports after every 3 adaptive tests, launched in dry run | Laravel, MySQL |
| [Lesson video factory](https://osamaibrahim1988.github.io/work/video-pipeline/) | A hand-made lesson video took days | Lesson in, two-voice animated episode, thumbnails and Shorts out, on a daily schedule | Python, Remotion |
| [Fitness studio platform](https://osamaibrahim1988.github.io/work/polearina/) (client) | One system for booking, credits, shop and courses | Built by AI agents under review; 560 tests passing; a double-refund risk fixed with two-phase refunds | Laravel 13, Filament |
| [QuietMic](https://osamaibrahim1988.github.io/work/quietmic/) | Paid noise removal costs money every month | CPU-only noise and echo removal for any call app | Python, ONNX |

## How I work

- **Incidents become rules.** A deploy built on my local code copy blanked the live dashboard on Sep 26, 2026. Since then I build on files pulled from the live server and compare checksums before and after upload.
- **Money paths get tested first.** Review found a refund that could pay twice on retry; I moved the gateway call out of the database transaction and added an idempotency key.
- **Risky features launch in dry run.** Parent progress reports ran read-only on live data first, with a write listener that recorded zero writes.
- **Independent review.** On the studio platform, review found 38 issues (3 blockers) in code whose own tests passed.
- **Numbers carry their source.** GA4 for traffic, the site database for accounts, and "not measured yet" where that is the truth.

## Tech stack

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![Filament](https://img.shields.io/badge/Filament-FDAE4B?style=flat&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-8BC0D0?style=flat&logo=alpinedotjs&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Remotion](https://img.shields.io/badge/Remotion-0B84F3?style=flat&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat&logo=stripe&logoColor=white)
![PostHog](https://img.shields.io/badge/PostHog-1D4AFF?style=flat&logo=posthog&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

## Contact

- Portfolio: https://osamaibrahim1988.github.io
- LinkedIn: https://www.linkedin.com/in/osama-ibrahim-3019797a
- Email: osamaibrahim@thetestadvantage.com
