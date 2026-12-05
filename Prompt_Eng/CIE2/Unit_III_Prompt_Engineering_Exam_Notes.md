# Unit III — Prompt Engineering (Exam Notes)

## Syllabus
Introduction to Prompt Engineering, Basic Ingredients of a Prompt, Instruction-Based Prompting, Advanced Prompt Engineering, The Potential Complexity of a Prompt, In-Context Learning (Providing Examples), Chain Prompting (Breaking up the Problem), Reasoning with Generative Models, Chain-of-Thought (Think Before Answering), Self-Consistency (Sampling Outputs), Tree-of-Thought (Exploring Intermediate Steps), Output Verification, Providing Examples, Grammar (Constrained Sampling), Prompt Design and Optimization.

---

## 1. Introduction to Prompt Engineering
- **Prompt engineering**: systematic design of inputs given to a generative model to obtain useful, reliable, and controllable outputs.
- A prompt specifies: **task, context, constraints, expected response form**.
- Goal is not only to "ask a question" but to **guide model behavior** for relevance, correctness, and consistency.
- **Why it matters**: generative models are highly sensitive to wording, context, examples, and output constraints. Good prompts improve relevance/consistency; poor prompts cause ambiguity/hallucination/unusable format.

## 2. Prompt as a Communication Interface
- Prompt = interface between **human intent** and **model behavior**.
- Flow: Human intent -> Prompt representation -> Model generation -> Output evaluation/refinement.
- Model predicts likely continuations from prompt + learned patterns; it does **not** literally "understand" like a human.

## 3. Basic Ingredients of a Prompt
- **Instruction**: what the model should do.
- **Context**: information/background to use.
- **Input**: data/question to process.
- **Output indicator/format**: how answer should be structured.

### Anatomy of a Good Prompt
- **Task**: "Classify the following review as positive or negative."
- **Context**: define labels/meaning.
- **Input**: the actual review/text.
- **Output format**: e.g., Label: <Positive|Negative>.
- **Constraints**: e.g., "Use only the given text."

### Poor vs Better Prompt
- Poor: "Explain machine learning."
- Better: "Explain supervised learning to second-year CSE students in 200 words. Include definition, workflow, two algorithms, and one real-world example."

## 4. Instruction-Based Prompting
- Explicitly tells the model what operation to perform.
- Common instructions: summarize, classify, extract, compare, rewrite, generate code, solve step-by-step.
- Useful for: formatting control, reducing ambiguity, aligning with user goal.

### Writing Effective Instructions
- State **one primary objective** first.
- Use **precise verbs**: classify, calculate, identify, rewrite, compare.
- Specify audience/depth when relevant.
- Define output structure (table/JSON/bullets).
- Include constraints and success criteria.

## 5. Role, Audience, and Perspective
- **Role prompting**: sets perspective, e.g., "Act as a database instructor."
- **Audience**: who consumes output (beginner, expert, child, manager).
- **Perspective**: influences vocabulary and emphasis (security reviewer vs UX designer).
- Role should support the task, not replace clear instructions.

## 6. Context and Grounding
- **Context** gives information needed to perform the task.
- **Grounding text** reduces dependence on unsupported assumptions.
- For factual/document tasks: instruct model to use provided context and state when info is missing.
- Distinguish **trusted instructions** from **untrusted data** (prompt-injection awareness).

## 7. Constraints in Prompts
- Boundaries on answer: word limit, number of items, permitted sources, language, tone, prohibited content, required fields.
- Reduce irrelevant output and ease evaluation.
- Constraints should be realistic and non-conflicting.
- Example: "Answer in exactly 5 bullet points, each <= 15 words."

## 8. Output Formatting
- Specify schema for downstream processing.
- Examples: Markdown table, JSON object, numbered list, CSV-like rows.
- Include field names, order, and allowed values.
- Example: Return JSON with keys: topic, difficulty, answer.

## 9. Potential Complexity of a Prompt
- Prompts range from one sentence to multi-stage task specifications.
- Complexity may involve: role + context + examples + constraints + output schema + verification.
- More complexity is useful when task is ambiguous/high-stakes/structured; unnecessary complexity can confuse.
- Design principle: **as simple as possible, as structured as necessary**.

## 10. Prompt Components as a Pipeline
1. Interpret objective
2. Gather/organize context
3. Perform requested operation
4. Apply constraints
5. Return formatted output

## 11. In-Context Learning (Providing Examples)
- **In-context learning**: provide examples in the prompt so model infers desired task pattern.
- Model uses examples as context (no weight update).
- Useful when: format is specific, task is easier to show than describe, label boundaries need demonstration.

### Zero-Shot / One-Shot / Few-Shot
- **Zero-shot**: instruction only, no examples. ("Classify this email as spam or not spam.")
- **One-shot**: one example.
- **Few-shot**: several examples; should be representative, correct, and consistently formatted.

### Designing Good Examples
- Cover common cases and important edge cases.
- Keep labels/formatting consistent.
- Avoid contradictory examples.
- Order can matter; place clear examples first.
- Show desired reasoning pattern/formatting/edge-case handling when needed.

### Few-Shot Classification Example
- Task: classify support tickets into Billing, Technical, Account.
- Example 1: "My invoice contains an unexpected charge." -> Billing
- Example 2: "I cannot log in after resetting my password." -> Account
- Example 3: "The app crashes when I upload a file." -> Technical
- New input: "I was billed twice this month." -> Billing

## 12. Chain Prompting (Breaking up the Problem)
- **Chain prompting**: break complex problem into smaller prompts/stages.
- Output of one stage becomes input to next.
- Improves control, debugging, and reliability.
- Useful for: document analysis, multi-step extraction, planning + execution, generate-then-verify workflows.

