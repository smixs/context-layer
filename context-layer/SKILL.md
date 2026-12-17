---
name: context-layer
license: CC-BY-4.0 (attribution required, Serge Shima)
description: >-
  Use when the user asks to build, clean up or audit the context layer of their folders or repo
  ("собери мне контекстный слой", "build my context layer"), to merge CLAUDE.md, GEMINI.md,
  .cursorrules or Copilot instructions into one AGENTS.md, to shrink a long rules file into a map,
  or when their agent keeps guessing, ignores their rules or misreads their terms.
---

# Context layer

The context layer is everything an agent reads before it starts to guess: instruction files, a map of what exists, the team's own words, skills and checks. This skill turns a pile of rule files into a small, honest layer: one source of truth, a root map of about 100 lines, a project map, a glossary, nested files and skills for details, and checks in place of rules a machine can verify.

## Ground rules for the whole run

- **Report, then change.** Step 1 only reads. Show the inventory and wait for the user's go-ahead before the first edit.
- **One step, one commit.** Work in git, on a new branch such as `context-layer`, so every step can be undone with one command and the whole run reviewed at once. If the folder is not a repository, offer `git init` with a first commit of the current state, or a backup copy if the user prefers. Commit only the paths you touched and leave the user's uncommitted work as it is. Show the diff after each step.
- **Ask before deleting** any file, including one whose content you have already merged.
- **Move the user's lines, propose your own.** Carry existing rules over in the user's wording. Every line you write yourself is a draft: mark it and get the user's yes line by line (see Pitfalls).
- **Ask with your question tool** if you have one (for example AskUserQuestion in Claude Code); otherwise ask in chat and wait. Batch questions and put your recommended answer first.
- Write new text in the language of the user's existing files.

## Steps

Do them in order. Each step ends on its "Done when"; reach it before starting the next.

1. **Inventory.** Find every instruction file in scope, nested ones and tool settings included. Count lines, note which tools load each file and when, list duplicates, contradictions and pointers to missing files. Ask which agents the user works with. Change nothing. → [inventory.md](references/inventory.md)
   Done when: one report covers every file found, each duplicate and contradiction cites `file:line` on both sides, and the user has answered it.
2. **One source of truth.** Merge everything into AGENTS.md, one per folder that needs instructions. Claude Code reads AGENTS.md only when no CLAUDE.md is on the path, so two files drift apart unnoticed. Recommend deleting CLAUDE.md; if the user wants Claude-only lines, keep a CLAUDE.md whose first line is `@AGENTS.md`. Contradictions go to the user as questions. → [one-source.md](references/one-source.md)
   Done when: every line of the old files is merged, settled by the user, or dropped with the user's yes; old files are deleted or reduced to the import; each tool the user named has passed the marker check in one-source.md (the user runs it in tools you cannot start).
3. **Root AGENTS.md is a map, not an encyclopedia.** Cut the root file to about 100 lines. Keep what the agent cannot find by looking, replace long text with pointers, and add a "When you do X → read Y" table. → [root-map.md](references/root-map.md)
   Done when: the root is about 100 lines or the user accepted more with a reason, every pointer opens an existing file, and every removed line is listed with where it went.
4. **Project map.** Build MAP.md: every project or top-level area with path, status, owner and a one-line hook that tells the agent whether to open it. → [project-map.md](references/project-map.md)
   Done when: every top-level folder is in the map or in its "not mapped" list, and each unknown field holds `?` with the question asked.
5. **Glossary.** Collect the user's words a model would misread: internal names, team jargon, everyday words with a local meaning. The user defines each one; you write down only their answers. → [glossary.md](references/glossary.md)
   Done when: each candidate word is defined by the user, renamed, or dropped, and the root links to the glossary.
6. **Nested files and skills.** Give a subfolder its own AGENTS.md only where it really differs: the nearest file wins and loads when the agent works there. Turn procedures into skills whose description says when to use them; the body loads on demand. → [nesting-and-skills.md](references/nesting-and-skills.md)
   Done when: each nested file holds only what differs from the root, each procedure longer than a few lines lives in a skill, and the root table points to both.
7. **Rules into checks, then audit.** Whatever a machine can verify becomes a linter rule, test or hook that fails with an error naming the fix; only judgment stays as text. Then audit what remains. → [checks-and-audit.md](references/checks-and-audit.md)
   Done when: every remaining line is judgment or a pointer, the agreed checks run and pass, and the before/after report is delivered.

## Final report

One message: a before/after table (files, lines, lines loaded at session start), what moved where, checks added, questions still open, the agreed re-check date, and how to undo (the step commits, newest first).

## Pitfalls

- **Model-written rule files help less and cost more.** An ETH Zurich study of AGENTS.md files ([arXiv 2602.11988](https://arxiv.org/abs/2602.11988)) found context files tend to lower task success and raise inference cost by over 20%; a summary of the paper puts model-generated files at about −2–3% success. The authors advise human-written files with minimal requirements. This is why the user confirms every line you add.
- **`@`-imports save no context.** They expand when the session starts, so splitting a long file into imports only rearranges it. Files that load on demand save context: nested AGENTS.md, path-scoped rules, skills.
- **One stray file brings the old rules back.** Any CLAUDE.md, `.claude/CLAUDE.md` or `CLAUDE.local.md` on the path makes Claude Code skip AGENTS.md. Gemini CLI reads AGENTS.md only once it is listed in its settings and still reads GEMINI.md beside it. Cursor and Copilot read CLAUDE.md too, so two copies load twice there.
- **"Save tokens" makes agents drop hard work.** Cursor saw models refuse ambitious tasks after such requests. Leave those lines out and judge cost per finished task.
- **Warnings get ignored.** A check that only warns changes nothing. Make it an error whose message says how to fix it.
- **Agents copy their neighbours.** A `@ts-ignore`, `eslint-disable` or `# noqa` in the next file gets copied. Fix the example before writing a rule against it.
- **Text that repeats the code goes stale.** "Tests live in /tests" or a copy of the package scripts costs context every session; the agent finds these by looking.
- **Loud rules hide contradictions.** Anthropic cut the Claude Code system prompt by over 80% and found pairs like "leave documentation as needed" next to "DO NOT add comments". State each rule once, at normal volume, with its reason.
- **The map goes stale.** A moved project keeps its old path in the map and the agent follows it. Add the map check from step 7 and agree a re-check date with the user.

Sources for each claim: [sources.md](references/sources.md).

---

*Author: Serge Shima ([t.me/aimastersme](https://t.me/aimastersme) · [sergeshima.com](https://sergeshima.com) · [aimasters.me](https://aimasters.me)) · License: CC BY 4.0, attribution required · Source: [smixs/context-layer](https://github.com/smixs/context-layer)*
