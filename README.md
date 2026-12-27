# enterprise-rag-lab

A RAG system that answers questions about company annual reports (PDF files). It shows the page where it found each answer. If the reports do not have the answer, it says `N/A`.

This project uses the data, questions, answers and scoring from the [Enterprise RAG Challenge, Round 2](https://github.com/trustbit/enterprise-rag-challenge).

> **Status:** planning. There is no code yet.

## Summary

| | |
|---|---|
| **Input** | 100 PDF files (14,454 pages) and 100 questions. Each question has a type: `number`, `name`, `names` or `boolean` |
| **Output** | One JSON file. Each answer has a value and a list of source pages |
| **Correct answers** | Yes. The organizers checked 100 answers by hand |
| **Score** | `Score = G + R/2`, maximum 150 (G: correct answers, R: correct pages) |
| **Scores to compare with** | Without RAG: 100.9. Winning team: 123.7 |
| **Our goal** | Score of 115 or more on all 100 questions |

## Data

- PDF files: [round2/pdfs](https://github.com/trustbit/enterprise-rag-challenge/tree/main/round2/pdfs)
- Questions: [round2/questions.json](https://github.com/trustbit/enterprise-rag-challenge/blob/main/round2/questions.json)
- Correct answers: [round2/answers.json](https://github.com/trustbit/enterprise-rag-challenge/blob/main/round2/answers.json)

To download the data and learn about each file, see [docs/challenge.md](docs/challenge.md#links-and-files).

Before you write code, read [What data can we use?](docs/challenge.md#8-what-data-can-we-use) It explains which files the system must never read.

## Documents

- [The challenge](docs/challenge.md): data, questions, input and output, scoring, and things to be careful about
- [Proposal](docs/proposal.md): goals, design, testing plan, steps and risks

## License

The code in this repo uses the MIT license. The challenge repo uses Apache 2.0.
