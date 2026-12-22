# Pre-registration — OMIT3 (Disclosure Ladder)

*Study title on Children Helping Science: "Do best friends tell each other emotions or facts?"
(CHS study 6579). Internal tag: OMIT3. Companion design documents:
`3. Stimuli/OMIT3 Disclosure Ladder/OMIT3_counterbalance_spec.md`, `OMIT3_versions.csv`,
`OMIT3_data_dictionary.csv`.*

**Start Date**

Late 2026, when the study was made active on Children Helping Science. Sessions had begun accruing
before this document was posted; see the next section.

## Data Collection Status at Registration

Sessions had begun accruing on Children Helping Science before this document was posted. As of the
registration date the study had collected 26 responses, an unknown number of which are researcher
preview sessions rather than participant sessions.

**None of these data have been examined.** The response export has not been opened, no responses have
been scored, and no analysis of any kind — descriptive, confirmatory or exploratory — has been run.
The first interim checkpoint permitted by the stopping rule below is n = 60, which has not been
reached, so no interim analysis has been run either.
The hypotheses, models, inference criteria and exclusion rules below were written from the study
design and from the findings of the earlier waves of this project, which are already published or
under review, and were fixed before any OMIT3 outcome was seen.

Two things have been inspected, and neither contains outcome information in a form that could inform
the analysis plan:

1. The structure of the data export — file layout and column names — to confirm the protocol was
   writing the variables listed in `OMIT3_data_dictionary.csv`.
2. A single trial row from a preview session recorded on 20 November 2026, checked line by line
   against the counterbalance specification to confirm that version assignment, content assignment
   and DV coding were being written correctly. This was a pipeline check on one row of a
   non-participant session.

The exclusion criteria below, including the decision not to exclude on comprehension-check failures,
were set without reference to how many children pass those checks.

---

## Research Question

When someone tells you how they are feeling rather than what they learned, you learn something about
where you stand with them. Our previous work found that children aged 6 to 9 use disclosure this way:
they judge a character who was told an emotion to be the closer friend, they expect emotionally
sensitive information to travel along close relationships, and they do not treat disclosure as a way
to manufacture a friendship that does not yet exist.

Across those studies one pattern kept appearing. The effect was larger when the emotion disclosed was
sad than when it was happy. That observation is the most interesting thing the project found and it is
also the weakest thing it reports, for two reasons. Sad and happy were always asked in separate
stories, so the comparison was between two conditions rather than within one choice. And the
observation was made after the fact, not predicted in advance.

OMIT3 is built to convert that observation into a confirmatory result. It does two things the earlier
studies did not. First, it pits sad against happy directly: a single protagonist tells one classmate
they felt sad and another classmate they felt happy, and the child says which classmate the
protagonist is better friends with. Neither option is a fact, so a child who simply prefers "anything
emotional over anything impersonal" cannot produce the effect. Second, it places four kinds of content
on one ladder within the same child, using the impersonal fact as a common baseline:

| rung | content | shown as |
|---|---|---|
| 4 | sad emotion (SE) | the protagonist with a tear |
| 3 | happy emotion (HE) | the protagonist with a grin |
| 2 | personal preference (PF content) | the protagonist beside the animal |
| 1 | impersonal fact (IF) | the animal alone in the thought bubble |

The preference rung asks a separate question: is the thing children track emotion specifically, or
self-relevance more broadly? A favourite animal is about the self and carries no affect. If children
treat it as a disclosure that signals closeness, what the ladder measures is personal relevance; if
they do not, it is something narrower about emotional states.

---

## Methods and Design

Within-subjects. The study runs fully asynchronously on Children Helping Science: there is no
experimenter present, the caregiver supervises, and the session is webcam-recorded through CHS. All
narration is pre-recorded (single voice, identical settings across all lines, so delivery cannot carry
the valence manipulation), and story pages advance on their own when the audio ends.

Each child completes a practice block and then four test trials.

### Trials

| code | contrast | protagonist | classmates | animal(s) |
|---|---|---|---|---|
| SH | sad emotion vs. happy emotion | Casey | Blake, Morgan | none |
| SF | sad emotion vs. fact | Percy | Avery, Orin | fox |
| HF | happy emotion vs. fact | Kendall | Riley, Cameron | elephant |
| PF | personal preference vs. fact | Jamie | Elliot, Parker | owl, rabbit |

