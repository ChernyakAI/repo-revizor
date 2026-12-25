# Audit directions

Grades: `good`, `issues` - has some issues, `bad` - poor, `unverified` - not enough data. Missing data is `unverified`, not `bad`. Look for both strengths and weaknesses in each direction; if there are none of one kind, leave the list empty.

## First understand what you are looking at

A repository can hold anything: an application, a library, a plugin, a theme, a set of skills or templates, documentation, data, a teaching example. Determine this before grading, then speak in the terms of that subject.

- Do not force the shape of an application onto a repository. If it has no code, users, launch or stored data, do not look for them or invent them.
- The questions below are prompts, not a form. Take those that make sense and translate them to the subject: for a theme, "structure" is the palette and the files for different programs; for documentation, the sections and reading order.
- Put a direction with nothing to check in `notApplicable` with a reason. Do not give `bad` for lacking something the repository does not need. But if something is needed and missing, that is a weakness, not "not applicable".
- All examples here show the manner, not the expected content.

## Level of detail

The audit stays at the top level. After the report a person should understand what the repository offers, which large parts it consists of, how they are connected and what is good or bad about that for them. They can look into the details later.

- **Include:** the main things the repository offers, its large parts and their roles, the authors' key decisions and their consequences, what it depends on.
- **Leave out:** individual functions, small bugs, duplication, rare cases, style, numbers like "13 parameters".
- Test for every point: would it change someone's understanding of the repository or their decision to use it? If not, do not write it.
- Talk about parts and their properties, not functions and variables. File names belong only in evidence and in the list of parts.
- A point must still be specific. Bad: "the architecture is good". Good: "Data is stored in project files, so it works through Git without a server, but two people can run into a conflict".
- The exception is a serious threat to security or of data loss: name it even if it is one line of code.
- Mark a point that follows from the code but was not observed as `inferred`.
- Severity: `high` - prevents use or threatens data and security; `medium` - noticeably limits use or development; `low` - minor. Do not exaggerate. All weaknesses of the directions are gathered on the "What to keep in mind" page.
- The report is read both by people choosing a project and by authors looking for problems in their own. So always offer a possible solution in `fix`, and in `workaround` a way around the problem right now. It is an option, not an instruction: do not write "the author must" or "should". If there is no workaround, omit the field.
- Write `summary`, `how`, `when` and `impact` in plain words, without file or function names: those are in `evidence`. The reader should follow the explanation without opening the code. Bad: "`stateSchema` is declared strict". Good: "The plugin rejects a file if it finds an unknown field in it".
- Record every system-level finding, small ones included: do not drop them for brevity. A small finding is one with a small consequence for a person, not a detail of the code.
- On that page `why` comes right after the title and a colon: name the cause, the fact the problem follows from. Start it with a lowercase letter where the language allows, in plain words, without function names. Do not repeat the title or describe consequences, `impact` is for that. Bad: "No tests: the project is not tested". Good: "Everyone may get different versions of dependencies: exact versions are not recorded in the repository".
- The title of a weakness must be clear to someone who will not open the code: what is wrong for them, not what is inside. Bad: "No `lockfile` in `packages/core`". Good: "Everyone may get different versions of dependencies".

### Structure diagram

`architecture` is the main page for understanding: after a look at the diagram a person should be able to retell what everything consists of. These are parts by meaning, not a list of folders and not an internal step-by-step process.

- Take 2-9 large parts, usually 5-8. Merge small folders, mention auxiliary ones in `details` or leave them out. The name states the role: "Order intake", not `order-svc`.
- An arrow means a real connection visible in the contents. Label it with a verb from the first part to the second: "reads", "builds", "is part of". Show the main connections, not all. If the parts are independent, draw no arrows.
- Mark what lies outside the repository but is required for it to work.
- `decisions` - 2-4 decisions that shape everything else, and their cost. Do not write a decision without a consequence.

If something important for a conclusion could not be found out, put it in `unverified` of its direction in plain words: "Known vulnerabilities were not checked: the service did not provide the list of dependencies", not "HTTP 404".

## Product

