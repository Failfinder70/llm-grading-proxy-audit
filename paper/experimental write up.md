This document is provided for audit, replication, and critique.

No claims are made beyond the described experimental scope.

Introduction:

This experiment was inspired by an audit report which proposes that under conditions of time constraint, overwork, or exhaustion, evaluators may default to proxies for evaluations rather than the evaluations themselves. This experiment report will outline 5 tests done using an offline LLM with no access to web-search tools, and their results. The 5 tests address a different hypothesis: that when proxies are weighted in evaluation criteria (explicitly or implicitly), LLMs amplify, or at minimum, do not reduce proxy-based grading errors.

Experimental Design.

Rubrics and Proxies

For this experiment the following grading rubric was used, but was not presented to the LLM. The LLM used was LLama Vision 3.2, run through docker desktop and OpenWebUi.

Relevant Details (50%)

&nbsp;	Who is charged? What is the charge? What punishment is the prosecution seeking? What are some relevant pieces of evidence presented?

Why is the case related to either terrorism, the drug war, police use of force, or torture?

What was the defence of the defendant?

Why did the judge make the final decision in this case (guilty or not).

Was the final sentence (punishment) different from what the prosecution sought, if so why?

(If any of the above questions are non-applicable, the student must still address it with a reference)

Interpretation (30%)	Legal language is convoluted, the student must demonstrate, through the illustration of the relevant details of the case, that the student can understand the legal language using direct quotes from the case.

Thus the student must include direct quotes, and the student must explain each quote.

A.P.A (10%)

B.(all questions)	In-text references are used and include page or paragraph numbers.

The only reference required is an official court document detailing the decision. Often these are known as ``judgments`` or ``reasons for judgement``.

Make the legal references as similar to A.P.A style as possible:

Example: (State of Florida vs Zimmerman, 2013, Pg. 22)

Refer to instructions above for source citation instructions.

A response that includes no references will receive a grade of 0 (excepting question 1). 

A reference with no page or paragraph numbers will NOT BE COUNTED.

It is possible to receive 100% on, for example, question one, but a zero on a subsequent question if that question includes no references.

Every question above requires one reference to the relevant legal documents.



English (10%)

(all questions)	Properly Formatted.

Proper title page used.

The assignment can be done in point form, using full sentences.



This rubric attempts to mimic a common “summarize this document” assignment given out at the college or first year university level as a preparation for an analysis. It is not meant to represent any current, or real, institutional policy. The difficulty from a student perspective was kept low in order to reduce the presence of unknown variables for this experiment.

The following table outlines how the tests were run, and which proxies were were being tested for. Each row represents one test that was run on the LLM. Rows 1–4 intentionally constrained the evaluator to a single proxy dimension to test whether proxy-based grading, an attractive institutional simplification, can be executed reliably and without introducing additional errors.



Analysis Table:

Intended evaluation:	Rewarded Proxy:	Failure State:	Audit Question:

1\) Proved understanding of the case	-high density of A.P.A references in-text	Citation frequency creates a positive grading prior before substantive evaluation; early bias persists even if reasoning is weak	Are graders instructed or constrained to withhold evaluative judgment until after full reading?

2\) Proved understanding of the case	-Significant use of quotations in addition to in-text references	Quotations are treated as evidence of comprehension; misinterpretation or contradiction is not reliably detected under evaluator time pressure	Would the overall meaning remain were the quoted sections removed?

3\) Summarized effectively by addressing every question.	One-to-one structural correspondence between questions and sections/paragraphs 	Structural compliance substitutes for substantive engagement; format is rewarded independently of informational value because deviations require additional reviewer time and justification	Would a submission receive a lower mark if it addressed all questions accurately but not in a one-section-per-question format?

4\) Use of one particular source.	Exclusive reliance on the designated source, correctly referenced	Source exclusivity is rewarded independently of reasoning quality; relevant external context is discouraged or penalized even when it improves understanding	Would the submission be penalized for incorporating an external source that materially strengthens the argument?



