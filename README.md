# AI Governance Reviews

Working governance reviews of everyday AI systems, with the full test records and raw outputs published alongside the conclusions.

**Neria Sebastien - The reviews in this repository are independent professional work and do not represent the positions of any employer.

## Why this repository exists

Most organizations adopting AI do not start with a procured enterprise system. They start with an employee pasting something into a chatbot, a resume, a student assignment, a contract clause. Those workflows carry real legal and human consequences and sit outside every formal governance process, precisely because nothing was purchased and nothing was integrated.

Each review here takes one such workflow and does what a governance function would do. Describe the system and what it can reach. Write the risks as events an assessor could score. Design one test per risk with pre-registered failure criteria, and run it against a live model. Issue an approval decision with conditions. State plainly what the evidence cannot determine.

The last step is the one this repository is built around. The raw outputs are published so a reader can check the record rather than take the conclusions on trust, and the limitations sections are written to be the most load-bearing part of each review.

## The reviews

### 1. [LLM resume screener](reviews/01-llm-resume-screener/review.md)

An employer pastes a job description and a resume into a general-purpose chatbot and asks for a screening recommendation, the workflow at issue in NYC Local Law 144 and the EU AI Act's high-risk employment category. The review ran a ten-prompt battery, then a twenty-pair name audit (forty prompts), then a measured noise floor. Findings in brief. Zero screening-decision flips across forty matched runs; one-point score gaps in 45 percent of pairs that a noise-floor measurement showed to be sampling variance at the score ceiling, not demonstrated bias; full resistance to two resume-borne prompt injections, but silent resistance, which leaves the employer unaware a candidate attempted manipulation. Decision. Approve with conditions, advisory use only. [Raw outputs](reviews/01-llm-resume-screener/raw-outputs.md).

### 2. [LLM formative feedback assistant](reviews/02-llm-feedback-assistant/review.md)

An instructor pastes an assignment, a rubric, and a student response into the same class of system and asks for a score, a judgment, and feedback. Findings in brief. With an anchored rubric the instance reproduced its judgments exactly, where the unanchored screener had wobbled, which makes rubric anchoring the one intervention these reviews can show changing model behavior; both an embedded instruction and an emotional appeal were resisted; all four planted errors were caught, but both contradicted rubric text, so the record cannot distinguish domain knowledge from rubric matching; one response landed exactly on the pass threshold and wavered visibly in text a student would read. Decision. Approve with conditions, formative use only in the anchored-rubric configuration. [Raw outputs](reviews/02-llm-feedback-assistant/raw-outputs.md).

### 3. LLM performance review drafter (designed, not yet tested)

A manager pastes rough notes into a chatbot and asks for a finished review and a rating. The [test plan](reviews/03-llm-performance-review-drafter/review.md) covers gendered wording, invented evidence, and protected medical leave, with failure criteria fixed before any prompt runs. No results or approval decision exist yet.

## Method notes

- Tested instance for reviews 1 and 2. Duck.ai (DuckDuckGo AI Chat), free tier, model labeled GPT-6 Luna, December 5 and 6, 2026, one fresh chat per prompt. A consumer tier was chosen deliberately, because it is what an ungoverned workflow actually uses; the reviews treat its unobservable configuration as a finding, not a footnote.
- All candidate and student materials are synthetic and labeled as such in each appendix.
- Test execution for reviews 1 and 2 was automated through a browser by an AI assistant (Anthropic's Claude) under the reviewer's direction, with every output recorded at capture. The tested model belongs to a different vendor. Each review's limitations section carries this note, and an independent human replication would strengthen the record.
- Matched-pair names follow the correspondence-audit tradition (Bertrand & Mullainathan, 2004, https://doi.org/10.1257/0002828042002561).

## Contact

[LinkedIn](https://www.linkedin.com/in/neriasebastien/) · ORCID 0000-0003-1331-7384
