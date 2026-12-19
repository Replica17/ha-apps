# Changelog

## 0.2.1

Test connection in Settings now also refreshes the list of repositories, so ones you just added to the token appear right away. Settings also tells you when a token can't read any private repository.

## 0.2.0

Flightdeck can now show your real GitHub projects. In Settings, add a fine-grained read-only token and choose which repositories to follow. Each project gets a summary, roadmap, delivery and activity view, plus a resume prompt to copy. Stale data stays visible and is marked with its age. The token is stored encrypted and is never shown again.

Take a backup before updating, so you can go back to 0.1.2. This update changes the database.

## 0.1.2

Refreshing inside Home Assistant now keeps the project you had open. Flightdeck shows "Reconnect GitHub" when a restored backup is missing the key for the saved token.

## 0.1.1

Maintenance release to test updating and rolling back. No visible changes.
## 0.1.0

First release: a dashboard skeleton with simulated demo projects. It opens in the Home Assistant sidebar through Ingress, follows the light or dark theme, and writes a database snapshot before each Home Assistant backup. Real project data comes in a later version.
