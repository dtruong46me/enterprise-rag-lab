# The Enterprise RAG Challenge, Round 2

Source: [trustbit/enterprise-rag-challenge](https://github.com/trustbit/enterprise-rag-challenge), commit `a4abdb9`. Numbers marked *(our count)* were calculated from the files in that repo. The organizers did not publish them.

## 1. What is the goal?

The challenge tests how well a system answers questions about company documents, and how often it makes up answers. Teams can use any technology. The system must:

1. Read a set of annual reports in PDF format.
2. Take a list of questions and give each answer in the correct format.
3. Show the PDF page that proves the answer.
4. Answer `N/A` when the reports do not have the information.

The challenge repo only has the data, the tool that makes the questions, and the scoring script. It does **not** have an example RAG system.

## 2. Data

| Set | PDFs | Questions | Correct answers | Best use |
|---|---|---|---|---|
| `round2/` | 100 | 100 | Yes | Main test |
| `round2/samples/` | 20 | 40 | No | Trying the system |
| `round1/` | 20 | 40 | Yes | Extra reading (different questions and scoring) |

About `round2/`:

- The PDFs are 505 MB and have 14,454 pages. The shortest has 11 pages, the middle one (median) has 123, and the longest has 1,043 *(our count)*.
- There are about 48 million characters. This is about 12 million tokens, if one token is 4 characters *(our count)*.
- 296 pages have almost no text (fewer than 50 characters). They may be empty pages, pictures or scans. Check them before you decide to use OCR (reading text from images) *(our count)*.
- Main currencies: USD 70, AUD 10, EUR 10, GBP 8, CAD 2.
- Each file name is a SHA1 code. `subset.csv` shows the company name, industry and currency for each code.

### Links and files

All the data is in the challenge repo. You do not need to sign up.

| File | What it has |
|---|---|
| [`round2/pdfs/`](https://github.com/trustbit/enterprise-rag-challenge/tree/main/round2/pdfs) | 100 PDFs, named `<sha1>.pdf` |
| [`round2/questions.json`](https://github.com/trustbit/enterprise-rag-challenge/blob/main/round2/questions.json) | 100 questions (input) |
| [`round2/answers.json`](https://github.com/trustbit/enterprise-rag-challenge/blob/main/round2/answers.json) | Correct answers and their pages. Use this for scoring only |
| [`round2/subset.csv`](https://github.com/trustbit/enterprise-rag-challenge/blob/main/round2/subset.csv) | SHA1, company name, industry and currency for the 100 PDFs |
| [`round2/submissions/`](https://github.com/trustbit/enterprise-rag-challenge/tree/main/round2/submissions) | 167 answer files sent by the teams |
| [`round2/samples/`](https://github.com/trustbit/enterprise-rag-challenge/tree/main/round2/samples) | 20 PDFs and 40 questions for practice |
| [`rank.py`](https://github.com/trustbit/enterprise-rag-challenge/blob/main/rank.py) | Scoring script |

`round2/dataset.json` does **not** have PDFs. It only has information about 7,747 reports, such as company name and number of pages. The organizers do not share the full 46 GB of PDFs, and this project does not need them.

### Download

Run these commands in the main folder of `enterprise-rag-lab`. They only download the files needed for Round 2 (about 0.9 GB on disk):

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/trustbit/enterprise-rag-challenge data/enterprise-rag-challenge
```

```bash
git -C data/enterprise-rag-challenge sparse-checkout set --no-cone '/*.py' '/round2/*.json' '/round2/*.csv' '/round2/pdfs/'
```

The PDFs will be in `data/enterprise-rag-challenge/round2/pdfs/`. Git ignores the `data/` folder, so you will not commit the PDFs by mistake. If you also want `samples/` and `submissions/`, clone the full repo (about 1.3 GB).

## 3. Questions

A script (`main.py`) made the questions from templates.

| Type | Questions | Correct answer is `N/A` | Example |
|---|---|---|---|
| `number` | 58 | 41 | *What was the Gross margin (%) for INMUNE BIO INC. …?* |
| `boolean` | 24 | 0 | *Did Downer EDI Limited announce a share buyback plan …?* |
| `name` | 9 | 1 | *Which of the companies had the lowest total assets in EUR …?* |
| `names` | 9 | 3 | *Which leadership positions changed at Datalogic …?* |

- **For 45 of the 100 questions, the correct answer is `N/A`.** Some questions do not make sense on purpose. For example, one asks a training company about its movie ticket sales.
- 8 questions compare 5 companies, so the system must read more than one report.
- The other 92 questions are about one company and give its name. The system can choose the correct report before it searches.

## 4. Input and output

**Input:** the PDFs and `questions.json`:

```json
[
  {
    "text": "Did Liberty Broadband Corporation announce a share buyback plan in the annual report? If there is no mention, return False.",
    "kind": "boolean"
  }
]
```

**Output:** one answer file:

```json
{
  "team_email": "you@example.com",
  "submission_name": "baseline-v1",
  "signature": "local-baseline-v1",
  "time": "2025-02-27, 13:00:00",
  "answers": [
    {
      "question_text": "Did Liberty Broadband Corporation announce a share buyback plan in the annual report? If there is no mention, return False.",
      "kind": "boolean",
      "value": true,
      "references": [
        { "pdf_sha1": "446545ae548543d8744f8d885ff75face3424ba4", "page_index": 6 }
      ]
    }
  ]
}
```

| Type | How to write `value` |
|---|---|
| `number` | Only the number: `122333`. Do not write `122k` or `122,333` |
| `name` | One text value |
| `names` | A list of text values |
| `boolean` | `true` or `false` |
| All types | `"N/A"` (capital letters) when there is not enough information |

- `page_index` **starts from 0** and counts the real pages in the PDF. Page 7 has `page_index` 6. Do not use the page number printed on the page.
- `question_text` must be exactly the same as the question. The scoring script uses it to match answers to questions.
- The original README does not list `signature` and `time`, but `rank.py` needs them.

## 5. Scoring

`rank.py` compares your answers with `round2/answers.json`. Each question gets two scores, from 0 to 1.

**G: is the answer correct?**

| Type | When you get points |
|---|---|
| `number` | The difference is less than 1% |
| `name`, `boolean` | The text is the same. Capital letters do not matter |
| `names` | Names in both lists ÷ all different names in the two lists |
| `N/A` | Both answers are `N/A` |

**R: are the source pages correct?** The score starts at 1. You lose 0.1 for each wrong page. You lose 0.25 for each group of proof pages that you miss. The score cannot go below 0. A question that compares 5 companies has 5 groups, one for each company.

```
Score = G + R / 2        (100 questions, maximum 100 + 50 = 150)
```

There are 100 questions, so `G` is also the accuracy in %. For example, the winning team had G = 81.8 and R = 83.8, so their score was 123.7.

### Run the scoring script

`rank.py` needs `pandas`, `pydantic` and `rich`. Put your answer file in `round2/submissions/` (create this folder if you do not have it). Then run this in the main folder of the challenge repo:

```bash
python rank.py
```

The script prints a ranking table. It also replaces `round2/ranking.csv`.

## 6. Scores to compare with

| System | G | R | Score |
|---|---|---|---|
| Always answer `N/A` *(our count)* | 45.0 | 81.8 | 85.9 |
| `N/A`, but always `False` for boolean *(our count)* | 54.0 | 81.8 | 94.9 |
| **`N/A`, but always `True` for boolean** *(our count)* | 60.0 | 81.8 | **100.9** |
| 10th place, team ranking | 67.0 | 82.8 | 108.4 |
| 1st place (Ilia Ris, o3-mini) | 81.8 | 83.8 | 123.7 |

**You can get 100.9 points without reading any report.** So the total score is not enough. Always show the results for `N/A` questions and for other questions separately.

Accuracy (G) for each group *(our count)*:

| Group | Questions | 1st place | Average of the top 20 answer files |
|---|---|---|---|
| `number`, answer is `N/A` | 41 | 98% | 91% |
| `number`, answer is a real number | 17 | **59%** | **50%** |
| `boolean` | 24 | 88% | 78% |
| `name`, answer is a real name | 8 | 88% | 78% |
| `names`, answer is a real list | 6 | 47% | 36% |

The hardest part is finding the correct numbers and lists of names. (One team can have more than one file in the top 20.)

## 7. Things to be careful about

1. **`ranking.csv` in the challenge repo is old.** It gives 1st place 122.2 points, because one question was counted as missing for every team. If you run `rank.py` again, you get 123.7. This is the same as in `leaderboard.png` *(our count)*.
2. **The correct answers may have mistakes.** The organizers say this too. For 3 questions, none of the top 20 files got any points. If your system fails on these questions, open the PDF and check.
3. **The scoring script does not work for 0 and negative numbers.** The rule `abs(pred - actual) < 0.01 * actual` is never true when `actual` is 0 or less. This does not change the results for the current 100 questions. But fix it if you add your own questions, for example about a company that lost money.
4. **Do not use the `has_*` columns in `subset.csv` in the system.** The question tool used them to choose companies. See [section 8](#8-what-data-can-we-use).
5. **All 8 compare questions ask for the "lowest" value in EUR, and the answer to 7 of them is Datalogic.** Good results here do not prove that the system is good at comparing companies.
6. **100 questions is a small number.** If the accuracy is 80%, the real value could be about 8 points higher or lower. A difference of 2 or 3 questions between two versions does not prove that one is better.

## 8. What data can we use?

The organizers do not give a full list of rules for this. These are **our rules**, to keep the test fair.

**Main rule:** when the system answers a question, it can only use things that a real user would have: the PDFs, the list of companies, and the question.

### The system can use

| Data | How |
|---|---|
| `round2/pdfs/` | Read, split, search and give to the LLM. All facts in the answers must come from here |
| `text` and `kind` in `round2/questions.json` | The input. Use `kind` to choose the answer format |
| `sha1` and `company_name` in `round2/subset.csv` | Find the correct PDF for each company |

### Be careful

| Data | Why |
|---|---|
| `cur` and `major_industry` in `subset.csv` | They were made automatically and may be wrong. Do not use them as proof. Read the currency from the PDF |
| `main.py` | You can read it to learn the question types. Do not copy its lists of metrics into your prompts |
| `round2/samples/`, `round1/` | Good for building the system and for example questions in prompts. They have no PDFs or questions in common with the main test *(our count)*. Round 1 questions have a different style |

### The system must never use

| Data | Why |
|---|---|
| `round2/answers.json` | It has the correct answers and pages. Only the scoring script can read it |
| `round2/submissions/`, `ranking.csv` | Other teams' answers. Use them only to compare scores |
| Answer files and ready-made databases from other teams, such as the winner's repo | The same problem. You would also not be testing your own system |
| `has_*` and `mentions_*` columns in `subset.csv`, `subset.json` and `dataset.json` | They are linked to how the questions were made. For all 24 `boolean` questions, the matching column is `True`, but the correct answer is `True` for only 15 *(our count)*. They are unfair and also often wrong |

### Rules for people

The person who builds the system can also cause bias:

1. Use the **dev** questions to find mistakes and change prompts. You can look at their answers.
2. Do not read the answers to the **test** questions. Do not change the system because of one test question.
3. Never put a question or answer from the main test in a prompt as an example. Use questions from `samples/` or `round1/`.
4. Do not write rules for one company or one question, such as "if the question is about X, answer Y".
5. This document already shows some answers: the compare questions (section 7) and the Liberty Broadband question (section 4). These questions must be in the dev group.

### Simple ways to stop mistakes

- Keep `answers.json` outside the folder that the system reads. Only the scoring code should know its path.
- Make a clean company list with only `sha1` and `company_name`. Do not give the full `subset.csv` to the system.
- Give the LLM only the question and the pages from the search. If an answer has no source page, do not trust it. The LLM may remember it from training, because these reports are public.
