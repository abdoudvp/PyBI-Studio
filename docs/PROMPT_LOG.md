# LLM prompt log

The assignment (section 9.1) asks for **real** prompts and forbids invented histories.
Entry P-01 describes what really happened. The fields marked **YOU** can only be filled by you.
Add one entry for each important prompt you write from now on.

---

## P-01: Feasibility, master prompt and first version

| Field | Content |
|---|---|
| Date | 2026-12-14 |
| Tool and model | Claude Code (desktop app), model Claude Opus 5.5 |
| Goal | Turn a brainstorm into a usable prompt, judge its feasibility, and build the project |
| Input file | `PyBI_Studio_Complete_Practical_Project_ING4.pdf` |

### Exact prompt

> im gonna give you my brainstorming ideas regarding a creation and designing of my PyBI studio which is similair to Power BI but in my own style and more creativity if possible also a concrete solid functionalities since its a sensitive project working with data that needs a complete accuracy results
> now heres my brain storming:
> buisness analyzing tool
> power bi and alts
> import data and different types of datas with all the formats related to the datasets
> show stats and table of those data with type missing values and different criterias
> data converter missing values imputer or deleter  and more data cleaning methods
> data explorer with data description  and stats
> visualisation with multiple charts and their configurations and interactive if possible
> dashboard with kpis and different columns and stats calculator
> different machine learning algorithms concepts methods and models and predictions and models training with corresponding parameters and criterions such as accuracy precison recall f1 score specification
> svm rbf
> add an ai chatbox related to the website(optional)
> time complexity and responding
> clean architecture
>
> now do your job acting as a prompt engineer and project consuler(the project description that you should comply to and respect its core idea and requirements as a baseline for you to start is the pdf uploaded) and give me the most useful prompt that i can work with and you can add ideas and creativity you see fit also give me a report on the feasibility of my ideas and a corresponding opinions or solutions or problems that you see on my ideas
>
> then implement and create the project

### Output

`docs/MASTER_PROMPT.md`, `docs/FEASIBILITY_REPORT.md`, `docs/ARCHITECTURE.md`, and all the code in `app.py`, `pybi/`, `tests/` and `sample_data/generate.py`.

### Problems found by the AI while building

| Problem | How it was found | Correction |
|---|---|---|
| The app suggested "mean of order_id". Duplicate rows made the identifier no longer unique, so it was not recognised. | Looking at the running app; the tests had passed | `profiling._is_row_number` works on distinct rows. Test `test_identifiers_are_found_even_with_repeated_rows` |
| A useless model (92.9% accuracy, 0 recall) showed green arrows marked "+0 vs naive" | Looking at the running app | `evaluation.beats_baseline` and an explicit warning. Test `test_high_accuracy_does_not_hide_a_useless_model` |
| Donut labels touched the title and the scatter legend was too close to the axis title | Looking at the running app | Margins and legend position in `charts._style` |
| The HTML download button disappeared after one refresh | Reading the code again | The page is stored with a signature of the report |
| The histogram of a whole-number column showed gaps that are not in the data | Looking at the exported web page | One bar for each whole number. Test `test_histogram_counts` |
| scikit-learn is blocked by Windows Application Control in the second Python installation | Running the tests there | Not bypassed. Anaconda is the recommended Python |

### Validation evidence

- `python -m pytest`: 220 tests passed at that time (Python 3.14.6, pandas 3.0.3, scikit-learn 1.9.0).
- An earlier run of the 134 tests without machine learning and without pages also passed with pandas 2.3.3.
- Leakage check: the training code was changed on purpose to use all rows. Two tests failed, as they should. The change was then undone.
- Checked in a browser: import of samples, explorer, suggested charts, KPIs with a filter, training, confusion matrix, chat.
- Not checked by hand in a browser: the content of each downloaded file, small screens, browsers other than the built-in one.

### YOU: what I accepted, rejected or changed

_(to fill)_

### YOU: what I learned, what I misunderstood, what remains risky

_(to fill)_

---

## P-02 and P-03: Online AI model, then offline

| Field | Content |
|---|---|
| Date | 2026-12-14 |
| Tool and model | Claude Code (desktop app), model Claude Opus 5.5 |
| Goal | P-02: connect the chat to Google Gemini. P-03: cancel this |

### Exact prompts

P-02 contained only a Google Gemini API key and a sample request to the `gemini-flash-latest` model. **The key has been removed from this log.**

P-03:

> ok keep it offline nvm

### Output and validation

The work was interrupted before any of this code was saved. The chat stays offline and rule-based. All project files were searched: none contains a key.

### YOU: why I chose to stay offline

_(to fill)_

---

## P-04: Delivery

| Field | Content |
|---|---|
| Date | 2026-12-14 |
| Tool and model | Claude Code (desktop app), model Claude Opus 5.5 |
| Goal | Package the project and explain how to start it |

### Exact prompt

> ok save the project on zip file and tell me how to run it

### Output and validation

`PyBI_Studio.zip`. A copy was extracted to another folder: 220 tests passed and the app started with `run.bat`.

---

## P-05: Technical report

| Field | Content |
|---|---|
| Date | 2026-12-14 |
| Tool and model | Claude Code (desktop app), model Claude Opus 5.5 |
| Goal | One report with explanations, screenshots, code extracts and prompts |

### Exact prompt

> and did you create a report explaining each aspect of the app and snippets of the app and prompts used?

### Output and files affected

`docs/PyBI_Studio_Report.docx`, `docs/PyBI_Studio_Report.pdf`, `docs/images/`, and this log. Code changed: `pybi/ui/components.py` and `pybi/ui/pages/ml_studio.py`.

### Problem found by the AI

While taking screenshots, the Data Cleaning page went back to its first tab after a message disappeared. All 220 tests had passed. Messages now have a fixed place on the page, and the same precaution was added to the Machine Learning Studio.

### Validation evidence

- `python -m pytest`: 222 tests passed, including two new ones.
- The new cleaning-page test was also run on the old code, where it failed as expected. The new machine learning test passed on the old code too, so it only protects against a future defect.
- The tabs were checked again in the running application.

### YOU: what I accepted, rejected or changed

_(to fill)_

### YOU: what I learned, what I misunderstood, what remains risky

_(to fill)_

---

## P-06: title

| Field | Content |
|---|---|
| Date | |
| Tool and model | |
| Goal | |

### Exact prompt

### Output and files affected

### What I accepted, rejected or changed

### Tests, errors and final result

### Reflection
