# Ork Meter for Codex

Ork Meter tracks your Codex usage in one live dashboard and, with plugin
optimizations, saves tokens and shows you what they were worth. Every
optimization is on from install. This repository
is the installer. It holds no product code: the plugin itself is a released
Python package and a reviewed helper binary, both served from
`https://orkmeter.com/releases/codex/`, and `release.json` here pins the one
version you get, by SHA-256.

Current release: **0.2.1**.

## Install

macOS and Linux, in your own terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/EDOS-Engineering/ork-meter-codex/main/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/EDOS-Engineering/ork-meter-codex/main/install.ps1 | iex
```

The installer is [install.sh](install.sh) / [install.ps1](install.ps1) in this
repository; read it first if you like. It adds this marketplace and the
plugin with Codex's own commands (`codex plugin marketplace add`,
`codex plugin add`), asks Codex where it installed the plugin, and runs that
release's setup. Setup opens Ork Meter in your browser; approve the
connection there and it returns to your terminal by itself. If your browser
is on another computer (SSH), choose to approve from another computer and
type the code it shows into the terminal. Run the installer yourself rather
than through an agent: it pairs your account.

After the first run, the same setup is always at a path with no version in
it, which runs the release this repository pins:

```sh
"${CODEX_HOME:-$HOME/.codex}/ork-meter-codex/bin/ork-codex" setup
```

On Windows it is `ork-codex.cmd` in the same folder. The same command takes
`capture status` and `disconnect`.

<details><summary>Install step by step instead</summary>

```sh
codex plugin marketplace add EDOS-Engineering/ork-meter-codex
codex plugin add ork-meter-codex@edos-codex
python3 -I -B "${CODEX_HOME:-$HOME/.codex}/plugins/cache/edos-codex/ork-meter-codex/0.2.1/scripts/ork_codex.py" setup
```

```powershell
codex plugin marketplace add EDOS-Engineering/ork-meter-codex
codex plugin add ork-meter-codex@edos-codex
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { "$HOME\.codex" }
py -I -B "$codexHome\plugins\cache\edos-codex\ork-meter-codex\0.2.1\scripts\ork_codex.py" setup
```

</details>

Requires the Codex CLI and any Python 3 to start the command (on Windows,
`py`). This release installs into Python 3.14, 3.13, 3.12 or 3.11 (the versions
`release.json` lists); the command finds one of those itself, on PATH, through
the Windows `py` launcher or through `uv python find`, and reruns under it. If
none is installed it says so and names the one install command for your
system. The first run downloads the
`ork-meter-codex` wheel over HTTPS, refuses it unless its SHA-256 equals the
digest in `release.json`, creates a private virtual environment under
`$CODEX_HOME/ork-meter-codex/package/0.2.1/`, installs the wheel and its
dependencies (`tiktoken`, `keyring`, `aiohttp`, `tomlkit`) from PyPI with
pip, and then runs the installed `ork-codex` command. Every later run verifies that record and
runs the command. Setup then downloads the Ork Meter helper for your
platform from the same release, verified against the release's
`manifest.json`, and pairs it with your account in the browser.

Nothing is built on your machine, no credential is sent to any download, and
nothing runs before its digest matches. Nothing needs administrator rights.

## Capture

Once paired, every Codex session is metered. Setup adds one `[otel]` table to
`~/.codex/config.toml` (after keeping a private copy of the file) that sends
Codex's own usage telemetry to a small receiver on `127.0.0.1`, which starts
when you log in: a launchd agent on macOS, a systemd user service on Linux,
a per-user startup entry on Windows. If Codex already sends telemetry
elsewhere, setup stops and asks before replacing it. Restart Codex sessions
or the Codex app that were already open.

### More than one server

You can connect this computer to up to 8 Ork Meter servers at once, for example
orkmeter.com and your company's Ork Meter Enterprise:

```sh
ork-codex connect https://enterprise.example.com
```

Each server gets the same token counts and tokens saved from then on, and one
that is slow or offline does not hold up the others: it gets what it missed
when it is back, up to 7 days later. `ork-codex status` shows each connection
with its last delivery. `ork-codex disconnect https://enterprise.example.com`
removes that one and keeps the rest.

