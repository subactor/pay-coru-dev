# AGENTS.md — subactor/pay-coru-dev

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-coru-dev`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/coru.dev/pay-coru-dev-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
