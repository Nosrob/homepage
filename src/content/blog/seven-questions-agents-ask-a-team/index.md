---
title: 'Seven questions agents ask an engineering team'
description: 'Review is only the first place where cheap code moves a constraint. The seven questions I sorted my own list into, where my team stands on each, and how we plan to take them.'
publishDate: 2026-12-19
tags: ['ai', 'engineering-management', 'delivery']
draft: false
---

In October I wrote that [the bottleneck had moved](/blog/the-bottleneck-moved), and I ended that post on a list of other things I expected to move after it. I said I would take them one at a time. Every post since has been about the first one, review and testing.

Two weeks ago I presented the subject to my whole company, people outside tech included, and for that talk I had to put the complete list on one slide. This post is that slide, written out. Seven questions, what moved behind each of them, and where my team stands. For most of them the answer to the last part is nowhere yet.

The list comes from a few months of watching what happened around me and reading a lot. It is one manager's sorting of his own questions, in a company that is at the very beginning of this.

## Two questions about the production chain

Code became cheap to write. The two ends of the chain around it did not get cheaper.

```mermaid
flowchart LR
  accTitle: The two questions on either side of the code
  accDescr: Writing code sits in the middle of the chain. The engineering flow is everything that happens before it and is the subject of our next loop. The delivery flow is everything that happens after it and is the one we already worked on.
  before[Before the code<br/>Engineering flow]:::alt --> code[Writing code] --> after[After the code<br/>Delivery flow]:::hl
```

