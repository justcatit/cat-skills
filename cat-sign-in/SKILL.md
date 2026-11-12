---
name: cat-sign-in
description: >
  Signing a person in to CAT CLI with a code from their inbox, and checking that CAT can run.
  Obligatory reading before the first catcli command of a task on a machine, whenever a CAT
  CLI command ends with exit code 2 or says nobody is signed in or a token was rejected, and
  when the person asks to sign in to or out of CAT or who is signed in. CAT CLI on the
  Starter and Team plans only: not with an Enterprise license key (that is cat-install-cat),
  never for the PowerShell or Python module, and not for a pipeline, a scheduler or a
  container (that is cat-run-in-pipeline).
---

# Sign in to CAT CLI

This is about CAT CLI. A person who works with the PowerShell or Python module needs a
license key and never a sign-in; do not install CAT CLI in order to sign in. Every fact is
on the documentation page it links; the same page as markdown is at the URL with `index.md`
appended.

## Critical rules

- Never call CAT Portal yourself, never read `.catportaltoken`, and never ask for a token or
  a license key in the conversation.
- Ask for the email only, never for a user name. Send nothing before the person confirmed
  the address.
- Never decide for the person that a lower plan will do.

## Check first

1. Run `catcli instance -s`. A valid Enterprise license key ends the check: nothing below
   applies, carry on with the task.
2. A license key that is there but not `Valid` (expired, or unusable): stop and tell the
   person, in this order. The key ran out on the date `instance -s` shows. To stay on
   Enterprise they set the renewed key themselves with `catcli instance --setLicenseKey`,
   never through the conversation; how to renew:
   https://docs.justcat.it/how-to-guides/licensing-and-admin/get-license/
   Or they can continue on Starter or Team by signing in, which changes what CAT may do:
   https://docs.justcat.it/how-to-guides/licensing-and-admin/get-license/#when-a-plan-ends
   Start the sign-in below only after the person chose it.
3. Otherwise run `catcli signin --status`. Exit code `0`: carry on. Exit code `2`: read the
   message, it says which of the cases below it is. `0` says who is signed in, not that
   every command will run; a later refusal has its own message.
4. `catcli signin` is in CAT CLI 3.2.1 and later. When `signin` is not a recognized verb
   (exit code `1`), the CLI is older: offer to update it (`cat-install-cat`). Until then
   the only sign-in is a personal access token the person sets as `CAT_PORTAL_TOKEN`
   themselves:
   https://docs.justcat.it/reference/cat-cli/introduction/#sign-in-plans-and-the-license-key

## The cases of exit code 2

- **Nobody is signed in.** Ask the person, in one of the two forms below, then sign in.
- **An expired sign-in names an email.** Say "I need to sign you in again as …" with that
  email, then sign in with it.
- **The token in `CAT_PORTAL_TOKEN` was rejected.** Do not start a sign-in: it is refused
  while the variable is set. Tell the person to set a valid token there or to remove the
  variable.

## The question to the person

When you found an email (in git):

> To continue, I need to sign you in to CAT Portal. If you have no account yet, one is
> created for this email: … By continuing you accept the terms of use
> (https://docs.justcat.it/terms-of-use) and the privacy policy
> (https://docs.justcat.it/privacy-policy). You'll get an email with a code I'll need to
> finish.

When you found none:

> To continue, I need to sign you in to CAT Portal. Which email should I use? If you have no
> account yet, one is created for it. By continuing you accept the terms of use
> (https://docs.justcat.it/terms-of-use) and the privacy policy
> (https://docs.justcat.it/privacy-policy). You'll get an email with a code I'll need to
> finish.

## Sign in

1. `catcli signin --email <the confirmed email>`.
2. Pass on that a code was sent and that using it accepts the terms; ask for the code.
3. `catcli signin --email <the same email> --code <the code>`.

- Exit code `13`: ask the person to check the code and try again; if it keeps failing,
  start over with `catcli signin --email`.
- Exit code `14`: stop and pass on the message as printed.

The forms, every message and exit code: https://docs.justcat.it/reference/cat-cli/signin/

## Other situations

- A sandbox that starts fresh each session keeps no sign-in: ask the person to put a
  personal access token into the sandbox's secrets as `CAT_PORTAL_TOKEN`.
- The person asks to be signed out: `catcli signout`.
  https://docs.justcat.it/reference/cat-cli/signout/
- How the sign-in, the token variable and the license key fit together:
  https://docs.justcat.it/reference/cat-cli/introduction/#sign-in-plans-and-the-license-key

## Related skills

- Installing CAT, or an Enterprise license key: `cat-install-cat`.
- A pipeline, a scheduler or a container: `cat-run-in-pipeline`.