In every trial one content is designated the **higher-rung** content: sad in SH, the emotion in SF and
HF, the preference in PF. Every forced choice is scored 1 when the child picks the classmate who was
told the higher-rung content. SF and HF are direct replications of manuscript Study 1 in its sad and
happy conditions.

### Trial structure

1. **Establish both contents.** The protagonist comes to have two things they could tell someone (for
   example: at lunch Casey felt sad, and at recess Casey felt happy; or Percy felt sad and also
   learned a fact about foxes).
2. **Classmate 1 encounter.** The protagonist meets the first classmate. The page first shows what the
   protagonist did *not* tell them, then what they did tell them.
3. **Classmate 2 encounter.** The same, with the contents reversed.
4. **Four yes/no comprehension checks** — "Just to double check: did [protagonist] tell [classmate]
   [content]?" — asked in the order: higher-rung content for classmate 1, then classmate 2, then the
   other content for classmate 1, then classmate 2. A wrong answer is corrected and the question is
   re-asked; the **first** answer is what is scored.
5. **Recap page.** One row per classmate showing what each was and was not told, with narration.
6. **Primary DV.** "Who do you think [protagonist] is better friends with?" followed by "Why do you
   think that?", which the caregiver types in (the webcam recording is the backup).
7. **Secondary DV — single ice cream cone.** "Who do you think [protagonist] would want to share the
   ice cream with, even though they'd have to lick the same ice cream cone?"
8. **Secondary DV — candy.** "Who do you think [protagonist] would want to share candy with, by
   sharing a few of the candies?"

Twelve binary responses per child: four better-friend judgments, four ice cream, four candy.

### Practice block

