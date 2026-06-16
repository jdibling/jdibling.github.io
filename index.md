---
title: Vibe Coding Will Be the Death of Us All
layout: default
---

# Vibe Coding Will Be the Death of Us All

At 9:30 AM on August 1, 2012, Knight Capital Group opened for trading. They handled roughly 10% of all US equity volume. By 10:15 AM they were finished.

A deployment script had silently failed to update one of eight servers because of SSH failures. Nobody caught it because the script had no error handling. Nobody could stop it because the trading system had no kill switch. Nobody understood what was happening in real time because there was no meaningful observability. For 45 minutes, a rogue server pumped 4 million orders into the market, buying high and selling low across 154 stocks, many of which they had no reason to touch. In 45 minutes, Knight Capital burned through $440 million of the capital it had taken them 17 years to build. By the time lunch was delivered to the kitchen, most of the engineers were on the phone with the recruiters they had been ignoring for months.

The script in question was written by one engineer, for personal convenience, never checked in, never reviewed, never tested. That engineer was no script kiddie, either - he was smart and experienced, very capable. But the company he worked for had a culture that made that kind of shortcut normal. It's not "Real Code," it's just a deployment script. Get the thing out. We'll deal with problems when they happen.

Then the problems happened. Knight Capital didn't survive "find out" mode. The next year, GETCO bought Knight Capital at a fire sale.

---

Vibe coding is the greatest revolution in software development in a generation. It has democratized building. It has torn down the gates of an exclusive guild and put the power to create software in the hands of anyone with an idea and an internet connection. It is making the world better.

That is what you are supposed to say. That is what the pitch decks say. That is what the LinkedIn thought leaders say — the ones with the follower counts and the course funnels and the weekend SaaS screenshots.

It is total bullshit. And here is how.

What vibe coding has democratized is not the ability to build software. It is the ability to produce the appearance of software — code that runs, that demonstrates a happy path, that looks like a system — without any of the understanding that makes software safe to put in front of real people with real consequences. The barrier it has lowered is not the barrier to competence. It is the barrier to the convincing simulation of competence.

Those are not the same thing. The difference between them is exactly what killed Knight Capital.

---

Vibe coders see themselves as heroes. Champions of the people held back by an elite guild. They are not engineers — they are liberators, tearing down velvet ropes so that anyone with an idea and a laptop can build. Anyone who pushes back is a gatekeeper. Anyone who demands rigor is defending their turf.

That is the bullshit.

The gates are not credentialing barriers. They are load-bearing walls. The discipline of understanding what your system does, how it fails, and what happens to the people depending on it — that exists not to protect engineers' salaries but because software running in the world has consequences that fall on users, not builders. The builder has already moved on to the next weekend project. The user is the one whose data was exposed, whose transaction was corrupted, whose account was silently wrong.

You cannot debug what you do not understand. You cannot understand what you never learned. Get serious or find another hustle — before your users pay the price for your ideology.

---

But the ronin with a Cursor subscription is not the primary threat. What is happening inside major enterprises is something darker, and the people responsible for it know exactly what they are doing.

Microsoft has embedded GitHub Copilot so deeply into its developer tooling it is effectively mandatory. Salesforce has publicly committed to reducing engineering headcount in favor of AI-generated code. IBM has been explicit that AI will replace significant portions of its software workforce. These are not technology decisions. They are financial decisions dressed as technology decisions. Senior engineers are expensive. Junior developers with Copilot subscriptions are cheap. The math is clean. The consequences are not yet visible.

What these companies are actually doing is firing the engineers who have seen systems fail in production and learned from it. The ones who carry in their heads the institutional knowledge of why things are built the way they are. The ones who, at 2 AM with production down and customers screaming, know where to look. Those engineers are being walked out and replaced with people whose primary job is to prompt an LLM and ship the output.