If your company's Ork Meter Enterprise is connected, its settings decide how
tokens are saved. Administrators can limit which servers a computer may send
to with `ORK_METER_PLUGIN_ORIGIN` in Codex's managed configuration. What is
recorded while a server is not allowed is never sent to it.

### Disconnect

`ork-codex disconnect` stops and removes the receiver and puts back the
`[otel]` settings you had before, leaving everything else as it is. With several
connections, name the server, or use `--all`. To revoke
the connection itself, use Connected plugins at <https://orkmeter.com/pair>.

## What leaves your machine

Usage metadata only: token counts, the model, the time of each response, where
reported the plugin version and its settings, and an opaque delivery id, sent to Ork Meter
after you pair. With plugin optimizations on, each session's savings totals
are sent too: tokens saved and cache re-reads avoided, per day, with a SHA-256
of the session's ID (never the ID itself). The plugin estimates re-reads
on later model calls in the same conversation, including calls within a
turn. It also estimates the turns avoided while waiting for a command.
The receiver on your computer drops everything else in
Codex's telemetry before handing it on: prompts, responses, tool arguments
and output, file contents, paths and account identifiers are never sent. The
full statement is at <https://orkmeter.com/privacy>.

## Updates

A new release is a new `release.json` and a new commit here. Codex fetching
it does not finish the update: the hooks, the capture receiver and the helper
keep running the release that was active. Run the installer above again, or
`ork-codex upgrade`; either installs the new version beside the old one and
moves them over, keeping every connection. `ork-codex upgrade` needs no
terminal and no new browser approval, and leaves your Codex settings as they
are. If it cannot finish, the earlier release keeps running.

Until then every `ork-codex` command says that the new version is downloaded
but not active, and `ork-codex capture status` shows `active_release`, the
release of the hooks, when Codex last ran them, and the `next_step` if
something is left to do.

Approve the hooks in Codex once: run `/hooks` and trust the entries whose
command ends in `# Ork automatic output filtering`. Until you approve them
Codex does not run them: no tokens are saved and no savings are recorded or
sent. Usage capture is not affected. Updates keep your approval, because the
hook commands are the same in every release.

Output filtering runs silently. Your commands and scripts receive their
original results, including the exit code. When the local relay can match
the result, it shortens the copy sent to the model. Otherwise the full
output passes through. An already running relay picks up this change the
next time it starts.

Versions up to 0.1.13 wrote their own paths into the hook commands, so every
update ended the approval and the hooks stopped until `/hooks` was opened
again, with nothing said. The update from one of those versions changes the
commands one last time and needs one more approval; `ork-codex upgrade` says
so. If Codex is then used without the hooks, `ork-codex status` starts with
`"optimizations": "Ork Meter optimizations are OFF. ..."` and every
`ork-codex` command prints that line.

**Savings were not sent before 0.1.9.** Versions 0.1.8 and earlier had a
defect: the plugin recorded its savings on your computer but never
sent them to Ork Meter, so Ork Meter and Ork Meter Enterprise dashboards showed
no Codex savings. 0.1.9 fixes it. Update by running the installer above again
(it upgrades the marketplace and reruns setup, keeping your existing
connection). On its first run 0.1.9 also sends the savings of earlier sessions
it can still match to their Codex session on this computer, from up to about a
year back. `ork-codex capture status` shows `savings_upload`.

**Savings stopped a day after setup before 0.1.10.** Versions 0.1.7 to
0.1.9 had a second defect: the hooks could not renew your organization's
signed settings, which are honoured for about a day, so from the day after
each setup no tokens were saved and there were no savings to record or send.
Usage capture was not affected. 0.1.10 fixes it: the hooks renew the settings
themselves. Update the same way, then approve the hooks in `/hooks`.

**0.1.11: every optimization on by default, and cache re-reads counted.**
Every optimization is now on from install, including for existing installs,
unless you turned one off yourself. Your savings now also show the cache
re-reads they avoided, a minimum. Update the same way, then approve the hooks
in `/hooks`.

