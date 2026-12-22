---
title: "Learning from other people’s security incidents"
date: 2026-12-21
summary: "What did the people responding to an incident know when they had to make a call? That’s the part of a technical report I keep coming back to."
description: "A cybersecurity casebook for reading incident reports together, starting with what 1Password and Cloudflare saw during the Okta breach."
tags: ["incident response", "security", "decision making"]
blurb: "What a missing log entry at Okta and a service account at Cloudflare taught me about reading incident reports together."
---

I like reading technical incident reports because I get to learn from other people’s experience. I’m interested in how someone got in, when they noticed, when they did something about it, and how quickly.

Who first noticed something was off? Where did the investigation stall? If they took a service offline at four in the afternoon, I want to know what they knew right before that. What were they still trying to find out, and why couldn’t it wait?

In September 2023, [someone on 1Password’s IT team got an email](https://www.bleepingcomputer.com/news/security/1password-discloses-security-incident-linked-to-okta-breach/) saying they’d asked Okta for a list of administrators. They hadn’t.

The employee had sent Okta a browser log to troubleshoot a sign-in problem. Had anyone else opened it?

[Okta spent two weeks looking](https://sec.okta.com/articles/2023/11/unauthorized-access-oktas-support-case-management-system-root-cause/) for suspicious downloads without finding any. They’d been checking the logs for support tickets. An IP address from BeyondTrust led them to a second set of entries. Opening the same attachment from the Files tab (which obscured the attacker’s actions) generated a different event with a different ID. [The additional logs](https://1password.com/blog/okta-incident) confirmed where the breach had started.

I wonder how long I’d have trusted that first search.

Gary Klein and his colleagues interviewed fire commanders. [Klein wrote](https://www.shadowboxtraining.com/wp-content/uploads/2024/09/Klein-et-al-1993-Decision-Making-in-Action-Models-and-Methods.pdf#page=151), “Rarely did the fireground commanders contrast even two options.” Experience suggested what to try first. They’d picture how it would play out and adjust if they saw a problem. Klein called this the [recognition-primed decision (RPD) model](https://www.gary-klein.com/rpd).

Knowing when to question a search result is the kind of [tacit knowledge](https://commoncog.com/tacit-expertise-extraction-software-engineer/) I’d like to pick up from other people. At [Commoncog](https://commoncog.com/calibration-case-method/), Cedric Chin groups stories around a common idea. Reading two accounts together brings out details I’d otherwise skim past.

That’s what I’m experimenting with through a [cybersecurity casebook](https://www.thesubtlety.com/cybercasestudies/). I used an LLM to help me gather and work through incident reports, interviews and testimony, then group stories that might be interesting to read together.

The stories are definitely starting points. I’ve found that language models often miss the most interesting bits of a technical walkthrough. It’s easy to get a perfectly good summary of the Okta breach that leaves out the Files tab. That’s why I’ve linked to the original accounts throughout.

Take [Cloudflare’s experience with the same breach](https://www.thesubtlety.com/cybercasestudies/#read-cloudflare). The team meant to rotate every exposed credential. They skipped one service token and three service accounts because they thought nobody used them anymore.

On November 15, [an intruder used that token and one of those accounts](https://blog.cloudflare.com/thanksgiving-2023-security-incident/) to get into Jira and Confluence. Among the tickets they read were the ones about Cloudflare’s response to the Okta breach.

I could easily have made the same decision. If I can’t tell what’s using a service account, I can’t tell what I’m going to break by rotating its credentials either.

The next time it’s my call, I think I’ll err on the side of caution and rotate them. I’m glad Cloudflare shared what happened.

Read through [the case studies](https://www.thesubtlety.com/cybercasestudies/) to better understand the decisions others have made and the precedent they’ve set.
