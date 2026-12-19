# Flightdeck

Flightdeck shows where each of your software projects stands, read from GitHub. It opens in the
Home Assistant sidebar through Ingress and has no ports of its own.

Until a GitHub token is connected, Flightdeck shows simulated demo projects.

## Connect GitHub

1. On GitHub, create a fine-grained personal access token for only the repositories you want to
   follow, with an expiry date.
2. Give it these repository permissions, all read-only: Contents, Issues, Pull requests, Actions,
   Deployments and Commit statuses. GitHub adds Metadata by itself.
3. In Flightdeck, open Settings, paste the token, and choose which repositories to follow.

Flightdeck tests the token and names any missing permission. It only reads from GitHub, but GitHub
does not say whether a token could also write, so choose read-only access yourself. The token is
stored encrypted and is never shown again. You can replace or remove it without losing your
projects. Active projects sync every 5 minutes and paused ones every 6 hours. Archived and
completed projects sync only when you check them.

## Check what is running

In a project's own Settings you can choose where Flightdeck finds the deployed version: a GitHub
release, tag or deployment, a version address, a Home Assistant entity, or this app itself. Every
15 minutes Flightdeck compares the running version with the expected one. It keeps only the version.

For the entity source, this app has access to the Home Assistant API. Home Assistant offers no
read-only variant of that permission. Flightdeck only reads the state of the entities you choose.

Backups: Flightdeck writes a consistent database snapshot before each Home Assistant backup.
Password-protect your backups, because they include the encrypted GitHub token and its key.
