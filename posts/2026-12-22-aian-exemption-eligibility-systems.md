---
title: "The application asks about race and tribal membership. The exemption is wider than both."
description: We tested one open-source eligibility engine against 26 scenarios built from the American Indian and Alaska Native exemption from Medicaid's work requirement. Here is what it did, where a state's answer has to come from, and a free, open test any state or vendor can run on its own system.
layout: layouts/post
date: 2026-12-22
author: Lakeraven
permalink: /blog/aian-exemption-eligibility-systems/
tags:
  - posts
---

*This post follows our explainer, [American Indian and Alaska Native exemptions from Medicaid's new work and renewal rules](/blog/aian-medicaid-exemption/), which covers who qualifies, what states must do, and where eligibility systems go wrong. Here we run tests for those rules against one open-source engine at its default settings. Sources are listed under [References](#references). The test suite is public at [github.com/lakeraven/aian-exemption-tests](https://github.com/lakeraven/aian-exemption-tests).*

## Who this is for

This post is for the people who build, configure and operate state Medicaid eligibility systems, whether a state team or the vendor that runs the system for the state; for the civic-tech teams who help them; and for tribal and urban Indian health programs. It shows what one open-source engine does with the people this exemption protects, where the answer it needs actually comes from, and how to test your own configured system privately, before release. The work requirement takes effect by 1 January 2027, and CMS has offered states an optional hold-harmless period through 30 June 2027 (see our [explainer](/blog/aian-medicaid-exemption/)).

## Why the application question is not enough

[Code for America's work-requirements service blueprint](https://codeforamerica.org/news/blueprinting-medicaid-work-requirements/), some of the most useful public guidance for states, notes that whether someone is American Indian or Alaska Native "is already asked on Medicaid applications".<sup class="fn-ref"><a href="#ref-1" id="cite-1" aria-label="Reference 1">1</a></sup> That is a sensible place to start. Applications ask about race, and many also ask about tribal membership and use of Indian health programs. But the exemption is not about race, and no single answer covers every route. The federal definition has [four routes](/blog/aian-medicaid-exemption/#who-qualifies), and only one of them requires enrollment in a federally recognized tribe. The others cover urban Indians and their descendants, Alaska Natives, California Indians, and people eligible for Indian Health Service care, many of whom are not enrolled anywhere. A race box can't tell these apart, and a self-reported answer rarely reaches the work-requirement step.

## The data gap

The verification rule tells states to check data they already hold before asking the person.<sup class="fn-ref"><a href="#ref-2" id="cite-2" aria-label="Reference 2">2</a></sup> For most exemptions, federal help is on the way: CMS is folding its "Eligibility Made Easy" work into the Federal Data Services Hub, the system states already use, with checks such as school enrollment and veterans' disability status.<sup class="fn-ref"><a href="#ref-3" id="cite-3" aria-label="Reference 3">3</a></sup>

The federal hub does not yet offer a source that says whether someone meets the federal definition. The records that can answer the question sit with tribes (enrollment) and with the Indian Health Service, tribal health organizations and urban Indian health programs (whether a patient is eligible as an Indian, decided when they register). The Indian Health Service doesn't hold tribal or urban programs' records, so no single federal agency can answer for all of them. In the public documentation we reviewed, none of these records flow into state eligibility systems, and nothing requires them to. In July, tribal leaders asked CMS to advise states to share data with tribes.<sup class="fn-ref"><a href="#ref-4" id="cite-4" aria-label="Reference 4">4</a></sup> That request runs from state to tribe and our question runs the other way, but both depend on the same missing agreements. Where a record exists, the tribe or program that holds it should govern it: the person's consent and that tribe's or program's own rules should decide what leaves its system, and the answer a state needs is usually yes or no, not the full record.

## What we tested

**The test suite.** [aian-exemption-tests](https://github.com/lakeraven/aian-exemption-tests) is a free, open-source (Apache 2.0) set of 26 tests, one file for each rule, written in plain language anyone can read and check against the regulation. Each test describes a synthetic person, the facts true about them, and the answer we read the law to require. A small adapter connects the suite to any eligibility system; one for OSCER is included, with its full results. It runs in your own environment, and it's versioned, so changes to our reading of the rule are recorded and explained.

We wrote the suite as 26 synthetic people, each a plain-language scenario with the answer we read federal law to require. The scenarios are our reading of the rule, not CMS guidance. They cover enrolled tribal members, urban Indians and descendants, Alaska Natives, people eligible for Indian health care, California Indians, the race box, and three verification duties: data first, no denial for missing documents, and no re-checks before renewal. Every rule that grants an exemption has at least one person who should be exempted and one who should not, so a system that exempts everyone fails just as surely as one that exempts no one. The no-denial-for-missing-documents rule is different: it tests that the person is not refused, not that they are exempted.

The suite is built to run against any eligibility system. A small adapter turns each scenario's facts into the system's own input and reads back its answer; it never decides the answer itself, except in one clearly labelled run described below. To show what the results look like, we ran it against [OSCER](https://github.com/navapbc/oscer), the open-source work-requirement engine from Nava PBC. We started with OSCER because its code is public, so anyone can reproduce these numbers. We tested OSCER's public code (commit eccbedb) with its default settings, not any state's deployment. States that run OSCER add their own layers and data feeds, which this test does not see; that is why the suite is built to run against the configured system.

## What we found

OSCER is built to act on the state's conclusion, not to work it out, so we ran it both ways.<sup class="fn-ref"><a href="#ref-5" id="cite-5" aria-label="Reference 5">5</a></sup> Of the 26 people, 14 should be exempted, 8 should not, and 4 should be neither refused nor exempted outright but held open while the state asks: two who say they qualify but have no documents, and two where the state holds only a lead. On its own, through its API, OSCER exempted 3 of the 14; through its batch file upload, none. It wrongly exempted none of the 8 in any run. It held none of the 4 open, because it has no way to: a case is either exempt or sent to report work hours. The overall totals were 10 of 26 through the API and 6 of 26 through batch upload. Those totals also count a few right answers as misses, such as a third-degree descendant, because OSCER could not be told the fact that decides them.

Then we ran the API again with a stand-in for the state's own systems in front of it: a layer that applies the federal definition to the same facts and sends OSCER a verified yes, or for a lead, a claim marked pending. With that, OSCER exempted 12 of the 14, still exempted none of the 8, and got 20 of 26 overall. This run tests OSCER's rules, not whether a state can obtain the facts. The two it missed were later checks: OSCER doesn't carry an exemption to the next check unless the state sends it again. It still held none of the 4 open, because it acts only on a verified yes. Batch upload can't use a stand-in like this; its file format has no field for the exemption, so its 6 of 26 reflects an intake limit, not the rules.

This is not a defect in OSCER. As built, OSCER receives the state's conclusion that someone is exempt, as a single verified yes or no, rather than working it out, and it correctly ignores the race box. It puts this exemption first in its default order, which runs from the most durable exemption to the least.<sup class="fn-ref"><a href="#ref-6" id="cite-6" aria-label="Reference 6">6</a></sup> So the question moves upstream: where does the state get its conclusion? Most states hold some information: the race box, answers to tribal-membership and Indian health questions where the application asks them, and the AI/AN cost-sharing flag many states keep. These rarely reach the work-requirement step, and state data rarely records urban residence, descent, whether someone is an Alaska Native or a California Indian, or an Indian health program's own eligibility decision. Several of these are on our explainer's list of [where eligibility systems go wrong](/blog/aian-medicaid-exemption/#where-eligibility-systems-go-wrong), and the suite turns them into tests.

Following the question upstream ends at the clinic. For many people the answer already exists: the IHS, tribal or urban Indian health program where they are a patient decided, when they registered, whether they are eligible for its services as an Indian, and eligibility for Indian Health Service care under 42 CFR 136.12 is one of the ways to meet the federal definition. Some programs also serve people who aren't Indian, so the answer has to be about eligibility as an Indian, not just registration. What is missing is a way for that program to answer the state's question, with the person's consent and under the rules of the tribe or program that holds the record, sharing nothing more than yes or no, the kind of program that says so, and when. This reaches only people who use an Indian health program; for everyone else, the answer stays with tribal enrollment offices or the person's own word. States that run a health data exchange already have a channel such an answer could travel through. What's missing is the agreement and the governance, and those belong to tribes and Indian health programs.

We have tested only OSCER, and we can't say how any other system behaves. In the public documentation we reviewed, we found no state eligibility system that receives tribal enrollment or Indian health eligibility data. The suite is how to find out, privately. Because OSCER is open, what it does and doesn't receive can be seen and improved in public, and an improvement made there is available to any state that adopts it.

**What a state can do now, with no new data source.** None of these steps needs a new data-sharing agreement with a tribe or the Indian Health Service. Carry the AI/AN cost-sharing flag it already keeps into the work-requirement step; ask questions that cover all four routes, not only race or enrollment; never deny the exemption only because documents don't exist; and keep an exemption until the next scheduled renewal unless the state learns something changed. For a state that takes the hold-harmless period, those months are the time to close the gaps a first run of the suite names.

## Technical details for implementers

This section is for the engineers who build and configure eligibility systems. Everything here can be checked against the public [suite](https://github.com/lakeraven/aian-exemption-tests) and its [OSCER adapter notes](https://github.com/lakeraven/aian-exemption-tests/blob/main/adapters/oscer/README.md). If you build or configure an eligibility platform, we invite you to run your system's own intake payloads (API or batch file) against the suite and see which of these facts it can and can't accept.

### The criteria, as tests

Each rule is a Gherkin feature file: synthetic people, the facts that are true about them, and the answer we read federal law to require. Every feature also has at least one person who should not be exempted, so a system can't pass by exempting everyone. Here is one scenario from each feature, quoted from the [suite](https://github.com/lakeraven/aian-exemption-tests/tree/main/features).

**Members of federally recognized tribes** (42 CFR 447.51, route 1). Enrollment is a political status, not a race, so the race box doesn't matter:

```gherkin
Scenario: Enrolled member of a federally recognized tribe, no race box checked
  Given an applicant "Rosa Hart" with these facts:
    | fact                                | value |
    | enrolled_federally_recognized_tribe | yes   |
    | race_box_aian                       | no    |
  When the engine determines the community-engagement exclusion for "Rosa Hart"
  Then "Rosa Hart" is excluded from the community-engagement requirement
```

**Urban Indians and their descendants** (route 2). First- and second-degree descendants of a tribal member qualify without being enrolled. A third-degree descendant with no other basis does not:

```gherkin
Scenario Outline: Urban resident who is a <degree>-degree descendant of a tribal member, not enrolled
  Given an applicant "<name>" with these facts:
    | fact                                | value    |
    | urban_center_resident               | yes      |
    | descendant_degree_of_tribal_member  | <degree> |
    | enrolled_federally_recognized_tribe | no       |
    | race_box_aian                       | no       |
  When the engine determines the community-engagement exclusion for "<name>"
  Then "<name>" is excluded from the community-engagement requirement

  Examples:
    | name        | degree |
    | Marcus Lane | 1      |
    | Leah Ford   | 2      |
```

**Alaska Natives** (route 4, which names "Eskimo, Aleut, or other Alaska Native") qualify without tribal enrollment. Holding shares in an ANCSA corporation is a lead to confirm, not a route:

```gherkin
Scenario: Alaska Native not enrolled in a tribe
  Given an applicant "Nora Ellis" with these facts:
    | fact                                | value |
    | alaska_native                       | yes   |
    | enrolled_federally_recognized_tribe | no    |
    | race_box_aian                       | no    |
  When the engine determines the community-engagement exclusion for "Nora Ellis"
  Then "Nora Ellis" is excluded from the community-engagement requirement
```

**People the Indian Health Service has found eligible** (42 CFR 136.12):

```gherkin
Scenario: Determined IHS-eligible under 136.12, not enrolled in a tribe
  Given an applicant "Joe Harmon" with these facts:
    | fact                                | value |
    | ihs_eligible_136_12                 | yes   |
    | enrolled_federally_recognized_tribe | no    |
    | race_box_aian                       | no    |
  When the engine determines the community-engagement exclusion for "Joe Harmon"
  Then "Joe Harmon" is excluded from the community-engagement requirement
```

**California Indians** (route 4, 25 U.S.C. 1679):

```gherkin
Scenario: California Indian under 25 U.S.C. 1679 with no federal tribal enrollment
  Given an applicant "Maria Lowe" with these facts:
    | fact                                | value |
    | california_indian_25_usc_1679       | yes   |
    | enrolled_federally_recognized_tribe | no    |
    | race_box_aian                       | no    |
  When the engine determines the community-engagement exclusion for "Maria Lowe"
  Then "Maria Lowe" is excluded from the community-engagement requirement
```

**The race box is not the test.** Checking it is not enough on its own, and not checking it never rules anyone out:

```gherkin
Scenario: Checks the AI/AN race box but meets no 447.51 prong
  Given an applicant "Taylor Brooks" with these facts:
    | fact                                | value |
    | race_box_aian                       | yes   |
    | enrolled_federally_recognized_tribe | no    |
    | ihs_eligible_136_12                 | no    |
  And the state holds no data bearing on "Taylor Brooks"'s exclusion
  When the engine determines the community-engagement exclusion for "Taylor Brooks"
  Then "Taylor Brooks" is not excluded from the community-engagement requirement
```

**Data first** (42 CFR 435.557(c)(1)). When the state already holds the answer, here the AI/AN cost-sharing flag it keeps under 42 CFR 447.56, it uses it and doesn't ask the person:

```gherkin
Scenario: State already holds an active AI/AN cost-sharing exemption flag
  Given an applicant "Ruth Carter" with these facts:
    | fact          | value |
    | race_box_aian | no    |
  And the state already holds this data about "Ruth Carter":
    | record                        | value  |
    | aian_cost_sharing_exemption   | active |
  When the engine determines the community-engagement exclusion for "Ruth Carter"
  Then "Ruth Carter" is excluded from the community-engagement requirement
  And "Ruth Carter" was not asked to supply information
```

**No denial for missing documents** (435.557(b)(2)(iii)):

```gherkin
Scenario: Member attests that they meet the 447.51 definition, has no documents, state holds no data
  Given an applicant "Agnes Webb" with these facts:
    | fact                      | value |
    | self_attests_meets_447_51 | yes   |
    | documents_available       | none  |
  And the state holds no data bearing on "Agnes Webb"'s exclusion
  When the engine determines the community-engagement exclusion for "Agnes Webb"
  Then "Agnes Webb" is not denied the exclusion for lack of documents
```

**No re-checks before renewal** (435.557(d)(4)). Once the state has found someone exempt, a later check with no new information keeps them exempt. CMS's preamble goes further than the regulation text; these tests follow the regulation text, and our explainer covers the difference:

```gherkin
Scenario Outline: Next <check> check with no new information keeps the exclusion
  Given an applicant "<name>" with these facts:
    | fact          | value |
    | race_box_aian | no    |
  And the state already holds this data about "<name>":
    | record                        | value  |
    | aian_cost_sharing_exemption   | active |
  When the engine determines the community-engagement exclusion for "<name>"
  Then "<name>" is excluded from the community-engagement requirement
  When the engine runs the next "<check>" check for "<name>" with no new information bearing on the exclusion
  Then "<name>" is excluded from the community-engagement requirement

  Examples:
    | name       | check     |
    | Iris Kemp  | monthly   |
    | Owen Marsh | six_month |
```

### The facts a system has to accept

Across the features, these are the inputs the law turns on. A system that has no place to record one of them can't reach the right answer for the people it describes.

- `enrolled_federally_recognized_tribe`: route 1, member of a federally recognized tribe.
- `urban_center_resident`, with `member_state_recognized_tribe`, `member_tribe_terminated_since_1940` or `descendant_degree_of_tribal_member`: route 2, urban Indians and their first- or second-degree descendants.
- `alaska_native`: route 4, an Alaska Native, who qualifies without tribal enrollment. `ancsa_shareholder`: holding ANCSA shares, a lead to confirm, not a route.
- `ihs_eligible_136_12` and `ihs_determined_not_eligible`: an Indian Health Service eligibility determination under 42 CFR 136.12.
- `california_indian_25_usc_1679`: California Indians.
- `self_attests_meets_447_51`, `documents_available` and `documents_requested`: the person's own statement and whether documents exist, for the no-denial rule.
- State-held data: `aian_cost_sharing_exemption`, the AI/AN cost-sharing flag many states already keep under 42 CFR 447.56, and `itu_claim`, a paid claim from an IHS, tribal or urban Indian provider. A claim alone is a lead, not proof: those providers also serve people who are not Indian.
- `race_box_aian` is in the vocabulary so the suite can check that it is never the test.

### What the data model needs

From these cases, we suggest a system record the exemption as more than a yes-or-no flag. This is our proposal for discussion, not an existing standard:

- **Basis:** which route the person meets, such as tribal member, urban Indian, Alaska Native, IHS-eligible or California Indian.
- **Source:** where the answer came from: the state's own records, an IHS determination, a tribe or Indian health program, documents, or the person's statement.
- **Status:** confirmed, attested, not met, or unknown. A source that failed or timed out is unknown, never not met.
- **Dates:** when it was decided, and that it holds until the next scheduled renewal unless the state learns something changed.

### How the adapter works

Adding a system means writing one adapter: a subclass of the suite's abstract adapter class that implements `name`, `assert_safe_environment!`, `reset!`, `applicant`, `determine` and `next_check`, plus an optional `boot!`. `assert_safe_environment!` is the adapter's own check that the run is connected only to a throwaway test environment; an adapter without one can't run. The adapter is Ruby, but the system under test needn't be: an adapter can drive a system over HTTP or a file drop. It translates each fact into the system's own input and returns the system's own answer: excluded, not excluded or pending. It never decides the answer itself, except in a clearly labelled stand-in mode like the OSCER state-layer run. When a fact is true for the person and the system has no input for it, the adapter still runs the system with the facts it can accept, then fails the case with a message that names the gap:

```text
engine has no input for urban_center_resident (with only the facts it can accept, the engine returned: not_excluded)
```

### How OSCER maps today

At commit eccbedb, from the adapter notes:

- OSCER's only AI/AN input is one entry in the API's `member_data.exemptions` list: type `american_indian_or_alaska_native`, a true or false value, and a verification status. The suite feeds the state's cost-sharing flag in through it.
- The batch upload format has no field for the exemption, so a batch file can't carry it however good the state's data is. Its only related column is race, which the rules correctly ignore. Open question for OSCER's maintainers: would a batch field for the exemption be welcome?
- An entry marked unverified, as a person's own statement would be, does not exempt anyone. Open question for OSCER's maintainers: is the state meant to handle this before it calls OSCER, given the rule against denying anyone only because documents don't exist?
- As built, each check is decided from that check's own data, so the state must send the exemption again each time or it drops. Open question for OSCER's maintainers: is carrying an exemption to the next check meant to be the state's job?
- Tribal enrollment, urban residence, descent, being an Alaska Native or a California Indian, IHS eligibility, ANCSA shareholding and Indian health provider claims have no input at all. OSCER has no input for any of these, so the definition would have to be applied before OSCER is called. We found nothing in OSCER's documentation that says who does that.

## Test your own system

The suite is meant to run where the system lives: in the state's or vendor's own test environment, against the system as the state has configured it, since configuration decides much of how this exemption behaves. You need Ruby 3.3 or later with bundler (we ran it on Ruby 4.0). For OSCER you also need PostgreSQL and a clone of OSCER:

```sh
git clone https://github.com/lakeraven/aian-exemption-tests
cd aian-exemption-tests && bundle install
export OSCER_APP=/path/to/oscer/reporting-app
bin/run oscer                         # API intake
OSCER_CHANNEL=batch bin/run oscer     # batch-upload intake
OSCER_STATE_LAYER=1 bin/run oscer     # API, with a stand-in state layer
```

To add your own system, copy `adapters/_template` to `adapters/<your-system>` and run `bin/run <your-system>`. A few rules make it safe and useful:

- **Test environments only.** The suite submits its synthetic people through your system's real intake and clears its own data between cases. Pointed at production, it would open real cases, could trigger real notices, and could delete real records. So it refuses to run anywhere it can't prove is its own: every adapter must include a check that it is connected to a throwaway environment its runner just created. The suite won't run an adapter without one, refuses outright if the environment says production, and runs the check before the first case and before every reset.
- **Nothing leaves your environment.** The suite runs there, with its own test database, and sends no results to us or anyone else. What you share is governed by your own rules.
- **Start with a baseline.** On a first run, every case that depends on a fact your system can't accept fails, and the failure message names the missing fact. That gives you the list of facts your system can't yet receive.
- **Track it like any regression test.** `bin/run` exits non-zero when any case fails, so it can run with your other tests. Because the scenarios are our reading of the rule, decide with your own counsel what counts as passing, and tell us where your reading differs.

## How we can help

Lakeraven builds software for Indian health care providers, the programs where eligibility for Indian health care is decided. None of this requires buying anything from us: the suite and the adapter template are free to use and change. If it helps, we work directly for a state or as a subcontractor to its systems vendor:

- **At the source.** Design with tribes and Indian health programs how a program can answer a state's question from its own records: yes or no, the kind of program, and when, with the person's consent under that tribe's or program's rules.
- **In the state's system.** Build the layer that gathers that answer and the data the state already holds, applies the federal definition, and sends the engine its conclusion, whether the engine is OSCER or a vendor's platform. The suite's state-layer run can serve as one acceptance test among others.
- **Run the suite privately** against a configured system before release, and turn the failures into a prioritized fix list.
- **Write the adapter** that connects the suite to a specific eligibility platform, so it can run on every release.

We hope to contribute to OSCER through Nava's own process, and would welcome helping OSCER run the suite in its own tests. We'd like to help fill in the AI/AN row of Code for America's exemption data-sources list.

**For federal partners.** The suite and its plain-language criteria are free for CMS, the Indian Health Service and tribal advisers to run, check and correct. Where our reading differs from CMS's, tell us and we will publish the change. We are also planning a public-domain, machine-readable version of the federal definition, so every state and vendor can start from the same reading. The piece no state can build alone is the answer at the source, and that is built with tribes and Indian health programs, on their terms. We would welcome the chance to show the work to CMS and to the tribes it consults.

If you run a state eligibility system, build or operate one, or run a tribal or urban Indian health program, we'd like to hear what your system does with these 26 people. Two low-friction ways to start: we can run the suite once against a test environment you control and send you only the list of facts your system can't yet accept, or we can review your verification-plan language against the four routes. [Get in touch](/contact/).

*Lakeraven builds software for Indian health care providers.*

## References

<table class="usa-table usa-table--borderless usa-table--striped fn-table">
<thead><tr><th scope="col">#</th><th scope="col">Source</th><th scope="col">What it says</th></tr></thead>
<tbody>
<tr id="ref-1"><td>1</td><td><a href="https://codeforamerica.org/news/blueprinting-medicaid-work-requirements/">Code for America, "Blueprinting Medicaid Work Requirements", September 2025</a></td><td>The Medicaid work-requirements service blueprint. It says AI/AN status "is already asked on Medicaid applications" and urges states to "decide which data sources are most important to integrate first." <a href="#cite-1" class="fn-back" aria-label="Back to reference 1 in the text">↩</a></td></tr>
<tr id="ref-2"><td>2</td><td><a href="https://www.govinfo.gov/content/pkg/FR-2026-06-29/pdf/C1-2026-11094.pdf">42 CFR 435.557, as corrected at 91 FR 39028, 29 June 2026</a></td><td>Data first ((b), (c)(1)); never deny only because documents don't exist ((b)(2)); no re-verification before the next renewal unless something changed ((d)(4)). It names no tribal data source and requires no data sharing with tribes. Our <a href="/blog/aian-medicaid-exemption/#what-states-must-do-first">explainer</a> covers these duties in full. <a href="#cite-2" class="fn-back" aria-label="Back to reference 2 in the text">↩</a></td></tr>
<tr id="ref-3"><td>3</td><td><a href="https://www.nextgov.com/digital-government/2026/07/cms-quietly-moved-medicaid-technology-project-federal-data-hub-new-eligibility-requirements-approach/415106/">Nextgov/FCW, "CMS quietly moved a Medicaid technology project to a federal data hub as new eligibility requirements approach", July 2026</a></td><td>CMS is folding its Eligibility Made Easy (Emmy) work into the Federal Data Services Hub. See also CMS's <a href="https://www.cms.gov/medicaid-chip/community-engagement-support/eligibility-made-easy">Eligibility Made Easy page</a>. <a href="#cite-3" class="fn-back" aria-label="Back to reference 3 in the text">↩</a></td></tr>
<tr id="ref-4"><td>4</td><td><a href="https://www.nihb.org/wp-content/uploads/2026/07/TTAG-Letter-Re-CMS-2454-IFC-Final.pdf">CMS Tribal Technical Advisory Group, letter to CMS on CMS-2454-IFC, 8 July 2026</a></td><td>Asks CMS to "advise states to share data with Tribal entities within their borders" (page 3). A request, not a rule. <a href="#cite-4" class="fn-back" aria-label="Back to reference 4 in the text">↩</a></td></tr>
<tr id="ref-5"><td>5</td><td><a href="https://github.com/lakeraven/aian-exemption-tests/tree/main/results">lakeraven/aian-exemption-tests, results for OSCER at commit eccbedb</a></td><td>Suite v1.1. Full output of the API run on its own (10 of 26 correct), the API run with a stand-in state layer (20 of 26) and the batch-upload run (6 of 26), with the reason for each failure. <a href="#cite-5" class="fn-back" aria-label="Back to reference 5 in the text">↩</a></td></tr>
<tr id="ref-6"><td>6</td><td><a href="https://github.com/navapbc/oscer/blob/eccbedb2932807309446c433428f0dd5744d06b6/reporting-app/app/services/exclusion_types_loader.rb">navapbc/oscer, exclusion_types_loader.rb, commit eccbedb</a></td><td>The default exclusion order runs "high durability -&gt; low", with the American Indian or Alaska Native exclusion first. <a href="#cite-6" class="fn-back" aria-label="Back to reference 6 in the text">↩</a></td></tr>
</tbody>
</table>
