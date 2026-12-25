# Report data format

One object replaces `__DATA__` in the template: `{ "report": { … }, "facts": { … } }`. `report` holds your conclusions, `facts` the numbers and details from the hosting service. For some languages `labels` is added, see "Language".

## Conclusions: `report`

Plain text without HTML or Markdown, except that names of files, functions and values in `backticks` are shown as code. Use them only in explanations, not in titles and short phrases. People read the report to understand how the system works and what it can do. It is a presentation: every point is split into short parts, with no solid paragraphs. The number in brackets is the maximum text length in characters: the page is designed for it. All texts are in the user's language.

```json
{
  "lang": "en",
  "mode": "full",
  "headline": "What the product is, in one phrase; if the project is discontinued, say so (170)",
  "license": "AGPL-3.0-only",
  "downloads": { "kind": "downloads | installs", "count": 12345, "period": "per month (40)", "channel": "Docker Hub (30)", "url": "https://… where this number is shown" },
  "about": {
    "problem":  "What is inconvenient or impossible without this project (160)",
    "solution": "<Name> is a … that …: what it is and how it removes the problem (160)",
    "result":   "What changes for the person (160)",
    "usage": [
      { "icon": "pen", "text": "Step (45)", "note": "What happens (70)" },
      { "icon": "play", "tag": "optional mark (25)", "text": "…", "note": "…", "back": { "to": 1, "text": "When we go back (45)" } }
    ]
  },
  "features": [{ "icon": "flow", "text": "Main feature (60)", "note": "What it gives a person (110)" }],
  "fit": {
    "yes": ["Continues the phrase “It suits you if”: you already work with… (110)"],
    "no":  ["Continues the phrase “It does not suit you if”: you need…"]
  },
  "trial": ["A step of a safe trial, in the imperative (160)"],
  "strengths":  [{ "text": "Main strength in plain words (90)", "note": "What it means for a person (110)", "direction": "docs", "finding": "the exact text of that point in directions" },
                 { "text": "…", "note": "…", "icon": "flow", "how": "How it works (260)", "evidence": [{ "path": "README.md", "lines": "10-24" }] }],
  "weaknesses": [{ "text": "Main weakness", "note": "What it threatens or what to do about it", "direction": "tests", "finding": "…" }],
  "safety": {
    "checks": [{ "id": "autorun", "result": "clean | attention | danger | unknown", "note": "What exactly was found here (110)", "finding": "text of the weakness" }]
  },
  "trust": {
    "makers": { "kind": "person | team | company | community | unknown", "text": "Who they are, how long on the service, what they made before (260)", "links": [{ "title": "Profile (40)", "url": "https://…" }] },
    "popularity": { "state": "natural | early | doubtful", "note": "Why (200)" },
    "ask": [{ "title": "Issues (40)", "url": "https://…" }],
    "signals": [{ "text": "Sign (40)", "value": "What is visible (60)", "verdict": "Conclusion (30)", "mark": "good | unclear | bad", "note": "What it means (130)", "url": "https://…" }]
  },
  "upkeep": {
    "state": "growing | steady | fading | abandoned | finished | unknown",
    "expect": [{ "text": "Situation (60)", "answer": "What to expect (35)", "mark": "good | unclear | bad", "note": "Why (120)" }],
    "plans": { "text": "What the authors promise next (220)", "path": "ROADMAP.md" }
  },
  "terms": {
    "kind": "open | copyleft | limited | none",
    "path": "LICENSE",
    "paid": { "mark": "no | yes | unknown", "note": "What is paid (40)", "url": "https://…" },
    "uses": [{ "text": "What a person wants to do (60)", "mark": "yes | condition | no | unknown", "note": "Condition or reason (120)" }],
    "included": [{ "name": "Whose it is (40)", "license": "MIT", "note": "What was taken and whether it changes the terms (140)", "path": "NOTICES.md" }]
  },
  "reliance": {
    "direct": { "count": 5, "path": "package.json" },
    "vulnerabilities": { "status": "none | found | unknown", "count": 2, "url": "https://…", "note": "What was checked and whether it affects the user (260)" },
    "pillars": [{ "name": "Pillar (30)", "parts": ["package name"], "role": "What it is for (80)", "impact": "critical | notable | easy", "note": "What happens without it and why (110)", "url": "https://…" }]
  },
  "documentation": {
    "languages": "English, German (60)",
    "site": "https://…",
    "visuals": "Interface screenshots (60)",
    "topics": [{ "text": "How to install (50)", "mark": "yes | partly | no", "note": "What is missing (80)", "pages": [{ "title": "Installation (40)", "path": "docs/install.md" }] }],
    "freshness": "What was compared with the project and whether it matched (220)"
  },
  "delivery": {
    "channels": { "text": "Where it is published (40)", "url": "https://…" },
    "notes": { "mark": "yes | partly | no", "url": "https://…" },
    "build": { "mark": "yes | partly | no", "path": "CONTRIBUTING.md" },
    "steps": [{ "text": "Step (40)", "mode": "auto | manual | none | unknown", "icon": "pen", "note": "How it happens (80)" }]
  },
  "testing": {
    "kinds": [{ "text": "Kind of tests (40)", "note": "What they check (110)" }],
    "scope": "Which main features are covered and which are not (300)",
    "results": { "passed": 1240, "failed": 0, "url": "https://…" },
    "coverage": { "percent": 87, "url": "https://…" }
  },
  "architecture": {
    "summary": "How it works and what it rests on (300)",
    "parts": [
      { "id": "core", "row": 1, "icon": "flow", "name": "Clear name (32)", "role": "What it is for, in one phrase (80)", "details": "More: what it does, what is important to know (300)", "path": "src/core" },
      { "id": "host", "row": 2, "icon": "box", "name": "…", "role": "…", "details": "…", "external": true }
    ],
    "links": [{ "from": "core", "to": "host", "text": "verb (24)" }],
    "decisions": [{ "text": "The authors' decision (80)", "effect": "What follows from it, good and bad (170)" }]
  },
  "directions": [{
    "id": "design",
    "grade": "good | issues | bad | unverified",
    "summary": "The conclusion and what it means for the user, 1-3 sentences (260)",
    "strengths":  [{
      "text": "The point in one phrase (110)",
      "how": "How it is done (260)",
      "impact": "What it gives (200)",
      "evidence": [{ "path": "src/main.ts" }]
    }],
    "weaknesses": [{
      "text": "The problem in one phrase, without a colon (80)",
      "why": "why it is so, continues the title after a colon (130)",
      "severity": "high | medium | low",
      "how": "How it works, in plain words (260)",
      "when": "Under which conditions it shows (170)",
      "impact": "What the user will see or lose (200)",
      "fix": "Possible solution, neutral (200)",
      "workaround": "Optional: how to get around it right now (170)",
      "inferred": true,
      "evidence": [{ "check": "The file list has no test files" }]
    }],
    "unverified": ["Something important that could not be found out; usually empty"]
  }],
  "notApplicable": [{ "id": "tests", "why": "Why it does not apply to this repository (120)" }],
  "alternatives": {
    "name": "What the audited product is called (30)",
    "summary": "The main difference from the alternatives, 1-3 sentences (260)",
    "projects": [{
      "name": "Alternative (30)", "url": "https://…", "stars": 1234, "about": "What it is (70)",
      "choose": "Continues the phrase “Better choice if”: … (150)",
      "evidence": [{ "url": "https://…", "title": "The alternative's documentation" }]
    }],
    "features": [
      { "text": "Feature (50)", "cells": ["yes", "partly: what is missing (45)"] },
      { "text": "…", "cells": ["no", "yes"] }
    ]
  },
  "scope": { "checked": "What was viewed, in one phrase (170)", "skipped": "What was left out, in one phrase (170)" }
}
```