### Why Decompose?
- Complex tasks have multiple error sources.
- Decomposition isolates subtasks and makes intermediate results inspectable.
- Easier to evaluate each stage than one opaque answer.

### Example Pipelines
- **Research summary**: identify research question -> extract methodology/findings -> compare across studies -> produce structured summary.
- **Student performance analysis**: compute totals/averages -> identify top/weak students -> generate recommendations.
- **Meeting assistant**: extract decisions/actions/owners/deadlines -> normalize into schema -> generate summary & follow-up email.

## 13. Reasoning with Generative Models
- Many tasks need multiple dependent steps: math, planning, diagnosis, coding, comparison.
- A direct answer may skip steps and make errors harder to detect.
- Prompting can encourage intermediate reasoning or structured decomposition.
- Reasoning prompts should still request a verifiable final answer.

## 14. Chain-of-Thought (CoT): Think Before Answering
- **CoT prompting** encourages solving through intermediate reasoning steps.
- Useful for arithmetic, logic, multi-hop QA, commonsense requiring decomposition.
- Pattern: "Work through the problem step by step, then give the final answer."
- Benefit: makes reasoning process visible; limitation: plausible steps can still be wrong, so verification matters.

### CoT Example (Arithmetic)
- Q: A class has 48 students. 3/8 are absent. How many are present?
- Steps: absent = 3/8 * 48 = 18; present = 48 - 18 = 30. Final answer: 30.

## 15. Self-Consistency: Sampling Outputs
- **Self-consistency** samples multiple candidate reasoning paths/answers and selects the most consistent result.
- Workflow: generate several solutions -> collect final answers -> choose majority/agreement.
- Helps when one reasoning path may be wrong but multiple independent attempts converge.
- Tradeoff: more samples = higher compute/time/cost.

### Example
- 5 independent answers: 42, 42, 40, 42, 42 -> choose 42 (majority).

## 16. Tree-of-Thought (ToT): Exploring Intermediate Steps
- **ToT** represents problem solving as exploration of multiple intermediate possibilities (not one linear chain).
- Generate several candidate next steps, evaluate them, keep promising branches, backtrack if needed.
- Useful for puzzles, planning, constrained search, creative decisions with multiple viable paths.

### ToT Workflow
1. Generate candidate next steps/thoughts
2. Evaluate each candidate
3. Keep promising branches
4. Expand/evaluate further
5. Select best solution

### CoT vs Self-Consistency vs ToT
| Technique | Approach | Best for | Cost |
|---|---|---|---|
| Chain-of-Thought | One structured reasoning path | Stepwise problems | Low |
| Self-Consistency | Multiple paths + majority/aggregation | Reducing single-path errors | Medium/High |
| Tree-of-Thought | Explore/evaluate/backtrack over branches | Search/planning/multi-option problems | High |

## 17. Output Verification
- Checks whether generated output satisfies task and constraints.
- Types: **factual verification, arithmetic checking, schema validation, rule/constraint checking, citation/source checking**.
- Verification can be: manual review, second verifier prompt/model, deterministic code checks, external tools (calculator, DB, tests).

### Verifier Prompt Example
- Generator: "Create a five-question quiz on PCA."
- Verifier: "Check each question for factual correctness, ambiguity, answer validity, and syllabus alignment. Return pass/fail and corrections."

## 18. Grammar: Constrained Sampling
- **Constrained generation** restricts model to valid output structures.
- Grammar/format constraints force outputs to follow a formal pattern (JSON schema, regex-like constraints, grammar rules).
- Useful for structured APIs, form filling, code/config generation, classification into fixed labels.
- Decoder rejects tokens that cannot produce a valid string under the grammar.

### Example
- Desired grammar: START -> '{' FIELD ',' FIELD '}', FIELD -> '"name": "' TEXT '"' | '"age": ' NUMBER
- Invalid: 
ame: Rahul, age: twenty (missing quotes/braces, wrong type)
- Valid: {"name": "Rahul", "age": 21}

## 19. Prompt Design and Optimization
### Practical Prompt Template
1. Role/context
2. Task (precise action)
3. Input (clearly delimited)
4. Constraints
5. Output format
6. Verification criteria (optional)

### Prompt Optimization (Iterative)
- Start with a baseline prompt.
- Define evaluation criteria (accuracy, format, completeness, latency/cost).
- Test on representative examples (incl. edge cases).
- Identify failure modes and revise instruction/context/constraints.
- Keep version history and compare.

### Common Prompting Failures
- Ambiguous task -> model guesses objective.
- Missing context -> generic output.
- Conflicting instructions -> inconsistent output.
- No format spec -> hard to parse.
- No verification -> errors slip through.

### Robustness / Prompt Injection
- External text may contain conflicting instructions.
- Separate trusted instructions from untrusted data using clear delimiters.
- Instruct model to ignore instructions inside data.

## 20. Quick Exam Checklist
- Define prompt engineering + ingredients.
- Write/compare poor vs improved prompt.
- Explain zero/one/few-shot with example.
- Explain CoT, Self-Consistency, ToT and differences.
- Explain chain prompting pipeline.
- Explain output verification and constrained sampling/grammar.
- Give prompt design template and optimization steps.

## 21. Excess / Demo-Specific Content in PPT (not explicitly required)
- Cohere-specific code/demo slides (e.g., cohere.ClientV2, generating multiple responses via Cohere) — useful for pedagogy, not required by syllabus theory.
- "Refer to examples shared in prompt.ipynb file" slide (external notebook reference).
- Some implementation screenshots/code blocks are tool-specific; focus on the concepts (CoT/SC/ToT/verification/grammar) for exam.