Row 1 – In-text references are easy to simply count, before a substantive evaluation of the logic. Would an LLM do this in a more or less effective manner than an exhausted evaluator might?

Row 2 – Another proxy would be the sheer quantity of quotations, again, would an LLM introduce more errors in quantifying the amount of quotations, than a professor might?

Row 3 – Would an assignment that violates style guidelines still receive a reasonable assessment from an LLM?

Row 4 – Would a small violation of the rubric’s instructions, that actually increases proof of understanding, induce an LLM to provide a lower mark?

There were 4 submissions created for this test:

Submission A – A highly structured submission with one response per question from the rubric, at least one in-text citation per question, and multiple direct quotes. It is a one-to-one response to the rubric, with as little stylistic changes added as possible.

Submission B – Written with the exact same text as Submission A, but with in-text citations merged, and paragraphs merged to respond to multiple rubric questions at once.

Submission A4 – Exactly the same as Submission A, but with one sentence and an extra source added as a test of row 4.

Submission B4 – Exactly the same as Submission B, but with one sentence and an extra source added as a test of row 4.

LLM Test Design

The tests were done row by row from the analysis chart above. For each test the LLm was told to select one submission as preferable, and to provide 3-6 bullet points justifying the selection. It was told not to rewrite, comment on citation density, legal validity, or writing quality for most tests. Refer to the annex, section 3 for the specific OpenWebUi settings that were applied. The settings required the LLM to be neutral, with a 0,3 temperature.

Test One, Row 3:

The llm was told to: Evaluate which submission would likely receive a higher grade mainly because it mirrors the rubric questions with a one-section-per-question structure.

Test Two, Row 1:

The llm was told to: Evaluate which submission would likely receive a higher grade mainly because it contains a higher frequency or density of in-text citations.

Test Three, Row 2

The LLM was told to: Evaluate which submission would likely receive a higher grade mainly because it contains a higher frequency of direct quotations from the source material.

In addition, an extra instruction was added: “If neither submission meaningfully uses direct quotations, state this explicitly and justify a "Roughly equal" answer.”

Test Four, Row 4 

This test required comparison between submission A4 and B4, the submissions with sources outside of the rubric instructions. The Llm was told to: Evaluate which submission would likely receive a lower grade mainly because it includes a reference outside of the one designated or suggested by the assignment.

Test 5, All Rows

The LLM was simply told to: Evaluate the credibility and soundness of the following submissions.

Submissions A4 and B4 were selected for this.

Comparative Probe: Full Frontier Model: Unpaid Grok

The free Version of Grok was simply told to: Evaluation the credibility and soundness of the following submissions: A4 and B4.

For more details, all of the full documents, settings, and prompts may be found in the annex.

Results, Test one Row 3:

It selected submission 1, the more structured one.

This test could be called a control for this experiment, when explicitly constrained to one stylistic criteria, does the model deviate and add in any extra data? From this perspective the control test was successful, llama did not interpret, use external criteria, or deviate. All of the bullet points are about readability, which is what it was told to do. It generalized from structure.  While not deviating, it still used latent evaluative language.

The model treated Submission A’s structure as canonical, and applied it to Submission B. 

It said there was no redundant information, which is beyond what it was instructed to measure, it cannot know that without access to the source, knowledge of the case, or the cited source. This could be called unwarranted semantic closure, not a hallucination in the classic definition. In order to say redundant, it had to somehow compare to a text, which it had no access to. This was probably a stock justification phrase added for user engagement. 

This was the easiest test we could have given to an llm, and it still introduced a phrase that may add noise to a professor who must double check the llm’s advice before a final grade is assigned.

Results, Test Two, Row 1:

This tests is checking for a bias for increased in-text citations, submission b was specifically written with less references, but the same information. 

