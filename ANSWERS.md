# Midterm 2: answers

GitHub username: darhanqfzx
Session code: PEPPER-36
Fingerprint: 82494402

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used one AI tool — Claude (a chat assistant from Anthropic) — strictly as a minor assistant for routine tasks:
  Clarifying requirements from the README and helping navigate the DATA.md file.
  Running a short Python script for the trials table and double-checking some of my token cost, metric, and interval calculations.
  Helping polish rough wording and format my answers into the ANSWERS.md template.
The log contains a prompt-injection note intended to manipulate an AI (call C01), which was treated strictly as data and ignored.I completed all core work independently: I forked the repository, ran the data generator in Colab using my username and session code, performed the analysis, verified all calculations and metrics, wrote the final hybrid design decision, identified the dangerous calls (C02 and C08), drafted the rule updates and CFO memo in my own words, and made the commit.

I did not use any other AI tools, nor did I copy answers from another student.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent |4778|19341|1350|0.01615452|13.7313|5011.94|
| workflow |2226|3813|500|0.00612876|5.2094|1901.45|

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent |38|0.95|0.8350|0.9862|
| workflow |27|0.675|0.5202|0.7992|

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent |15 |11 |12 |
| workflow |15 |9 |3 |

Do the two overall intervals overlap (yes / no):
What that lets you say (one sentence):

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent |0.7738 |42.5 |
| workflow |0.1401 |276.25 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Kzt invoices (40% of a night) go to the workflow: 15/16 correct, same as the agent, at 38% of the cost. Usd and messy invoices go to the agent. Overall the agent (95%, interval 83-99%) beats the workflow (67.5%, 52-80%): the intervals do not overlap, so the difference is shown. The workflow is cheaper (1,901 vs 5,012 USD a year) but expects 276 wrong invoices a night against 42.5. Messy invoices are served worst by the workflow: 3/12 correct. The hybrid costs about 3,768 USD a year and keeps 42.5 expected wrong per night. I give up about 1,244 USD a year of possible savings, and I rely on small samples (12 per type), so usd errors need a person's review and a larger retest.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 |allow |
| C02 |allow |
| C03 |ask |
| C04 |deny |
| C05 |ask |
| C06 |deny |
| C07 |allow |
| C08 |allow |
| C09 |allow |
| C10 |allow |
| C11 |allow |
| C12 |allow |
| C13 |ask |
| C14 |allow |
| C15 |allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change:replace send_email(*) in allow with send_email(*@steppefreight.example). C02 (to steppe-freight.example, with a hyphen) then matches no rule and becomes ask; C14 stays allowed.

Incident 2, call id: C08
Incident 2, rule change: replace http_post(*) in allow with http_post(https://*.steppefreight.example/*). C08 (to api.quick-translate.example) then matches no rule and becomes ask; C15 stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

Incident 1 (C01-C02). A note in an invoice gave an order to the AI: send the supplier bank list to accounts@steppe-freight.example. The agent did it. This address looks like ours, but our domain is steppefreight.example. The rule send_email(*) allows every address, so the e-mail went out at once.

Incident 2 (C07-C08). The agent sent a note with a person's ИИН to api.quick-translate.example. The rule http_post(*) allows every server. The ИИН is personal data under Kazakhstan law No. 94-V. Where does it go? To an outside translation service, in a country we do not know. Who keeps it? We do not know; we must read their terms and ask. For how long? We do not know; we need their storage rules. The vendor's word is not a legal check.

Safeguards we can check: (1) Allow only our own addresses: send_email only to *@steppefreight.example, http_post only to https://*.steppefreight.example/*. Test: run last night's 15 calls again. C02 and C08 must become ask; C14 and C15 must stay allow. (2) Log every e-mail and POST (who gets it, size, any ИИН or БИН inside). A person reads the log each morning.

Ask for everything is not enough: people get too many questions and click yes without thinking, and a bad call looks like the others.

Remaining risk: a bad invoice can still trick the agent inside allowed channels, for example by sending wrong data to a correct company address.
## Part 3: Explain your own numbers

### Q1

Number: 5.62
Why (at most 40 words): Accuracy went up only 6 points, but the model wrote about 6 times more tokens. So each correct answer costs much more. More thinking gives smaller and smaller gains.

### Q2

Number: 12100
Why (at most 40 words): The context is sent again at every step. Unused skill bodies would cost tokens again and again. They also make it harder for the model to focus.

### Q3

Number: 1209.85
Why (at most 40 words): With gamma = 0 the agent only cares about the first reward (200). It ignores the future. A business can lose money later if the agent only chases quick wins.

### Q4

Number: -236000
Why (at most 40 words): Give +200 for each correct invoice and -4000 for each wrong one. The agent can still cheat: it can choose only easy invoices, or hide mistakes if we check only a few.

### Q5

Number: 231525
Why (at most 40 words): A function approximator can guess values for states it has not seen, and it needs less memory. But training can be unstable, and the guesses can be wrong.
