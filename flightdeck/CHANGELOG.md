# Changelog

## 0.19.0

No public notes for this version.

## 0.18.0

Two new sections and a smarter use of your allowance.

- Bugs, a new section in Features, lists the open GitHub issues labelled "bug", the most severe first, with their age and the feature they affect. A feature with an open bug names it on its own row. Other open issues are folded below.
- Usage, a new section in Summary, shows what is left of the Claude and Codex allowance, when it resets, and how much of the work went to this project. It appears once your Mac has sent its first numbers.
- The kit can now say whether a big job or a review fits in the allowance that is left, or has to wait for a reset.

## 0.17.0

Three changes in one release: a fuller start for new projects, release history, and a reminder for missing design pictures.

- "New project" also asks who uses it, what it must do, which ideas can wait and which apps you like. The start prompt puts those answers into the project's own files and asks Claude Code to say where the brief is weak. It no longer asks for an amount of time.
- Releases, a new section in Delivery, shows what each version brought: its notes, the features it shipped and where it runs.
- "Renders needed" appears under Waiting on you when a planned milestone has screens without their pictures. The milestone page has one prompt per screen to copy.

## 0.16.0

A project now explains itself, and a new project starts with a plan.

- Context, a new section at the end of Summary, has what the project is, its own rules, its files and the resume prompt.
- "New project", next to the title of the project list, turns your answers into a start prompt for Claude Code.
- A repository that doesn't use Flightdeck yet can be started from its own page.

## 0.15.0

A project now has five tabs instead of seven, and all of them fit on an iPhone.

- Recent activity is a folded list at the end of Delivery. Old links to it still work.
- Project settings open from a link next to "Check now".

## 0.14.1

The browser tab and the home screen of a phone now show the Flightdeck icon. Before, they got no icon at all.

## 0.14.0

Progress now counts only what is proven. A criterion counts when it is in the scope you approved, it is ticked, and a passing test covers it, or when you accepted the milestone. What doesn't count is named with the reason, so some projects show a lower number than before.

Press Cmd K, Ctrl K or / to find a project from any page. Sheets have their approved colors in dark mode, and pages on the phone start a little higher.

## 0.13.0

Flightdeck has its own icon, an airplane seen from above, in Home Assistant, the browser tab and on the home screen of a phone.

Each project can now keep a list of its brand and listing: icon, logo, store text and screenshots, and for the projects that need it what the App Store asks and sounds. Flightdeck shows under Delivery, in Design and key journeys, what is there and what is missing.

## 0.12.2

Tapping a message about one thing now opens that thing. A message about several things, a digest and the test message open the Overview. Before, a tap opened the page you had open last.

## 0.12.1

Each message to your phone is now also in Home Assistant's notifications, with a link to Flightdeck. You can read it there after the one on the lock screen is gone.

It stays until you dismiss it or Home Assistant restarts. Every user of your Home Assistant can see it.

## 0.12.0

Flightdeck can now send a message to your phone when something new waits on you.

- Choose your phone in Settings, under Notifications. Nothing is sent before you do. Send a test message to try it.
- One message for an approval, a pull request ready to merge, a milestone to accept, an open question or a token problem. Each is sent once, and what is dealt with within a few minutes is not sent.
- Quiet hours, from 22:00 to 07:00 unless you change them. What starts waiting then comes after them, in one message.
- A digest of what waits and what was merged, every day or when you are home again after 2 days or more.
- Messages name projects, milestones and pull requests, never text from a repository. Tapping one opens Flightdeck.

## 0.11.2

Warnings on the Overview now mean that something is wrong.

- An open question says "Open question" instead of "Suspected".
- Checks that never started say "Not tested" instead of a red cross and "Confirmed".
- "Incomplete" only shows when something could not be read. A project without test results says so on its own page. "All clear" still never shows while a project is untested.

## 0.11.1

A design audit went over every screen on iPhone and desktop, light and dark. This release fixes what was clear.

- Icons on green and orange are easy to see in dark mode.
- Tabs, back links and rows are easier to tap on the iPhone.
- "Waiting on you" has shorter titles, and the sheet no longer repeats them.
- Checks read "Passed" and "Never started" instead of GitHub's own words, and dates look the same everywhere.
- A page that can't load says what happens next.
- Before you stop following a project, Flightdeck says that its settings are deleted.

There are no new permissions and no data migration.

## 0.11.0

Every project now starts its design from two short texts: a taste profile, which says how the apps should look and feel, and a writing style guide, which says how they talk. Both come with the Flightdeck kit 2.11.0 and are drafts until they are reviewed.

Flightdeck shows them under Delivery, in "Design and key journeys": whether each one is a draft, its principles, and a link to the file. If a text can't be read, it says why.

