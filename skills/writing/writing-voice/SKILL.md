---
name: writing-voice
description: Use to apply, grow or consolidate the author's writing voice in a blog repo. Three branches. 套用 (apply): before handing over any post you wrote or edited (post-write runs it before the author edits), read the author's sample posts, then fix only the sentences that clearly break a rule in the repo's voice rules file. 收納 (collect): after each round of the author's edits to an AI-written post, compare the AI draft with the author's version and propose rules or examples for the author to approve. 整併 (consolidate): when the rules file is over its size limit (checked at the start of every 收納) or the author asks, propose merging, generalising or retiring rules and resolving rule/example conflicts. Holds only the process; the rules live in each repo's voice files, named in its CLAUDE.md.
---

# writing-voice

This skill is the process only. The voice lives in **three places per repo**, named in the repo's `CLAUDE.md` (`## Article conventions`):

- **Rules file** — `Voice file: <path>` (e.g. `docs/voice.md`). Only rules, each with at most 3 representative examples. 套用 reads this file and the samples.
- **Examples directory** — `Voice examples: <path>`. Optional; default is the rules file's path without `.md` plus `-examples/` (e.g. `docs/voice-examples/`). Every other example, one file per rule. Read only in 收納 and 整併, or when a rule's meaning is unclear.

- **Samples** — `Voice samples:`, optional. 2–3 published posts (or one section of each) the author picked as sounding most like them, each with the kind of post it stands for. They show what single-sentence rules can't: rhythm, how paragraphs connect, how much is left plain. Take **only tone and rhythm** from a sample; its facts, opinions, topic, headings and structure never go into another post. A listed sample that isn't there → skip it and say so.

Read the rules there and write them there; never keep rules in this skill.

**Find the voice files first.** No `Voice file:` line, or the file doesn't exist → ask the author where it is (or whether to start one, in the structure below). Don't guess. A missing examples directory is fine; create it when the first example moves there.

**Precedence.** The author's own sentences win over everything. The voice file wins over other writing skills and the repo's conventions. Inside the voice file, **a rule wins over its examples**: an example that contradicts its rule is a defect to fix in 整併, not a reason to bend the rule.

**AI finds, the author decides.** Whenever rules conflict with each other, with an example, or with a new edit, your job is to find it, lay out the options, and say which one you'd take and why in one line, marked 建議. The author picks; never resolve it silently.

**At most 3 decisions at a time.** A longer list gets approved unread. Put the ones that matter most first; name the rest in one line (暫緩) so the author can ask for them.

**Voice changes get their own PR.** Every voice commit (`voice: 標記待整併`, `voice: 整併`, `voice: 收納 <post>`) goes on a branch of its own from the default branch, `voice/<post slug>`, never on the post's branch. A worktree keeps the post branch checked out while you do it: `git worktree add ../voice-<post slug> -b voice/<post slug> origin/<default-branch>`. Open one PR for it after the round's last voice commit, with `Refs #<N>` (not `Closes`, so the post issue stays open) and the approved items in the body, risk classified from its files as in `issue-ship` Step 3, and leave it for the author to merge. Two reasons: the rules file shapes every later post, so a rule change deserves a review of its own rather than riding inside one post; and a post PR stays `risk: low` only while it changes just the post and its images. Tell the author the voice PR's link so the post PR can name it.

## Size limit

The limit is on **rule text**, without the examples: rules compete for attention in every draft, while an example only explains its rule, and counting examples forced a 整併 just to move them around. Default: under **8 KB** of rule text and **25 rules**. A repo can override either in `CLAUDE.md` with `Voice limits: <KB> KB / <N> rules`.

Measure: `grep -vE '^- [0-9]{4}-|^ +→|^- (再次確認|漏網)' <rules file> | wc -c` for rule text (it drops example lines and counters), `grep -c '^### ' <rules file>` for rules. Over either limit → 整併 before any new rule is added (see 收納 step 1).

## Voice file structure

Rules file:

