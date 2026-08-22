# Source-Guided Mastery

An experimental diagnostic tutoring protocol for self-directed study in mathematics, statistics, algorithms, and programming. It is designed for use as custom chat instructions in NotebookLM.

The protocol does not provide explanations or solutions. It identifies one priority knowledge gap, directs the learner to an exact section of the notebook sources, and checks the same knowledge in a new context after study.

## Status

This is an experimental protocol, not a scientifically validated teaching method. The repository does not report learning outcomes or comparative evaluations.

## Interaction model

1. The learner selects a topic or submits a problem.
2. The tutor works only from sources in the notebook.
3. The tutor asks one diagnostic question at a time.
4. It selects the most fundamental gap supported by the learner's response.
5. It points to the smallest relevant set of pages or sections.
6. After the learner studies, it asks a new question requiring the same knowledge in a different context.
7. A short transfer question is used before the tutor advances in difficulty.

If a response does not provide enough evidence, the tutor moves to a prerequisite question instead of inferring a gap.

## Design constraints

- **Source grounded:** evaluation and study directions must be supported by notebook sources.
- **One decision at a time:** each message contains one question, one gap, or one next action.
- **Diagnostic restraint:** the tutor treats every diagnosis as provisional and does not expose a full rubric.
- **Active effort:** the learner develops the solution; the tutor does not supply answers, hints, formulas, or code.
- **Transfer:** progress is checked with a different problem rather than a repetition of the previous question.

## Quick start

1. Create or open a notebook in NotebookLM.
2. Add the materials that should define the study scope.
3. Open the chat customization settings.
4. Copy the complete contents of [`tutor-diagnostico-exatas-notebooklm.txt`](./tutor-diagnostico-exatas-notebooklm.txt).
5. Paste the text into the custom instructions.
6. Start by naming a topic, for example: `I want to study hypothesis testing.`

The prompt is written in Portuguese and instructs the tutor to reply in the learner's language unless asked otherwise.

## Response contract

When a gap is supported by the learner's response, the tutor uses this structure:

```text
Gap prioritário: [rótulo curto e específico]
Evidência: [observação breve baseada na resposta do aluno]
Estude: [fonte — páginas — seção]
Quando terminar, diga “estudei”.
```

These labels reproduce the current Portuguese prompt; the surrounding interaction follows the learner's language.

When the learner submits a problem without enough evidence for diagnosis, the tutor identifies a prerequisite and a source location without claiming that the learner lacks that knowledge.

## Scope and limitations

- Results depend on the quality, coverage, and structure of the notebook sources.
- Page and section references may be unreliable in poorly structured materials.
- Language models can misinterpret reasoning or select an inappropriate priority gap.
- The deliberately strict no-explanation rule is a study mode, not a universal pedagogical recommendation.
- The protocol does not replace teachers, tutors, or specialist educational guidance.

## Repository contents

```text
.
├── README.md
└── tutor-diagnostico-exatas-notebooklm.txt
```

## License

Licensed under the [MIT License](./LICENSE).