The systems those senior engineers built are still running. Still holding. Still benefiting from design decisions made years ago by people who are no longer in the room. But those systems will need to change. They will encounter failure modes their original architects anticipated and designed around, and the new team will not know those failure modes exist until they are inside one. And there will be nobody left who understands the system well enough to know where to look.

Knight Capital had 17 years of accumulated capital. It was gone in 45 minutes. The enterprises making these decisions today are liquidating a different kind of capital — institutional knowledge, hard-won judgment, the accumulated understanding of how their own systems actually behave — and booking it as a cost saving. The bill will come due. It always does. And by the time it does, the technical debt will be private equity's problem — a liability discovered during due diligence on a company being sold for scrap, long after the people who created it have cashed out and moved on.

---

The senior engineers still in the room deserve a word, because this is not a clean picture.

Some are pushing back. Many are not, and the reasons are complicated. When your employer mandates Copilot, and your performance review measures velocity, and your mortgage depends on your job, professional principle is not as straightforward as it looks from the outside. Institutional forces are real. The pressure to comply is real.

But there is a form of complicity that needs to be named. When an experienced engineer ships code they do not understand — generated but not reviewed, not reasoned about, not owned — they are lending their credibility to a process that does not deserve it. Their name is on the commit. Their judgment is supposed to be the safeguard. When they abdicate that, the safeguard disappears, and what remains looks like engineering but is not.

The engineers under genuine institutional duress have my sympathy. The ones who have simply decided that generating and shipping is easier than thinking and reviewing have made a choice. They should own it.

---

The responsibility for all of this sits with the money.

Vibe coding culture did not emerge from nowhere. It emerged from a specific and deliberate ideological environment: the venture capital-funded, growth-at-all-costs, move-fast-and-break-things ethos that has governed the software industry for twenty years. That ethos treats engineering discipline as friction. It treats the senior engineers who push back on reckless timelines as obstacles. It treats technical debt as private equity's problem, to be discovered by someone else, later, when the company is already on its way out the door.

The VC partners pressuring portfolio companies to cut senior engineering costs in favor of AI-generated output are not making a technology bet. They are externalizing risk — onto users, onto the public, onto whoever is in the blast radius when something goes wrong. They will not be in the blast radius. They will be onto their next fund.

This is the same logic that produced Knight Capital's disaster. Not the race condition in the code, but the organizational culture that normalized shortcuts, that built a system with no kill switch, no position limits at the infrastructure level, no meaningful observability, and ignored the automated alerts when they fired. That culture did not emerge from bad engineering alone. It emerged from an organization under pressure to move faster than its engineering discipline could safely support.

We are manufacturing that pressure, deliberately and at scale, across the entire industry. We are doing it with clear eyes. And we are calling it a revolution.

---

The pushback required is not complicated, but it is hard.

It means CTOs who tell their boards that cutting senior engineering headcount to fund Copilot licenses is not a technology strategy. It means VPs of Engineering who measure quality alongside velocity and are willing to defend that in a room full of people who only want to talk about shipping speed. It means senior engineers who refuse to put their names on code they do not understand, regardless of the institutional pressure to do so. It means investors who ask hard questions about technical risk — not just TAM and growth rate — before they write the check.

It means the industry collectively deciding that software running in the world, making decisions that affect real people, deserves to be built by people who understand what they are building.

Knight Capital's $440 million was gone in 45 minutes because nobody asked the hard question soon enough. The question was not complicated: what happens if this goes wrong, and can we stop it?

That question has always had an answer. The answer requires engineering discipline, institutional courage, and the willingness to slow down long enough to think.

The algorithm that will kill us will not be malicious. It will not be sentient. It will be a race condition, or a missing circuit breaker, or a deployment script with no error handling, shipped by someone who was vibing when they should have been engineering, at a company that fired the people who would have caught it, funded by money that was never going to be in the blast radius anyway.

We have been warned. The question is whether anyone with the power to act is paying attention.


```yaml
   theme: jekyll-theme-minimal
```