- Evidence has exactly one of these fields: `path` (a file of the audited commit, with `lines` if needed), `url` with `title`, or `check` - what was checked and with what result. For details from `facts` use `check`.
- Main strengths and weaknesses: up to 5 of each, without jargon: what matters to the user, not what is most complex in the code. A danger to the user is a weakness too. A click opens an explanation under the point. If the point is already covered in a direction, give `direction` and `finding`: the explanation is taken from there. If it is about features or working conditions and belongs to no direction, give `icon`, `how` and `evidence`.
- `scope` - two short phrases at the bottom of the "Strengths and weaknesses" page, without the number of files read, error codes or tool names.
- A direction has up to 4 strengths and 6 weaknesses.
- `alternatives` becomes a comparison table: up to 5 projects, 5-12 features. In `cells` the first cell is the audited project, then the alternatives in the order of `projects`. Values: `yes`, `partly`, `no` (not found in the documentation), `unknown` (the documentation was not enough); a short note may follow after a colon, and `partly` requires it. The values themselves stay in English, the note is in the user's language. `stars` - the number of stars on the hosting service, if any. No alternatives - leave `projects` and `features` empty and say in `summary` what you searched for.
- Do not repeat one thought in `text`, `how`, `when` and `impact`: each field answers its own question. If it does not fit, remove what is secondary instead of abbreviating words.
- `license` - the actual license according to the license file, in short, even if the service did not recognise it. If there is none, say "no license" in the user's language.
- `downloads` - optional: downloads through the main distribution channel. `kind` - what the source counts: `downloads` or `installs`. `count` is the number from the source, not rounded or recalculated; `period` says what it covers: "per month", "all time", "of the latest release"; omit it if the source does not say. No public counter - omit the field; write zero only if the counter itself shows it.
- There is no overall decision ("take it", "avoid it", "be careful") anywhere: we do not know why the reader came. The cover holds only facts about the project.
- `about` - the "Purpose" page: three blocks and a usage chart. Do not promise what the code and documentation do not show: you have not run the project.
- `about.usage` becomes a flow chart: 3-5 steps in order, or an empty array if there is no order of actions. `tag` - an optional mark on the card; equal marks get one colour, no more than three different ones. `back` - an optional arrow back if the work really goes in a circle; no more than one. `icon`: any from `features` or pen, play, check, flag, box, download.
- `notApplicable` - directions with nothing to check in this repository. `security`, `license` and `maintenance` are always checked.
- `architecture` becomes an interactive diagram. `row` - the row from top to bottom, 1-4, up to 4 parts per row, ordered as in the array. At the top is what a person deals with, at the bottom what everything rests on. `external: true` - a part outside the repository, it has no `path`. Arrows join only adjacent rows or neighbours in a row, up to 12; there may be none. `id` is in Latin letters. `icon` as in `about.usage`.
- `safety` is required in both modes: 4-8 checks, `id` - autorun, remote, sending, secrets, hidden, agent, rights, honesty. `attention` and `danger` require `finding` - the `text` of a weakness from `security`, the tile leads to it; if it is in another direction, add `direction`. `clean` and `unknown` do not have these fields.
- `trust` is required if there is a `community` direction. `makers.links` has 1-4 links, `ask` 0-4, `signals` 3-6. `mark` sets the colour of the conclusion. `url` of a sign is optional.
- `upkeep` is required in both modes, 3-5 situations. `mark` sets the colour of the answer: `good` - can be counted on, `unclear` - unknown, `bad` - should not be counted on. `plans` is optional and has `path` or `url`.
- `terms` is required in both modes. `kind`: `open` - almost no conditions (MIT, Apache, BSD), `copyleft` - changed versions stay under the same terms (GPL, MPL, OFL, CC BY-SA), `limited` - some kinds of use are forbidden, `none` - no license. Only `none` needs no `path`. `uses` has 3-7 rows; `note` is required for everything except `yes`. `included` - up to 6 third-party parts, each with `path` or `url`; none - an empty array.
- `reliance` is required if there is a `dependencies` direction. `direct` - the number of direct dependencies needed at run time, without development tools; `path` - the file that lists them. `parts` of a pillar - which of these dependencies belong to it, up to 8 names; each name in one pillar only. If a pillar is not connected as a package, such as a platform or service, leave `parts` empty. Dependencies missing from the table are shown as a number with a link to the file; if there are only a few, distribute them all among the pillars. No dependency list - omit `direct` and `vulnerabilities`. `count` only with `found`. `url` is optional.
- `documentation` is required if there is a `docs` direction. `topics` - 3-8 questions; `pages` - 1-3 pages with the answer, each with `path` or `url`, and an empty array for `no`. `note` is required for `partly`. `site` and `visuals` only if they exist. No documentation - an empty `topics`, the summary is then not shown.
- `delivery` is required if there is a `delivery` direction. `steps` becomes a diagram: 2-5 steps in order, `icon` as in `about.usage`. `notes` - whether releases have descriptions of changes, `build` - whether one can build it by following instructions; both have `url` or `path`, except for `no`. Nothing to build - omit `build`. The page takes the latest version and its date from `facts`. The project is not released anywhere - an empty `steps`, the summary is then not shown.
- `testing` is required if there is a `tests` direction: `kinds` - up to 6 kinds of tests, `scope` - an overall estimate. No tests - an empty `kinds` without `scope`, the summary is then not shown. `results` and `coverage` are optional: only public data with a link to where it comes from.
- `features` - 3-6 main features of the system, preferably 6 or 3: they stand three in a row. Only what the code or documentation confirms, not slogans. Choose `icon` by meaning: flow, people, chip, agent, history, plug, data, shield, speed, screen, code, docs, search, cloud, tool.
- `fit` - 1-5 conditions each about the reader's task and circumstances that they can check for themselves, not a retelling of strengths and weaknesses. `trial` - 3-5 steps for this project; an empty array if it must not be tried.
- `inferred: true` - the point follows from the code but was not observed in practice. Otherwise omit the field.
- In `quick` mode the fields `alternatives`, `architecture`, `delivery`, `documentation`, `reliance`, `testing` and `trust` are not needed, and `how`, `when` and `impact` are optional.