**0.1.12: scripts finish again, and savings figures are lower but true.**
Current Codex models often run commands from a small script. Earlier versions
could end such a script early, with Codex showing "Script failed", and could
count tokens as saved that the model would never have received. 0.1.12 fixes
both: your scripts run to the end, and a saving is counted only for output the
model would really have received. Expect the savings recorded from now on to be
lower than before; they are the true figures.

In 0.1.12, shortening the last command could still make Codex display
"Script failed" even when the command succeeded.

Also in 0.1.12:

- `ork-codex upgrade` makes a downloaded release the active one and keeps your
  connection and settings. Before, a new release could be downloaded and never
  used, and nothing said so.
- Your connection to Ork Meter renews itself while usage capture runs. Before,
  it ended after about 30 days and you had to connect again.

To update, run the installer above again. If Codex has already downloaded
0.1.12, this is enough:

```sh
"${CODEX_HOME:-$HOME/.codex}/ork-meter-codex/bin/ork-codex" upgrade
```

Then approve the hooks in `/hooks`; this update needs it too. Until you do, no
tokens are saved. Restart Codex sessions that were already open.

**0.1.13: several Ork Meter servers at once.** One computer can now send its
usage and tokens saved to orkmeter.com and to your company's Ork Meter
Enterprise at the same time. Your current connection stays as it is. To add a
server, with its address:

```sh
"${CODEX_HOME:-$HOME/.codex}/ork-meter-codex/bin/ork-codex" connect https://enterprise.example.com
```

`status` shows each server with its last delivery, and `disconnect` with an
address removes one. A server you add gets what is recorded from then on. See
"More than one server" above.

Update as for 0.1.12, then approve the hooks in `/hooks`; this update needs it
too. Until you do, no tokens are saved. Restart Codex sessions that were
already open.

**0.1.14: approve the hooks once, and updates keep it.** Before 0.1.14 every
update ended your approval of the Ork Meter hooks, and Codex saved no tokens
until you approved them again, with nothing to tell you so.

After updating to 0.1.14, run `/hooks` in Codex once and trust the four Ork
Meter entries, whose commands end in `# Ork automatic output filtering`. This
is the last time: later updates keep that approval. If Codex is used while the
hooks are not running, `ork-codex status` and `ork-codex doctor` now say
"Ork Meter optimizations are OFF".

Update as for 0.1.12, then restart Codex sessions that were already open.

**0.1.15: savings on the commands current Codex models run.** Current Codex
models run small shell programs (several reads, searches or Git commands in
one go), and earlier releases shortened and recorded almost none of their
output. 0.1.15 shortens large reads, searches and Git or GitHub output in
those programs, and Ork Meter shows what that saved.

Model turns saved by automatic polling now count too. When Codex waits on a
long-running command, Ork Meter keeps waiting in one step where the model would
have asked again; those skipped turns were never recorded before, and now they
are sent with your savings.

Update as for 0.1.12, then restart Codex sessions that were already open. If
you approved the hooks for 0.1.14, that approval still holds; from an earlier
release, approve them once in `/hooks`.

**0.1.16: automatic polling reaches every conversation, and clearer reports.**

- Automatic polling now also works in conversations started before it was
  installed, and keeps working from the second day after an update. Before,
  those conversations went straight to the model and most polling turns were
  never saved.
- Automatic polling also waits, up to 270 seconds, on builds, tests and CI
  watches before handing back to the model, so the model asks again less
  often. Servers, watchers and any command it does not know keep the model's
  own wait.
- `ork-codex status` no longer reports ordinary Codex log batches as dropped:
  `exports_without_usage` counts exports with nothing to report, and
  `dropped_exports` now means usage that may be lost.
- `ork-codex savings` shows what the automatic hooks saved. Before, it showed
  nothing on a computer where the hooks ran.
- `ork-codex upgrade` also moves an `ork-codex` link on your `PATH` that named
  one earlier release, so `ork-codex` runs the version you upgraded to.

Update as for 0.1.12, then restart Codex sessions that were already open. The
0.1.14 hook approval still holds.

**0.1.17: savings in the scripts Codex models write.**

- The automatic hooks now shorten large test, build, read and search results
  when the model's script runs several commands one after another, or runs a
  batch of them together and shows each result. Before, they shortened a
  result only when the script ran a single command, so most results stayed
  whole and no savings were recorded.