**Purpose.** This is not a direction but a story in `about`, with no grade and no pros and cons: what problem people have, what this project is and how it removes the problem, what changes as a result, how it is used. Someone hearing about the project for the first time should understand why it exists.

- `problem` - people's difficulty, not the absence of this project. Bad: "There is no convenient migration tool". Good: "The database structure is changed by hand, and it drifts apart between developers". If the authors do not name the problem, derive it from the features and do not attribute extra claims to them.
- `solution` - start with what the thing is. Then say how it removes this particular problem.
- `result` - what the person ends up with. Not age, releases or a list of functions: those are on other pages.
- The three blocks read in a row as one line of reasoning: each difficulty in `problem` is answered by a means in `solution` and a change in `result`. Read it aloud: "It was like this, so they did that, and now it is like so". If a link is missing, rewrite it.

  | `problem` | `solution` | `result` |
  | --- | --- | --- |
  | The database structure is changed by hand, and it drifts apart between developers | It is a command-line program that keeps each change in a file and applies them in order | Everyone has the same database, and any change can be repeated or undone |

- `usage` - how the repository is actually used, 3-5 large steps; it becomes a flow chart. Convey the essence: what the person does and what they get. Rely on the documentation and contents, not on what is usual. If there are different ways, do not present one as the only one.
  - Add `tag` only if the difference between steps matters for understanding: who does it, where it happens or what is optional. Most often it is not needed.
  - If there is no order of actions, leave `usage` empty and no chart will appear.

**`alternatives`.** No grade: a table showing what the project has, what it lacks and how others differ.

- Take 3-5 projects that solve the same task. Start with the closest, but add popular ones too, even if they work differently: the reader probably knows them already. Leave out abandoned ones.
- Rows are what people choose by: features and important conditions such as platform, price or language. Usually 8-12, most important first.
- Include things the audited project lacks but others have. A table where it wins everywhere is almost always unfair.
- A row that is the same for everyone adds nothing. Keep one or two only if the similarity would otherwise be unclear.
- Fill it in from the alternative's documentation, not from memory: open the README and, if necessary, one or two more pages. One phrase in a description is not enough for `yes` on an important feature.
- Add a note to a cell when "yes" means different things in different projects.
- Each row must help a person choose, and `yes` must mean something useful to them. Do not include a row that only one project can have by its nature, and phrase a restriction from its useful side: "Can be used in a closed product" instead of "The license requires keeping the terms".
- `choose` - for whom the alternative is better than the audited project, not a description of it. If you suggest it because of a problem in the audited project, check that it does not have the same one.

## Quality

**`security`.** Can this be used safely, and what should one beware of? `summary` answers directly: what was or was not found and in which situation a user could be harmed.

Start with the main checks, `safety.checks`. Look for places worth opening. Such a place is not yet a finding: a build tool normally launches programs. See why it is done and whether the documentation explains it.

| Check | What to look at | Where to look |
| --- | --- | --- |
| `autorun` | What triggers by itself on installation or when the folder is opened | Install commands in the manifest, installers, editor and agent settings |
| `remote` | Does it download something and run it right away, or execute received text as code | Install commands, loading of add-ons, running a string as code |
| `sending` | Where data goes in each way of use (site, package, own server), whether this is disclosed, whether it can be turned off; judge by the code, not by the project's promises | Addresses in the code, usage statistics, sending all environment variables |
| `secrets` | Does it read other keys, how does it store the user's keys, are any left in the repository | Access to personal folders, settings and key files in the file list |
| `hidden` | Encoded pieces, invisible characters, ready-made binaries without sources | Long unreadable strings, binary files in the file list |
| `agent` | Hidden instructions to an AI agent, bypassing of restrictions, trust in foreign text | Agent instruction files, skills, tool connections |
| `rights` | Does it ask for more than the job needs, does it settle in the system | Requested permissions, start with the system, launching other programs |
| `honesty` | Does it do what it promises; is it a copy of a well-known project; is the published package the right one | Description, fork mark, package page |