## Language

`report.lang` is the tag of the user's language: `en`, `ru`, `de`, `pt-BR`. The page formats dates and numbers by it.

The template has ready-made page labels for `en` and `ru`. For any other language add your translation next to `report` and `facts`: `"labels": { … }`. Take the `"en"` object from the `<script type="application/json" id="labels">` block of the template (read only that block), keep all keys and symbols such as `✓` and translate the values.

## Facts: `facts`

```json
{
  "collectedAt": "2026-01-31T12:00:00Z",
  "repo": { "name": "owner/repo", "url": "https://github.com/owner/repo", "commit": "full SHA", "commitDate": "…", "createdAt": "…", "archived": false },
  "links": {
    "file": "https://github.com/owner/repo/blob/<SHA>/{path}",
    "folder": "https://github.com/owner/repo/tree/<SHA>/{path}",
    "lines": "?plain=1#L{from}-L{to}",
    "issues": "https://github.com/owner/repo/issues",
    "pulls": "https://github.com/owner/repo/pulls",
    "releases": "https://github.com/owner/repo/releases",
    "commits": "https://github.com/owner/repo/commits/<SHA>",
    "forks": "https://github.com/owner/repo/forks",
    "checks": "https://github.com/owner/repo/commit/<SHA>/checks"
  },
  "popularity": { "stars": 1234, "forks": 56 },
  "languages": { "TypeScript": 120000, "CSS": 8000 },
  "activity": { "commitsTotal": 320 },
  "releases": { "total": 12, "latest": [{ "tagName": "v1.2.0", "publishedAt": "…", "isPrerelease": false }] },
  "weekly": { "firstWeek": "2025-02-02", "commits": [3, 0, 7], "stars": [1, 4, 2], "releases": [{ "tag": "v1.2.0", "date": "2026-01-20" }] },
  "milestones": [{ "title": "v1.3", "dueOn": null, "progress": 40, "url": "https://…" }],
  "issues": { "open": 10, "closed": 90, "openPRs": 2, "mergedPRs": 40, "recentSample": 30, "answeredInSample": 21, "medianDaysToFirstReply": 1.5 },
  "people": { "contributorsListed": 14, "listIsPartial": false, "topShare": [{ "login": "name", "share": "62%" }], "last100Commits": [{ "who": "name", "count": 70 }] },
  "ci": { "checksOnCommit": 8, "outcomes": { "success": 8 } },
  "files": { "total": 210, "testFiles": 34, "lockfiles": ["package-lock.json"], "automation": [".github/dependabot.yml"] }
}
```

