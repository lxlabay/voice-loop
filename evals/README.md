# Evaluation status

**Changes after v0.1.0 have not been evaluated on a model.** This covers the storage location, saved drafts, voice anchors, observation counting, the new description, cases V11–V13 and the trigger checks.

## v0.1.0

Four synthetic scenarios were forward-reviewed by a separate agent using the candidate instructions: thin corpus, fact guardrails, feedback/consent, and community restrictions. No critical fail was observed in those four scenarios; two clarifications were added (do not infer an author's first-person stance from data alone; if community rules are inaccessible provide only discussion points). This was a small agent review, not a benchmark, human study, or proof of writing quality. The other scenarios in cases.md remain to be tested. The skill frontmatter passed format validation. No real author data was used in the public package.

For stronger validation, run all cases from [inputs](inputs/) in fresh sessions on each target host, including the comparison without the skill described in [cases](cases.md); paste a sample authored by the user, with consent and outside this repository, and compare revised samples. Publish results only with the model/date and scope of testing.
