# Learning from feedback

## Identify the learning input

Accept (1) a correction the author explicitly makes, including during revision of a draft, (2) a side-by-side draft and final, (3) a new authenticated writing sample, or (4) a critique confirmed by the author. Obtain exact versions if available: check saved drafts first (see [Storage](storage.md)), then ask for the original. A published text isn't automatically self-written, and approval of one draft isn't proof of a universal preference. Do not scrape or infer content that is inaccessible. Preserve channel/language context.

## Propose a delta

For every meaningful difference:
1. Record the observed change (kept/cut/reordered/added/rephrased), source version and channel.
2. Infer a candidate rationale with a confidence label. A fact correction updates the evidence ledger, not the voice profile; a one-off constraint is scoped to the task. If interpretation is unclear, ask the author.
3. Decide between an observation and a rule:
   - The author states a standing preference: propose a rule now, as CONFIRMED.
   - A new edit with no stated preference: log it under Observations with its date, channel, piece and a count of 1. Ask once, for the whole comparison, whether any of the changes is a standing preference.
   - The edit matches a logged observation from a different piece: raise the count. At 2 pieces propose a rule as TENTATIVE; at 3 or more, as OBSERVED. Several edits within one piece count once.
   - The author calls it a one-off: don't count it. If they reject a proposed rule, mark the observation declined and don't propose it again unless they raise it.
   Use only these statuses in the Observations table: `open` (logged), `proposed` (rule awaiting the author's answer), `promoted` (approved; add the rule ID), `declined`. Put any other note in the pieces column.
   Observations never steer drafts; only approved rules do. If observation storage isn't allowed, list them in the reply instead.
4. Propose a compact, concrete update with a rule ID, scope, confidence, example if approved, and date. Show old versus proposed rule and what future drafts would do differently.
5. Present all proposed rules together so the author can approve, reject or edit them in one reply. Do not silently persist profile changes. A request to learn from edits authorizes analysis; the saved rule still needs confirmation. No rule changes without a reviewable proposal.
6. On explicit approval and an authorized private storage location, edit only the relevant profile fields, preserve history/unrelated content, re-read the result, and report which rules actually saved. If persistence isn't available, return a patch/profile to save manually. Never write into a public checkout, upload a private profile publicly, or invent cross-provider synchronization.

## Add new texts to an existing profile

Use this when the author brings more of their own writing, not an edited draft.

1. Confirm that the texts belong to the profile's owner. Sort them as described under Uploaded files in [Calibration](calibration.md).
2. Skip pieces already listed under Sources, so that one text is never counted twice. If the profile has no Sources list, take the pieces named in its evidence table and ask about any doubtful match.
3. Compare the new pieces with each existing rule in the same channel and language:
   - **Supports it:** add the source. Propose moving TENTATIVE to OBSERVED once 3 separate pieces support it.
   - **Contradicts it:** show both examples and ask whether the style changed, depends on context, or the rule is wrong. Never override a CONFIRMED rule with inferred evidence.
   - **Shows a new pattern:** propose a new rule with its evidence count. A new channel or language gets its own rules and stays provisional.
4. Suggest a new or better voice anchor if one of the texts shows a habit more clearly. If the profile has no held-out sample and there are now 4 or more genuine pieces, set aside one of the new ones.
5. Present what would be added, strengthened, changed or retired in one short list. Apply only what the author approves. Then update Sources and Change history.

Texts by the author are stronger evidence than AI drafts they edited. Keep the two apart.

## Close the loop

Compare the next draft with the held-out sample recorded in the profile, if there is one, and the approved rules; ask the user to judge which version better matches their view. Track revisions requested, rule conflicts, and approved learning deltas only when the user wants a record. If the author's style changes, separate temporary shifts from durable changes and update the scope. Treat high impressions/downvotes as content/distribution signals, not proof of voice fidelity. Choosing to keep the draft as-is is valid feedback, not automatically a new rule.

Keep the profile short enough to read before every draft. When rules overlap or exceed about 25, propose merging or retiring some; the author approves this like any other change.

When conflicts occur, explicit latest author preferences outrank old inferred observations; truth and privacy always matter. If a correction changes substantive content, seek author verification rather than learning the incorrect fact as style.
