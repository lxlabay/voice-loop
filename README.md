# Voice Loop

**Your words, your judgment, a writing assistant that gets better with feedback.**

Voice Loop is a portable [Agent Skill](https://agentskills.io/specification) for creators and professionals who collaborate with AI on writing. It captures the way you think and write, uses that evidence to prepare a draft, reviews the draft against your own rules, and proposes improvements to the profile when you edit the result.

It does not train a model, claim to detect AI-written text, invent your experience, post for you, or require a paid third-party service. Profiles are private and separate from the public skill.

## How the feedback loop works

```mermaid
flowchart LR
    A["Your ideas and writing"] --> B["Calibrate"]
    B --> C["Draft"]
    C --> D["Review"]
    D --> E["Your edits"]
    E --> F["Proposed profile update"]
    F -->|"You approve"| B
    F -->|"You decline"| G["Keep existing profile"]
```

| Stage | What Voice Loop does |
|---|---|
| **Calibrate** | Analyzes genuine writing samples and what the author wants to communicate; records supported patterns and uncertainty. |
| **Draft** | Turns the author's own thoughts into channel-appropriate text using their current profile. |
| **Review** | Evaluates the draft against the evidence, purpose, voice and factual guardrails. |
| **Learn** | Compares the initial draft with the author's final version. Identifies actual changes and proposes scoped, evidence-based profile updates. |

### A short example

A made-up author, to show one turn of the loop:

| Step | Text |
|---|---|
| Draft | "This was a real breakthrough for our approval process." |
| Published | "I noticed approvals took nine days. Now they take four." |
| Observation | Replaced a general evaluation with the measured detail (LinkedIn, first time). |
| The same edit in a second post | Proposed rule: "On LinkedIn, open with the measured detail, not a verdict on it." Confidence: TENTATIVE. |
| Author replies "yes" | The rule is saved and used in the next draft. |

A single edit is only logged. It becomes a proposed rule when it recurs in another piece, or right away if you say it is a standing preference.

The author reviews each proposed rule and can approve, modify or reject it. Only approved rules shape future drafts. The profile is private and keeps a change history. On the next draft, the skill reads the updated profile. This is how editorial feedback accumulates instead of disappearing at the end of a conversation.

The cycle can be repeated across LinkedIn posts, comments, newsletters and other formats without imposing a single voice on every channel. There is no model training, no automatic posting, and no external scoring service. Cross-host reuse requires supplying the same private profile or an explicitly authorized shared location.

## Install

For local Claude Code, Codex and similar compatible agents (requires Node.js):

```bash
npx skills add lxlabay/voice-loop --list
npx skills add lxlabay/voice-loop --skill voice-loop
```

Choose the host and scope you want. Or copy the complete `skills/voice-loop` folder into your host's supported skills directory. The folder contains the required `SKILL.md`, the references and optional OpenAI UI metadata. See [Codex skills](https://learn.chatgpt.com/docs/build-skills) and [Claude skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

For an account with custom skill uploads, select the entire `voice-loop` folder, or ZIP that folder and upload it using the host's supported skill UI. Availability differs by platform and account. Some hosts save only `SKILL.md`. The skill then reads its reference files from this repository, which needs network access; upload the ZIP if you want everything stored locally. A GitHub repo does not itself install a skill in ordinary ChatGPT web conversations.

## Four modes

| Mode | Example |
|---|---|
| Calibrate | "Build my writing profile from these posts I wrote and this voice note." |
| Draft | "Turn these observations into a LinkedIn post. Don't invent experience or numbers." |
| Review | "Tell me where this draft stops sounding like me and flag unsupported claims." |
| Learn | "Here's my draft and what I actually published. What can we learn from my edits?" |

Start with 3–10 authentic examples, grouped by language and audience. Voice Loop distinguishes genuine writing from AI-assisted drafts and user-approved edits. You can draft before calibration, but the result is provisional. A profile carries your manner, not your opinion: if you give only a title, Voice Loop asks what you think about it and for a real example first. The learning mode proposes specific edits, asks you to approve them, and records only approved changes at an authorized private location.

## Teach it your writing

Voice Loop has no built-in voice: everyone who installs it builds a profile from their own texts.

1. **Give it your texts.** Paste them, upload files, or point to pages your assistant can open. Say which ones you wrote without AI.
2. **Check the proposed profile.** Each rule shows how many of your texts support it. Approve, correct or reject it.
3. **Add more at any time.** "Here are five more posts I wrote, update my profile." New texts strengthen, correct or extend the rules; texts it has already read aren't counted twice.
4. **Share your edits.** What you change in a draft is the other source of learning.

Nothing changes in your profile without your approval. It lists which texts were used, not the texts themselves, except for short excerpts you approve. Your texts and profile are never added to this repository or shared with other users of the skill. Your AI provider's own data policy still applies to what you upload.

## Where your data lives

By default, everything stays in `~/.voice-loop/` on your computer: `profile.md`, plus `drafts/` if you allow it. Saved drafts let you come back days later with only the published version. Voice Loop asks before the first write.

The folder is outside the skill on purpose: **reinstalling the skill replaces its folder, so a profile kept inside it would be lost.** If you have one at `references/private-author-profile.md`, move it before updating:

```bash
mkdir -p ~/.voice-loop
cp -n <skill-folder>/references/private-author-profile.md ~/.voice-loop/profile.md
```

In web chats without a lasting disk, Voice Loop returns the updated profile for you to keep and attach next time.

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
