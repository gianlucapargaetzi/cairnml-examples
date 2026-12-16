# Checks: Example 3, private code and credentials

Needs your GitHub account and the GitHub App steps by hand (steps 3 and 4).

## GitHub (outside CairnML)
- [ ] `cairnml-private-demo` exists, is **private**, and a private browser window shows 404.
- [ ] The GitHub App exists and is installed on that repository only ("Only select repositories").
- [ ] The App's permissions are **Contents: Read and write** and **Workflows: Read and write**, everything else No access (read-only is enough for Example 4 alone, but Example 6 pushes).

## Terminal
- [ ] `cairnml credential list` shows the App with a working state.
- [ ] Before the assignment: `cairnml repository list` shows the repository with READ AS `not readable`; after it: `credential`.
- [ ] `cairnml repository add https://github.com/<you>/cairnml-private-demo --type code --project <id> --credential <id>` (if used instead of the UI) prints `credential`.

## UI
- [ ] **Settings → Access**: the App is listed, state OK. Adding it with a wrong key is refused with a reason, and nothing is saved.
- [ ] **Repositories & Datasets → Add repository or dataset**: type **Code repository**, the address, project examples. The new row has the type **Code**, **Added by** you, **Visibility** one person, an 8-character **ID**, and a **red closed** Access lock while nothing is assigned.
- [ ] Side panel → **Credentials**: one **empty** row (App "–", Owner you, Project `examples`, red lock) with only the lock button.
- [ ] Assign your credential: the Access lock turns **green open**; the Credentials table has one row (your App, you, `examples`, green lock, **Last used** filled after **Check now**).
- [ ] **Check now** reports the repository as readable. Assigning a credential of an App that is **not installed** on the repository is saved, not refused: the Access lock stays **red closed**, the side panel shows **Access refused** and the reason (`The assigned credential cannot read it: ... the GitHub App ... is not installed on ...`), and `cairnml repository list` shows READ AS `not readable`. After the App is installed, **Check now** turns the lock green.
- [ ] The row's **trash is disabled** (the project `examples` lists it) and its tooltip says so. **More → Make shared** opens the share dialog (it explains that a shared repository is read with a company credential, and there is none yet).
- [ ] **Project settings → Repositories** of `examples` lists it with the green lock and "Added by" you.

## Database
- [ ] `user_access`: one `kind: "app"` document, `scope: "user"`, `app_id`, `label`; the secret is encrypted (no `BEGIN` in clear text).
- [ ] `repository`: key `github.com/<you>/cairnml-private-demo`, `roles: ["code"]`, `owner` you, `state: "ok"`, `anonymous: false`.
- [ ] `repository_assignment`: one document (repository, you, `credential` = the App's id, `none_needed` false, `last_used` set after a check).
- [ ] `share`: one `scope: "projects"` link to `examples` (`inherited: false` when added by hand).

## GitHub Enterprise (optional, only on a server other than github.com)
- [ ] The App was made on the enterprise server's own page, and its credential has the **API address** `https://<host>/api/v3` (without it the key is refused).
- [ ] The repository address is `https://<host>/<you>/cairnml-private-demo`; before the assignment READ AS is `not readable`, after it `credential`, exactly as on github.com.
- [ ] An `origin` in ssh form (`git@<host>:<you>/cairnml-private-demo.git`) runs on an agent in Example 4 (the agent clones over https with the server's token).
- [ ] Nothing reads the repository before the assignment: a credential that is only listed (or added for everyone by an admin) leaves the lock red.

## FAIL signs
- The App's key can be read back anywhere; the lock is green without a credential for a private repository; the trash is enabled while a project lists the repository.

## Result (2026-11-12)
- PASS: the App (id 5709920) added in Settings → Access; a wrong key is refused and nothing is saved; the repository added as Code: red closed lock and an empty credential row before the assignment, green open lock and a row with the App, you, `examples` after; `cairnml repository check` reads it; the trash is disabled.
- Found: the add-credential dialog showed a generic message instead of the server's reason ("GitHub did not accept this App ID or key"); fixed for all repository and credential dialogs.
- Found: `cairnml-private-demo` existed on GitHub but was **empty** (never pushed). Step 2 of the README has to be done, or the next example fails; the enqueue check then said "GitHub could not be reached" (GitHub answers 409 for an empty repository): now it reports no commit instead.
- Found: `cairnml repository check` said "the project's owner has none assigned" outside any project; the fallback wording and warning now apply only inside a project.

## Result (2026-12-16, re-walk on a GitHub Enterprise server)
- PASS: both repositories read with `zhaw test app` (`cairnml repository list` READ AS `credential`).
- Seen: assigning the App to a private repository it is **not installed on** (a third repository of the same account) is saved, `cairnml repository add` exits 0 and prints `not readable (The assigned credential cannot read it: ... the GitHub App ... is not installed on ...)`; the list lock is red, the side panel shows **Access refused** with the same reason, and the Credentials row has a red lock.
- Not checked in this walk: **Check now** after installing the App on that repository.
