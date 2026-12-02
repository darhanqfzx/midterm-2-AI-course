# Midterm 2: answers

GitHub username: darhanqfzx
Session code: PEPPER-36
Fingerprint: 82494402

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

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

## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 words):
