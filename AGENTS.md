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

- **Calculation problems (unique answer):** `quiz_prompt` must ask for the **actual final answer(s)** of the problem (covering all subparts `(a)–(d)` when multi-part), with `quiz_options` giving the candidate answer tuples and `quiz_correct_index` pointing to the exact correct answer.
- **Calculation problems with non-unique answers** (e.g., "find a basis of $W^\perp$", "find an orthogonal basis of $w^\perp$", "give an example"): **never** list one arbitrary valid basis or example in `quiz_options` and expect the user's calculation to match it—there are infinitely many valid answers. Instead, make `quiz_prompt` and `quiz_options` **independent of the user's particular choices** by asking for a unique invariant or characterizing property of the solution (e.g., the dimension of the subspace together with its defining equation(s) or reduced system, or the exact conditions every valid answer must satisfy).
- **Proof / theorem problems:** `quiz_prompt` must ask a focused conceptual or key-step question to confirm the user understands how the proof works (e.g., why a hypothesis is needed, what key inequality/property is used, or what an intermediate step establishes). **Never** paste or summarize the proof itself with a `[ ? ]` blank—that spoils the solution before the user solves it.

## 5. Change-of-basis convention (mandatory)

"Change of basis from $S$ to $S'$" always means **converting coordinates of a vector from $S$ to $S'$**. Many textbooks use the opposite convention (columns of the matrix are the new basis vectors written in the old basis). **Never use the textbook convention**, even if the source exercise does.

For bases $E = \{e_1, \dots, e_n\}$ and $E' = \{e'_1, \dots, e'_n\}$, every problem that involves a change of basis must:

1. **Define $P$ as the change-of-coordinates matrix from $E$ to $E'$** by
   $$[v]_{E'} = P\,[v]_E \quad \text{for every vector } v,$$
   and **explicitly state the corresponding basis relation**
   $$e_j = \sum_{k=1}^n p_{kj}\, e'_k, \qquad j = 1, \dots, n,$$
   i.e. the $j$-th column of $P$ is $[e_j]_{E'}$, the old basis vector $e_j$ written in the new basis $E'$.
2. **Write out the explicit matrix $P$** with its entries $p_{ij}$ in the statement, before any proof or solution starts, and say what each column represents:
   $$P = \begin{pmatrix} p_{11} & \cdots & p_{1n} \\ \vdots & & \vdots \\ p_{n1} & \cdots & p_{nn} \end{pmatrix} = \Big( [e_1]_{E'} \;\Big|\; \cdots \;\Big|\; [e_n]_{E'} \Big).$$
3. **Keep the notation consistent** across the statement, hints, solution and quiz. Do not switch to the inverse matrix, and do not write "the matrix from $E$ to $E'$" for the inverse. If the inverse is needed, call it $P^{-1}$ and say it is the change-of-coordinates matrix from $E'$ to $E$.

If a statement is easier to phrase in terms of the new basis vectors (e.g. "$u_k$ is a combination of $v_1, \dots, v_k$"), state the result for $P$ as defined above and give the other form only as an equivalent remark in the solution.

## 6. Variable naming in linear algebra

Use conventional letters so a reader can tell vectors from scalars at a glance.

- **Vectors:** $u, v, w, x, y, z$ (with subscripts or primes), and $e_j$ for standard or orthonormal basis vectors. Bases of $V$ and $U$ are typically $\{v_1, \dots, v_n\}$ and $\{u_1, \dots, u_m\}$. **Never** name vectors $s, t, r, a, b, c, k, \lambda$ or other letters conventionally reserved for scalars, ranks or indices.
- **Scalars in linear combinations and coordinates:** use Greek letters, e.g. $v = \alpha_1 u_1 + \dots + \alpha_n u_n$, $[v]_S = (\alpha_1, \dots, \alpha_n)^T$, $\sum_i \lambda_i w_i = 0$, $\mu$ for a second family. Do not use $x_i, y_i$ for coordinates of an abstract vector.
- **Matrix entries** stay Latin: $A = [a_{ij}]$, $P = [p_{ij}]$, $Q = [q_{ij}]$.
- **Components of a column vector in $K^n$ or $\mathbb{R}^n$** may be written $x = (x_1, \dots, x_n)$ when the problem is about $K^n$ itself (e.g. norms on $\mathbb{R}^n$). When the same column is used as coordinates of an abstract vector, name its entries with Greek letters.
- Keep the same letters across the statement, hints, solution and quiz.

## 7. General conventions

- **Never leak the solution method in `statement`:** Do not tell the solver *how* to solve or prove a problem inside `statement` (e.g., never write "Using the Pigeonhole Principle, prove…", "Using the polarization identity, find…", "Use Fermat's theorem to…", "by successive squaring", "You may use Bézout's identity…"). Put method and technique pointers in `hints` (and prerequisite theorems in `prerequisites`), keeping `statement` purely to the mathematical question and any definitions needed to make the problem well-posed (only specify an algorithm when the output would otherwise be non-unique, such as Gram–Schmidt in a fixed order).
- **Natural numbers include $0$:** $\mathbb{N} = \{0, 1, 2, 3, \dots\}$. Write $\mathbb{N}_{>0}$ or "positive integers" when $0$ must be excluded. Never follow a source that starts $\mathbb{N}$ at $1$; restate its problems (and recheck their answers) for $0 \in \mathbb{N}$.
- Leave `source` as `""` unless the user explicitly asks for a source.
- Follow the JSON format and fields in `problems/README.md`. `content/` is the single source of truth for child `subtopic`s: always use clean human-readable display titles (e.g. `"Gram–Schmidt Algorithm"`, `"Similar Matrices"`, `"Matrices of General Linear Maps"`), and create a dedicated subtopic and JSON file whenever a batch covers a genuinely distinct subtopic instead of lumping unrelated concepts into an existing file.
- Verify every numerical answer (e.g. with a script) before writing it.
- After editing, run validation: `cd nerjik/backend && uv run --no-sync python -m app.sync_problems --validate --dir ../../content/problems`.
