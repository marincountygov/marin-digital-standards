# Dependency policy

Approved 2026-12-11.

Marin's digital products use as little outside code as they can. Every dependency is approved before it is used, has an owner, and is removed when it is no longer needed.

## Who this applies to

Everyone who changes a MarinOS repository: staff, contractors and automated tools. It covers apps, shared repositories and the app template. A prototype is not covered until the day it becomes an app. Everything in it is then reviewed like a new request.

## What counts as a dependency

| Type | What it is | Examples |
|---|---|---|
| Visitor | Outside code, fonts or services that reach a visitor's browser | A chart library, a font, a data service the page calls |
| Build | Code or services that help make what we publish | A feed parser, a GitHub Action, a data API |
| Test | Tools that only check our work | A browser test tool, an accessibility scanner |

These also count:

- Code copied from another project into ours, even one file or one function.
- A package that another package brings with it.
- A new major version of something already approved.
- A new use of something already approved, such as moving a test tool into an app.

These do not count: our own shared code (App Shell, Marin UI, marin-data), what browsers, Node and Python include, and ordinary links to other sites.

## The rule

No dependency goes into a repository until it is on the approved list. Adding it first and asking later is not allowed, including in a trial that will be merged.

The approved list is `marin-digital-standards/security/approved-dependencies.json`. It is the only place approval is recorded, so an app cannot approve itself.

For how fonts, styles and scripts are served to visitors, see `product-design/runtime-dependencies.md`. That rule says where an approved file must live. This one says whether we may use it at all.

## Step 1: Try to do without

Stop at the first answer that works:

1. Can we leave the feature out, or make it simpler?
2. Does the browser, Node or Python already do this?
3. Does App Shell, Marin UI or another Marin app already do this?
4. Is something on the approved list able to do this?
5. Could we write and test it ourselves in about a day, and would it be as safe and accessible?

Do not write our own version of encryption, or of a parser for complex files from people we do not know. A well-kept library is safer.

## Step 2: Check for a hard stop

Any "yes" means the request is declined:

1. Does it have a known security flaw that affects our use, with no fix?
2. Is it abandoned, or has its maker stopped giving security fixes?
3. Is its license missing, or does it conflict with how we publish our code?
4. Does it send visitor data to someone else without a documented, approved reason?
5. Does it load code live from another site into our pages?
6. Does it need a weaker content security policy, such as `unsafe-eval` or `unsafe-inline`?
7. Does it create a keyboard, screen reader, contrast or zoom barrier we cannot fix?
8. Is there no way to get it from its official source and confirm the file is genuine?

Map images from a named host are not live code. They follow `product-design/maps.md`, and the host still goes on the approved list.

## Step 3: Answer the review questions

| Area | Question | A good answer |
|---|---|---|
| Need | What can people not do without it? | One plain sentence about a real task |
| Fit | How much of it will we use? | Most of it, not one function |
| Security | What data does it touch? What flaws has it had, and how fast were they fixed? | Little or no personal data. Fixes within weeks |
| Upkeep | Who maintains it? When was the last release? | More than one person, and active in the last year |
| Chain | How many other packages does it bring? | None for visitor code. Few, and all listed, for the rest |
| Accessibility | Was it tested with a keyboard, a screen reader, 200% text and an automated scan? | Yes, in our page, with results attached |
| Speed | How many KB does it add? Does it load only when used? | Small, and loaded on use. PageSpeed scores do not drop |
| Privacy | Does it contact another server or store anything? | No |
| License | What is the license? | MIT, ISC, BSD or Apache 2.0. SIL OFL for fonts. Anything else needs a closer look |
| Exit | How would we remove it? | It sits behind one file of ours, so a swap touches one place |

## Step 4: Decide

| Type | What approval needs |
|---|---|
| Visitor | All ten answers, no hard stops, and a working test in our page |
| Build | All answers except accessibility and speed. Say which secrets it can reach |
| Test | Need, security, upkeep, chain, license and exit |

The platform owner decides. There are three results:

- **Approved:** it goes on the list, for the named version and use only.
- **Approved until a date:** used when a better answer is coming. The check fails after that date.
- **Declined:** the reason is recorded, so the same request is not worked through twice.

When the answers are close, the answer is no.

## Request form

