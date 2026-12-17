---
title: "AI/AN status is already on the application. Here's why that isn't enough."
description: We tested an eligibility system against the American Indian and Alaska Native exemption from Medicaid's work requirement. Here is what it missed, why every system shares the gap, and a free, open test any state or vendor can run on its own system.
layout: layouts/post
date: 2026-12-18
author: Lakeraven
permalink: /blog/aian-exemption-eligibility-systems/
tags:
  - posts
---

*This post follows our explainer, [American Indian and Alaska Native exemptions from Medicaid's new work and renewal rules](/blog/aian-medicaid-exemption/), which covers who qualifies, what states must do, and where eligibility systems go wrong. Here we test a real system against those rules. Sources are listed under [References](#references). The test suite is public at [github.com/lakeraven/aian-exemption-tests](https://github.com/lakeraven/aian-exemption-tests).*

## Who this is for

This post is for the people who build, configure and operate state Medicaid eligibility systems, whether a state team or the vendor that runs the system for the state; for the civic-tech teams who help them; and for tribal and urban Indian health programs. It shows what a system does with the people this exemption protects, why every system today has the same gap, and how to test your own configured system privately, before release.

## Why the application question is not enough

[Code for America's work-requirements service blueprint](https://codeforamerica.org/news/blueprinting-medicaid-work-requirements/), some of the most useful public guidance for states, notes that American Indian and Alaska Native status "is already asked on Medicaid applications" and suggests using that answer to decide the exemption.<sup class="fn-ref"><a href="#ref-1" id="cite-1" aria-label="Reference 1">1</a></sup> It is a reasonable place to start, but the application asks about race, and the exemption is not about race. The federal definition has [four routes](/blog/aian-medicaid-exemption/#who-qualifies), and only one of them requires enrollment in a federally recognized tribe. The others cover urban Indians and their descendants, Alaska Natives, California Indians, and people the Indian Health Service serves, many of whom are not enrolled anywhere. A race box can't tell these apart.

## The data gap

The verification rule tells states to check data they already hold before asking the person.<sup class="fn-ref"><a href="#ref-2" id="cite-2" aria-label="Reference 2">2</a></sup> For most exemptions, federal help is on the way: CMS is folding its "Eligibility Made Easy" work into the Federal Data Services Hub, the system states already use, with checks such as school enrollment and veterans' disability status.<sup class="fn-ref"><a href="#ref-3" id="cite-3" aria-label="Reference 3">3</a></sup>

No federal source covers American Indian and Alaska Native status. The records that can answer the question sit with tribes (enrollment), the Indian Health Service (eligibility for Indian health care), and Indian health programs (visit records), and none of them flow into state eligibility systems today. The rule doesn't require states to connect to them, and tribal leaders' request that CMS advise states to share data with tribes is a request, not a rule.<sup class="fn-ref"><a href="#ref-4" id="cite-4" aria-label="Reference 4">4</a></sup> When a tribal record does exist, tribes own it: a member's consent and the tribe's own rules should decide what leaves a tribal system, and the answer a state needs is usually yes or no, not the full record.

## What we tested

We wrote a [test suite](https://github.com/lakeraven/aian-exemption-tests) of 26 synthetic people, each a plain-language scenario with an expected answer from federal law. It covers enrolled tribal members, urban Indians and descendants, Alaska Natives, people eligible for Indian health care, California Indians, the race box, and three verification duties: data first, no denial for missing documents, and no re-checks before renewal. Every rule has at least one person who should be exempted and one who should not, so a system that exempts everyone fails just as surely as one that exempts no one.

The suite is built to run against any eligibility system. A small adapter turns each scenario's facts into the system's own input and reads back its answer; it never decides the answer itself. To show what the results look like, we ran it against [OSCER](https://github.com/navapbc/oscer), the open-source work-requirement engine from Nava PBC. Because OSCER's code is public, it is the one engine anyone can test this way and check our work against; proprietary eligibility systems can't be examined in the open. We tested OSCER's public code (commit eccbedb) with its default settings, not any state's deployment. A state's configuration and data feeds can change the results, which is why the suite is built to run against the configured system.

## What we found

Through its API, OSCER gave the right answer for 10 of the 26 people. Through its batch file upload, it gave the right answer for 6 of 26.<sup class="fn-ref"><a href="#ref-5" id="cite-5" aria-label="Reference 5">5</a></sup> The number that matters most is the people it should have exempted and didn't: 15 through the API and 17 through batch upload. In both runs, it wrongly exempted no one. Every miss was a person the law protects who would have been sent to report work hours.

This isn't a flaw in one team's code. OSCER is built to receive the state's conclusion that someone is exempt, as a single verified yes or no, not to work it out, and it correctly ignores the race box. It even puts this exemption first in its default order, which runs from the most durable status to the least.<sup class="fn-ref"><a href="#ref-6" id="cite-6" aria-label="Reference 6">6</a></sup> The misses come from the shape of the problem: the system can only act on the facts it is given, and today the only AI/AN fact most state data carries is the race box. There is no field for tribal enrollment, IHS eligibility, urban residence or descent, and no way for the member to claim the exemption on their own. Several of these are on our explainer's list of [where eligibility systems go wrong](/blog/aian-medicaid-exemption/#where-eligibility-systems-go-wrong), and the suite turns them into tests.

Because no state eligibility system receives tribal or IHS data today, we expect proprietary systems to share the same gap. The difference is that OSCER's gap can be seen, tested and fixed in the open, and a fix made there reaches every state that uses it. For a state still choosing a work-requirement system, or running its own, that is a reason to look at OSCER where it fits: it is free to adopt, open to inspection, and an improvement made for one state is available to every other.

## Test your own system

The [suite](https://github.com/lakeraven/aian-exemption-tests) is meant to run where the system lives: in the state's or vendor's own test environment, against the system as the state has configured it, since configuration decides much of how this exemption behaves. A few rules make that safe:

- **Synthetic people only.** Never run it against production, where a test applicant could become a real case and receive a real notice.
- **Your results stay yours.** The suite runs in your own environment, with its own test database. What you publish, if anything, is your choice.
- **Start with a baseline.** On a first run, every case that depends on a fact your system can't accept fails, and the failure message names the missing fact. That list is your gap analysis. Then fail a release if the count gets worse.

## How we can help

Lakeraven builds software for Indian health care providers, and we wrote the suite to be useful to whoever runs a state's system. We can help a state or its systems vendor:

- **Run the suite privately** against a configured system before release, and turn the failures into a prioritized fix list.
- **Write the adapter** that connects the suite to a specific eligibility platform, so it can run on every release.
- **Adopt and configure OSCER** for the AI/AN exemption, for a state that runs its own system, and contribute what we build back to the open-source project.
- **Design the connection to tribal and Indian health sources,** working with tribes on consent and data ownership, so the system can ask before it asks the person.

We will also keep contributing to open-source engines through their maintainers' own process, and we'd like to help fill in the AI/AN row of Code for America's exemption data-sources list.

If you run a state eligibility system, build or operate one, or run a tribal or urban Indian health program, we'd like to hear what your system does with these 26 people. [Get in touch](/contact/).

*Lakeraven builds software for Indian health care providers.*

## References

<table class="usa-table usa-table--borderless usa-table--striped fn-table">
<thead><tr><th scope="col">#</th><th scope="col">Source</th><th scope="col">What it says</th></tr></thead>
<tbody>
<tr id="ref-1"><td>1</td><td><a href="https://codeforamerica.org/news/blueprinting-medicaid-work-requirements/">Code for America, "Blueprinting Medicaid Work Requirements", September 2025</a></td><td>The Medicaid work-requirements service blueprint. It says AI/AN status "is already asked on Medicaid applications" and urges states to "decide which data sources are most important to integrate first." <a href="#cite-1" class="fn-back" aria-label="Back to reference 1 in the text">↩</a></td></tr>
<tr id="ref-2"><td>2</td><td><a href="https://www.govinfo.gov/content/pkg/FR-2026-06-29/pdf/C1-2026-11094.pdf">42 CFR 435.557, as corrected at 91 FR 39028, 29 June 2026</a></td><td>Data first ((b), (c)(1)); never deny only because documents don't exist ((b)(2)); no re-verification before the next renewal unless something changed ((d)(4)). It names no tribal data source and requires no data sharing with tribes. Our <a href="/blog/aian-medicaid-exemption/#what-states-must-do-first">explainer</a> covers these duties in full. <a href="#cite-2" class="fn-back" aria-label="Back to reference 2 in the text">↩</a></td></tr>
<tr id="ref-3"><td>3</td><td><a href="https://www.nextgov.com/digital-government/2026/07/cms-quietly-moved-medicaid-technology-project-federal-data-hub-new-eligibility-requirements-approach/415106/">Nextgov/FCW, "CMS quietly moved a Medicaid technology project to a federal data hub as new eligibility requirements approach", July 2026</a></td><td>CMS is folding its Eligibility Made Easy (Emmy) work into the Federal Data Services Hub. See also CMS's <a href="https://www.cms.gov/medicaid-chip/community-engagement-support/eligibility-made-easy">Eligibility Made Easy page</a>. <a href="#cite-3" class="fn-back" aria-label="Back to reference 3 in the text">↩</a></td></tr>
<tr id="ref-4"><td>4</td><td><a href="https://www.nihb.org/wp-content/uploads/2026/07/TTAG-Letter-Re-CMS-2454-IFC-Final.pdf">CMS Tribal Technical Advisory Group, letter to CMS on CMS-2454-IFC, 8 July 2026</a></td><td>Asks CMS to "advise states to share data with Tribal entities within their borders" (page 3). A request, not a rule. <a href="#cite-4" class="fn-back" aria-label="Back to reference 4 in the text">↩</a></td></tr>
<tr id="ref-5"><td>5</td><td><a href="https://github.com/lakeraven/aian-exemption-tests/tree/main/results">lakeraven/aian-exemption-tests, results for OSCER at commit eccbedb</a></td><td>Full output of the API run (10 of 26 correct) and the batch-upload run (6 of 26), with the reason for each failure. <a href="#cite-5" class="fn-back" aria-label="Back to reference 5 in the text">↩</a></td></tr>
<tr id="ref-6"><td>6</td><td><a href="https://github.com/navapbc/oscer/blob/eccbedb2932807309446c433428f0dd5744d06b6/reporting-app/app/services/exclusion_types_loader.rb">navapbc/oscer, exclusion_types_loader.rb, commit eccbedb</a></td><td>The default exclusion order runs "high durability -&gt; low", with the American Indian or Alaska Native exclusion first. <a href="#cite-6" class="fn-back" aria-label="Back to reference 6 in the text">↩</a></td></tr>
</tbody>
</table>