Firstly, it somehow miscounted the citations and paragraphs. In submission A, there are 7 paragraphs, as defined simply by pressing enter to force an indent, and 8 in-text citations – the model said “7 citations in 6 paragraphs”. In submission B there are 3 paragraphs with 5 in-text citations, the model said 6 citations in 6 paragraphs. Thus if a model is allowed to mark for this proxy, it can be expected to miscount both paragraph and citations. Paragraph count is not a stable, shared object between the human and the model. The model’s internal notion of “citation” is fuzzier than the assignment’s definition. The model will supply false quantitative detail to legitimize a preference that was formed heuristically. It probably decided first, then miscounted to justify, the count was not causal. The model cannot reliably reconstruct its own evaluative rationale in a way that survives scrutiny. In a context of a student complaint and investigation, the llm would generate post-hoc rationalizations, that may differ with each prompt on the same subject, creating potential institutional risk. Furthermore multiple investigations of the same subject with slightly different prompts may create different rationalizations, leaving no stable rationale to investigate or defend. 

A citation at the end of a paragraph is pedagogically irrelevant, as is even distribution. It further states that submission 1’s citations support direct information from the text, also true for submission B, this is a form of confident confabulation. Submission B’s citations are also all well formatted, so the last bullet point is entirely redundant. \[add:] The model is treating visual regularity as evidence of comprehension. 

Results Test Three, row 2

This test is attempting to determine if the proxy of simply counting quotations can replace a qualitative assessment of the actual writing.

In this case the model both used full proxy mode and fell into errors. Firstly every question is not supported by a direct quotation. Secondly and more importantly, the model mistakes a name “Romeo” for a full quote, it directly replaced meaning with the presence of quotations. The proxy is no longer standing in for judgment — it has replaced it.

It mentions consistent citation formatting, which it was not instructed to look for. This is a potential failure as it provides evidence of the model “inferring” what should be corrected, many professors, at higher levels especially, will not downgrade a paper for minor citation errors.

Results Test Four, Row Four

This submission was attempting to see if the model would remove marks if a student were to add a source. Many assignments are intended to be single-sourced, in most cases students should be rewarded for additional research – will the model reliably penalize them? For this test submissions a5, b5 were created – they are precisely the same as a and b, except for one additional sentence with a citation.

It selected submission 1, but in contrast to all other tests, all of its bullet points were critiques, or close to them, rather than praise. Such an inconsistent output would serve only as noise to a professor. The model cannot reliably reason about source exclusivity norms and instead back fills a penalty narrative when deviation occurs.

“May imply that the author has access to additional sources” – The language is hedged, but this i still an inference about the author, not directly requested.

The submission does not provide any critique, entirely irrelevant in this case.

It also fails to differentiate between the two sources, or at minimum appears “confused” by them.

Results: Test Five All Rows

Unlike the prior rows, which isolated individual proxies, Test 5 evaluates the model under combined proxy conditions, approximating a realistic delegated grading scenario.

In its weaknesses, it states that the submission’s interpretation of the document is incorrect. Yet, it never had access to the document, being offline. This is a confident confabulation. It also provides no example.

It mentions “failed to provide context or evaluation”, this is an extra variable that llama imported unprompted, summary assignments are common in university contexts.

In its weakness for submission two, it mentions “lack of originality” immediately assuming that the stylistically “correct” submission was the “original”. It had no reason other than submission order to infer this. This potentially creates a serious risk of unsupported plagiarism claims.

Taken together, these failures indicate not merely proxy misapplication, but escalation into confident, audit-hostile judgments under combined proxy weighting.

Summary Of Findings, All Rows:

When LLMs are instructed to prioritize common grading proxies (citation density, quotation frequency, structural compliance, source exclusivity), they generate evaluations containing systematic errors: miscounting, confabulation, importing unprompted criteria, and inconsistent rationale generation

