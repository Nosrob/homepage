---
title: What a good review finding looks like
publishDate: 2026-12-19
description: Before an AI reviewer runs on every PR, write one page that says what deserves a comment in your repo. What goes on that page, who writes it, and how it stays honest.
tags:
  - ai
  - code-review
  - harness
draft: false
---

The last post ended on a promise. An AI reviewer needs a written statement of what a good finding looks like in your repo, and I said that would be the next post. That was two months ago.

In between, a working group in my company spent a month on code review and testing with agents. A few engineers from different squads tried AI reviewers on real PRs and compared notes, and we presented the conclusions to the rest of engineering at the start of December. I ran the group and I did not read the diffs, so what follows is what I heard in the room, checked against what I read.

The group ended without choosing a tool. The ones we tried were close enough to swap, and two of them changed their pricing or their review modes during the month. We preferred a decision we can undo to a comparison that never ends. I expect whatever we think of them today to be out of date by spring. One sentence about findings held from the first week to the last, and it is where I would start the page.

## The rule the group wrote first

Whatever we add around review has to make review faster.

It sounds obvious. It still rules out a lot, because it judges a finding from the author's chair. Can I act on this comment in a minute? Does it tell me something the tests did not? If the answer is no twice in a row, I stop reading the reviewer, and I think a reviewer nobody reads is worse than none, since the PR still shows a green check next to its name.

Anthropic's Claude Code team gives the same idea a harder edge ([How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/), October).

> A person can wave off a nit in seconds. An agent fixes it, which means another commit and another round of review.

When the author is an agent, a comment that did not need to exist costs a commit and a review round. So the page has to say, before anything else, what earns a comment.

## Say what failure looks like in this repo

In that same post, each part of the codebase has a `REVIEW.md` written by its code owners. They note that the good ones are short, and that they say what failure looks like in that repo. Their two examples fit in two words each. For docs, "it lies". For config, "it misroutes".

I like this more than any list of rules, because it gives the reviewer something to aim at. It also matches the map the group ended up with. We listed what a reviewer on a PR is supposed to look at and found four things: bugs and security, conventions and architecture, performance, and whether the change does what the ticket asked. At the end of the month only the first was covered, by a reviewer that now runs on our PRs. The other three sat in a column we called the holes. No single tool covered all four.

A bug is the one failure a model can guess without you. The others have to be written down. For a service that ingests events, I would try "it drops data without saying so". For a public API, "it breaks a client who changed nothing". I have not tested either sentence on a real reviewer yet. They are where I would start the conversation with the owners.

Conventions go somewhere else. Anthropic keeps them in `CLAUDE.md`, the file that says what the project is, its stack, its goals and non-goals, and every review loads it. That makes two files, one that describes the project and one that describes what going wrong means here.

## Ask for a file and a line

The good `REVIEW.md` files, they write, "ask for a file and line as evidence instead of a guess from a name".

That one requirement does most of the work of [the checklist from the last post](/blog/checking-ai-reviewer-fixes). The first question there was whether the problem is real. With a file and a line, checking takes seconds. Without them, the author has to rebuild the reviewer's reasoning before they can even disagree with it.