```text
Name and version:
Official source:
Type (visitor, build or test):
Repository and feature:
What people cannot do without it:
What we tried instead, and why it did not work:
Hard stops (list any, or "none"):
Answers to the review questions:
Size added, and when it loads:
Other packages it brings:
Owner:
How we would remove it:
```

## How to send a request

1. Fill in the form.
2. Open a pull request here that adds one entry to `approved-dependencies.json`, with the filled-in form as its description.
3. The platform owner approves by merging it, or closes it and says why.
4. Then add the dependency to the app.

Each entry holds:

| Field | What it says |
|---|---|
| `name`, `version`, `kind` | What it is. `kind` is file, npm, pypi, action, container, repository, runtime, system, host or service |
| `type` | visitor, build or test |
| `repos`, `use` | Where it may be used, and for what. `["*"]` is every repository |
| `source`, `license`, `owner`, `reason` | The answers from the review |
| `approved`, `review` | The date it was approved, and the next yearly review |
| `ends` | For a temporary approval: the last day it passes |
| `sha256`, `integrity` or `commit` | How the check knows the file is genuine |
| `brings` | Packages that come with it |
| `hosts`, `directives` | For an outside host: its address, and what a page may use it for |
| `advisories` | For a library file: its package, such as `{"ecosystem": "npm", "package": "xlsx"}`, so the weekly check can look it up. Add `version` when the file's version is not the package's |
| `acceptedAdvisories` | A published flaw that does not affect us: its `id`, the `reason`, and an `until` date. After that date the weekly check lists it again |

`firstParty` at the end of the list names files that look like outside code but are ours.

## How it is checked

`marin-app-shell/scripts/audit-dependencies.py` compares a repository with the list. Each repository runs it on GitHub from `.github/workflows/shared-checks.yml`, and on your machine from `scripts/check.sh`. To run it by hand:

```sh
python3 marin-app-shell/scripts/audit-dependencies.py marin-magic
```

It finds library files, fonts, packages, imports, install commands, GitHub Actions, containers and outside hosts. It cannot recognize a short piece of copied code or see what a data job downloads, so reviewers still look for those.

Every week, marin-os runs two more checks in its Weekly dependency check job. A failed run is the alert.

- The sweep copies every repository, except marin-budget for now, and runs the same audit on each, so anything that got past a repository's own checks still turns up.
- The advisory check looks up every npm and pypi package, every package one brings, every GitHub Action, and every library file with `advisories` in GitHub's advisory database. It lists each published flaw at the approved version, with the version that fixes it.

To run the advisory check by hand:

```sh
python3 marin-app-shell/scripts/check-advisories.py
```

## After approval

- Pin the exact version. Never use "latest" or a range. Pin a GitHub Action to its exact commit.
- The one exception is a Linux system tool used only in tests, such as a PDF reader. It is approved by name, because its version comes with the test machine.
- Keep the file in our repository, unchanged, with its license and checksum.
- Add it to the app's `THIRD_PARTY_NOTICES.md`.
- Load it only when its feature is used.
- Use one version of a library across all apps.

## Upkeep

| When | What happens |
|---|---|
| Every pull request | The check compares the repository with the approved list |
| Every week | The Weekly dependency check job in marin-os sweeps every repository and compares the list with published security flaws |
| A serious flaw that affects us | Fix, remove or turn off the feature within 7 days |
| Any other flaw that affects us | Fix within 30 days |
| A normal new release | Wait 14 days before taking it, in case it has problems. Security fixes do not wait |
| Once a year | The owner confirms each one is still needed, or removes it |

## Urgent exceptions

Only to fix a security problem or an app that is down. The platform owner approves it in writing. It goes on the list with an end date no more than 14 days away, and gets a full review before then.

## Examples

| Request | Result | Why |
|---|---|---|
| A sample-data library for five kinds of made-up values | Declined | 786 KB, no longer maintained, and a short list of our own does the job |
| A library for one SHA-256 hash | Declined | Browsers include it |
| A chart library used by six apps | Approved until a date, then removed (2026-12-15) | One shared copy with no extra packages, while the apps moved to our own charts in the App Shell. Each app came off the list as it moved, and the entry went when the last one did. The App Shell's `audit-charts.py` keeps chart libraries out |
| An accessibility scanner | Approved, test | Never reaches visitors, and improves every app |
| A visit counter loaded live from another server | Approved until a date, then removed (2026-12-17) | Code could change with no review. It was allowed for a short time and then taken out of the one app that used it, so no app loads a live script from another server |
