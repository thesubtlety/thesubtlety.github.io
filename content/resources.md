+++
title = "Resources"
type = "page"
description = "A short list of enduring references on security, risk, red teaming, and adversarial thinking."
+++

A collection of enduring references on security, risk, and adversarial thinking. In short:

- We have no idea if anything we do actually works[[1](https://magoo.medium.com/next50-ea33c5db5930)]. Measurement and root causes remain security's fundamental unsolved problem
- The industry thinks training fixes people but research shows it makes things worse [[2](https://arxiv.org/pdf/2112.07498)]. Use passkeys/webauthn/yubikeys.
- Most breaches don't matter for most orgs. [[3](https://www.cisa.gov/sites/default/files/publications/CISA-OCE_Cost_of_Cyber_Incidents_Study-FINAL_508.pdf)] 85% fail to meet accounting materiality thresholds and the median cost-to-revenue ratio: 0.37%
- Only 12% of patches matter for APT defense. But immediate patching = 4.9x lower compromise odds vs. 1 month delay. [[4](https://arxiv.org/pdf/2205.07759)]
- While useful, EDRs are fundamentally ineffective against actual APT actors[[5](https://www.mdpi.com/2624-800X/1/3/21)]

## Red Teaming & Adversarial Assessment

- [An Adversary's View of Your Digital System](https://www.osti.gov/servlets/purl/1252941) `2015 [PDF]` - Sandia National Labs. An adversary-based assessment method that uses attack graphs to find critical paths. Includes a useful generic threat matrix.
- [Red Teaming Handbook (3rd Edition)](https://assets.publishing.service.gov.uk/media/61702155e90e07197867eb93/20210625-Red_Teaming_Handbook.pdf) `2021 [PDF]` - UK Ministry of Defence. Red team mindset and methods, including quick techniques meant for everyday decisions rather than formal engagements.
- [10 Red Teaming Lessons Learned Over 20 Years](https://oodaloop.com/analysis/ooda-original/10-red-teaming-lessons-learned-over-20-years/) `2015 [Website]` - Matt Devost. Asymmetry, OODA loops, the tenth-man rule, and keeping findings honest when sponsors don't like them.
- [Adversarial Red Team Assessment Framework](https://www.dst.defence.gov.au/sites/default/files/publications/documents/DST-Group-TR-3335.pdf) `2017 [PDF]` - Australian Defence Science and Technology Group. Treats red teaming as a spectrum, from critical analysis and tabletops to live field exercises, with attention to cognitive bias.
- [Six Rules for Wargaming](https://warontherocks.com/2015/11/six-rules-for-wargaming-the-lessons-of-millennium-challenge-02/) `2015 [Website]` - War on the Rocks. Lessons from Millennium Challenge 2002: never validate from a single wargame, and don't let concept developers grade their own tests.

## Risk Measurement & Cybersecurity Economics

- [Cybersecurity is not very important](http://www.dtc.umn.edu/~odlyzko/doc/cyberinsecurity.pdf) `2019 [PDF]` - Andrew Odlyzko. Argues that decades of insecurity haven't caused catastrophe, so muddling through is a workable strategy.
- [The Kaplan and Garrick Definition of Risk and its Application to Managerial Decision Problems](https://nps.edu/documents/103424423/106950799/DRMI+Working+Paper+2011-3.pdf) `2011 [PDF]` - K.D. Wall, Naval Postgraduate School. Adds a fourth question to the Kaplan and Garrick definition of risk: how does the decision maker feel about the outcome?
- [Measuring Security (And Risk) - Geer](https://all.net/Metricon/measuringsecurity.tutorial.pdf) `2006 [PDF]` - A tutorial on security measurement. Metrics should be “decision support, possibly under fire.”
- [Next50: Measuring and Managing Organizational Security](https://magoo.medium.com/next50-ea33c5db5930) `2018 [Medium]` - Ryan McGeehan. Security needs a measurement revolution like meteorology's: classified root causes, open breach data, and probabilistic forecasts.
- [Cost of a Cyber Incident](https://www.cisa.gov/sites/default/files/publications/CISA-OCE_Cost_of_Cyber_Incidents_Study-FINAL_508.pdf) `2020 [PDF]` - CISA. Incident costs are heavy-tailed: 85% fall below financial materiality thresholds, and the median cost is 0.37% of revenue.

## Phishing & Security Awareness

- [On Fire Drills and Phishing Tests](https://security.googleblog.com/2024/05/on-fire-drills-and-phishing-tests.html) `2024 [Google Blog]` - Google. No evidence that phishing tests reduce successful phishing; use announced drills and phishing-resistant authenticators instead.
- [Phishing in Organizations: Findings from a Large-Scale and Long-Term Study](https://arxiv.org/pdf/2112.07498) `2021 [arXiv PDF]` - Lain, Kostiainen, Čapkun. A 15-month study of 14,000 employees: embedded training didn't help, and having employees report phishing worked well.

## Incident Response & Detection

- [Empirical Assessment of EDR Systems Against APTs](https://www.mdpi.com/2624-800X/1/3/21) `2021 [Journal Article]` - Karantzas and Patsakis. Eleven EDRs against 20 attack vectors; 10 attacks succeeded without an alert.
- [Incident Response Scenarios](https://www.thesubtlety.com/incident-response-scenarios/) `[Website]` - Tabletop exercises for incident response teams, using Ryan McGeehan's scenarios. Not affiliated.
- [Cybersecurity Casebook](https://www.thesubtlety.com/cybercasestudies/) `[Website]` - Public incident reports read for the decisions: what responders could see at the time, what they did, and what they learned later. Links to the original accounts.
- [Examining the Efficacy of Decoy-based and Psychological Cyber Deception (Tularosa Study)](https://www.usenix.org/system/files/sec21-ferguson-walter.pdf) `2021 [USENIX PDF]` - Ferguson-Walter et al. With 130 red teamers, decoys slowed attackers down, and so did telling them deception might be present.
- [Thinkst Canary](https://thinkst.com/ts/) `[Website]` - Honeypots and canary tokens, free and paid.

## Threat Intelligence 
- [China's Offensive Cyber Ecosystem](https://ethz.ch/content/dam/ethz/special-interest/gess/cis/center-for-securities-studies/pdfs/before-vegas-cyberdefense-report.pdf) `2024 [PDF]` - ETH Zurich. How China's hacking contests, bug bounties, and 2021 disclosure rules give state agencies early access to zero-days.
- [Software Updates Strategies: a Quantitative Evaluation against Advanced Persistent Threats](https://arxiv.org/pdf/2205.07759) `2022 [arXiv PDF]` - Di Tizio, Armellini, Massacci. Applying only the 12% of updates that fix known vulnerabilities works about as well as applying all of them, and updating immediately has 4.9x lower odds of compromise than waiting a month.

## Reference
- [APT Groups and Operations](https://www.vx-underground.org/apts.html) `[Website]` - VX-Underground. A large public collection of APT malware samples and campaign reports.
- [Security Mindmaps](https://www.amanhardikar.com/mindmaps.html) `[Website]` - Aman Hardikar. Mind maps of security domains.
- [Infosec Reference](https://rmusser.net/docs/#/) `[Website]` - rmusser. A large index of technical security references.

## Leadership & Organizational Strategy

- [Doing a Job - Admiral Hyman Rickover](https://govleaders.org/rickover.htm) `1982 [Website]` - On ownership and standards: “When doing a job—any job—one must feel that he owns it.”
- [Trying Too Hard](https://brianlangis.wordpress.com/wp-content/uploads/2018/02/williams-trying_too_hard.pdf) `1981 [PDF]` - More information raises confidence in a forecast but not its accuracy.
- [Strategy is About What You Don't Do - Jason Chan](https://www.youtube.com/watch?v=rXG6ExQbIZo) `[YouTube]` - Strategic focus and prioritization
- **Turn the Ship Around** (L. David Marquet) `2013 [Book]` - L. David Marquet. Intent-based leadership: people say “I intend to…” instead of asking permission, and own the decision.
- **Drive** (Daniel Pink) `2009 [Book]` - Daniel Pink. For complex work, motivation comes from autonomy, mastery, and purpose once pay is fair.

## Papers & Talks

- [This World of Ours](https://www.usenix.org/system/files/1401_08-12_mickens.pdf) `2014 [USENIX PDF]` - James Mickens. Your threat model is either Mossad or not-Mossad.
- ["Employees Who Don't Accept the Time Security Takes Are Not Aware Enough": The CISO View of Human-Centred Security](https://www.usenix.org/system/files/usenixsecurity23-hielscher.pdf) `2023 [USENIX PDF]` - Hielscher et al. CISOs know their controls cause friction, but compliance requirements keep them in place.
- [Resilience in Complex Adaptive Systems](https://www.youtube.com/watch?v=PGLYEDpNu60) `2013 [YouTube]` - Richard Cook, Velocity NY 2013.
- [Learning the wrong lessons from Offense (Haroon Meer)](https://www.youtube.com/watch?v=AQfbPpkaq88) `2016 [YouTube]` 
- [Attack Driven Defense - Zane Lackey](https://www.youtube.com/watch?v=BSDIhZYR4E4) `2014 [YouTube]`
- [Building and Leading Corporate Red Teams by Dale Pearson](https://www.youtube.com/watch?v=2kWMIffjNXI) `2018 [YouTube]`