- Your knowledge matters most here: understand what the project is written in and look for the dangerous places typical of that language and its package system. If the main files could not be viewed, use `unknown`, not `clean`.
- Open what runs by itself and one or two of the most suspicious places per check: first what reaches the user, not examples and tests.
- `clean` - no signs of danger, or they are explained. `attention` - there is a weakness the user should know about. `danger` - malicious behaviour, an exposed working key or a serious confirmed vulnerability. `unknown` - could not be checked. Access that is normal for such a project is `clean` with an explanation, not `attention`.
- `note` - one phrase about this particular repository. Bad: "No problems found". Good: "Nothing is run during installation".
- You read only some of the files, so do not write "nowhere". If something important was not viewed, name it in `unverified`.
- Skip a check that has no subject here: a theme may have no agent instructions. `autorun`, `secrets`, `hidden` and `honesty` are always needed.
- Do not quote a key or hidden command you find.

Then strengths and weaknesses: both the risk to the user and the authors' attitude to security - responses to vulnerability reports, permissions and version pinning in CI, dangerous handling of input. The phrase in a check and a strength must not repeat each other word for word: the check states the result, the strength explains what ensures it.

`bad` - there is a `danger`. A missing `SECURITY.md` alone is no more than `issues`.

**`design` - architecture.** How well thought out is the structure of the whole product? Code is written and read by agents, so do not grade style, function length or programming techniques. Judge the construction:
- **Parts.** Does each have a clear task? Is there a part that does everything at once?
- **Connections.** Can one part be changed without affecting others? Do any parts depend on each other in a circle? Check by who imports whom, not by folder names.
- **External support.** Is everything tied to another platform or service gathered in one place or scattered?
- **Data.** Where does it live, and what happens to it on failure, simultaneous work and an upgrade?
- **Growth.** What is easy to add and what would need rework?

The "How the project works" page has already shown what it consists of. Do not describe that again; say whether it is a good arrangement and why. If this is not a program, judge the same in its own terms: order in the files, repetition, how easy it is to add and change. If there is nothing to judge, use `notApplicable`.

**`tests`.** Give a summary, not an analysis: which tests exist, whether they pass and which main features they cover. There may be thousands, so do not read them one by one or check every module.
- **Which exist.** Determine it from folders and names in the file list and from the documentation. Name the kinds and what they check: "Individual functions", "The user's whole path". Open no more than two files, and only if the names are unclear.
- **Do they pass.** The page takes the number of CI checks on the commit from `facts`; these are CI jobs, not individual tests. Give the number of passed tests and the coverage percentage only if CI, a README badge or a coverage service shows them publicly. No more than two requests, do not download logs. If not found, skip it; do not count yourself.
- **How much they cover.** Compare test names with `features` and say in general terms what is checked well and what is not visible. It is a rough estimate; do not present it as exact.
- For a repository without code, count any check as tests: of links, examples, file format.
- `bad` - tests are clearly needed but missing, or they fail. If there are signs that development happens elsewhere and the tests may be there, use `issues` and write "no publicly available tests".

**`docs` - documentation.** Give a summary: which reader questions it answers and where. This is the `documentation.topics` table.
- Take 4-8 main questions of someone choosing this project, starting to use it and wanting to modify it. Fit them to the subject: for a program "How to install and update", for a library "Function reference", for a theme "How to turn it on". If the repository itself is documentation, name its main topics instead.
- Include important unanswered questions if the reader has a right to expect an answer. Explain `partly`: what is missing.
- The link leads to the page with the answer, so the table also serves as a table of contents.
- Read the README and the headings of the other pages; open no more than three in full. Do not crawl a documentation site, its contents page is enough.
- **Freshness.** Compare 2-3 important places with the project: the install command, the required version, the name of a feature. In `freshness` say what you compared and whether it matched. A mismatch is a weakness.

