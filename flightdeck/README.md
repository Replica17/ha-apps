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

Flightdeck tests the token and names any missing permission. With this token it only reads, but GitHub
does not say whether a token could also write, so choose read-only access yourself. The token is
stored encrypted and is never shown again. You can replace or remove it without losing your
projects. Active projects sync every 5 minutes and paused ones every 6 hours. Archived and
completed projects sync only when you check them.

## Approve and merge with a button (optional)

Without this, Flightdeck never changes anything on GitHub and you copy the commands. With a second
token you get buttons to approve a scope or design, accept a milestone, merge a pull request and
upload a missing design picture.

1. On GitHub, create another fine-grained token on the account that owns the repositories. Let it
   expire after 90 days or less, and choose "Only select repositories" with only the ones where you
   want buttons.
2. Give it Issues: read and write, and Contents: read and write. Leave everything else at no access.
   GitHub adds Metadata by itself.
3. In Flightdeck, open Settings, choose "Set up actions" and paste it.

Flightdeck uses it to post the command you see as a comment, to merge the commit you see as one
commit, and to add a picture with its line in docs/design/RENDERS.md to the branch of a milestone.
It never writes a picture to the default branch, never overwrites a branch, and looks at GitHub
again right before each change. When part of what decides a change could not be read, such as the
milestone issue, its comments, the checks or the design pictures, or when a milestone has two open
pull requests, it does nothing and says which part it was. Only GitHub's "not found" counts as absent.
A list that GitHub gives only part of counts as unread. When a required check could not run, there is a
Merge button only once the pull request records that you accepted that check missing, by its name. A pull request whose title names no
milestone, or whose branch isn't named after it, such as the `claude/...` branches of cloud sessions, gets no
Merge button: merge it on GitHub. A merge also needs the exact design version
approved, a milestone in the pull request's title, and screenshots that are approved or unchanged.
An acceptance names the newest merged pull request of the milestone, looked up among all of them.
GitHub can't limit the token to only these things: whoever has it can change
the issues and the files of the repositories you chose. It can't change GitHub Actions workflows.

The token is stored encrypted, apart from the one for reading, and is never shown again. The buttons
only work for the Home Assistant user who saved it. Anything that can sign in to Home Assistant as
that user can use them too. Turning the actions off deletes the token here. Delete it on GitHub as well.

## Check what is running

In a project's own Settings you can choose where Flightdeck finds the deployed version: a GitHub
release, tag or deployment, a version address, a Home Assistant entity, or this app itself. Every
15 minutes Flightdeck compares the running version with the expected one. It keeps only the version.

For the entity source and for messages, this app has access to the Home Assistant API. Home Assistant
offers no narrower permission. Flightdeck reads the entities and the person you choose, and the lists
of phones and people to choose from. The only actions it calls are a message to the phone you chose
and a copy of it in Home Assistant's own notifications.

## Documents that went out of date

Once a week Flightdeck compares the documents of each active project that uses its kit with the files
they describe. What is out of date shows under "Needs a look", with the reason. Flightdeck never
changes a document, and paused projects are skipped.

## Design reviews

For each project with a user interface, the Delivery tab shows the last critique of its screens, the open
findings, the last accessibility check and audit, and which built screens nobody looked at yet. It reads
them from docs/design/REVIEWS.md in the project. "Needs a look" names findings that block a merge, and once
a week that an audit of an active project is due, if its files changed since the commit that was audited. A finding
that you accepted leaves the list once your comment `/allow-finding D1` is on a milestone issue. Flightdeck starts
no audit by itself: tell Claude to run `/design-review audit`.

## Security scans

Each pull request of a project with the kit reports a secret scan and a dependency scan among its local
checks. When the newest merged one reports no passed scans, or the newest scan ran more than 30 days ago
(by the time in its row, else when its pull request was opened), "Security not checked" shows under
"Needs a look" for that project. A scan of another commit with exactly the same files counts too, but only
after the merge. An open pull request without passed scans is not offered for a merge.
Flightdeck runs no scan itself, and paused, completed and archived projects show nothing.

## Messages on your phone

In Settings, choose a phone that uses the Home Assistant app and save. Nothing is sent before that.