```markdown
# <blog> 寫作風格（voice）

## 所有文章
### <rule name>：<one positive sentence: how to write>
- 改前 → 改後（<YYYY-MM-DD>, <post>）
- <at most 3 examples, each showing a different facet>
- 再次確認 <N> 次（最後：<YYYY-MM-DD>, <post>）
- 漏網 <N> 次（最後：<YYYY-MM-DD>, <post>）

## <post type or group of types>
<!-- rules that only hold for some post types -->
```

Section names are the voice file's own (e.g. one section per `post-type:`, or `技術文章` / `其他文章`). Use the section that covers the post's type; if none matches by name, use the closest and say which.

Examples directory: one file per rule, `<rule name>.md`, a flat list of `- 改前 → 改後（<YYYY-MM-DD>, <post>）`. The rules file's examples aren't repeated there.

No log table: the history is git. Every 收納 is one commit `voice: 收納 <post>`, every 整併 one commit `voice: 整併`. `git log --oneline -- <rules file>` is the record.

A voice file still in the old layout (a `收納紀錄` table, or more than 3 examples per rule) is converted by its next 整併: extra examples move to the examples directory, the table is dropped.

## 套用 (apply)

Run before handing over any post, new or revised.

The rules are for **finding what's wrong**, not a list of features every post must show. A draft pushed to satisfy each rule ends up further from the author than the draft it started from.

1. Read the samples closest to this kind of post, then the whole rules file (not the examples directory). `post-write` does this before drafting; if you haven't read them in this session, do it now.
2. Settle the draft's content and facts first.
3. Look for sentences that **clearly break** a rule in `所有文章` or in the section for this post's type, starting with the rules that have a `漏網` count. Fix each with the smallest change that works. Not clearly broken → leave the sentence alone.
4. Add nothing just because a rule describes it: no verdict on a subheading, no list made out of a paragraph, no bracketed aside, no joke, no connective the sentence reads fine without. Keep the draft's section order and headings unless a rule is clearly broken there.
   Done when: you can name the rule each changed sentence broke; undo any change you can't name one for.
5. **Rule and example disagree** → follow the rule, and append `（待整併：<one line on the mismatch>）` to that example. Commit it on its own (`voice: 標記待整併`) on the voice branch, never mixed with the post.
6. **Keep the author's own words.** Sentences the author already edited stay exactly as they are, slang and typos included. When the post is transcribed from the author's own note (a vault or personal note), you may adjust wording, but **never delete a sentence the author wrote**, even if a rule (e.g. 重複) seems to call for it. Flag it to the author instead.
7. On hand-over, tell the author in a line or two which rules changed the post, and any example you marked 待整併.

## 收納 (collect)

Run after **each round** of the author's edits to an AI-written post (in `post-write`, right after the `edit: 作者編修` commit), or when you find a post the author changed.

1. **Check the size limit.** Measure the rules file. Over → run 整併 first and commit it; then continue. Still over after 整併 (the author rejected enough of it) → this round adds no new rules: propose them as **暫緩** so the author sees them, but don't write them.
2. **Find the two versions.** AI draft: the last commit before the author's edits (in `post-write`, the parent of `edit: 作者編修`). Author version: the `edit: 作者編修` commit, uncommitted working-tree changes, or the published version. Posts are often in another worktree: `git worktree list`, then `git status` in each. Done when: `git diff` between them shows only the author's changes.
3. **Read the diff.** `git diff --word-diff <AI draft> <author version> -- <file>` (uncommitted: `git diff --word-diff` in that worktree).
4. **Classify every hunk:**
   - **Style**: different wording, tone, structure, title, a sentence removed, with the facts unchanged.
   - **Fact**: the author corrected content. Not a voice rule; don't repeat the mistake.
   - **Private**: the author removed something that shouldn't be public (a name, a private project, a personal detail). Not a voice rule, and its words never go into an example: the voice files are read in full for every later post, and git keeps them even after a later edit. Unsure whether a removal was style or privacy → ask the author.
   - **One-off**: a choice that only holds for this post.
   Done when: every hunk has a class.