- Required: `collectedAt`, `repo` (except `archived`), and `file` and `folder` in `links`. Dates are in ISO 8601.
- `links` - page addresses on the service that hosts the repository. The example shows GitHub; other services have their own form. Put the real SHA into the addresses and leave `{path}`, `{from}` and `{to}` as they are: the page fills them in. Open one resulting file address to make sure the form is right. Omit what the service does not have.
- What you could not find out, do not write: omit the field or the whole block, and the page will show "no data" or remove the tile. Zero means a checked zero. Do not estimate by eye or invent.
- Within a block you do give, fill in every field. Exceptions: `popularity` may have only one field, `files` needs only `total`, `medianDaysToFirstReply` and `dueOn` may be `null`, and `weekly` may have only `commits` or only `stars` if the service does not provide the other.
- `files`: count `testFiles` from the list of paths; `lockfiles` - files with exact dependency versions of the product itself, not of its tests, examples or website, `automation` - settings of automatic updates such as Dependabot or Renovate; none found - empty arrays. If the file list came incomplete, omit `files`. There is no need to count lines of code.
- `languages` - the languages of the repository with their sizes or shares, as the service gives them. Services usually count only code. If the repository consists mainly of texts or data, take the sizes from the file list instead and include those files, for example Markdown, without images and other binary files.
- `releases.latest` - up to 6 latest, newest first. If one repository releases several packages, count only the main one in `total`, `latest` and `weekly.releases`, and write the version without the package name: `v1.2.0`, not `package-v1.2.0`.
- `weekly` - a chart for the last year, or since creation for a young project. Weeks run without gaps from the Sunday `firstWeek` to the current one; `commits` and `stars` have one number per week and equal length. `releases` - releases during this time without pre-releases: the usual interval between releases is calculated from them. Collect both lines. For stars look for a ready-made history on the service: GitHub gives new stars per week at `/repos/{owner}/{repo}/stargazers/history?page=1` (30 weeks per page, newest first, `week` is the Sunday in Unix seconds, `total` the number for that week), so a year takes two requests. Do not page through the list of everyone who starred the repository and do not restore the history from the total. If a line cannot be obtained in a few requests, omit it and say so with the reason in the chat reply; if neither can, omit the whole block.
- `milestones` - open milestones, the nearest due date first.
- `issues`: `recentSample` - how many recent issues were viewed (up to 30), `answeredInSample` - how many of them got a reply from a project member; if the service does not mark members, from anyone except their author and bots, `medianDaysToFirstReply` - the median number of days to such a reply. `open` and `closed` count issues only: some APIs, including GitHub's, mix change requests in. `openPRs` and `mergedPRs` are change requests, whatever the service calls them.
- `people` - without bots. `topShare` - up to 5 people with their share of commits, `listIsPartial` - the contributor list is incomplete. `last100Commits` - authors of the last 100 commits, not counting merges.
- `ci` - results of automatic checks on this commit. Name failed ones `failure`. No checks - `checksOnCommit` `0` and an empty `outcomes`.