Evidence also has a date. [Florian Bruniaux](https://florian.bruniaux.com) put it this way last month, in [his write-up of a conversation with Bruno Soulez](https://www.florian.bruniaux.com/blog/articles/reviewing-less-code/) on the podcast IFTTD: "After a fix, a review of the previous revision does not establish the state of the new one." So a finding carries three things: where it is, what the reviewer saw there, and on which commit.

The group asked the same of the author. One team's agents now write the PR description with a skill that keeps it short and attaches proof, screenshots and traces from the staging environment. With the proof in the description, a reviewer can validate the change without checking out the branch.

## Decide what never gets posted

Half of the page is a list of things the reviewer keeps to itself.

At Anthropic, findings that are only about style, diagnostics or cleanup are dropped before anyone sees them. What does get posted is tagged Important, Nit or Pre-existing, "so a bug the PR didn't introduce doesn't look like the author's fault". The `REVIEW.md` caps the nits and lists the paths to skip. I would put generated code and vendored files there, and whatever the owners already know they will never fix in a review.

One more line from their description stayed with me. The good files ask for a summary that starts with a count and says plainly when there is nothing to fix. A reviewer that is allowed to answer "nothing" will not go looking for something to say.

## Say where a person has to look

Some findings have only one useful form, which is to get someone.

Bruniaux, who no longer opens every generated diff, is precise about where he still does. "Updating a public link, changing an account permission and altering payment behavior need separate judgments." And a visual tweak is easy to reverse, "while a form can collect sensitive information, initiate a charge or change an authorization decision".

The working group reached the same place from the other side. The PR description I just mentioned ends with a folded block that gives the blast radius of the change, the effort a review would take, and a score for how much human attention it needs. One of the reviewers we tried groups the files of a PR into logical batches, so a person can go through them batch by batch and ask questions without checking anything out.

The habit that came out of the month has no strict rule behind it. If you know the codebase well, reading what your agent wrote is enough, and you ping someone for a targeted read when you have a real doubt. If you are not at home in the repo, you ask someone who knows the area before you merge. The group also wants a review notification to go back to meaning that a person is asking for one.

So the page names the paths and the kinds of change where the reviewer's job is to call a person, and to say which lines and why.

## Who writes it, and who can change it

The owners write it. In Anthropic's follow-up post on verification ([How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/), November), the people who own the code write the checks for it "and refine them until they flag what the owner would flag". That is the test I would use for the page too. Read ten findings. Would the owner have left them?

The same post has a rule I had not thought of. Their reviewer reads `REVIEW.md` from the base or default branch, never from the pull request's changes. The reason fits in one sentence. "If a change can modify the check that judges it, the check is broken." An agent that is tired of a rule could otherwise edit the rule in the PR that breaks it.

They also prefer tuning one reviewer to stacking a second, more expensive one on top. I have no experience to set against that. It does fit the sentence we closed our presentation on, that the tool matters less than the method.

## Let the author's reaction grade the page

A page like this goes stale within weeks if nothing feeds it.

Anthropic sorts every comment the reviewer leaves by how the person on the PR responded: they fixed it, said it was wrong, said the behaviour was intentional, or decided it did not matter. Four buckets, and three of them point to a line of the page that needs editing. They also run the reviewer on PRs known to be clean and count how often it reports something that would have led someone to make a harmful change.

Repeated comments move into the file. So do misses, with a bar I find reassuring. In the verification post, a pattern has to occur in at least two PRs and be identifiable from a diff before it is considered as a rule. Three agents then try to disprove it, and a human approves it in a PR. Rules get tidied up on a routine as well, because files like this only grow if you let them.

```mermaid
flowchart LR
  accTitle: How the page stays current
  accDescr: The owners write the page, the reviewer reads it from the base branch and posts findings, and the author's reaction to each finding sorts it. Comments judged wrong, intentional or unimportant, and bugs the reviewer missed, go back to the owners as edits to the page.
  page[REVIEW.md<br/>on the base branch]:::hl --> bot[Reviewer] --> finding[Finding<br/>file, line, commit]
  finding --> react[Author's<br/>reaction]
  react -. wrong, intentional,<br/>didn't matter .-> owners[Owners edit]
  miss[Missed bug<br/>seen twice]:::alt -.-> owners
  owners --> page
```

## The page I would start with

Ours is at the test stage. The group drafted review rules as a section of the agent instructions file, and each repo still has to fill in its own. Anthropic keeps the two files apart, and I do not know yet whether a section is enough. This is the sketch I would bring to the owners of one repo, for them to tear apart.

```markdown
# REVIEW.md

## What failure looks like here
It drops data without saying so.

## What a finding must carry
- File and line, and what you saw there.
- Tag: Important, Nit or Pre-existing.
- At most three nits per PR.

## Never post
- Style, naming, cleanup.
- Anything under generated/ or vendor/.

## Call a person, and say which lines
- Permissions, payments, personal data.
- Schema migrations.

## Summary
Start with the count. If there is nothing to fix, say so.
```

It is twenty lines and needs no product. Anthropic's advice on rolling it out is as modest. Start on one repo, tune the file for a few weeks, then widen.

What the group told the rest of engineering is that it is fine if a colleague does not read every PR, and that each of us stays responsible for what we merge. I agree, and it is also why I want this page written. The fewer PRs a second person reads, the more the reviewer's findings are the only outside look a change gets.

The group left one disagreement open, and this page touches it. Today each engineer runs their own checks with their own agent setup, and nothing in the pipeline shows that a PR went through any of them. Some of us want that enforced in CI. Others think each team answers for its repo and that we cannot afford to run everything on every PR. I have not made up my mind. A file that lives in the repo, that every reviewer loads and that a PR cannot rewrite for itself, is the smallest shared check I can think of. It is also the first piece of the harness the team would own together, and I still owe that post.