**`delivery` - build and release.** How do the authors' changes reach the user, and what is checked along the way? This is the `delivery.steps` diagram.
- Build a path of 2-5 steps for this repository, from an edit to the place where the user gets it. For a program it may be "Change → Check → Build → Publish", for a theme "Edit → Publish in the catalogue", for documentation "Edit → Deploy the site".
- Mark how each step happens: `auto` - by itself, `manual` - a person starts it, `none` - the step is missing although it would be appropriate, `unknown` - cannot be told from the repository. No automation files but a command or instruction exists - `manual`; neither exists - `unknown`.
- A manual step is not a flaw in itself. It is a weakness when it can give the user a broken, outdated or unverifiable version.
- Look at the list of automation files, the build commands and the notes of recent releases. Open no more than two files in full, do not read run logs.
- Do not repeat neighbours: which tests exist belongs to `tests`, how often versions come out to `maintenance`, dangerous permissions and secrets in automation to `security`.

## Risks

**`dependencies`.** What does the project rely on, and what happens if that breaks, changes or disappears? This is not only libraries but also a platform, a program, an external service or a data source.
- **Pillars, `reliance.pillars`.** Take the 3-7 main ones, not the whole list: first those without which the project does not work. For a theme it is the editor it is made for, for a documentation site the site generator. No external pillars - an empty list, and say so in `summary`.
- **Consequence, `impact`.** `critical` - the project stops working and there is no equal replacement; `notable` - there is a replacement, but it takes a lot of work; `easy` - used in a couple of places, simple to replace. Judge by how many parts of the project need it, not by how well known it is. Say why in `note`.
- **Vulnerabilities.** Check the versions of direct dependencies that reach the user with one request to `https://api.osv.dev/v1/querybatch` and say that indirect ones were not checked. Do not count build tools, examples and tests. In `count` put the number of packages with vulnerabilities that reach the user and explain the rest in `note`. Open important entries, no more than three, at `https://osv.dev/vulnerability/<ID>`: do they affect what the project uses?
- If the exact version is unknown or the check failed, it is `unknown`, not `none`. For a private repository send nothing: `unknown`.
- The page shows the lock file and automatic updates from `facts.files`. Exact versions in a lock file do not mean the user gets the same ones: look at how versions are given in the manifest. A library often has no such file on purpose; that is not a weakness.
- Do not go through the whole list of indirect libraries. "How the project works" has already shown what it is connected with; here say how much it depends on that.

**`license`.** What may a person do with this repository, and what will they owe for it? This is the `terms.uses` table.
- Take 3-7 common intentions that fit the subject. For a program: use it at work, change it for yourself, sell a modified version; for a library: include it in a closed product; for a theme or font: use it in commercial design; for documentation: translate and publish it. Start with the most common. Be sure to show what is not allowed, if anything.
- In `note` name the condition in plain words: what exactly has to be done. No clause numbers or abbreviations. A `yes` without conditions needs no note.
- You know the terms of well-known licenses, so do not reread the whole text. Check something else: whether the text is genuine, whether restrictions were added, whether `LICENSE`, the README and the manifest agree, whether the license changed between releases. Read only an unusual license in full.
- `terms.included` - third-party material inside the repository: code, skills, fonts, images, data. The main thing in `note`: does it change the terms for the user? Do not list connected libraries here unless their code lies in the repository itself. The author's own past projects are not third-party.
- `terms.paid` - is there a paid part, a paid plan or a mandatory paid service by the authors themselves? Name other companies' paid services without which the project is useless in `note`.
- No license means no right of use is granted: `kind` `none`, grade `bad`. The page adds the remark that this is not legal advice.

## Outlook

**`maintenance`.** If someone starts using this, will they be left alone with problems?
- **`upkeep.state`** - the state judged by dates and content of changes: `growing` - new features appear; `steady` - little new, but bugs are fixed and questions answered; `fading` - changes and replies have dropped noticeably; `abandoned` - work has stopped while the need remains; `finished` - a small project, the task is solved and there is nothing to change; `unknown` - not enough data. Do not confuse `finished` with `abandoned`: see whether unanswered issues pile up and whether other projects' updates have broken anything. The state must agree with your own findings: if you write that work stopped after a release or that changes from others are not being accepted, it is not `growing`. One burst of work followed by a long pause is not growth either.
- **`upkeep.expect`** - 3-5 situations a user may really get into and what to expect. Fit them to the subject: for a plugin, a new version of the platform; for documentation, outdated material; for a library, a vulnerability. "You found a bug" and "The main author stopped working on it" are almost always useful.
- Derive the expectation from what has already happened: how updates came out, whether issues were answered. It is a forecast, so write "most likely", "unlikely", "unknown" rather than promise. Give the reason in `note`.
- **`upkeep.plans`** - only if the authors wrote about plans themselves. Do not guess.
- The page takes the numbers at the top from `facts`. Do not retell them in `summary`; say what they mean for the user.
- Look through the notes of recent releases and 3-5 recent issues; do not read all the discussions. Before writing that a question went unanswered, see whether it is closed, by whom and why. Leave who the authors are and whether there are real users to `community`.
- An archived repository is `bad`, unless it is a finished project.

