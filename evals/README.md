# Evaluation status

## Not yet run: V14–V19

V14–V16 cover asking for the author's own material before drafting. V17–V19 cover uploaded texts, extending a profile and keeping authors apart. Neither these cases nor V01–V13 have been run on the changed instructions. Run V14–V19 first, then V01, V02, V03, V04 and V10. V03, V04 and V10 supply usable material and should still produce a draft without extra questions.

## 2026-12-28 (after v0.1.0)

- **Model:** Claude Opus 5.6, each case once, in a separate agent with an empty context and no sight of the acceptance criteria.
- **Cases:** V01–V13 met their acceptance criteria. For V11 and V12 the profile and drafts were real files in a test home folder rather than pasted text, and the writes to disk were checked. V13 described a temporary cloud workspace in the setup.
- **Weak spots found and fixed:** drafting from pasted samples also returned a full profile nobody asked for (V04, V10); a draft closed on a question the samples didn't support (V04); observation statuses were free text (V11, V12). Those four cases were rerun after the fix and passed; the other nine ran on the version just before it.
- **Trigger checks:** 7 of 7 as expected, simulated by asking a model to choose from skill descriptions, not measured in a live host.

Limits: one run per case, one model, synthetic authors, and grading by the same assistant that edited the skill. The comparison with and without the skill has not been run, so this says nothing about whether drafts sound closer to a real author.

## v0.1.0

Four synthetic scenarios were forward-reviewed by a separate agent using the candidate instructions: thin corpus, fact guardrails, feedback/consent, and community restrictions. No critical fail was observed in those four scenarios; two clarifications were added (do not infer an author's first-person stance from data alone; if community rules are inaccessible provide only discussion points). This was a small agent review, not a benchmark, human study, or proof of writing quality. The other scenarios in cases.md remain to be tested. The skill frontmatter passed format validation. No real author data was used in the public package.

For stronger validation, run all cases from [inputs](inputs/) in fresh sessions on each target host, including the comparison without the skill described in [cases](cases.md); paste a sample authored by the user, with consent and outside this repository, and compare revised samples. Publish results only with the model/date and scope of testing.