5. **Match each style hunk against the rules file**, reading the rule's examples file when needed:
   - Not covered by any rule → **新增規則**.
   - Fits a rule and shows a facet its examples don't → **補例子**.
   - Fits a rule that was already in the file when the AI draft was written: the draft should have followed it → **漏網**. (It can be 補例子 as well, when it shows a new facet.)
   - Fits a rule added after the draft was written, and its examples already show the same thing → **再次確認**.
   - Goes against a rule, or undoes something the draft did only to satisfy a rule → **衝突**. Never a new rule.
6. **Draft the proposal for the author**, at most 3 items to decide (see the top), grouped:
   - **新增規則**: `<rule name>：<one positive sentence>`, which section it goes in, and the 改前 → 改後 from this diff.
   - **補例子**: the rule, the new example, and where it goes. Rule has fewer than 3 examples → add it. Already 3 → name the weakest one it replaces; the replaced one moves to the examples directory. Only a new facet earns a place; never add one just because it's newer.
   - **再次確認** and **漏網**: one line for all of them, counted as one item. Each rule's line goes up by one, with this post as the latest. No new example.
   - **改寫常漏的規則**: a rule whose `漏網` reaches 3 isn't working as written. Propose a clearer sentence or a better example, not another count; when the author approves the rewrite, drop its `漏網` line so counting starts again.
   - **衝突**: the rule, the edit, and these options, with your 建議: 縮小規則範圍 (rewrite the rule so it no longer covers this case) / 加例外 (keep the rule, add `例外：…`) / 舊規則退場 (remove the rule; this edit may become a new rule) / 只算這篇的特例 (change nothing).
   - **暫緩**: new rules not written this round, because step 1 left it over the limit or there were already 3 items.
   - **只屬這篇不收**: one-offs, and why they're not general.
   Every 改前 is quoted from the AI draft, which may hold details the author then cut. Keep only the words that show the change, and replace anything the published post doesn't contain with `…`, so an example never publishes what the post left out.
   Present them as a list the author can approve or reject item by item.
7. **Write only what the author approves**: rules under their section, examples under their rule, displaced examples into `<examples dir>/<rule name>.md`. Commit the voice files **on the voice branch** (see the top): `voice: 收納 <post>`. Never mix it into the author-edit commit or the post's own changes. Nothing approved → no commit and no voice PR; say so in the post PR.

## 整併 (consolidate)

Run when 收納 step 1 finds the rules file over its limit, when the author asks, or when examples are marked 待整併. Its result is always its own commit, `voice: 整併`, never mixed with 收納.

1. **Read both.** The whole rules file and every file in the examples directory. Note the current size and rule count against the limit.
2. **Find candidates**:
   - **合併**: two or more rules that govern the same thing. Propose the merged `<rule name>：<sentence>`; their examples pool, the best 3 stay in the rules file.
   - **收斂成原則**: several narrow rules (or one rule full of special cases) that one general sentence covers. Propose that sentence.
   - **退場**: a rule the author's later edits go against, or one that another rule already covers, or one the author says held for a single post. **Never because it hasn't come up lately**: a rule that works leaves nothing to correct, so silence is what success looks like, and dropping it brings the mistake back. A rule of more than 10 `voice: 收納` commits' silence may be shortened, not removed.
   - **規則互相衝突**: two rules that call for opposite things. Options: merge them, or write the order (`<rule A> 優先於 <rule B>`, or when each applies).
   - **例子不符**: check **every example**, in both files, against its rule; include every `待整併` mark. Options for each: move it to the rule it does fit / delete it / change the rule so it fits (which is a rule change; say so).
   - **舊格式**: a `收納紀錄` table → drop it (git has the history). More than 3 examples on a rule → keep the 3 that show the most different facets, move the rest to the examples directory.
3. **Present a checklist** of at most 3 items (see the top): first what brings the file back under its limit, then contradictions. Each has its before → after text, its options when it has more than one, and your 建議. End with the size and rule count if everything were approved. Done when: the author has ticked or rejected every item shown.
4. **Apply only what was approved.** Moved examples keep their date and post. A retired rule's examples file is deleted with it (git keeps it). Merged rules' examples files are merged into one.
5. **Commit** `voice: 整併` (on the voice branch, before that round's `voice: 收納`). Report the new size and rule count. Still over the limit → say so; 收納 then holds new rules as 暫緩.
