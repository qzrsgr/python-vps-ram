# Python VPS hosting: How much RAM your app needs, what a plan should cost, and how to keep Gunicorn or uvicorn alive after a reboot (plan table + 6-step deploy)

Python VPS hosting comes down to three decisions: how much RAM your workload actually touches, whether you get root so you can pin any Python version, and whether the process serving requests comes back by itself after a reboot. Core count matters less than most people assume for a Flask or FastAPI app that spends its time waiting on Postgres or an upstream API.

Price is where this market gets strange. BageVM lists a 4 GB plan with 2 vCPU and 5 TB of transfer at **$5.99** in Los Angeles. Cloudzy's 4 GB tier was $14.48 when I pulled the page, and LightNode's 4 GB Agency plan is $14.70. That gap is real, and so are the trade-offs behind it. What follows covers what to buy, what it should cost, how to deploy onto it, and when a VPS is the wrong purchase entirely.

## Quick pick

> Most readers shipping a FastAPI or Flask app with a database should start on BageVM's **MEDIUM** plan: 2 vCPU, 4 GB RAM, 30 GB SSD, 5 TB transfer, **$5.99** in Los Angeles. Running a bot, a scraper or a nightly ETL script instead? The **$1.99 TINY** plan (1 vCPU, 1 GB) covers it.
>
> 👉 [See BageVM's current plans and prices](https://www.bagevm.com/aff.php?aff=71)

Prices on BageVM's pricing page appear as flat amounts with no billing term printed next to them. Confirm the cycle and the final total on the checkout page before you commit.

## BageVM's plans, in full

BageVM doesn't market these as Python plans. That's fine, because a Python VPS is an unmanaged KVM box with root access, Python 3 from the distribution's repositories, and your own virtualenv. What matters is the RAM and transfer split, and BageVM publishes both for two locations.

**Los Angeles**

| Plan | vCPU / RAM | SSD / transfer | Good for | Price as listed |
| --- | --- | --- | --- | --- |
| TINY | 1 / 1 GB | 10 GB / 1 TB | Always-on bots, scrapers, cron jobs | $1.99 · [ Order](https://www.bagevm.com/aff.php?aff=71) |
| STARTER | 2 / 2 GB | 20 GB / 2 TB | Small Flask or Django site, staging | $3.99 · [ Order](https://www.bagevm.com/aff.php?aff=71) |
| MEDIUM | 2 / 4 GB | 30 GB / 5 TB | FastAPI + Postgres in production | $5.99 · [ Order](https://www.bagevm.com/aff.php?aff=71) |
| LARGE | 4 / 8 GB | 50 GB / 10 TB | Multi-site, Celery workers, bigger datasets | $10.99 · [ Order](https://www.bagevm.com/aff.php?aff=71) |

**Hong Kong**

| Plan | vCPU / RAM | SSD / transfer | Good for | Price as listed |
| --- | --- | --- | --- | --- |
| TINY | 1 / 1 GB | 10 GB / 1 TB | Bots and scripts serving Asian users | $2.99 · [ Order](https://www.bagevm.com/aff.php?aff=71) |
| STARTER | 2 / 2 GB | 20 GB / 2 TB | Low-traffic API, regional latency matters | $5.99 · [ Order](https://www.bagevm.com/aff.php?aff=71) |
| MEDIUM | 2 / 4 GB | 30 GB / 5 TB | Production API for Asia-Pacific traffic | $8.99 · [ Order](https://www.bagevm.com/aff.php?aff=71) |
| LARGE | 4 / 8 GB | 50 GB / 10 TB | Several services on one box | $15.99 · [ Order](https://www.bagevm.com/aff.php?aff=71) |

Hong Kong costs 50% more than Los Angeles for identical specs. Buy there only if your users are in Asia and the latency difference shows up in your own measurements.

Three things the pricing page does not tell you: which CPU model you get, what port speed the transfer allowance runs at, and what the refund policy is. It also doesn't list the operating system images available. That last one matters, because the deployment steps below assume Ubuntu, Debian, Alma or Rocky. Ask support before paying if any of these decides the purchase for you. The page carries its own disclaimer that products and prices "may not be updated in time due to adjustment, for reference only," so the checkout page is the number that counts.

## What the same money buys from other providers

Four providers at roughly the same monthly spend, all figures pulled from their own pricing pages in late October 2026:

| Around $6/month | RAM / vCPU | Storage / transfer | Price |
| --- | --- | --- | --- |
| BageVM MEDIUM (Los Angeles) | 4 GB / 2 | 30 GB SSD / 5 TB | $5.99 |
| OVHcloud VPS-1 | 4 GB / 2 vCores | 40 GB NVMe / unlimited, 500 Mbps | from $4.54 |
| Cloudzy 1 GB | 1 GB / 1 | 25 GB NVMe / 1 TB | $3.48 promo, $6.95 regular |
| LightNode Start | 2 GB / 1 | 50 GB NVMe / 1 TB | $7.71 |
| Around $11/month | RAM / vCPU | Storage / transfer | Price |
| --- | --- | --- | --- |
| BageVM LARGE (Los Angeles) | 8 GB / 4 | 50 GB SSD / 10 TB | $10.99 |
| OVHcloud VPS-2 | 8 GB / 4 vCores | 75 GB NVMe / unlimited, 1 Gbps | from $8.50 |
| Cloudzy 8 GB | 8 GB / 4 | 240 GB NVMe / 7 TB | $26.48 promo, $52.95 regular |
| LightNode Premium | 8 GB / 4 | 50 GB NVMe / 3 TB | $27.70 |

Align RAM and transfer before you compare headline prices. At 4 GB, BageVM is the cheapest of the four and gives you five times Cloudzy's transfer allowance, but a quarter of its storage and plain SSD rather than NVMe. At 8 GB, OVHcloud's VPS-2 actually lists lower than BageVM's LARGE and throws in more storage, so the price advantage disappears as you move up. OVHcloud's "from" figures are entry prices that can depend on region and term, and none of these pages show a renewal increase, so check the cart for each before deciding.

The Cloudzy numbers also illustrate a trap worth naming: $3.48 is a 50% discount off a $6.95 list price, and the page showed that discount on the day I fetched it. Budget for the list price if you plan to stay more than a few months.

## How much RAM do you actually need?

Buy by workload, not by price. The tiers below are the ones that come up repeatedly in deployment write-ups, and they map cleanly onto BageVM's four plans.

- **1 GB** — a bot, a Telegram or Slack integration, a scraper, a scheduled ETL job. Long-running, low memory, one process. Cloudzy's own guidance puts an always-on trading bot on its 1 GB tier for exactly this reason.
- **2 GB** — a small Flask or Django site with modest traffic, SQLite or a compact Postgres, and room for Nginx next to your app server. This is the staging tier as much as a production tier.
- **4 GB** — a FastAPI service with uvicorn, Postgres, Redis and Nginx all on one box. Cloudzy's product page claims a 4 GB instance handles "thousands of req/s" for FastAPI + uvicorn + Postgres; treat vendor throughput figures as directional, but 4 GB is the realistic floor for a production API with a database beside it.
- **8 GB** — several sites or services on one machine, heavier Django with Celery workers, or pandas jobs that load real datasets into memory.
- **CPU inference** — 4 GB handles low-traffic model serving. Anything heavier needs a GPU machine, and no amount of RAM on a shared vCPU will fix that.

👉 [Pick between the 1 GB and 4 GB BageVM plans](https://www.bagevm.com/aff.php?aff=71)

## From git clone to a live endpoint: six steps

Python web apps don't run inside the web server the way PHP does. A long-lived application server handles requests, and everything else exists to keep that process alive and reachable. WSGI is the traditional synchronous interface used by Flask and most Django apps; ASGI adds async code, WebSockets and long-lived connections, and is what FastAPI and Django Channels use. That distinction decides your application server.

1. **Install Python and venv.** SSH in, then install Python 3 and the `venv` module from your distribution's packages (`apt` on Ubuntu/Debian, `dnf` on Alma/Rocky). If you need a specific minor version, install pyenv and run several side by side.
2. **Create the environment and install dependencies.** Clone the repo, run `python3 -m venv .venv`, activate it, then `pip install -r requirements.txt`. Never pip install into system Python.
3. **Choose the application server.** Gunicorn for WSGI apps like Flask, uvicorn for ASGI apps like FastAPI. Bind it to `127.0.0.1` or a Unix socket. Binding to `0.0.0.0` exposes the app server directly to the internet and is the single most common mistake in these deployments.
4. **Write a systemd unit.** A `.service` file in `/etc/systemd/system` whose `ExecStart` points at your venv's gunicorn or uvicorn binary. Then `systemctl enable myapp` so it starts on boot and restarts on crash.
5. **Put Nginx in front.** Reverse proxy to the local port or socket, and let Nginx serve static files directly. This is also where you set request size limits and timeouts.
6. **Point DNS at the VPS and issue a certificate.** Certbot from Let's Encrypt, with automatic renewal, once the A record resolves.

Two practical snags. First, packages with native extensions: `python -m pip install numpy pandas` usually pulls compatible prebuilt wheels and skips compilation entirely, but anything without a wheel needs a compiler, Python development headers and extra system libraries, which is where a 10 GB disk gets tight. Second, background work: use cron or systemd timers for scheduled scripts, and run Celery with Redis or RabbitMQ as separate services.

## Three things to confirm before you pay

**BageVM limits outbound traffic on port 22 by default.** A third-party write-up describes it as an anti-abuse measure, and an October 2024 LowEndTalk thread has a customer reporting that SSH connections from his VPS to other servers on port 22 failed, that support declined to unblock it, and that his service was terminated and refunded after he escalated. Whatever you make of that thread, plan around the restriction: if your deploy script clones from GitHub over SSH or pushes to a remote over port 22, switch to HTTPS remotes or a non-standard SSH port before you migrate anything.

**No refund window is published on the pricing page.** For comparison, HostPapa advertises 30 days, Cloudzy 14 days and VyomCloud 7 days, and HostPapa excludes domain fees from its guarantee. If a refund window is part of why you're willing to try a new provider, get BageVM's terms in writing from support first.

**It's a young company.** Third-party write-ups describe BageVM as founded in 2023 and selling since March 2024, operating under BAGE CLOUD LLC. Treat that as background rather than reassurance, and keep your app portable: a repo, a `requirements.txt` and a documented systemd unit move to another host in an afternoon. Also remember that unmanaged means unmanaged. Nobody patches the OS or upgrades Postgres for you.

👉 [Check BageVM's current pricing before ordering](https://www.bagevm.com/aff.php?aff=71)

## When a VPS is the wrong purchase

Buy something else in three cases. If you run occasional scripts rather than a persistent service, a scheduled job on your own machine or a CI runner costs nothing and skips the whole systemd exercise. If you don't want to touch Nginx, systemd and OS updates, a managed VPS line (HostPapa sells managed and unmanaged separately, and its managed tier covers patching, updates and migration help) or a platform-as-a-service is the honest choice. And if you're running heavy data processing, several production services on one machine, or anything needing full hardware isolation, a dedicated server is the correct tier; a $10 VPS with 4 shared vCPUs will not get you there.

## FAQ

**Do I need a virtualenv?**
Yes, one per project. `python3 -m venv .venv && source .venv/bin/activate` before installing anything. Installing into the system interpreter conflicts with distribution packages and turns every future upgrade into a repair job.

**pip, Poetry or uv?**
All three work. pip ships everywhere and is the safe default. Poetry adds lock files and proper dependency resolution. Most new projects now reach for uv.

**Can I install any Python version?**
Modern Python 3 comes from apt on Ubuntu/Debian or dnf on Alma/Rocky. For an exact minor version, use pyenv to keep several installed side by side, or build from source if you need a specific build flag.

**Will numpy and pandas install on a small plan?**
Usually without compiling, because prebuilt wheels cover common platforms. Packages without wheels need build tools and development headers, and those plus the downloaded source can strain a 10 GB disk.

**Does my app come back after a reboot?**
Only if you wrote a systemd unit and ran `systemctl enable`. A gunicorn process you started by hand inside an SSH session dies when the session closes.

**Can I run scheduled jobs and task queues?**
Yes. cron or systemd timers for scheduled scripts, Celery with Redis or RabbitMQ for queues, with each service managed by its own systemd unit.

## Final call

A bot, a scraper or a nightly script: BageVM TINY at **$1.99**. A FastAPI or Flask API with a database behind it: MEDIUM at **$5.99**, which is where the price gap against Cloudzy and LightNode is widest. Several services or a team sharing one box: LARGE at **$10.99**, though run the OVHcloud VPS-2 comparison first if you don't need 10 TB of transfer. Traffic concentrated in Asia: the Hong Kong tables, at the higher prices listed.

Before you enter card details, confirm three things with support: which OS images you can install, what billing term the listed price assumes, and whether the outbound port 22 block affects your deploy pipeline. Those three answers decide whether a cheap plan stays cheap.

👉 [Start with BageVM's MEDIUM plan or compare the full lineup](https://www.bagevm.com/aff.php?aff=71)
