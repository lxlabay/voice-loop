# Storage

## Location

Default private workspace, outside the skill folder and outside any repository:

```
~/.voice-loop/
  profile.md            the author's profile (rules, voice anchors, observations)
  drafts/               delivered drafts, one file each
  authors/<name>/       same layout for each additional author
```

Each person has their own profile. Before using or updating one, check its Owner / scope line against the current author; on a shared computer or in a shared project, ask if it is unclear. Never combine texts, rules or anchors from two people, and don't show one person's profile to another.

An explicit location from the user takes precedence. Never store private files in the skill folder, which is replaced on reinstall, or in a public checkout.

If an older installation has `references/private-author-profile.md` inside the skill folder, use it, warn that a reinstall will delete it, and offer to copy it to the default location. Never overwrite an existing profile there: show the differences and ask.

## Consent

Before the first write, ask once, naming the location and what would be kept: the profile, delivered drafts, and observations from edits. The author can allow any subset; record the answer under Storage permissions in the profile. If the author declines the profile itself, store nothing.

This permission covers saving drafts and logging observations. It never covers changing a rule or storing a voice anchor: each of those needs its own approval.

## Drafts

Save the version delivered to the author as `drafts/YYYY-MM-DD-<channel>-<slug>.md`, with the date, channel, language and status (`delivered` or `compared`) above the text. If a draft is revised in the conversation, save the last version delivered. Leave out confidential source notes.

When the author later supplies only a final text, match it to a saved draft by topic and channel. If more than one fits, or the match is uncertain, ask. After learning from a draft, mark it `compared` and offer to delete it. Delete only with the author's agreement.

## Hosts without a lasting disk

Web chats and temporary cloud workspaces may discard the home folder even when a write succeeds. Unless the location is known to last, treat it as temporary: return the complete updated profile as a file or text, ask the author to keep it and attach it next time, and don't say it was saved. For Learn, ask for the original draft.
