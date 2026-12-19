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

For the entity source and for messages, this app has access to the Home Assistant API. Home Assistant
offers no narrower permission. Flightdeck reads the entities and the person you choose, and the lists
of phones and people to choose from. The only actions it calls are a message to the phone you chose
and a copy of it in Home Assistant's own notifications.

## Messages on your phone

In Settings, choose a phone that uses the Home Assistant app and save. Nothing is sent before that.

- When something new waits on you, Flightdeck waits a few minutes, reads the project again and sends
  one message if it still waits. The same thing is never sent twice.
- A digest can come every day, or when you are home after 2 days or more. It says what waits and what
  was merged, and is left out when nothing is new.
- Each message is also in Home Assistant's notifications, with a link to Flightdeck, until you dismiss
  it or Home Assistant restarts. Every user of your Home Assistant can see it there.
- Tapping a message about one thing opens that thing. Any other message opens the Overview.
- Nothing comes during the quiet hours. What still waits after them comes in one message.
- A message names the project and what it needs. It never holds text from a repository.

Backups: Flightdeck writes a consistent database snapshot before each Home Assistant backup.
Password-protect your backups, because they include the encrypted GitHub token and its key.
