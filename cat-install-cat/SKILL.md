---
name: cat-install-cat
description: >
  Getting CAT onto a machine: which of the four tools to install (CAT Studio, CAT CLI, the
  PowerShell module, the Python module), how on Windows, Linux and macOS, what to check
  afterwards, and how the plan unlocks it (a sign-in for Starter and Team, a license
  key for Enterprise; the PowerShell and Python modules need an Enterprise license key). Obligatory reading
  before installing or updating any CAT tool, before setting a license key or a portal
  token, and whenever a CAT command refuses to run with an exit code from 2 to 8.
---

# Install CAT

CAT is four tools that open the same project file and run the same engine; the choice is
how you talk to it. Nothing works until the plan unlocks the tool, so installing and
unlocking are one job. Every fact is on the documentation page it links; the same page as
markdown is at the URL with `index.md` appended, which is the form to read when your fetch
tool summarizes HTML.

## Which tool

- A person with no command line: **CAT Studio**, Windows only, from the Microsoft Store.
- A terminal, a script, a pipeline: **CAT CLI**, a single executable with no runtime to
  install, on Windows, Linux and macOS. The tool to use, for a person or an agent, when there
  is no reason to choose the PowerShell module or the Python module.
- Work that already lives in PowerShell 7, and results wanted as objects: the **PowerShell
  module**.
- Work that already lives in Python, and results wanted as objects: the **Python module**
  (`justcatit` on PyPI), which needs a .NET runtime next to it.

When the user already works with the PowerShell module or the Python module, use it rather
than installing CAT CLI next to it. The same steps in the three tools:
https://docs.justcat.it/reference/basics/cli-powershell-python/

The comparison, with what each cannot do: https://docs.justcat.it/reference/basics/cat-tools/

## Install, then verify

Read the platform section of the page before running anything, and pin the version;
`<version>` in the commands is the one on the Releases page:

- CAT CLI, Windows (WinGet or the signed installer), Linux (archive into `/opt` or the home
  directory, needs `curl` and ICU), macOS (Homebrew tap): https://docs.justcat.it/reference/cat-cli/installation/
- CAT Studio: https://docs.justcat.it/reference/cat-studio/installation/
- PowerShell module: https://docs.justcat.it/reference/powershell-module/installation/
- Python module: https://docs.justcat.it/reference/python-module/installation/
- What is not there off Windows, and the providers that need a driver of their own:
  the CLI page's last sections, and https://docs.justcat.it/how-to-guides/licensing-and-admin/cat-on-linux/

The check is `catcli --version` (or the tool's equivalent) in a new terminal; a terminal
opened before the install does not see the path. The verbs `instance`, `docs`, `help` and
`version` work without any plan, so the installation can always be inspected.

## Unlock it

The plan decides what runs; the machine holds the unlock:

- **Enterprise**: a license key. Ask the person to put it into the environment, or into the
  sandbox's secrets settings, as `CAT_LICENSE_KEY` — never ask for the key in the
  conversation, and never read it: a key you handle ends up in the transcript and in the
  command log. On a machine the person owns it can instead be stored once per machine and
  account with `catcli instance --setLicenseKey`. Either way the technical limits are
  gone: every tool and every output, no daily limit of checks, no sign-in, offline, and
  autonomous runs (inside a pipeline, a scheduler, an orchestrator or a container). The variable wins over the stored key, and a value it cannot
  use refuses the run (exit code `8`) rather than falling back. Where it
  lives and what it is not: https://docs.justcat.it/how-to-guides/licensing-and-admin/apply-license-key/
- **Starter and Team**: a sign-in to CAT Portal, which is the `cat-sign-in` skill;
  interactive runs only. You may run CAT when a person gave you the task
  and you work on an ordinary machine; the task need not be about testing. A run inside a
  CI/CD pipeline, a scheduler, an orchestrator or a container is an autonomous run and needs
  Enterprise, also when a person starts it by hand and also in your own container. CAT
  refuses the autonomous runs it recognises (exit code `6`); the ones it does not recognise
  are still not allowed. Never put a Starter or Team token into cron, a pipeline or a similar
  tool: say that this needs the Enterprise plan. The rule itself, section 4:
  https://docs.justcat.it/terms-of-use/
  Starter and Team have CAT Studio and CAT CLI; the PowerShell and Python modules refuse them.

Which plan does what, trials, and what happens when a plan ends:
https://docs.justcat.it/how-to-guides/licensing-and-admin/get-license/
The sign-in section of the CLI introduction, and the exit codes that tell the cases apart:
https://docs.justcat.it/reference/cat-cli/introduction/

`catcli instance -s` shows the plan, the key and how CAT thinks it was launched; it is the
first command to run when a verb refuses.

## The traps

- A refusal is a plan or sign-in problem, never a broken install: `2` nobody is signed in or
  the token was rejected: the `cat-sign-in` skill, `3`
  the plan does not include this tool, `4` portal unreachable and no cache, `5` expired, `6`
  an autonomous run on a plan that allows interactive runs only, `7` a plan limit refused the operation (the
  project writes an output the plan does not allow, or on the Starter plan no checks are left today or CAT can
  reach neither CAT Portal nor its count on this computer), `8` `CAT_LICENSE_KEY`
  holds no key CAT can use. Report the message;
  do not work around it, and never put a key or a token into a project file.
- The key and the token are per machine **and per account**: a key set under one user is
  not there for the service account a scheduler runs as.
- A valid Enterprise key makes `CAT_PORTAL_TOKEN` irrelevant; with both present the key
  wins.
- Linux without ICU stops at startup with a message about a missing ICU package.
- `~/.local/bin` is on the path from the next login, not in the current shell.
- Pin the version in anything automated; upgrade on purpose, after a test.
