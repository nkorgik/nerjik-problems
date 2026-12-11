# Agent Rules for the Problem Bank (`content/`)

These rules apply to every agent that creates or edits problems in `content/problems/`. Follow them strictly.

## 1. Never conflate problem patterns

Every problem must contain **exactly one problem pattern**. The main patterns are:

- **Calculation:** compute, list, find all, determine, decide yes/no with a concrete counterexample, using **specific numbers or objects**.
- **Proof:** prove a general statement (with variables like $m, n, a, b$, "for all", "if and only if").

**Never put a proof part inside a calculation problem, and never put a calculation part inside a proof problem.** If a source exercise mixes them, split it into separate problems.

## 2. Multi-part problems: all parts must follow the same pattern

When a problem has subparts (a), (b), (c), (d), …:

- Every subpart must be **the same kind of task** as the others, using different concrete data. Example: four different residues to compute, or four different "does mod X imply mod Y?" questions.
- Do **not** use the last subpart as a "generalization" or "now prove the general case". That general statement goes in its **own separate proof problem**, with its own key, title, hints, solution, and quiz.

Bad (do not do this):

> (a) If $a \equiv b \pmod{18}$, must $a \equiv b \pmod{6}$? … (d) Let $m, n \ge 2$. Prove that … holds iff $m \mid n$.

Good:

> Problem 1 (calculation): (a)–(d) are all concrete "must $a \equiv b \pmod{X}$ imply $\pmod{Y}$?" questions.
> Problem 2 (proof): "Let $m, n \ge 2$. Prove that … iff $m \mid n$."

## 3. Theorems become proof problems

A theorem from a source becomes a standalone proof problem. Parts of a proof problem must all be proofs. Do not add numerical exercises to it. Put worked numerical examples only in the solution, as illustrations.

## 4. Quiz requirements

Quizzes must directly verify that the user solved the problem itself—never ask a random or unrelated side question.

- **Calculation problems:** `quiz_prompt` must ask for the **actual final answer(s)** of the problem (covering all subparts `(a)–(d)` when multi-part), with `quiz_options` giving the candidate answer tuples and `quiz_correct_index` pointing to the exact correct answer.
- **Proof / theorem problems:** `quiz_prompt` must ask a focused conceptual or key-step question to confirm the user understands how the proof works (e.g., why a hypothesis is needed, what key inequality/property is used, or what an intermediate step establishes). **Never** paste or summarize the proof itself with a `[ ? ]` blank—that spoils the solution before the user solves it.

## 5. General conventions

- Leave `source` as `""` unless the user explicitly asks for a source.
- Follow the JSON format and fields in `problems/README.md`, and use subtopic slugs or titles from the catalog where they exist.
- Verify every numerical answer (e.g. with a script) before writing it.
- After editing, run validation: `cd nerjik/backend && uv run --no-sync python -m app.sync_problems --validate --dir ../../content/problems`.
