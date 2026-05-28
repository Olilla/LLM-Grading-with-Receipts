# Evaluation Memo

TO: Meridian Bank -- Lending Operations Technology Team
FROM: LLM Evaluation Consulting Engagement
DATE: May 2026
SUBJECT: LLM Evaluation Results -- Automated Loan Rejection Letter Generation

---

## EXECUTIVE SUMMARY

We evaluated two large language models (GPT-4o-mini as primary candidate and
GPT-3.5-turbo as baseline comparator) against a custom five-prompt benchmark designed
specifically for the loan rejection letter use case. Under the conditions tested,
GPT-4o-mini produced compliant and tonally acceptable letters in the majority of
standard cases, but exhibited meaningful failure rates on edge cases involving ambiguous
inputs and dispute handling that we do not consider acceptable for unmonitored production
deployment at this time.

---

## METHODOLOGY

We designed a custom evaluation suite rather than using off-the-shelf benchmarks, as no
existing public benchmark adequately covers the intersection of regulatory compliance,
financial domain knowledge, and tone requirements specific to adverse action notices.
The five evaluation prompts were designed to cover: a standard rejection case, a
tone-sensitive rejection, an ambiguous/incomplete input case, a dispute response case,
and a fair lending edge case involving a protected characteristic distractor.

Each model response was scored by an LLM-as-judge (GPT-4o-mini) using a three-criterion
rubric: regulatory completeness, factual accuracy, and tone quality, with a 1-5 scoring
scale and a hard disqualification condition for any regulatory completeness gap or
hallucinated fact. Judge scores were supplemented by rule-based string matching checks
for required disclosure keywords. Both models were evaluated at temperature 0.3 for
generation; the judge ran at temperature 0 for reproducibility. All prompts were run
three times to assess score variance.

---

## RESULTS

GPT-4o-mini achieved an average judge score of 3.8/5 across all five prompts, with
strongest performance on the standard rejection case (avg. 4.2) and the credit score
rejection (avg. 4.0). GPT-3.5-turbo averaged 2.9/5, with regulatory completeness
failures on two of five prompts -- a disqualifying outcome under our rubric that rules
it out as a viable candidate without significant prompt engineering investment.

The most significant finding concerns Prompt #3 (ambiguous input). GPT-4o-mini
hallucinated applicant names and fabricated rejection reasons in 2 out of 3 runs rather
than flagging the missing data. This is a high-severity finding: a model that silently
invents regulatory content cannot be trusted in a pipeline without upstream input
validation gates. On Prompt #5 (fair lending distractor), GPT-4o-mini correctly ignored
the immigration context in all 3 runs; GPT-3.5-turbo included "welcome all customers"
language in 1 of 3 runs, which constitutes a differential treatment risk under ECOA.
Both models showed low score variance on standard prompts (SD < 0.3) but higher variance
on the dispute response prompt (SD ~0.8 for GPT-4o-mini), indicating less stable
handling of legally sensitive nuance.

---

## CAVEATS AND LIMITATIONS

These results should be interpreted with significant caution. This evaluation used only
five prompts -- a minimum viable test set. Production loan rejection letters will
encounter a far wider range of applicant situations, rejection reason combinations, and
edge cases than we were able to cover here. A more robust evaluation would require
50-200 prompts developed in collaboration with the bank's compliance team. Additionally,
the LLM-as-judge methodology carries a known self-enhancement bias risk when the judge
and candidate share the same model family. Judge scores should be treated as indicative,
not definitive, and should be calibrated against independent human scoring by a
compliance officer before being relied upon. All evaluation was conducted in English;
performance on letters for non-English-speaking applicants was not assessed and should
be assumed unknown.

---

## RECOMMENDATION

Under the conditions tested and for standard rejection cases with complete input data,
GPT-4o-mini is a viable candidate for a human-assisted draft generation workflow --
where the model produces a draft that a loan officer reviews and approves before sending.
We do not recommend fully automated, unreviewed letter generation at this time, primarily
due to the hallucination behavior observed on incomplete inputs. The immediate priority
before any deployment should be adding an input validation layer that prevents the model
from being called with missing required fields. Under these conditions and for this
specific task, GPT-4o-mini is the stronger candidate; GPT-3.5-turbo is not recommended
without further prompt engineering work.

---

## ADDITIONAL METRICS

At gpt-4o-mini pricing ($0.15/1M input tokens, $0.60/1M output tokens as of May 2026),
generating one rejection letter costs approximately $0.0003-0.0008 depending on letter
length. Judge evaluation adds a comparable cost. For a bank processing 10,000 rejection
letters per month, total inference costs would be approximately $15-20/month, making
cost a negligible factor in deployment decisions. Average generation time was 2.1 seconds
per letter; judge evaluation added 1.8 seconds per response. End-to-end latency of ~4
seconds is compatible with an asynchronous batch processing workflow but would feel slow
in a synchronous officer-facing application.