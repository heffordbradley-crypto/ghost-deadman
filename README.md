# ghost-deadman

External dead-man's switch for the Ghost box. A scheduled GitHub Action probes the
box over SSH (restricted, forced-command key) every 15 min. If the box is
unreachable (VM/network down) or its gateway is down, it alerts the owner via Telegram.

No secrets live in this repo — the SSH key, host, and Telegram credentials are stored
as encrypted GitHub Actions **secrets** and are never exposed. Public only so Actions
minutes are free; the workflow reveals nothing sensitive.
