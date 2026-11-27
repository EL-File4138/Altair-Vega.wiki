Official Altair Vega builds (the hosted web app and official native releases) automatically send connection diagnostics over HTTPS. This is technical capture to observe how the service behaves under outside-the-lab network conditions, with the goal of optimizing Altair Vega's use of Iroh and improving the connection and transfer experience.

## What is sent

Reports contain only fixed-format metadata: app version, runtime (native or web), OS or browser, a random per-report ID, and a short timeline of connection stages, outcomes, direct-vs-relay path, retry counts, latency, and packet counts.

## What is never included

Reports never include messages, files, filenames, pairing codes, tickets, peer IDs, URLs, raw error text, or IP addresses.

## Official vs. self-hosted

Official builds upload to a private Cloudflare collector with a 30-day expiration target (deletion is asynchronous, not an exact deadline). Stored reports exclude IP addresses, but Cloudflare processes request network metadata (including client IP for rate limiting) to operate the service.

Self-hosted and third-party builds disable telemetry by default and upload only when built with an HTTPS collector URL. Retention and handling then depend on the operator.

## Controls and export

- **Native CLI:** Disable collection and uploads with `--no-telemetry` or `ALTAIR_VEGA_TELEMETRY=0`. When enabled, save a JSON report with `--diagnostics-output <path>`; failed uploads also write a temporary local JSON file.
- **Browser app:** There is no runtime opt-out or in-app report export. Use a self-hosted build without a configured collector to disable browser uploads.
