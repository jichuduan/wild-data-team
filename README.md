# Sentiment in Five-Turn WildChat Conversations

This repository contains the code, codebook, and aggregate results for our
COMPSS 211A team project. We use Gemini to score the tone of user messages in
five-turn WildChat conversations and examine whether tone becomes more negative
as conversations continue.

- **Project website:** https://jichuduan.github.io/wild-data-team/
- **Team:** Yunzhi (Wendy) Zhang, Macy Chen, Wangmeiqi (Maggie) Wei, Jeannette Harris, Jichu Duan
  (roles and contributions are listed on the website under "Team Roles and Contributions")

## Project overview

**Research question:** In multi-turn user–ChatGPT conversations, does the tone
expressed in user messages become more negative as the conversation proceeds?

**Secondary questions:**
1. How do the length and wording of user messages change across turns?
2. If tone becomes more negative, is that negativity directed at the AI or at other targets?

- **Unit of analysis:** one user message; turn = its position (1 to 5) in a conversation.
- **Data source:** [WildChat-1M](https://huggingface.co/datasets/allenai/WildChat-1M) (AllenAI, ODC-BY 1.0 license), English conversations with exactly five user messages.
- **Main result:** mean tone became slightly more negative from turn 1 (−0.019) to turn 5 (−0.082); the paired turn-5 minus turn-1 difference was −0.063 (95% CI −0.108 to −0.019, N = 316 conversations). Most conversations (88%) showed no change.
- **Important limitation:** scores measure the tone of message text, not users' attitude toward AI, and Gemini tended to score more negatively than human reviewers.

## Repository contents

```text
.
├── README.md                              setup, run order, data access, results
├── pyproject.toml, uv.lock, .python-version   pinned Python 3.13 environment
├── data/
│   └── wildchat_cleaned_exactly5.json     cleaned public subset (432 conversations)
├── notebooks/
│   ├── data_import_cleaning.ipynb         step 1: sample, download, and clean WildChat
│   └── 04_quantitative_findings.ipynb     step 4: length, word use, target, repeat-user check
├── scripts/
│   └── llm_sentiment_analysis_v4.py       steps 2 and 3: Gemini validation and full scoring
├── docs/                                  project website (GitHub Pages)
│   ├── index.md                           the website
│   ├── codebook_v4.md                     sentiment codebook used by coders and Gemini
│   ├── turn_summary.csv                   aggregate per-turn results
│   ├── assets/                            figures shown on the website
│   └── sentiment_methods/                 extended methods note and audit summaries
└── notes/planning/                        early individual planning notes
```

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/jichuduan/wild-data-team.git
   cd wild-data-team
   ```

2. Install the pinned environment with [uv](https://docs.astral.sh/uv/):

   ```bash
   uv sync --frozen
   ```

3. Select the `.venv` environment as the Python interpreter and notebook kernel
   (for example in VS Code).

The optional NLP packages (`uv sync --frozen --all-groups`) are not needed for
this project.

## Run order

Run every command from the repository folder.

1. **Collect and clean the data.** Run `notebooks/data_import_cleaning.ipynb`
   from top to bottom. It draws a random sample of 30,000 conversations
   (seed 42) through the Hugging Face datasets-server API and writes
   `data/wildchat_cleaned_exactly5.json`. This takes about 2 hours because of
   API rate limits. You can skip this step and use the file already in `data/`.

2. **Validate the scoring method.** Set your Gemini API key in the terminal
   (never write it into a file in this repository):

   ```bash
   export GEMINI_API_KEY="your-key"
   uv run python scripts/llm_sentiment_analysis_v4.py --input data/wildchat_cleaned_exactly5.json --model gemini-3.5-flash-lite --validation-only
   ```

   The human pilot used 10 conversations drawn with
   `random.Random(42).sample(range(432), 10)` from the 432 cleaned
   conversations (row indices 12, 52, 57, 71, 114, 125, 140, 327, 377, 379).
   After removing 4 non-English messages, 46 messages remained. Two coders
   scored them independently using `docs/codebook_v4.md` and adjudicated
   disagreements; Gemini scored the same 46 messages. (If
   `llm_results/manual_validation_PRIVATE.csv` does not already exist,
   `--validation-only` draws its own message-level sample instead, which
   differs from this pilot.)

3. **Score all messages.** After the validation is approved:

   ```bash
   uv run python scripts/llm_sentiment_analysis_v4.py --input data/wildchat_cleaned_exactly5.json --model gemini-3.5-flash-lite --all --validation-approved --exclude-conversation-index [INDEX]
   ```

   Repeat `--exclude-conversation-index` for each excluded conversation: one
   medically sensitive and two mixed-language conversations
   (indices: [to fill in]). This writes the per-turn summary
   (`llm_summary.json`, key `turn_summary`), a preview chart
   (`llm_tone_turns.png`), and private label files to `llm_results/`. The
   website's `docs/turn_summary.csv` and `docs/assets/figure_turn_sentiment.svg`
   contain the same per-turn values, exported from that summary
   ([to fill in: which notebook or command made these two files]).

4. **Run the quantitative findings.** Copy the text-screened label file to
   `data/private/turn_labels_text_screened_PRIVATE.csv`, then run
   `notebooks/04_quantitative_findings.ipynb` from top to bottom. The length
   and word-use sections need only the cleaned data; the target and
   one-conversation-per-user sections need the private label file. The
   notebook saves `docs/assets/figure_target_by_turn.svg`.

Gemini outputs can vary slightly between runs, so rerun scores may differ a
little from the published numbers.

## Data and privacy

- **Source and access:** WildChat-1M is a public dataset on Hugging Face,
  released under the ODC-BY 1.0 license, which allows redistribution with
  attribution. Please cite Zhao et al. (2024) when using it.
- **Coverage:** 30,000 sampled conversations → 17,074 English → 432 with
  exactly five user messages after de-duplication → 316 in the sentiment
  analysis after language and sensitivity exclusions.
- **Committed to GitHub:** code, the codebook, aggregate results and figures,
  and the cleaned subset `data/wildchat_cleaned_exactly5.json` drawn from the
  public WildChat-1M release.
- **Kept private (never committed):** API outputs and individual-level labels
  (`llm_results/`, `data/private/`, any `*_PRIVATE.csv`), manual coding files,
  and API keys. These paths are listed in `.gitignore`.
- **Before sending text to Gemini:** we screened for API keys, excluded one
  medically sensitive conversation, and redacted emails, URLs, and phone
  numbers.

## Results

- **Main finding:** mean user-message tone fell from −0.019 at turn 1 to
  −0.082 at turn 5; the share of negative messages rose from 1.9% to 9.5%.
  Within the same conversations, the turn-5 minus turn-1 difference was −0.063
  (bootstrap 95% CI −0.108 to −0.019).
- **Validation:** two human coders agreed exactly on 86.96% of the 46 pilot
  messages (Cohen's κ = 0.709; quadratic weighted κ = 0.763). In a targeted
  review of 140 messages that oversampled likely errors, Gemini matched human
  scores in 70.7% of cases and was more negative in 33 of 41 disagreements.
- **Evidence:** `docs/turn_summary.csv`, `docs/assets/`,
  `docs/sentiment_methods/`, and `notebooks/04_quantitative_findings.ipynb`.
- **Claim not supported:** that users become dissatisfied with AI as
  conversations continue, or that this pattern holds for all ChatGPT users or
  conversation lengths.

## Team workflow

- Work happened on short task branches merged through pull requests; any
  teammate could merge after at least one other teammate reviewed and approved
  the change.
- Tasks were coordinated in a WhatsApp group chat and shared Google Docs.
- Reviewers pulled the branch, ran the code locally, and commented on the pull
  request before approving.