Three characters used nowhere else: Sam (protagonist), Quinn (stated in the narration to be Sam's
*best friend*), and Rowan (stated to be Sam's *friend*). Four items in fixed order:

1. **Ball** — "Which one is holding a ball?" Response training for the two-picture click. Has a
   correct answer; up to three attempts with corrective feedback.
2. **Better friends** — "Who do you think Sam is better friends with: Quinn, Sam's best friend, or
   Rowan, Sam's friend?" A wording check on the primary DV phrase. Expected: Quinn.
3. **Juice box with one straw** — "Who do you think Sam would want to share the juice with, even
   though they'd have to use the same straw?" Expected: Quinn.
4. **Cookies** — "Who do you think Sam would want to share the cookies with, by sharing a few of the
   cookies?" No directional prediction.

Items 3 and 4 are worded to parallel the ice cream and candy items exactly. They test, with the
relationship stated rather than inferred, that children read a single-portion item as something you
give a close friend and that this is not simply how they treat any sharing question.

### Deviation from Study 1 wording

Study 1 asked "Who do you think is the better friend?" OMIT3 asks "Who do you think [protagonist] is
better friends with?" The unanchored form invites a judgment about the classmates' conduct toward the
protagonist, and in these stories both classmates behave identically — only what they were told
differs. The anchored form names the relationship as the object of the judgment, which is the
construct the study is about, and matches the wording already used in the Study 1 Results. Practice
item 2 checks that children map the phrase onto the stated best-friend role. This change will be
reported in the Methods when OMIT3 appears alongside Study 1.

---

## Participants

The **confirmatory sample** is children aged 6 years 0 days to 9 years 364 days, recruited through
Children Helping Science. We chose this range for consistency with the earlier waves of this project
and with past literature indicating that children at this point in development have the
theory-of-mind reasoning and social perspective-taking skills these tasks require (e.g. Liberman &
Shaw, 2018; Woo et al., 2024). Every hypothesis, model and inference criterion below refers to this
sample.

The study advertisement on Children Helping Science is open to children aged 5 to 9, which is wider
than the confirmatory range. Five-year-olds who take part are therefore **not excluded and not
analyzed as part of the confirmatory sample**. They are retained, reported with their own descriptive
statistics, and analyzed only as a labelled exploratory extension, on the grounds that the
developmental literature we rely on above does not cover them. No hypothesis is registered about
them, and no confirmatory result will be reported from a sample that includes them.

The study is narrated in spoken English and requires that the child can hear the narration and see the
screen, so it is restricted to children whose families report that the child can participate in a
spoken-English, audio-based task.

---

## Sample Size

This is a **sequential design with a maximum sample size**. We will collect data until either the
stopping criterion below is met or we reach **120 children aged 6;0–9;11 with usable data**, applying
the exclusion criteria below, whichever comes first. Five-year-olds do not count toward this target.

The maximum is set by the SH trial, which contributes a single forced choice per child and is
therefore the least precise test in the design. At n = 120, a one-sided test against chance has 80%
power to detect a choice rate of .61. The three fact-anchored trials are additionally informed by the
mixed model, which pools across trials, so their effective precision is higher. The maximum is
roughly double the 57 children of Wave A.

### Stopping Rule

Bayes factors are interpretable under optional stopping: the evidence a sample carries does not
depend on the intention that produced the sample size. The rule below is fixed in advance so that the
decision to stop cannot be influenced by inspecting results that are not part of the criterion.

**The governing test is H3 — the SH trial, sad versus happy — and nothing else.** No other hypothesis,
descriptive statistic or subgroup may trigger a stop, in either direction.

- **Interim analyses** will be conducted at exactly **n = 60, 80 and 100** children with usable data in
  the confirmatory age range. No analysis will be run at any other sample size.
- At each checkpoint we compute the **one-sided Bayesian binomial test for H3** (JZS prior, predicted
  direction: sad over happy) and nothing else.
- **Stop for H3** if BF₁₀ ≥ 10. **Stop for the null** if BF₁₀ ≤ 1/10. Otherwise continue.
- If no checkpoint triggers a stop, collection ends at **n = 120** regardless of the result.

The threshold is 10 rather than the 3 used for the final analyses. A sequential design takes repeated
looks at accumulating data, and a threshold of 3 crossed at an interim look is weak evidence that a
few additional participants can reverse; 10 is the conventional choice for sequential Bayesian designs
and keeps the rate of stopping on noise low.

**What the interim analysis may return.** The interim check is restricted to a single number — the
Bayes factor for H3 — computed by a script that reports that value and the current n and nothing
else. No other hypothesis is estimated, no model is fitted, and no descriptive breakdown of the other
three trials is produced, at any checkpoint. Everything else in this document is analyzed once, at
the final sample size, whatever that turns out to be.

### Consequences of Stopping Early

**Effect sizes will be biased upward.** A study that stops when evidence crosses a boundary has, on
average, overshot. If collection stops before n = 120 we will report the stopped-sample estimate as
primary, state in the results that sequentially-stopped estimates are upward-biased, and report the
unbiased alternative where one is available. The OMIT3 effect size will not be used as the basis for
a power or design analysis of any future study.

**The secondary hypotheses may be underpowered.** H5 (the ordering of the three fact-anchored trials)
and H6 (ice cream versus candy) are not part of the stopping criterion and gain nothing from H3
resolving early. If collection stops at an interim checkpoint, those tests will be run at whatever n
was reached, and we will report their precision honestly rather than treating an inconclusive
secondary result as a null. This is an accepted cost of the design: the study is powered to settle
H3, and H5 and H6 are answered with whatever sample settling H3 required.

---

## Hypotheses

**H1 (SF, replication).** Children will choose the classmate told the **sad emotion** over the
classmate told the fact at above-chance rates.

**H2 (HF, replication).** Children will choose the classmate told the **happy emotion** over the
classmate told the fact at above-chance rates.

**H3 (SH, primary novel test).** Children will choose the classmate told the **sad** emotion over the
classmate told the **happy** emotion at above-chance rates. This is the confirmatory version of the
exploratory pattern in the earlier studies.

**H4 (PF).** Children will choose the classmate told the **personal preference** over the classmate
told the fact at above-chance rates.

**H5 (ordering).** Among the three fact-anchored trials, the probability of choosing the higher-rung
classmate will be ordered SF > HF > PF. Combined with H3 this gives the predicted ladder
IF < PF < HE < SE.

**H6 (sharing items).** Children will choose the classmate told the higher-rung content more often for
the **single ice cream cone**, which requires physical intimacy, than for the **divisible candy**. The
cross-task analysis of the earlier samples found these two items to be uncorrelated with each other
while each tracked the better-friend judgment, which is what motivates testing them as separate routes
rather than as one sharing measure.

We make no directional prediction about age. Age is included as a covariate and any age effect is
treated as exploratory.

### What the design cannot test

PF is never pitted against an emotion. Where a preference sits relative to happy or sad is read off
two fact-anchored effect sizes within the same child, which is indirect. H5 is stated as an ordering
of effect sizes for that reason, and any claim about preference versus emotion will be reported as
such.

---

## Primary and Secondary DVs

**Primary DV** — `better_friend`: for each trial, whether the child chose the classmate told the
higher-rung content in response to "Who do you think [protagonist] is better friends with?"
(1 = higher-rung classmate, 0 = other classmate). Four observations per child.

**Secondary DVs** — `icecream` and `candy`: the same coding for the single ice cream cone and the
divisible candy. Four observations each per child.

**Recorded, analyzed as exploratory or descriptive**

- `why_text` — the caregiver-typed answer to "Why do you think that?", asked after the better-friend
  judgment only. Qualitative; will be coded and reported descriptively, with the coding scheme
  developed after data collection and labelled exploratory.
- `better_friend_rt`, `icecream_rt`, `candy_rt` — response times from the moment the characters become
  clickable. Exploratory.
- Practice items and comprehension checks — reported as rates (see below).

---

## Primary Analyses

**1. One-sided Bayesian binomial test against chance** (JZS prior), in the pre-registered direction,
on the primary DV, run separately for each of the four trials. This addresses H1–H4.

**2. Bayesian probit generalized linear mixed-effects model** with brms default priors, on the primary
DV across all four trials:

    better_friend ~ 0 + trial + (1 | ID)

`trial` is a four-level factor, fitted **without an intercept** (cell-means parameterization) so that
each trial has its own coefficient on the probit scale and each is tested against zero directly; zero
is chance. Because each child contributes one better-friend response per trial, a random slope for
trial is not identified, so the model carries a random intercept only. The four coefficients address
H1–H4 within the multilevel model, and the contrasts SF − HF, HF − PF and SF − PF address H5.

**3. Age model:**

    better_friend ~ 0 + trial + trial:age_c + (1 | ID)

with `age_c` the child's age in years at the session, mean-centred within the confirmatory sample
(6;0–9;11), computed from the CHS birthdate difference.

**4. DV item model**, over all twelve binary responses per child, addressing H6:

    chose_hi ~ trial * item + (1 | ID)

where `item` has three levels (better friend, ice cream, candy). The ice cream − candy contrast is the
test of H6.

---

## Inference Criteria

For all model-based analyses we will assess whether zero falls within the 95% credible interval. The
absence of zero will be interpreted as supporting evidence for the presence of an effect; the presence
of zero will be interpreted as supporting evidence for the null.

For the one-sided Bayesian binomial tests, BF₁₀ > 3 will be read as evidence for the hypothesis and
BF₁₀ < 1/3 as evidence for the null, with values in between read as inconclusive. These thresholds
apply to the **final** analyses only; the interim checkpoints described under Sample Size use the
stricter 10 and 1/10 and govern collection rather than interpretation.

A difference between two credible effects, or between an effect that is credible and one that is not,
will not be claimed unless the contrast between them is itself estimated and its credible interval
excludes zero.

**Prior sensitivity.** The primary models use brms defaults. We will additionally refit model 2 under
three prior sets — weakly informative, tighter, and wider — as specified in `OMIT_CLEAN.R`, and report
the primary conclusions as sensitive or robust to that choice.

---

## Counterbalancing

Eight versions (V1–V8), one drawn at random for each session and stamped on every data row. The full
specification is in `OMIT3_counterbalance_spec.md` and the version-by-trial table is `OMIT3_versions.csv`.

- **Trial order** — a Williams square balanced for first-order carryover. Each trial appears once in
  each serial position across the version set.
- **Which classmate receives the higher-rung content** — pattern P (V1–V4) and its reverse, pattern Q
  (V5–V8). Within a child the higher-rung content is told first on two trials and last on two; across
  children, each trial's higher-rung content goes to each classmate in four of the eight versions.
- **SH emotion order** — sad established first in V1, V2, V5, V6; happy first in the rest.
- **SH scene** — sad at lunch and happy at recess in V1, V3, V5, V7; reversed in the rest, so the
  valence is not confounded with the setting.
- **PF animal roles** — the owl is the favourite and the rabbit the fact in V1, V4, V6, V7; reversed in
  the rest.
- **Sharing-item order** — ice cream before candy in V1, V3, V6, V8; candy first in the rest. Constant
  within a child.
- **Practice layout** — the stated best friend appears on the left in odd versions and on the right in
  even ones; the ball is held by the friend in V1, V4, V6, V7 and by the best friend in the rest, so
  the first correct click is the best friend in half the versions.

Fixed across versions: classmate 1 is always on the left, and the better-friends question is always
asked before the two sharing items.

Versions are drawn at random rather than assigned by a server-side balancer. We will monitor the
counts as data accumulate and, if they become uneven, restrict the draw to under-sampled versions for
the remainder of collection. Version will not be entered as a predictor in the confirmatory models.

---

## Manipulation and Comprehension Checks

These are reported as rates. None of them gates the primary analysis; their role in exclusions and
sensitivity analyses is specified in the next section.

- **Practice ball item** — correct on the first attempt (`practice_bestfriend_correct`), and attempts
  taken. Indicates that the child understood the click response.
- **Practice better-friends item** — proportion choosing the stated best friend. A check that the
  primary DV's wording is read as being about the relationship.
- **Practice juice box (single straw)** — proportion choosing the stated best friend. The check for the
  ice cream item: it tests that children treat a single-portion offer as something directed at a close
  friend when closeness is given rather than inferred.
- **Practice cookies** — proportion choosing the stated best friend. The divisible comparison. If
  children choose the best friend at the same rate here as for the juice box, the ice cream item is
  not isolating physical intimacy, and H6 will be interpreted in that light.
- **Per-trial comprehension checks** — four per trial, scored on the first answer. We will report the
  proportion of trials on which all four were correct first time
  (`checks_passed_first_try`), broken down by trial and by age.

---

## Exclusion Criteria

**Session level.** A child's data are excluded entirely if:

- the child is older than 9;11 on the date of the session. Children younger than 6;0 are not
  excluded; they are set aside from the confirmatory sample and reported as the exploratory
  extension described under Participants;
- the session is a repeat participation by a child already in the sample (first session retained,
  identified by the CHS child identifier);
- no trial was completed through its better-friend judgment;
- **caregiver or familial interference** of a kind that could bias responses — a caregiver or sibling
  telling the child which character to pick, talking the child through the choice, or answering for
  them. Because the study is unmoderated and runs in the family home, this is judged from the webcam
  recording, by a coder who is unaware of which classmate received which content on the trial being
  coded;
- **technical failure** that prevented the child from receiving the stimuli — narration that did not
  play (`audio_ok` false on story pages), a device or connection failure that ended the session mid-task,
  or a browser that could not display the task.

**Trial level.** Individual trials are excluded if:

- the family used the "Leave study" control partway through the trial (`exited_early`, read from the
  CHS response data); the trial in progress and any later trials are excluded and completed trials
  are retained;
- the trial's audio failed while the trial's earlier trials played normally.

**Not an exclusion criterion.** Failing a comprehension check does not exclude a trial or a child. The
checks are corrected and re-asked before the DV is reached, so a child who answered wrong on the first
attempt has nevertheless been told the correct state of affairs before making the judgment. All
completed trials enter the primary analysis.

**Pre-registered sensitivity analyses.** Model 2 will be refit:

1. restricted to trials on which all four comprehension checks were correct on the first attempt;
2. restricted to children who were correct on the first attempt of the practice ball item;
3. restricted to children who chose the stated best friend on the practice better-friends item.

If the primary conclusions differ between the full sample and any of these subsets, both will be
reported and the discrepancy described, with the full-sample result treated as primary.

We expect exclusions to be more frequent than in the moderated Zoom waves of this project, because no
experimenter is present to detect and correct interference, confusion, or equipment problems while the
session is running. Collection continues until 120 children aged 6;0–9;11 remain after exclusions.

---

## Data Handling

CHS is the system of record: every response, the counterbalance assignment, and the webcam recording
are stored in the CHS response for the session. The task additionally writes one row per trial to a
Google Sheet for monitoring, keyed by a `session_id` stamped on every row, which carries no identifying
information. Where the two disagree, the CHS record governs. Variable definitions are in
`OMIT3_data_dictionary.csv`.

Analysis will be conducted in R with brms, in a single script following this project's existing
conventions, and the script, the de-identified data, and the stimulus materials will be posted with the
report.
