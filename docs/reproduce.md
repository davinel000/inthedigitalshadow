# Reusing the research method

This guide is for artists, designers and researchers who want to examine their own creative production through the traces it leaves behind. For the physical installation and TouchDesigner system, see [How the installation works](../installation/README.md).

Embodied Debrief uses project residue — files, plans, budgets, conversations, notes and embodied observations — to revisit a completed production. The four modes below are working lenses developed for one situated case, rather than a universal model or a validated diagnostic instrument.

## Start with one question

Choose one completed project and one question that its surviving traces might help you investigate. You do not need to collect every type of data or use an LLM.

| Lens | Question | Possible source material | Public example |
| --- | --- | --- | --- |
| Collect | How did the project accumulate mass? | File timestamps and sizes, message counts, spending, material acquisitions, shared-document history | [Project mass](../data/derived/project_mass), [Collect figure](../data/derived/figures/collect.svg) |
| Allocate | How were limited time, attention and resources assigned? | Planned schedule, actual timeline, budget, self-tracking marks | [Allocation tables](../data/derived/allocate), [Allocate figure](../data/derived/figures/allocate.svg) |
| Delegate | What work was handed to humans or machines, and what work returned? | Your own request-bearing messages, responses and follow-up actions | [Delegation tables](../data/derived/delegate), [task-type comparison](../data/derived/figures/delegate_request.svg), [uptake comparison](../data/derived/figures/delegate_uptake.svg) |
| Overload | Where did the project exceed available capacity, and what persisted afterward? | Reconstructed events, notes, optional sleep and heart-rate records | [Overload tables](../data/derived/overload), [phase comparison](../data/derived/figures/overload_phase_comparison.svg) |

## A minimal workflow

1. Set a project boundary and date range. Write down what you want to understand.
2. Select a small, relevant source set. Keep private material local; do not collect data just because it exists.
3. Build a dated table with a consistent unit (event, day, week or phase). Record the source, transformation and uncertainty of each layer.
4. Aggregate and visualize the table. Use the [public templates](../data/templates) and [derived figures](../data/derived/figures) as reference structures.
5. Read the resulting patterns alongside your own recollections and production context. Record what the traces cannot establish.

### Notes on each lens

**Collect.** A scan of surviving files gives an observed lower bound, not a complete history of production. Deleted files and overwritten versions may be invisible. Separate file accumulation from save frequency; compare different units through clearly labeled normalization rather than adding them together.

**Allocate.** Keep planned and reconstructed actual work separate. The red marks in this project recorded directed blocks of attention, not completed tasks, and cover only a limited period.

**Delegate.** Define request and uptake categories before coding. Distinguish the population of messages from the subsets used for task and uptake comparisons; document exclusions and denominators. An optional local model can assist annotation, with manual review of ambiguous cases. The public tables are descriptive aggregates, not evidence that one type of collaborator is universally more efficient.

**Overload.** Reconstruct chronology and define phases independently of wearable metrics. Align optional physiological summaries afterward. Treat them as partial, context-dependent observations, not clinical measurements or proof of causation.

## What is reproducible here?

The repository includes reduced tables, figure files, a small collection of CSV templates and methodological explanations. These allow inspection of published patterns and adaptation of the approach to other material. The full private analysis corpus, local `delegate-analysis` pipeline, registries and manual review records are not included. The repository is therefore not a turnkey reproduction of the complete original analysis.

The [detailed source and processing reference](reproduce-reference.md) records the original workflows and local tool names for readers who want more depth. Those names are historical references, not commands that can be run from this repository.

## Privacy and interpretation

Work locally with raw chats, health exports, private notes and identifiable records. Publish only reviewed, appropriately reduced or anonymized outputs. See [Data Policy](data-policy.md) and [Methodology](methodology.md). The [key findings](key-findings.md) and [thesis](../romanov_in_the_digital_shadow.pdf) explain the original case and its limits.

When using the Embodied Debrief method, datasets or figures in another project, publication or AI-assisted output, please credit Slava Romanov and link to the specific source. See [Citation and attribution](citation.md) for examples and permissions guidance.