Update as for 0.1.12, then restart Codex sessions that were already open. The
0.1.14 hook approval still holds.

**0.1.18: savings in more of the scripts Codex models write.**

- The automatic hooks now also shorten large results that a script shows
  through a helper it stored earlier in the session, shows entry by entry from
  a batch, or shows trimmed or with fixed text around it.

Update as for 0.1.12, then restart Codex sessions that were already open. The
0.1.14 hook approval still holds.

**0.1.19: polling turns counted at the pace models really poll.**

- Turns saved by automatic polling are now counted at the pace models were
  measured to poll: a model takes a turn of its own between polls. Earlier
  releases counted long waits as more turns than a model really takes.
- Updating corrects the turns already recorded on your computer the same way,
  only ever downward, and sends the corrected totals with your savings.

Update as for 0.1.12, then restart Codex sessions that were already open. The
0.1.14 hook approval still holds.

**0.1.20: more savings from test runs, scripts and GitHub output.**

- Test runs now save tokens for Go, pytest, Jest, Vitest, Mocha, Node's test
  runner, Cargo and .NET, verbose or not, passing or failing. Every failure,
  its message and the summary still reach the model.
- Scripts the model writes inline, and GitHub CLI JSON, now save tokens too.
- Turns saved by automatic polling now also report the tokens they would have
  added to the conversation and read again, measured from your own session.
- A session whose saved turns a release corrected to nothing now sends the
  correction with your savings.

Update as for 0.1.12, then restart Codex sessions that were already open. The
0.1.14 hook approval still holds.

**0.1.21: your company's Ork Meter shows more of what you saved.** Ork Meter
Enterprise now also receives the output tokens that automatic polling saved.

Update as for 0.1.12, then restart Codex sessions that were already open. The
0.1.14 hook approval still holds.

**0.1.22: more savings from file reads and Git output.** When a long file,
diff or search result does not fit, Codex now sees its outline (top-level
declarations, headings, one hit per file) instead of the whole text, as long
as the outline is at most half the size. The full output stays recoverable.

Update as for 0.1.12, then restart Codex sessions that were already open. The
0.1.14 hook approval still holds.

**0.1.23: savings measured against the usage they came from.**

- Your usage in Ork Meter now records whether Ork Meter could save tokens when
  it ran: active, off by your company's policy, off on this computer, or not
  included in your connection. The savings share no longer counts usage where
  Ork Meter could not save anything.
- Turning Ork Meter off in `/plugins`, or removing it, now leaves Codex's output
  and requests exactly as Codex makes them.

Update as for 0.1.12: `ork-codex upgrade` also installs the new usage helper and
restarts usage capture with it. Then restart Codex sessions that were already
open. The 0.1.14 hook approval still holds.

**0.2.0: you see where output was cut, and savings are counted in full.**

- Every shortened result now says at each cut how many lines are missing. The
  full output stays recoverable.
- Results of any command lose lines that say nothing new: lines that only
  report a passing test, a line printed three or more times in a row, and the
  job, step and time that `gh run view --log` repeats on every line. Failures,
  skips and summaries stay.
- Output that was shortened is not read again at every later step of the
  session. Ork Meter now counts that for each step. Recent Codex versions no
  longer record what the earlier count relied on, so it showed zero. The first
  session after the update counts the savings already recorded on your computer
  again, once.

Update as for 0.1.12, then restart Codex sessions that were already open. The
0.1.14 hook approval still holds.

**0.2.1 improves reporting for long commands and shortened output.**

- A long build or test can save several polling turns. The plugin estimates
  those turns from the wait and uses the session's earlier polls to estimate
  additional input and output tokens when available.
- Shortened results keep their exit status and recovery reference. Later
  calls can reuse a preview even when Codex sends only the newest input.
- `ork-codex capture status` shows savings rows still awaiting full
  acknowledgement. The receiver retries estimates after a helper upgrade.

These are estimates. The model may have behaved differently without the
plugin. Restart existing Codex sessions after updating to use the new relay.

## Support

<https://orkmeter.com/support>. Security reports: [SECURITY.md](SECURITY.md).
Licence: [LICENSE](LICENSE). Third-party components:
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
