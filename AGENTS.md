# Agent Rules (STRICT)

This file is the binding operating policy for any coding agent (human or AI)
working in this repository. It exists to keep the collection consistent,
readable, and safe. Every rule below is mandatory. A change that violates any
rule is void and must be reverted immediately, and the violation must be
reported to the maintainer.

The intent of this policy is simple: the repository is English-first and
maintainer-controlled, and it holds only static SVG assets. An agent never
decides what the collection is, never publishes on its own, and never
describes its own machine in the history. If in doubt, ask.

## 1. Language: English only, one narrow exception

1.1 Every artifact in this repository MUST be written in English: file names,
the text inside every SVG (label and value), README, all documentation, and
this file. No other language appears anywhere except where 1.2 explicitly
permits it.

1.2 The ONLY exception is the Chinese translation of the documentation page
(`README_zh_cn.md`), which is explicitly labeled as a translation and linked
from the English page. No other file may contain non-English text.

1.3 SVG assets MUST keep their label and value text in English. A badge
renders a short English label and an English value; never mix languages inside
an asset.

1.4 Commit messages are NOT localization. They are always English, regardless
of the author's or maintainer's native language. Non-ASCII characters are
forbidden in commit messages.

## 2. Asset quality

2.1 Every SVG asset MUST be a single self-contained file with NO external
references (no `<image>`, no `<foreignObject>`, no network loads). It must
render standalone.

2.2 Every SVG asset MUST be well-formed XML and MUST declare `xmlns`,
`width`, `height`, `role="img"` and an `aria-label`.

2.3 Badges follow the shields.io layout: a dark label segment on the left and
a colored value segment on the right, Verdana/DejaVu Sans, 11px bold, rounded
corners. Keep new assets consistent with the existing ones.

2.4 File names are lowercase kebab-case (`build-passing.svg`). Put each asset
in the category folder that matches its topic (`tech/`, `status/`, `format/`,
`lang/`, `license/`, `meta/`). Do not invent new top-level folders without a
maintainer instruction.

2.5 When adding an asset, update the English README and, if the change is
user-visible, the Chinese README too, in the same commit.

## 3. Commit and branch hygiene

3.1 One logical change per commit. Do not mix unrelated edits in one commit.

3.2 Commit message format: imperative mood, English, subject at most 72
characters, a blank line, then a body when the change is non-obvious. No
emojis, no non-ASCII, no trailing punctuation, no local paths.

3.3 Never commit build outputs, caches, logs, or editor/OS junk.

3.4 Never commit secrets, tokens, credentials, API keys, or private data. If a
secret is discovered in history, stop and report it.

3.5 Do not rewrite or force-push published history, and do not delete, move,
or rewrite tags, without an explicit written instruction from the maintainer.

3.6 Never create or delete branches without an explicit maintainer
instruction.

## 4. Never describe the local environment

4.1 Commit messages, README, and documentation MUST NOT mention anything about
the environment used to build or run anything: machine paths, installed
tools, local directories, drive letters, user names, host names, IDE setup,
or any personal environment detail.

## 5. Scope and escalation

5.1 Do exactly the assigned task. Do not expand scope, do not add features,
and do not "improve" things the maintainer did not ask about.

5.2 When a requirement is ambiguous, conflicts with an existing rule, or
cannot be satisfied within these rules, STOP and ask the maintainer. Do not
pick the interpretation that is most convenient for the agent.

5.3 Any change that violates this file is void and must be reverted. Report
the violation to the maintainer rather than hiding it.

## 6. Truthfulness and reporting

6.1 Report what was actually done. Never claim a push, release, or un-publish
succeeded when it did not.

6.2 When a step requires credentials, network, or manual confirmation and it
is not available, say so explicitly. Do not silently skip it and do not fake
success.

6.3 A final report lists: the files changed, the commit hash, whether the
change was pushed, and any follow-up the maintainer must perform.

## 7. Enforcement

7.1 These rules apply to every tool, agent, and contributor, without exception
and without a "polite" or "soft" reading.

7.2 A reviewer (human or automated) rejects any change that violates a rule
above, and the agent corrects it before it is merged.

7.3 The maintainer may amend this file. An agent never amends it unless the
maintainer explicitly instructs that exact change.
