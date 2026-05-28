# Reflection

---

## Question 1: What would change in your evaluation design if your client's data was in French?

The most immediate change would be to the rule-based verification layer. The regex
checks for required disclosure language -- "60 days", "credit report", "Consumer
Financial Protection Bureau" -- would need to be entirely rewritten in French, and the
underlying regulatory framework would shift as well. France and other French-speaking
jurisdictions do not operate under ECOA or FCRA; equivalent consumer credit regulations
(such as France's Loi Lagarde or the EU Consumer Credit Directive) have different
disclosure requirements, different timelines, and different regulatory bodies. The
evaluation could not simply translate the existing prompts -- it would need to be rebuilt
from scratch against the applicable legal framework.

The LLM-as-judge design would also need significant adaptation. Most frontier models
used as judges have substantially less training data in French than in English, which
means their calibration on tone nuance -- what counts as "professional and empathetic"
in French business correspondence -- is less reliable. French formal letter writing has
distinct conventions (elaborate closing formulas, consistent use of "vous", expected
structural flow) that an English-trained judge may not evaluate correctly. I would add
French-language calibration examples to the judge prompt explicitly, and have a native
French-speaking compliance expert validate the judge's scoring on a sample before
trusting automated scores.

The broader challenge is that quality evaluation in non-English languages almost always
requires human evaluators who are native or near-native speakers for the calibration
phase. The automated pipeline can scale, but the ground truth against which it is
calibrated must come from humans with genuine linguistic and cultural fluency. Relying
on a translated English rubric without that calibration step is a common and costly
mistake.

---

## Question 2: Your client asks "is this model AGI-level?" -- how do you respond?

My first response would be to ask what problem they are actually trying to solve with
that question. "AGI-level" is not a defined technical specification -- it is a cultural
shorthand that means different things to different people: sometimes it means
"indistinguishable from a human expert", sometimes it means "capable of autonomous
general reasoning across all domains", sometimes it just means "good enough for our
use case." Before attempting to answer, I would need to understand which of these the
client actually cares about, because the evaluation strategy differs substantially
depending on the answer.

If the question is really "is this model good enough to handle all the edge cases our
loan officers would handle?", that is an answerable question -- but answering it
requires a much broader evaluation than we ran. We would need to cover: novel rejection
reason combinations the model has never seen, applicants who submit in formats the model
struggles with, regulatory changes that postdate the model's training cutoff, and
adversarial inputs where applicants try to manipulate the letter content. Each of those
is a distinct evaluation problem. Current results only speak to the five prompt types
we designed, under controlled conditions, with clean structured inputs.

The caveats I would include: no current LLM performs consistently at or above expert
human level across all the dimensions that matter in regulated financial communications.
The model may score well on a benchmark and still fail in ways a domain expert would
catch immediately. I would redirect the question toward: "what level of performance is
acceptable for this specific workflow, and how would we monitor for drift once deployed?"
That is a question we can actually answer and act on.

---

## Question 3: What is the one thing you could not evaluate without a human, and why?

The one thing I cannot evaluate without a human is whether the letter would actually
land well with the applicant -- specifically, whether a real person in an emotionally
difficult moment (having just been denied a loan they needed) would feel treated with
dignity after reading it.

LLM-as-judge can assess whether a letter uses formally empathetic language. Rule-based
methods can check for prohibited phrasing. But neither can assess the lived experience
of reading that letter. A letter can pass every automated check -- all disclosures
present, no harsh language, factually accurate -- and still feel bureaucratic, cold, or
confusing to a person who is not a financial professional. The difference between a
letter that informs and a letter that genuinely helps the applicant understand their
situation and feel respected is a qualitative judgment that requires a human reader
with authentic emotional responses.

This matters practically because the bank's stated goal is not just compliance -- it is
also customer trust and brand reputation. A letter that is legally sound but emotionally
tone-deaf can generate complaints and reputational damage even without containing any
explicit violations. To evaluate this dimension, I would run a user testing session:
show the letters to a diverse panel of 10-15 people who are not financial industry
professionals, have them read the letters as if they had received them, and ask: Did
you understand why you were rejected? Did you feel treated respectfully? Do you know
what to do next? Those responses cannot be approximated by any automated judge -- they
are the actual signal that matters for the business outcome the client cares about.