**1. Delivery flow.** What moved here is verification. Producing a change costs almost nothing, and checking it costs what it always did. How do we review and test all that code without lowering quality? This is the only question we have worked on. A group of volunteers spent a month on it, and I wrote up [what we concluded](/blog/not-every-pr-needs-a-human-review). The earlier posts on [who merges](/blog/who-merges-when-the-reviewer-is-a-bot) and on [checking a reviewer's fixes](/blog/checking-ai-reviewer-fixes) belong here too.

**2. Engineering flow.** What moved here is intention. Code now gets written by something that does not see the context that should guide it. Our decisions are made in a thread or in a meeting, the specs live in a wiki, and each of us starts an agent from zero on our own machine. I would like an agent started by anyone to already know the history of our decisions, our specs and our tests. It would save time, and it would keep the agent from breaking something obscure that is there for a good reason and poorly documented. So how do we build the context of a project, and share it? This is our next subject.

## Five questions about the organization

**3. Governance of artifacts.** What moved is legitimacy. Anyone can make a prototype exist in one night. That is a very good thing for testing an idea, and it lets more people help shape the product. But how do we keep product and tech coherent, and aligned with the strategy, without cutting those initiatives short? My own worry is that a prototype that exists gets challenged less. It is already there, it makes people want it, and the question becomes when it reaches production. Nobody asks anymore whether the feature makes sense, or whether it is well thought out technically.

**4. Team topology.** What moved is responsibility. Each of us keeps an expertise, but it stopped being a wall, since a backend engineer with agents can ship a front-end change. Maybe my question is naive. Should we keep building separate front-end and back-end expertise? Should we adopt the product engineer role that other companies talk about so much? Does it still make sense to keep our squads as they are? I have no answer to any of the three.

**5. People and the collective.** What moved is judgment. It used to be built by doing the work, and part of the work is no longer done by the same hands. Anyone can now go straight ahead alone on a project and get answers very fast from an agent. I think that is risky for a team that needs to share what it knows, and it changes what mentoring a junior means. What do we refuse to sacrifice here, and how do we protect it?

**6. Planning and roadmap.** What moved is decision. Changing your mind became cheap, and choosing did not. We think, design and build faster, so on paper we can react much faster than before. Should we still plan our roadmaps the way we do today? Does the limit we put on the number of projects running in parallel still make sense?

**7. Security.** What moved is trust. Access was granted to people, and it is now used by agents. I see two things. People across a company hand a lot of data to agents, some of it confidential and some of it personal, and I am not entirely comfortable with that, even though nobody can control everything. And reported vulnerabilities keep coming, which worries us and worries our customers. This is the one question that did not wait for a working group.

## Why not all seven at once

While I was sorting this list, several people around me had ideas and started initiatives, each on one piece of it. The textbook move would have been a transformation program, with a workstream per question and a steering committee. I did not want that, mostly because I doubt we would have finished anything.

The other reason is the pace. During the month we spent trying AI reviewers on real PRs, the tools changed under us, pricing and features both. And it is not only us. Anthropic, which sells these tools and therefore has a stake in the story, published three posts on how its own teams handle review in under two months, on [code review](https://claude.dev/blog/solving-code-review-at-anthropic/) on October 15, on [verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) on November 16, and on [approvals](https://claude.dev/blog/our-prs-doubled-every-45-days/) on December 8, the last one introduced as "the next chapter". A team with far more means than mine rewrites its answer every few weeks.

A program planned over two quarters assumes the problem holds still long enough for the plan to apply. Ours does not hold still for a month. So I want decisions we can undo, and a format that produces some every few weeks.

## One month, one slice

The format borrows two ideas from [Shape Up](https://basecamp.com/shapeup), Ryan Singer's book on how Basecamp builds product. The first is the [appetite](https://basecamp.com/shapeup/1.2-chapter-03). You decide how much time a question is worth, and the scope adjusts to fit. The second is the [circuit breaker](https://basecamp.com/shapeup/2.2-chapter-08). In the book's words, "If they don't finish, by default the project doesn't get an extension." The book is about building product, and applying it to how a team changes its own practices is my transposition.

Our appetite is one month, and the scope is a slice of one question. For the first loop we took the problem everyone could already see, code piling up in front of review. We gave ourselves that short time and that narrow scope on purpose, to move fast and to keep the group from drifting into a project too big to finish.

Seven volunteers with different expertise, from different squads, worked on it for a month between October and November. We talked together for one to two hours a week, to compare notes and decide what to try the following week. The testing itself happened in between, on time each of us took from the rest of the week. We shared the diagnosis, put tools to the test, tried things on real projects, checked in halfway, and presented our conclusions to the rest of engineering. Then we stopped.

<figure class="diagram not-prose"><svg viewBox="0 0 780 258" style="min-width:560px" fill="currentColor" role="img" aria-label="A thread that makes three loops, one per month-long iteration. The first, on the delivery flow, is done, with five steps along it: kickoff, first tests, midpoint, conclusion, presentation. The second, on the engineering flow, starts with a new kickoff early in 2027. The third is still to come."><path class="dg-line dg-hl" d="M10,180 L86,180 C296,180 296,50 167,50 C37,50 37,180 248,180 L323,180" fill="none" stroke="currentColor"/><path class="dg-line dg-alt" d="M310,180 L386,180 C596,180 596,50 467,50 C337,50 337,180 548,180 L623,180" fill="none" stroke="currentColor" stroke-dasharray="8 6"/><path class="dg-line" d="M610,180 L686,180 C896,180 896,50 767,50 C637,50 637,180 848,180" fill="none" stroke="currentColor" stroke-dasharray="2 7" opacity=".6"/><circle class="dg-node" cx="42" cy="180" r="6" fill="none" stroke="currentColor"/><circle class="dg-node" cx="255" cy="96" r="6" fill="none" stroke="currentColor"/><circle class="dg-node" cx="167" cy="50" r="6" fill="none" stroke="currentColor"/><circle class="dg-node" cx="79" cy="96" r="6" fill="none" stroke="currentColor"/><circle class="dg-node" cx="276" cy="180" r="6" fill="none" stroke="currentColor"/><circle class="dg-node dg-alt" cx="363" cy="180" r="6" fill="none" stroke="currentColor"/><text class="dg-label" x="42" y="203" text-anchor="middle">Kickoff</text><text class="dg-label" x="243" y="101" text-anchor="end">First tests</text><text class="dg-label" x="167" y="36" text-anchor="middle">Midpoint</text><text class="dg-label" x="91" y="101">Conclusion</text><text class="dg-label" x="276" y="203" text-anchor="middle">Presented</text><text class="dg-label" x="363" y="203" text-anchor="middle">Kickoff</text><text x="167" y="234" text-anchor="middle">Delivery flow</text><text class="dg-label" x="167" y="252" text-anchor="middle">Done</text><text x="467" y="234" text-anchor="middle">Engineering flow</text><text class="dg-label" x="467" y="252" text-anchor="middle">Early 2027</text><text x="715" y="234" text-anchor="middle">And then…</text></svg></figure>

The circuit breaker fired once inside the loop. At the halfway point we had compared several AI reviewers and still had no winner. We could have asked for another month of comparison. We stopped looking for a winner and spent the second half on what happens before the reviewer runs, and that track ended up carrying most of our answer.

A month means we barely scratched the first question. What we left open goes back on the list next to the six others, and nothing gets extended by default.

We also ended less categorical than we started. At the beginning we thought we would come out with tools to impose on all of engineering. We came out showing what is possible with Capy and why we think it goes in the right direction, and we left the choice open.

For the second loop I would narrow the problem much sooner, at the kickoff, to shrink the range of things to try. We cannot overhaul everything, and a month is not enough to do it all.

I think the presentation at the end of each loop is the part that matters most. In its December post, Anthropic says that once the tooling allowed merging without a human approval, people still asked for reviews and blocked their own changes. "The rest was the team building trust in the system, and that took time." A loop that shows its results to everyone every month is my cheap version of that.

## What I do not know

The first thing is whether this is stable enough. The [2024 DORA report](https://dora.dev/research/2024/dora-report/) found that unstable organizational priorities cost productivity and raise burnout, and that good leadership does not compensate for it. Is a new subject every month a way of doing exactly that? My answer for now is that the list of seven does not move. The loop changes, and people volunteer for one month at a time.

The second is whether the format fits the five organizational questions at all. Trying an AI reviewer on real PRs gives you an answer in days. Changing the shape of a squad or a planning ritual takes a quarter to show its effect, if it shows at all. I do not know yet what a one-month loop on team topology looks like.

The next loop will be on the engineering flow, and we will probably open a new call for volunteers early in 2027.
