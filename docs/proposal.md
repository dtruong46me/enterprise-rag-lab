# Proposal: a RAG system for annual reports

Status: draft. For details about the data and scoring, see [challenge.md](challenge.md).

## 1. The problem

Annual reports can have hundreds of pages and many tables, and each company writes them in a different way. Finding one number by hand is slow. Asking an LLM directly is risky: the number may look right but be wrong, and there is no source to check.

This project will build a system that gives answers in the correct format and shows the source page. It will say `N/A` when the report does not have the answer.

## 2. Goals

| Result (all 100 questions in Round 2) | Without RAG | Our goal | 1st place |
|---|---|---|---|
| Score | 100.9 | **115 or more** | 123.7 |
| G (correct answers) | 60% | 75% or more | 81.8% |
| Correct on the 17 `number` questions with a real number | 0% | 50% or more | 59% |
| Correct on the 45 `N/A` questions | 100% | 90% or more | 91% |

We must reach the last two goals together. A system that says `N/A` too often can still have a good total score.

**We will not do:** a website, user accounts, Vietnamese language support, model fine-tuning, or the full 46 GB of reports.

## 3. Design

```mermaid
flowchart LR
    subgraph A[Prepare the data, run once]
        PDF --> Parse[Read each page] --> Chunk[Split into chunks] --> Index[(Search index)]
    end
    subgraph B[Answer questions]
        Q[Question + type] --> Route[Find the company] --> Ret[Search] --> Page[Get full pages] --> Rerank --> LLM[LLM writes the answer] --> Val[Check] --> Out[submission.json]
    end
    Index --> Ret
```

| Step | First choice | Why |
|---|---|---|
| Read the PDF | Docling. Keep tables as Markdown and save the real page number | Most numbers are in tables, and we need page numbers for sources |
| Split into chunks | 300 tokens, with 50 shared tokens. A chunk never covers two pages | Each chunk belongs to one page |
| Find the company | Match the company name with a clean list (only `sha1` and `company_name`), then search only in that report | Every question gives the company name, so we search 1 report and not 100 |
| Search | Vector search (by meaning). Later, also try BM25 (by exact words) | BM25 may help with special terms such as "Tier 1 capital ratio" |
| Get full pages | Search with chunks, but give the LLM the full page | The LLM can see table titles, units and years |
| Rerank | An LLM scores how useful each page is. Keep about 10 pages | Fewer pages that do not help |
| Answer | A different prompt for each question type. The output has the reasoning, value and pages | The format is correct, and mistakes are easier to find |
| Check | Only accept pages that we gave to the LLM. Fix units (thousands, millions) | Stops fake sources and numbers that are 1,000 times too small |

**Compare questions:** ask one small question for each company, then compare the numbers. If a company uses a different currency, leave it out and do not convert the number. But keep the source pages for all 5 companies in `references`, because the scoring checks all 5.

This design is based on the [winning solution by Ilya Rice](https://github.com/IlyaRice/RAG-Challenge-2). It also uses Docling, 300/50 chunks, search by company, full pages, LLM reranking and a fixed output format. The winner also tried changing tables into plain text. That version (v.5) got 120.3 points, but the version without it got 123.7. So we will not use this step at first.

## 4. Testing

**Split the questions.** We will use 50 questions for development (dev) and 50 for the final test. Both groups will have a similar mix of question types and `N/A` answers. We will only study mistakes and change prompts with the dev questions. We will run the test questions only at the end of each step in section 5. The 8 compare questions and the Liberty Broadband buyback question will go in the dev group, because our documents already show their answers.

**Fair testing.** The system can only use the PDFs, the questions, and the list of company names. It must never read `answers.json`, other teams' files, or the `has_*` columns. See the full list in [What data can we use?](challenge.md#8-what-data-can-we-use)

**What we will measure in each run:**

| Part | What we measure | Question |
|---|---|---|
| Search | Recall@k: how often a correct page is in the top k results (only for questions with known pages) | Did we find the correct page? |
| Answer | G for each type, with `N/A` and real answers shown separately | Is the answer correct? |
| Made-up answers | % of `N/A` questions where the system gives a value | Does it know when to say `N/A`? |
| Missed answers | % of questions with a real answer where the system says `N/A` | Does it say `N/A` too often? |
| Sources | R | Are the pages correct? |
| Cost | Time and money for each question | Can we use it in real life? |

When an answer is wrong, look at Recall@k first. It shows if the problem is in the search or in the LLM.

**Experiments.** We will change only one thing each time:

1. `pdftotext` or Docling
2. Vector search, BM25, or both
3. Give the LLM chunks or full pages
4. With or without reranking
5. Two different LLMs with the same pages

With only 50 dev questions, a difference of 1 or 2 may be luck. So we will check which questions changed from wrong to right, and from right to wrong. We will not look only at the total.

## 5. Steps

| Step | Work | Finished when |
|---|---|---|
| M0. Scoring | Download the data, make the clean company list, split dev and test, prepare the scoring script, add results for each group | We get the same scores: 100.9 (without RAG) and 123.7 (1st place) |
| M1. Simple version | `pdftotext`, vector search, one LLM | We have a valid file with 100 answers, and we know Recall@k |
| M2. Better search | Docling, full pages, BM25, reranking | Recall@10 on dev questions is 85% or more |
| M3. Better answers | A prompt for each type, unit checks, compare questions | We reach the goals in section 2 |
| M4. Report | Table of experiments, study of wrong answers | Another person can run the project with the README |

M0 comes first because we need the scores to make every later decision.

## 6. Risks

| Risk | What we will do |
|---|---|
| Wrong units (the report says "in thousands") | Use full pages. Ask the LLM to write the unit separately |
| Page number is wrong by 1 | Save `page_index` from 0 when we read the PDF. Test it with a page we know |
| The system says `N/A` too often | Measure missed answers |
| The system only works well on these 100 questions | Use dev and test groups. Do not write rules for single questions |
| Some correct answers are wrong | Write down these questions. Do not change the answers when we report the score |
| Reading 14,454 pages is slow | Save the results. Start with the 20 PDFs in `samples/` |

## 7. Decisions to make

1. **LLM and embedding model:** use an API or run them on our own computer? This changes the cost and the hardware we need. Suggestion: use an API for M1 to M3, then try a local model as an experiment.
2. **Computer for reading PDFs:** do we have a GPU? If not, test the speed of Docling on the 20 sample PDFs first.
3. **API budget and deadline:** we do not know these yet, so the steps have no dates.