- When something new waits on you, Flightdeck waits a few minutes, reads the project again and sends
  one message if it still waits. The same thing is never sent twice.
- When a message has too many things to list, it names the first ones and counts the rest, such as "And 2 more".
  Everything that waits is on the Overview.
- When Claude has waited 5 minutes for your permission on your Mac, the message names the project, never
  the command. It is a message of its own and waits for nothing else, such as a project that is still being read. It needs live activity from your Mac. While messages are on, Flightdeck asks
  GitHub every 2 minutes for that, also when nobody has it open, so the message comes 5 to 8 minutes after the question.
- When the 5 hours or the week of Claude or Codex reset, one message says so. It needs the usage numbers
  that your Mac sends, and follows the same choice as the other messages.
- A digest can come every day, or when you are home after 2 days or more. It says what waits and what
  was merged, and is left out when nothing is new. What was sent already is not new. It says that nothing is waiting
  on you only when it could read everything and no merge is held up. A project that could not be read, or your Mac, is named, and what it merged meanwhile comes in the next digest, for that project only. The
  digest for coming home is tried again each hour until every project could be read.
- What already waits when you switch messages on is no news: Flightdeck reads GitHub first, and a project it
  could not read then sends nothing old once it is read.
- A merge that Flightdeck can't do now stays on the Overview, and its row says why. That is so when its checks, scope or
  screenshots could not be read, or its milestone has two open pull requests. The message comes once the merge
  can go through. Until then a digest only says how many merges can't go through yet. When only the name of its branch or title is in the way, the
  message does come, because you can merge that one on GitHub.
- Each message is also in Home Assistant's notifications, with a link to Flightdeck, until you dismiss
  it or Home Assistant restarts. When Home Assistant doesn't say where Flightdeck is, the message still
  comes and says that its link is missing. Every user of your Home Assistant can see it there.
- When Claude's or Codex's week will run out before its reset at the current pace, one message says when.
  Until 4 January 2027, 00:00 UTC, it adds that Claude gives up to 2x usage, so the forecast can be off.
  When much of the day's Claude usage was wasted, one message that day says on what, and in which project.
  Both need the usage numbers from your Mac.
- When a project has used 80% of the share of the week you gave it under Usage, one message says so, once per week
  for Claude and for Codex each. It needs the usage numbers from your Mac too.
- When your Mac starts to use a newer version of a model, one message says from what to what, on which page that rests and
  how to go back. A newer version that needs your OK or a newer program comes as something that waits on you, also once.
  Both need the usage numbers from your Mac.
- Tapping a message about one thing opens that thing, and one about usage opens a project with Usage. One about a model opens Models. Any other message opens the Overview.
- When every message to your phone failed for an hour, that waits on you on the Overview. Choose the phone again in Settings and send a
  test message. No message can tell you this, so look here when it stays quiet for long.
- When the token for the buttons runs out within two weeks, or GitHub rejects it, that waits on you too, with a message.
- Nothing comes during the quiet hours. What still waits after them comes in one message.
- A message names the project and what it needs. It never holds text from a repository.

## When Flightdeck itself stops

A stopped app sends no message, which looks the same as "nothing waits on you". Set up two things in Home Assistant once:

1. Open Settings, Apps, Flightdeck and turn on "Watchdog". Home Assistant then starts Flightdeck again when it stopped or no longer answers.
2. Let Home Assistant tell you when that didn't help. Under Settings, Devices & services, Home Assistant Supervisor, open the device Flightdeck and
   enable its entity "Running". Then make an automation, choose "Edit in YAML" and paste this, with your own phone:

```yaml
alias: Flightdeck is not running
triggers:
  - trigger: state
    entity_id: binary_sensor.flightdeck_running
    to: "off"
    for: "00:15:00"
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: Flightdeck
      message: Flightdeck has not been running for 15 minutes, so it sends no messages. Open Settings, Apps, Flightdeck and look at its log.
mode: single
```

A backup or an update stops Flightdeck for less than that, so neither gives a message.

## Backups

Home Assistant stops Flightdeck for a few seconds while it backs it up, so that the copy is complete, and then
starts it again. A restore brings back exactly that moment.
Password-protect your backups, because they include the encrypted GitHub token and its key.
