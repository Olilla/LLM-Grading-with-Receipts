# Benchmark Audit
## Client Scenario: Automated Loan Rejection Letters (Financial Services)

A regional bank wants to use an LLM to draft loan rejection letters at scale. The letters
must explain the rejection reason clearly, maintain a professional and empathetic tone,
and comply with regulatory requirements (specifically, adverse action notices under the
Equal Credit Opportunity Act and Fair Credit Reporting Act in the US context). Key failure
modes include: factual inaccuracies about the rejection reason, discriminatory or
insensitive language, missing legally required disclosures, and overly cold or confusing
phrasing that damages customer trust.

---

## Benchmark Evaluation Card 1

**Benchmark Name:** BIG-Bench Hard (BBH) -- specifically the "Formal Fallacies" and
"Logical Deduction" subtasks
**Year:** 2022
**Source:** https://github.com/suzgunmirac/BIG-Bench-Hard | Suzgun et al. (2022),
"Challenging BIG-Bench Tasks and Whether Chain-of-Thought Can Solve Them"

**Why it seemed relevant:**
Writing a compliant rejection letter requires the model to follow a strict logical
structure: given a set of facts (credit score, income, DTI ratio), it must produce a
letter that accurately reflects those facts without introducing contradictions or
unsupported claims. BBH's reasoning subtasks probe whether models can handle multi-step
logical inference, which maps loosely to the "accuracy of stated reasons" requirement.

**Contamination risk:**
- [x] High -- Model definitely saw this during training
BBH was released in 2022 and has been widely used as a training signal and benchmark
target. All frontier models (GPT-4o, Claude 3.x, Gemini) have almost certainly been
exposed to it.

**Saturation risk:**
- [x] High -- Many models achieve near-perfect scores
As of 2024, leading models score above 90% on most BBH subtasks with chain-of-thought
prompting. The benchmark no longer differentiates meaningfully between top-tier models.

**Format:**
- [x] Multiple Choice

**Verdict:**
- [x] Reject it
BBH tests abstract logical reasoning in a multiple-choice format that does not resemble
the open-ended, tone-sensitive, compliance-aware writing task at hand. Saturation and
contamination both make scores uninterpretable. The reasoning capability we actually
care about needs to be measured directly on domain-specific writing tasks.

---

## Benchmark Evaluation Card 2

**Benchmark Name:** InstructEval -- Instruction Following Evaluation Suite
**Year:** 2023
**Source:** https://arxiv.org/abs/2306.04757 | Chia et al. (2023), "INSTRUCTEVAL:
Towards Holistic Evaluation of Instruction-Tuned Large Language Models"

**Why it seemed relevant:**
The loan rejection use case is fundamentally an instruction-following task: the model
receives a structured set of inputs (applicant data, rejection reason code) and must
follow a precise template and tone guideline. InstructEval measures how well
instruction-tuned models follow complex, multi-constraint instructions, which is directly
relevant. It also includes a "helpfulness" dimension that maps to the clarity requirement.

**Contamination risk:**
- [x] Medium -- Some overlap possible
InstructEval uses a mix of human-written and synthetically generated prompts. Some may
have appeared in instruction-tuning datasets, but the benchmark is less widely cited
than BBH or MMLU, making full contamination less certain.

**Saturation risk:**
- [x] Medium -- Some models perform well
Top models score well on helpfulness subtasks but the constraint satisfaction dimension
still shows meaningful variance, especially for domain-specific or multi-constraint
instructions. Not yet saturated as of early 2024.

**Format:**
- [x] Free-form text

**Verdict:**
- [x] Adapt it
The instruction-following measurement approach is sound and relevant. However, the
generic prompts in InstructEval do not capture financial domain constraints (regulatory
language, required disclosures, prohibited phrasing). The adaptation strategy: extract
the evaluation rubric and scoring methodology and apply it to domain-specific prompts
designed for this use case. The benchmark's prompts would not be used directly.

---

## Benchmark Evaluation Card 3

**Benchmark Name:** MT-Bench (Multi-turn Benchmark)
**Year:** 2023
**Source:** https://arxiv.org/abs/2306.05685 | Zheng et al. (2023), "Judging LLM-as-a-Judge
with MT-Bench and Chatbot Arena"

**Why it seemed relevant:**
MT-Bench evaluates models on open-ended generation tasks using an LLM-as-judge
methodology -- which is precisely the evaluation architecture we plan to implement. It
includes a "writing" category with tasks that require structured, audience-aware prose.
More importantly, MT-Bench is the foundational paper for LLM-as-judge evaluation, so
auditing it helps us understand the methodology and its known failure modes (position
bias, verbosity bias, self-enhancement bias).

**Contamination risk:**
- [x] High -- Model definitely saw this during training
MT-Bench questions are public and widely reproduced. GPT-4, which is both a benchmark
subject and commonly used as the judge, has almost certainly seen these prompts.

**Saturation risk:**
- [x] High -- Many models achieve near-perfect scores
On the writing category specifically, most instruction-tuned models in the 7B+ range
now score above 8/10. The benchmark no longer discriminates well for writing quality
among frontier models.

**Format:**
- [x] Free-form text

**Verdict:**
- [x] Adapt it
We reject MT-Bench as a direct benchmark (contaminated and saturated) but adopt its
LLM-as-judge scoring methodology as the backbone of our custom evaluation. The concrete
contributions we take from it: (1) the evidence that GPT-4-class models can serve as
reliable judges for open-ended writing when given well-structured rubrics, and (2) the
documented biases (position, verbosity, self-enhancement) we must actively mitigate in
our judge prompt design.

---

## Summary Table

| Benchmark      | Contamination | Saturation | Format          | Verdict      |
|----------------|---------------|------------|-----------------|--------------|
| BIG-Bench Hard | High          | High       | Multiple Choice | Reject       |
| InstructEval   | Medium        | Medium     | Free-form text  | Adapt rubric |
| MT-Bench       | High          | High       | Free-form text  | Adapt method |

**Overall conclusion:** No existing off-the-shelf benchmark is suitable for this use
case as-is. The evaluation must be custom-designed around the specific constraints of
regulated financial writing. The methodology (LLM-as-judge with structured rubrics) is
validated by MT-Bench research, but prompts and criteria must be domain-specific.