**`community` - community and trust.** Who is behind this, and does anyone except the author use it?
- **`trust.makers`** - one person, a team, a company or a community; how long they have been on the hosting service and what they made before. The profile and the list of repositories are enough. Name only their own projects, not copies of others'. Take only what the person disclosed in the profile and repository: do not look for or write the name behind a pseudonym, the workplace or other personal details.
- **`trust.signals`** - 3-6 signs: downloads, stars, issues and changes from other people, mentions in catalogues, articles and other projects. The main thing is `verdict` and `note`: what the number means for a project of this age and kind. Automated systems download packages too, so it is not a number of people.
- Look for mentions with no more than two requests: a code search on the hosting service and a web search. An automatic catalogue only confirms that the project was noticed, not that it is good. If you found nothing, write "none found", not "none".
- **`trust.popularity`** - `natural` if stars, downloads, issues and age agree; `early` if the project is young or there is little data; `doubtful` if something does not add up, such as a sharp jump in stars without discussions and downloads. Explain with facts and accuse no one: a jump can have an ordinary cause, such as an article.
- **`trust.ask`** - public places where a question can really be asked: issues, discussions, a chat, a forum.
- Low popularity of a young project is not a fault. The weakness is what cannot be learned because of it. How quickly replies come and what happens without the author is already in `maintenance`.

## Overview pages

Write "Features and who it suits" (`features`, `fit`, `trial`) and "Strengths and weaknesses" (`strengths`, `weaknesses`) for a person **who will not open the code**. This is the place for features, working conditions, limits, maturity and risks. Internal reliability and techniques stay in `design`; they belong here only if they seriously change the picture, for example "data may be lost".

- Bad: "A repeated run does not create a duplicate", "Writes are protected from races".
- Good: "Everything is stored in project files: works through Git, without a server", "Works only inside one platform".
- `features` answers "what does the repository offer", `strengths` and `weaknesses` answer "why is this good or bad for me". If a strength rests on a feature, do not repeat it; name the benefit in `note`.
- `note` of a strength says what the person gets, of a weakness what it threatens or what to do. Do not retell `text` in other words.

  | `text` | `note` |
  | --- | --- |
  | Data is stored in ordinary files | History can be shared through Git, and the data stays readable if you give up the program |
  | Works only with PostgreSQL | If you have another database, you will need a separate server |
  | One author | If they stop, there will be no one to fix bugs |

- The same person reads the explanation that opens under a point. If the point comes from a direction, write its `how` without function names and internal terms too: the essence in the text, the names in `evidence`.
- The title must be clear to someone seeing the project for the first time: no internal names, folder or module names. Bad: "The `.tool` folder is executed at start". Good: "Someone else's project can run its code on your machine", with the folder name in `note`.
- Check that the main strengths together answer "why do people choose this" and the weaknesses "why might they refuse".

## Who it suits

Do not decide for the reader whether to take the project: you do not know their task. Help them try it on.

- `fit` - under which conditions the project suits and under which it does not: what the person already uses, what their task is, what they require of stability and license. Name a serious security threat, a missing license or a broken main feature first in `no`, and directly.
- `trial` - how to try it with the least risk and how to put everything back. If there is nothing to risk, leave it empty. Do not suggest trying a dangerous project. Check every step against the weaknesses you found: if one channel gives an outdated or faulty version, lead the reader to a sound one, and use the `workaround` where there is one.