Projects without these files look as before. There are no new permissions and no data migration.

## 0.10.0

Designs made as pictures, for example in ChatGPT or Codex, now have a place. A project lists them in its repository, and Flightdeck shows each one on the feature it belongs to and on the milestone, next to the built screen, with a large view of both. It compares nothing itself: that stays a comparison by eye.

A milestone can name its screens. Flightdeck then says how many of the required pictures exist, which are still drafts and which are missing. By default every main screen needs iPhone and desktop in light mode plus empty, loading and error, and every dialog needs one. Dark mode, iPad and rare states are optional, and each project can change that.

Features can be grouped and filtered by product area, and decisions by six types. Settings now says "GitHub API limit", because that number is about GitHub and not about Claude or Codex.

The Flightdeck kit 2.10.0 brings the rules behind this. Projects without these files look as before. Pictures are read with the existing read-only token and are not stored on Home Assistant. There are no new permissions and no data migration.

## 0.9.0

Flightdeck now shows whether a project sticks to its plan. The Overview and every project page show how far version 1 is in percent, counting only finished and accepted Must features, next to how much the scope grew since it was approved. The Summary adds the goal, the feature budget, the success measure and the time set for it.

Features show their priority, reason, size against the size they really took, and what they need first. The Roadmap has Now, Next and Later and the parked ideas. Under Delivery you see whether the screens still match the approved design and whether each key journey has a test. Broken plan rules, a skipped prerequisite, used-up time and unapproved design changes appear under Needs a look.

The Flightdeck kit 2.9.0 brings the rules behind this: one milestone at a time, a feature budget, and no change to the version without a recorded decision. Projects without these files look as before. There are no new permissions and no data migration.

## 0.8.0

Every project now has a Decisions tab. It shows the decisions that wait on you apart from the ones already made, each with its date, its reason and links to the milestones and features it affects. Approvals and merges that wait on you are there too, and you can search the list. An open decision also shows on the Overview, marked as suspected because an agent wrote it.

The tab reads DECISIONS.md in the forms projects already use, also without the Flightdeck kit. A missing or unreadable file is explained. In the Features tab, a feature now links to its design when the repository holds it.

The Flightdeck kit 2.8.0 says how to write a decision that still waits for an answer. There are no new permissions and no data migration.

## 0.7.0

Every project now has a Features tab: one list of what the product does, with each feature as not started, in progress, built or done. Filter by status, search by text, and see percentages for the whole list and for features split into steps. Work on an open pull request shows before it is merged.

The list lives in FEATURES.md in the project. The Flightdeck kit 2.7.0 adds that file, /plan writes it and /deliver keeps it up to date. A feature is done only when it works, is merged and its milestones are accepted. A project without the file says so.

There are no new permissions and no data migration.

## 0.6.0

Flightdeck now shows the local test results that pull requests report: outcome, tested commit, and every check with its start and duration. It compares the tested files with the latest commit, so an old result never counts for newer code. Results are always labelled self-reported, and an unclear one is never shown as passed.

The Overview no longer calls a project untested when its local checks passed on the current files. Failed local checks appear under "Needs a look".

There are no new permissions and no data migration.

## 0.5.1

The Roadmap tab now says correctly why no milestone is active: the last one is accepted, or the roadmap has no milestones with an ID such as M3. Before, it wrongly said that STATUS.md names no milestone.

There are no new permissions and no data migration.

## 0.5.0

Flightdeck now warns when work moves away from the approved plan: criteria changed after the approval, excluded files touched, a pull request without an approval, several open pull requests, too many review rounds or failed runs, many commits without progress, and a STATUS.md or roadmap that no longer fits GitHub. Each warning says what was approved, what is there now and what to do next.

Every milestone page compares approved with actual. In a project's own Settings you can change the thresholds or reset them. Missing evidence shows as unavailable, never as passing.

There are no new permissions and no data migration.

## 0.4.0

Flightdeck can now check which version of a project is really running. In a project's own Settings, choose where to look: a GitHub release, tag or deployment, a version address, a Home Assistant entity, or this app itself. Flightdeck compares that with the expected version every 15 minutes, and lists a difference, a failed deployment or an unreachable service under Needs a look.

GitHub checks that never started, for example because of a billing limit, now show as "Never started" instead of "Failing".

This version asks for access to the Home Assistant API. Flightdeck uses it only to read the entities you choose as a version source, and only if you choose one.

## 0.3.0

The Overview now shows what is waiting on you and what needs a look: approvals, merges, acceptance, failing checks, and work that has gone quiet. Each item gives the cause, the reason and the next step, and says whether it is Confirmed or Suspected.

A short line tells you if everything could be checked, or if something is out of date, incomplete or unknown. Deployment and drift are not checked yet, so it says "incomplete" for now.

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
