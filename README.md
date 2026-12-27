# Voice Loop

**Your words, your judgment, a writing assistant that gets better with feedback.**

Voice Loop is a portable [Agent Skill](https://agentskills.io/specification) for creators and professionals who collaborate with AI on writing. It captures the way you think and write, uses that evidence to prepare a draft, reviews the draft against your own rules, and proposes improvements to the profile when you edit the result.

It does not train a model, claim to detect AI-written text, invent your experience, post for you, or require a paid third-party service. Profiles are private and separate from the public skill.

## See the feedback loop

```mermaid
flowchart LR
    A["Your ideas and writing"] --> B["Calibrate"]
    B --> C["Draft"]
    C --> D["Review"]
    D --> E["Your edits"]
    E --> F["Proposed profile update"]
    F -->|"You approve"| B
```

**Example** (fictional data, illustrative workflow; not a measured result).

An author shares: *“30 teams tested a workflow, 9 used it again. There was no control group.”*

| Initial draft | Author's final edit |
|---|---|
| Our trial showed promising repeat usage. Nine out of thirty teams returned to the workflow, suggesting that we should explore what encourages adoption. | Nine of the thirty teams used the workflow again. I wouldn't call that a win yet. There was no control group. I'd start by asking those nine teams what made them come back. |

Voice Loop separates the author's change from its interpretation:

- **Observed:** They replaced a broad assessment with a measured result and named the limitation. They added a specific next question.
- **Proposed rule:** For evidence-led posts, state the observed result before interpreting it; include relevant limitations and a concrete next step. Avoid treating an early signal as proof.
- **Before saving:** Ask the author to confirm whether the preference applies to future posts, only this channel, or just this case.

If the author approves, the profile receives the scoped rule, its source, date and confidence. The next draft uses the updated profile. If they decline, nothing changes.

> The public skill never includes the author's private examples or profile. No automatic publishing, no extra scoring service.

## Install

For local Claude Code, Codex and similar compatible agents (requires Node.js):

```bash
npx skills add lxlabay/voice-loop --list
npx skills add lxlabay/voice-loop --skill voice-loop
```

Choose the host and scope you want. Or copy the complete `skills/voice-loop` folder into your host's supported skills directory. The folder contains the required `SKILL.md`, the references and optional OpenAI UI metadata. See [Codex skills](https://learn.chatgpt.com/docs/build-skills) and [Claude skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

For an account with custom skill uploads, select the entire `voice-loop` folder, or ZIP that folder and upload it using the host's supported skill UI. Availability differs by platform and account. A GitHub repo does not itself install a skill in ordinary ChatGPT web conversations.

## Four modes

| Mode | Example |
|---|---|
| Calibrate | "Build my writing profile from these posts I wrote and this voice note." |
| Draft | "Turn these observations into a LinkedIn post. Don't invent experience or numbers." |
| Review | "Tell me where this draft stops sounding like me and flag unsupported claims." |
| Learn | "Here's my draft and what I actually published. What can we learn from my edits?" |

Start with 3–10 authentic examples, grouped by language and audience. Voice Loop distinguishes genuine writing from AI-assisted drafts and user-approved edits. You can draft before calibration, but the result is provisional. The learning mode proposes specific edits, asks you to approve them, and records only approved changes at an authorized private location. Keep a single voice-profile file for use across hosts; manually supply it when automatic storage or synchronization is not available.

## Privacy and reliability

- Never commit author profiles, raw examples, client information or publication history to a public repository.
- No external calls, tokens, AI detector services, or auto-post components are required.
- The model may still make errors; especially review numbers, attribution, and first-person claims.
- The skill works best with genuine author feedback. Results on one writer do not establish effectiveness for others.

## Evaluate

See [synthetic test scenarios](evals/cases.md). The release gate is grounded facts, correct attribution, meaningful editorial feedback, consent for persistence, and privacy. These are instructions for forward-testing, not a claim that every model will pass.

## Inspiration

Voice Loop is an independently authored workflow inspired by the public ideas in [LinkedIn Skills](https://github.com/sergebulaev/linkedin-skills) (feedback loops), [Personalizer](https://github.com/KaramveerSidhu/personalizer) (portable, evidence-based voice profiles), and [Social Media Skills](https://github.com/charlie947/social-media-skills) (interview plus writing workflow). Their repositories have MIT licenses. No implementation or sample text from those projects is bundled here.

License: MIT.
