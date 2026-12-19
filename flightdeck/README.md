# Flightdeck

Flightdeck shows where each of your software projects stands, read from GitHub. It opens in the
Home Assistant sidebar through Ingress and has no ports of its own.

Until a GitHub token is connected, Flightdeck shows simulated demo projects.

Backups: Flightdeck writes a consistent database snapshot before each Home Assistant backup.
Password-protect your backups, because they include the encrypted GitHub token and its key.
