---
title: "AI/AN status is already on the application. Here's why that isn't enough."
description: Why eligibility systems miss American Indian and Alaska Native people who are exempt from Medicaid's work requirement, what a correct system does, and a free, open test any state or vendor can run against its own system.
layout: layouts/post
date: 2026-12-18
author: Lakeraven
permalink: /blog/aian-exemption-eligibility-systems/
tags:
  - posts
---

*Sources are numbered and listed under [References](#references) at the end. The test suite described here is public at [github.com/lakeraven/aian-exemption-tests](https://github.com/lakeraven/aian-exemption-tests).*

## A person the system misses

Picture a woman who is an enrolled citizen of a tribe based two states away. She lives and works in another state, gets her care at an urban Indian clinic there, and is on Medicaid. Under federal law she is exempt from Medicaid's new work requirement, and she keeps her yearly renewal instead of moving to renewals every six months.<sup class="fn-ref"><a href="#ref-1" id="cite-1" aria-label="Reference 1">1</a>,<a href="#ref-2" id="cite-2" aria-label="Reference 2">2</a></sup> Her state's eligibility system has no record of her tribe. It has no way to ask her tribe, and no rule that tells it to try. Unless she knows to speak up and has the right paper on hand, the system treats her like anyone else. She gets a notice to report work hours. If she misses it, she can lose coverage she was never supposed to risk.

She is not a rare case. About 87% of Native people live outside tribal areas such as reservations.<sup class="fn-ref"><a href="#ref-3" id="cite-3" aria-label="Reference 3">3</a></sup> A tribal policy leader told KFF Health News that a Navajo Nation citizen living in Connecticut "may have a difficult time being identified by the state."<sup class="fn-ref"><a href="#ref-4" id="cite-4" aria-label="Reference 4">4</a></sup> The federal definition covers members of every federally recognized tribe, wherever the tribe is based. A system that only knows its own state's tribes will miss people the law protects.

This article is for the people who build, configure and operate state Medicaid eligibility systems, whether a state team or the vendor that runs the system for the state; for the civic-tech teams who help them; and for tribal and urban Indian health programs. It explains what the law asks for, where today's data and tools stop, and how any state or vendor can test its own configured system against the cases that matter most, privately and before release.

## Why this exemption comes first

H.R. 1 requires many Medicaid expansion adults to show 80 hours a month of work or other activity. It also lists people who are exempt. American Indians and Alaska Natives are one of those groups. The rule says a person is exempt if they "meet the definition of Indian at § 447.51."<sup class="fn-ref"><a href="#ref-1" aria-label="Reference 1">1</a></sup>

Tribal membership and Indian health eligibility are long-lasting statuses. They don't end when a job ends or a pregnancy ends. OSCER, the open-source work-requirement engine from Nava PBC, reflects this: it puts the AI/AN exemption first in its default exemption order, which runs from the most durable status to the least.<sup class="fn-ref"><a href="#ref-5" id="cite-5" aria-label="Reference 5">5</a></sup>

## What the leading guidance covers

Code for America has done some of the most useful public work on how states can carry out these rules. Its Medicaid work-requirements service blueprint (September 2025) and its guide for states (August 2025, updated July 2026) push the same sound idea: use data the state already has, so people don't have to prove things the state can look up.<sup class="fn-ref"><a href="#ref-6" id="cite-6" aria-label="Reference 6">6</a>,<a href="#ref-7" id="cite-7" aria-label="Reference 7">7</a></sup> The guide says that "the agency should try to identify compliance through available data sources before asking the applicant for information." The blueprint urges states to "decide which data sources are most important to integrate first." It lists the full set of Indian groups the law names ("Indian, Urban Indian, California Indian, or IHS eligible Indian"), and points out that forms should ask only what is needed.

On how to find AI/AN members, the blueprint says one thing: this status "is already asked on Medicaid applications," and that answer could be used to decide the exemption. That is a good starting point. The rest of this article is about what the guidance doesn't yet cover.

## Why the application question is not enough

The question most applications ask is about race. The exemption is not about race. It turns on a legal and political status. 42 CFR 447.51 gives four ways to qualify:<sup class="fn-ref"><a href="#ref-8" id="cite-8" aria-label="Reference 8">8</a></sup>

- Member of a federally recognized tribe, including Alaska Native villages and corporations.
- Urban Indian: lives in an urban center and is a member of any tribe (including state-recognized or terminated tribes), a child or grandchild of a member, or an Alaska Native.
- Considered an Indian by the Secretary of the Interior.
- Considered an Indian by the Indian Health Service for health care, which includes California Indians and many people who are not enrolled anywhere.

Only the first route needs enrollment in a federally recognized tribe. A race box can't tell these routes apart. Some people check it who don't qualify, and many who qualify don't check it, or skip the optional race question altogether. Our [companion explainer](/blog/aian-medicaid-exemption/#who-qualifies) covers the four routes in plain language.

## What the federal rule asks for

The verification rule, 42 CFR 435.557, sets three duties that matter most here:<sup class="fn-ref"><a href="#ref-9" id="cite-9" aria-label="Reference 9">9</a></sup>

- **Data first.** Check reliable information the state already holds before asking the person for anything.
- **No denial for missing papers.** When no documents are reasonably available, accept other information, such as the person's own statement. Never deny or end coverage only because documents don't exist.
- **No re-checks.** Once a person is found exempt, don't re-verify before the next scheduled renewal unless the state learns something changed. In the rule's preamble, CMS says states may not re-verify American Indian status at all.<sup class="fn-ref"><a href="#ref-10" id="cite-10" aria-label="Reference 10">10</a></sup>

## The data gap

"Data first" only works if there is data to check. For most exemptions, federal help is on the way. In July 2026, Nextgov reported that CMS is folding its "Eligibility Made Easy" (Emmy) tool into the Federal Data Services Hub, the system states already use.<sup class="fn-ref"><a href="#ref-11" id="cite-11" aria-label="Reference 11">11</a></sup> The checks it describes cover things like school enrollment and veterans' disability status.

No federal source covers AI/AN status. The records that can answer the question sit with tribes (enrollment), the Indian Health Service (eligibility for Indian health care), and Indian health programs (visit records). None of those flow into state eligibility systems today. The rule itself doesn't require states to connect to them. Tribal leaders have asked CMS to advise states to share data with tribes, but that is a request, not a rule.<sup class="fn-ref"><a href="#ref-12" id="cite-12" aria-label="Reference 12">12</a></sup>

When a tribal or IHS record does exist, it should be used with care. Tribes own their enrollment data. A member's consent and the tribe's own rules should decide what leaves a tribal system, and the answer a state needs is usually yes or no, not the full record.

## What goes wrong today

### State policy

Our public [state scorecard](/aian-medicaid-scorecard/) grades every state's published policy against ten requirements drawn from these rules, with a quote and link for every finding. As of 20 November 2026, only 2 of the 44 states subject to the rules meet all ten. The median state meets 4. Fifteen states publish policy that contradicts at least one requirement. The most common gaps:

- Six-month renewals with no AI/AN carve-out. This is the requirement states most often contradict outright.
- Covering only enrolled tribal members, and missing urban Indians, descendants, Alaska Natives and California Indians.
- No path for members of tribes from other states.
- Demanding documents the person may not have.
- No commitment not to re-check status at renewals or data matches.

### System behavior

Policy is only half the story. The other half is what the configured system does. We wrote a [test suite](https://github.com/lakeraven/aian-exemption-tests) of 26 synthetic people, each written as a plain-language scenario with an expected answer from federal law. Every rule has at least one person who should be exempted and one who should not, so a system that exempts everyone fails just as surely as one that exempts no one.

The suite is built to run against any eligibility system. A small adapter turns each scenario's facts into the system's own input and reads back its answer; it never decides the answer itself. To show what the results look like, we ran it against [OSCER](https://github.com/navapbc/oscer), the open-source engine from Nava PBC. Because OSCER's code is public, it is the one engine anyone can test this way and check our work against; proprietary eligibility systems can't be examined in the open. We tested OSCER's public code (commit eccbedb) with its default settings, not any state's deployment. A state's configuration and data feeds can change the results, which is why the suite is built to run against the configured system. Through its API, OSCER gave the right answer for 10 of the 26 people. Through its batch file upload, it gave the right answer for 6 of 26.<sup class="fn-ref"><a href="#ref-13" id="cite-13" aria-label="Reference 13">13</a></sup>

The number that matters most is the people it should have exempted and didn't. Through the API, that was 15 people. Through batch upload, it was 17. In both runs, it wrongly exempted no one. Every miss was a person the law protects who would have been sent to report work hours.

This isn't a flaw in one team's code. OSCER is built to receive the state's conclusion that someone is exempt, as a single verified yes or no, not to work it out, and it correctly ignores the race box. The misses come from the shape of the problem: the system can only act on the facts it is given, and today the only AI/AN fact most state data carries is the race box. There is no field for tribal enrollment, IHS eligibility, urban residence or descent, and no way for the member to claim the exemption on their own. Any system fed the same data would make the same misses. Because no state eligibility system receives tribal or IHS data today, we expect proprietary systems to share the same gap. The difference is that OSCER's gap can be seen, tested and fixed in the open, and a fix made there reaches every state that uses it. For a state still choosing a work-requirement system, or running its own, that is a reason to look at OSCER where it fits: it is free to adopt, open to inspection, and an improvement made for one state is available to every other.

## What a correct system does

Here is the behavior any system can be tested against, whoever built or operates it:

- **Asks the right question.** It asks whether the person meets any of the four routes, not their race.
- **Checks tribal and Indian health sources first.** Where a tribe, IHS or an Indian health program can confirm status, the state asks before it asks the person.
- **Accepts the person's word when no source answers.** No source, no documents, still exempt under the state's attestation rules. A source that is down counts as "unknown," never as "no."
- **Never re-checks.** The exemption carries forward until the next scheduled renewal, and renewals stay yearly.
- **Works across state lines.** A member of a tribe based anywhere in the country is treated the same as a member of a local tribe.

None of this requires a state to collect or store tribal enrollment records. It requires a way to ask, and a way to accept an answer.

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

If you run a state eligibility system, build or operate one, or run a tribal or urban Indian health program, we'd like to hear what your system does with the person at the top of this article. [Get in touch](/contact/).

*Lakeraven builds software for Indian health care providers.*

## References

<table class="usa-table usa-table--borderless usa-table--striped fn-table">
<thead><tr><th scope="col">#</th><th scope="col">Source</th><th scope="col">What it says</th></tr></thead>
<tbody>
<tr id="ref-1"><td>1</td><td><a href="https://www.federalregister.gov/documents/2026/06/03/2026-11094/medicaid-program-community-engagement-requirement-for-certain-individuals">42 CFR 435.554(c)(2), in CMS's interim final rule CMS-2454-IFC, 91 FR 33348, 3 June 2026</a></td><td>Anyone who meets the definition of "Indian" in 42 CFR 447.51 is excluded from the work requirement. <a href="#cite-1" class="fn-back" aria-label="Back to reference 1 in the text">↩</a></td></tr>
<tr id="ref-2"><td>2</td><td><a href="https://www.ssa.gov/OP_Home/ssact/title19/1902.htm">Social Security Act section 1902(e)(14)(L)(ii)</a></td><td>The six-month renewal rule for expansion adults doesn't apply to the same American Indian and Alaska Native groups, so they keep renewals every 12 months. <a href="#cite-2" class="fn-back" aria-label="Back to reference 2 in the text">↩</a></td></tr>
<tr id="ref-3"><td>3</td><td><a href="https://minorityhealth.hhs.gov/node/8/revisions/685/view">HHS Office of Minority Health, American Indian/Alaska Native health profile (2020 data), as cited by KFF Health News</a></td><td>About 87% of American Indian and Alaska Native people live outside tribal statistical areas. The link is an archived version of the page. <a href="#cite-3" class="fn-back" aria-label="Back to reference 3 in the text">↩</a></td></tr>
<tr id="ref-4"><td>4</td><td><a href="https://kffhealthnews.org/health-care-costs/medicaid-work-rule-requirement-native-american-north-carolina-exemption-coverage/">KFF Health News, report on how states verify the Native exemption from Medicaid work rules, 13 November 2026</a></td><td>Liz Malerba of the United South and Eastern Tribes on tribal citizens living in other states. <a href="#cite-4" class="fn-back" aria-label="Back to reference 4 in the text">↩</a></td></tr>
<tr id="ref-5"><td>5</td><td><a href="https://github.com/navapbc/oscer/blob/eccbedb2932807309446c433428f0dd5744d06b6/reporting-app/app/services/exclusion_types_loader.rb">navapbc/oscer, exclusion_types_loader.rb, commit eccbedb</a></td><td>The default exclusion order runs "high durability -&gt; low", with the American Indian or Alaska Native exclusion first. <a href="#cite-5" class="fn-back" aria-label="Back to reference 5 in the text">↩</a></td></tr>
<tr id="ref-6"><td>6</td><td><a href="https://codeforamerica.org/news/blueprinting-medicaid-work-requirements/">Code for America, "Blueprinting Medicaid Work Requirements", September 2025</a></td><td>The Medicaid work-requirements service blueprint: integrate the most important data sources first; AI/AN status "is already asked on Medicaid applications"; the Indian groups the law names. <a href="#cite-6" class="fn-back" aria-label="Back to reference 6 in the text">↩</a></td></tr>
<tr id="ref-7"><td>7</td><td><a href="https://codeforamerica.org/resources/work-requirements-implementation-toolkit/">Code for America, "Implementing Medicaid Work Requirements: A Guide for States", August 2025, updated July 2026, in its work requirements implementation toolkit</a></td><td>Agencies should try to identify compliance through available data sources before asking the applicant. <a href="#cite-7" class="fn-back" aria-label="Back to reference 7 in the text">↩</a></td></tr>
<tr id="ref-8"><td>8</td><td><a href="https://www.law.cornell.edu/cfr/text/42/447.51">42 CFR 447.51, definition of "Indian"</a></td><td>Four routes: a member of a federally recognized tribe; an urban Indian; someone the Interior Department considers an Indian; or someone HHS considers an Indian for Indian health care, including California Indians and Alaska Natives. Race is not one of the routes. <a href="#cite-8" class="fn-back" aria-label="Back to reference 8 in the text">↩</a></td></tr>
<tr id="ref-9"><td>9</td><td><a href="https://www.govinfo.gov/content/pkg/FR-2026-06-29/pdf/C1-2026-11094.pdf">42 CFR 435.557, as corrected at 91 FR 39028, 29 June 2026</a></td><td>Data first ((b), (c)(1)); never deny only because documents don't exist ((b)(2)); no re-verification before the next renewal unless something changed ((d)(4)). It names no tribal data source and requires no data sharing with tribes. <a href="#cite-9" class="fn-back" aria-label="Back to reference 9 in the text">↩</a></td></tr>
<tr id="ref-10"><td>10</td><td><a href="https://www.federalregister.gov/documents/2026/06/03/2026-11094/medicaid-program-community-engagement-requirement-for-certain-individuals">Preamble to the interim final rule, 91 FR 33366</a></td><td>CMS: "States will not be required to (and may not) reverify someone's status as an American Indian for exclusion from the community engagement requirement." <a href="#cite-10" class="fn-back" aria-label="Back to reference 10 in the text">↩</a></td></tr>
<tr id="ref-11"><td>11</td><td><a href="https://www.nextgov.com/digital-government/2026/07/cms-quietly-moved-medicaid-technology-project-federal-data-hub-new-eligibility-requirements-approach/415106/">Nextgov/FCW, "CMS quietly moved a Medicaid technology project to a federal data hub as new eligibility requirements approach", July 2026</a></td><td>CMS is folding its Eligibility Made Easy (Emmy) work into the Federal Data Services Hub. See also CMS's <a href="https://www.cms.gov/medicaid-chip/community-engagement-support/eligibility-made-easy">Eligibility Made Easy page</a>. <a href="#cite-11" class="fn-back" aria-label="Back to reference 11 in the text">↩</a></td></tr>
<tr id="ref-12"><td>12</td><td><a href="https://www.nihb.org/wp-content/uploads/2026/07/TTAG-Letter-Re-CMS-2454-IFC-Final.pdf">CMS Tribal Technical Advisory Group, letter to CMS on CMS-2454-IFC, 8 July 2026</a></td><td>Asks CMS to "advise states to share data with Tribal entities within their borders" (page 3). A request, not a rule. <a href="#cite-12" class="fn-back" aria-label="Back to reference 12 in the text">↩</a></td></tr>
<tr id="ref-13"><td>13</td><td><a href="https://github.com/lakeraven/aian-exemption-tests/tree/main/results">lakeraven/aian-exemption-tests, results for OSCER at commit eccbedb</a></td><td>Full output of the API run (10 of 26 correct) and the batch-upload run (6 of 26), with the reason for each failure. <a href="#cite-13" class="fn-back" aria-label="Back to reference 13 in the text">↩</a></td></tr>
</tbody>
</table>