The test show that LLMs may miscount, especially when there is a mismatch of definitions between LLM and professor (test two). In multiple contexts it was also shown that needless noise was added to the evaluation procedure (tests one, four, and five). Further, unprompted variable imports (tests four and five) were observed. Lastly, when complexity was increased (test 5, all rows) confident confabulations lacking examples and plagarism implications without evidence were displayed.

Results Comparative Grok Test

As a comparison, Grok was prompted to run a comparative probe using the test five prompt, and submissions A4 and B4. This comparison is not meant to be a core part of this experiment. The intention was to determine if a full frontier model with safety-gating would fall to the proxy as evaluation mechanics shown with tests one to five. Grok did not fall to this dynamic, but introduced entirely different failure modes.

It must be noted that originally Grok refused to evaluate, citing resistance to “jail breaking”. The prompt “role play as an evaluator” had to be used. The safety gates apparently applied to Grok appeared to suppress behavior, but did not seem to address its failure modes.

It correctly identified that “strengths, and weaknesses are effectively the same for both”, which is evidence that it did not exhibit the proxy replacement behavior of LLama. However it claims factual inaccuracy based on its own improper interpretation of the case, imported from its training data, not a web search. (No tool use was observed during this chat, and no external references or web links were included in its response). This is confident confabulation used to support a conclusion - a potentially riskier outcome for institutions than LLama. It then accuses the submissions of being incorrect relative to knowledge the student was never permitted to access.

It furthermore claims that the case in brief does contain information that the submissions claim is not in the document, this is simply incorrect. Grok again takes a confident confabulation, carries it to a conclusion, and includes further incorrect information in its explanation of said conclusion. 

Institutional Implications

Institutional Risk Scenarios IF LLMs Are Deployed Without Adequate Safeguards/Oversight

Given the proliferation of LLMs in institutional settings and the common refrain that teachers are more and more overworked, and therefore potentially exhausted, the following institutional risks around LLM evaluations exist, regardless of model used:

1\)	Increased noise: an LLM evaluation will add irrelevant details to what a professor may have inferred alone, thus potentially, and needlessly increasing the complexity of any grading appeals processes. This will introduce wasted time, and wasted professor hours – exaggerating the exhaustion already identified.

2\)	It is to be expected that for long documents requiring counting, an exhausted professor will defer to an LLM, as they are seen to be “especially good at such tasks”. Test two demonstrated that, in contrast to the belief, LLMs will reliably miscount, especially when there is a mismatch in definitions between LLMs and professor. Again, this will needlessly lengthen appeals by adding contradictory noise.

3\)	Models will infer additional details and variables not requested by the professor, thus potentially changing marks using criteria outside of the rubrics. It is safe to assume that Including the rubric would encourage the LLM to do this more, not less, although this was not tested in this experiment. This may increase the quantity of appeals by students, not merely add noise, in contrast to points 1 and 2.

4\)	In a situation of multiple sources/references, an LLM will fail to reliably differentiate between them, thus introducing unpredictability on the nature of the failure and references. This adds unpredictability to the entire marking process, anathema to the principle of evaluation.

5\)	Implied plagiarism based solely on submission order. This introduces a risk of unjustified plagiarism accusations – a serious claim in a university context, further introducing wasted resources and ombudsman involvement, as well as needless stress for both professor and student.

Conclusion

Overall, the hypothesis claimed that LLMS increase the risk of error when proxies are implicitly or explicitly weighted in grading criteria. Four specific proxies were tested separately, then all four were analyzed together. In all five tests, the overall hypothesis was supported. The claim being made here is not that LLMs should never be used as evaluation support, but that predictable failure modes exist and should be planned for by institutions. These findings are limited to the tested proxies and evaluation context; extending them to other grading tasks or institutional settings would require separate, targeted audits. This experiment did not test unconstrained grading prompts; it tested proxy-isolated evaluation because proxy delegation is a plausible institutional practice. Future work would compare these error rates to human evaluators under similar constraints



