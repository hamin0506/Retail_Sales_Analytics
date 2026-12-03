# Retail sales insights and recommendations

## Scope and metric basis

The observed span is January 1, 2022 through January 18, 2025. Monthly comparisons use complete calendar months through December 2024. January 1–18, 2025 uses December 1–18, 2024 as its comparator. Unless a shorter window is stated, Q5–Q8 use the full observed span. All amounts use the source's recorded amount units with currency unspecified. There are 12,575 distinct transactions, of which 11,971 (95.20%) have recorded spend. Revenue sums available spend, including recorded zero. AOV divides that revenue by the spend-bearing count. Average daily revenue uses covered calendar days. Bridge contributions are arithmetic allocations and divide the interaction equally between the two components. Confidence below concerns the description of this dataset. [KPI definitions](../docs/kpis.md) · [Analytical evidence crosswalk](../analysis/results/analytical/evidence-crosswalk.md) · [Independent verification](../tests/analysis/verification.json)

## Verified observations

### Q1 · Monthly movement

The largest rise was December 2022 to January 2023, up 9,851.50 (+25.79%). Spend-bearing counts rose from 287 to 362 and AOV eased from 133.10 to 132.74. The revenue bridge assigns +9,969.23 to count and −117.73 to AOV. The largest fall was January to February 2024, down 10,763.50 (−22.47%). Count fell from 363 to 304 and AOV fell from 131.98 to 122.19, contributing −7,497.92 and −3,265.58, respectively. February was shorter (29 versus 31 days), and average daily revenue also fell from 1,545.44 to 1,280.86. Spend completeness moved in both comparisons, so a change in spend-bearing count reflects both how many transactions occurred and how many had recorded spend. [Q1 monthly windows and bridges](../analysis/results/analytical/q1.json)

### Q2 · Category movements and offsets

The table gives the largest category movement by absolute revenue change and selected offsets. Each change is current minus prior recorded revenue. [Q2 complete signed category bridges](../analysis/results/analytical/q2.json)

| Prior to current | Overall change | Largest category movement | Examples moving against the overall change |
| --- | ---: | --- | --- |
| February to March 2022 | −2,329.50 | Butchers −3,977.50 | Milk Products +2,006.50 |
| December 2022 to January 2023 | +9,851.50 | Milk Products +3,814.50 | Butchers −1,676.50 |
| January to February 2024 | −10,763.50 | Food −2,660.50 | Patisserie +514.00 and Milk Products +396.00 |
| November to December 2024 | +4,390.50 | Milk Products +2,792.00 | Electric household essentials −1,139.50 and Food −557.00 |
| December 1–18, 2024 to January 1–18, 2025 | −961.00 | Milk Products −2,901.50 | Computers and electric accessories +768.50 |

### Q3 · Item concentration and channel detail

Butchers in February–March 2022 was the largest category movement across the monthly comparisons. The three largest ranked declines were `Item_25_BUT` (−1,517.00), `Item_23_BUT` (−570.00) and `Item_13_BUT` (−529.00). Together they represent 65.77% of the net category decline and 49.99% of the sum of absolute ranked item changes. `Item_25_BUT` had eight transactions in February and zero in March. Two items had undefined variances because of missing spend and were excluded from the ranking. The gap between net and absolute shares reflects offsetting item movements and the different denominators. [Q1 largest category movement](../analysis/results/analytical/q1.json) · [Q3 March 2022 item bridge and exclusions](../analysis/results/analytical/q3.json)

In November–December 2024, the three largest Milk Products item changes totaled +2,597.50 (93.03% of the net category increase and 57.92% of the sum of absolute ranked item changes). `Item_18_MILK` and `Item_23_MILK` had zero November transactions in this comparison. Their December gains and the `Item_19_MILK` increase are useful cases to follow up by channel. [Q3 December 2024 item and channel bridge](../analysis/results/analytical/q3.json)

| Item | In-store change | Online change | Net change |
| --- | ---: | ---: | ---: |
| `Item_19_MILK` | +832.00 | +448.00 | +1,280.00 |
| `Item_18_MILK` | +549.00 | +274.50 | +823.50 |
| `Item_23_MILK` | +190.00 | +304.00 | +494.00 |

### Q4 · Units per transaction and product mix

Among comparable transactions with recorded spend, quantity and price, December 2024 AOV rose by 3.00 from November. Higher units per transaction contributed +10.80 and lower weighted unit price contributed −7.79, with the components rounded separately. Complete-case coverage was 95.68% in November and 94.95% in December. Recorded unit prices were fixed within each of the 200 tested category-item keys, and recorded spend reconciled to quantity × price on the complete cases. That makes the weighted-price movement an observed product-mix difference in this population. [Q4 complete-case bridges and price checks](../analysis/results/analytical/q4.json)

### Q5 · Channel gap

Online recorded revenue was 791,401.00 across 6,354 transactions, with 6,068 spend-bearing transactions and AOV of 130.42. In-store recorded revenue was 760,670.00 across 6,221 transactions, with 5,903 spend-bearing transactions and AOV of 128.86. The Online revenue advantage of 30,731.00 splits into 21,390.90 from the count component and 9,340.10 from the AOV component. Computers and electric accessories had the largest Online revenue advantage (+16,045.50), while Furniture favored In-store (Online minus In-store of −3,912.00). In Food, both channels had 794 transactions and the complete-case Online AOV advantage was associated with a higher-priced mix (+4.08) and a small offset from units per transaction (−0.33). Customer and time composition can still differ within a category. [Q5 overall and within-category channel bridges](../analysis/results/analytical/q5.json)

### Q6 · Item ranks

Within Beverages, `Item_2_BEV` ranked first by recorded units and 17th by revenue (693 units and 4,504.50 in revenue). `Item_24_BEV` ranked tenth by units and second by revenue (406 units and 16,037.00 in revenue). The source uses dense ranks within category, so tied values share a rank. Use the gaps to flag which items to inspect when unit and revenue priorities differ. Decisions about ordering or profitability require inventory or cost data. [Q6 within-category ranks and examples](../analysis/results/analytical/q6.json)

### Q7 · Customer frequency and AOV

Among the 25 observed customers, the top spender, `CUST_24`, recorded 68,452.00 from 543 transactions, of which 519 had recorded spend. This customer ranked first by spend-bearing frequency, second by all-transaction frequency and ninth by AOV (131.89). For each of the top three spenders, the spend-bearing frequency component exceeded the AOV component in the recorded-spend bridge against the mean customer, based on mean spend-bearing count and pooled AOV. This describes the observed customers over the same dates. [Q7 customer ranks and bridges](../analysis/results/analytical/q7.json) · [Independent customer count](../tests/analysis/verification.json)

### Q8 · Recorded discount groups

Across the full span there were 4,219 Yes, 4,157 No and 4,199 Unknown transactions (33.39% Unknown). Within the 16 category and channel combinations, Yes AOV exceeded No AOV in eight and Yes mean quantity exceeded No mean quantity in six. For example, the Yes-minus-No differences in Online Patisserie were +26.28 AOV and +0.69 units per quantity observation. In Online Computers and electric accessories the differences were −17.23 and −0.53, respectively. [Q8 status counts and slice differences](../analysis/results/analytical/q8.json) · [Independent Unknown status check](../tests/analysis/verification.json)

| Online segment | All transactions, Yes / No / Unknown | Eligible observations for each outcome, Yes / No |
| --- | ---: | ---: |
| Patisserie | 260 / 246 / 255 | 249 / 230 |
| Computers and electric accessories | 278 / 313 / 242 | 264 / 290 |

Unknown stays in status counts and outside the Yes-minus-No comparisons. Each outcome uses its own recorded denominator. In these two examples, the spend-bearing and quantity-observation counts happen to coincide. These descriptive differences can reflect product, time, customer mix, or which records are missing. Discount amount, eligibility, and assignment details are unavailable. The comparisons do not estimate promotional effectiveness. [Q8 group denominators and missing outcomes](../analysis/results/analytical/q8.json)

## Hypotheses to check

- **December concentration or an isolated move.** Check whether the same Milk Products items and channels recur among the leading contributors in subsequent comparable windows. Confidence in the December concentration is high within recorded spend. Persistence is unverified. [Q2 matched January bridge](../analysis/results/analytical/q2.json) · [Q3 December and January item bridges](../analysis/results/analytical/q3.json)
- **Food's Online mix.** Check whether the weighted-price difference persists within comparable dates and, where there are enough observations to interpret the result, customer groups. Confidence in the full-span arithmetic is high. The drivers of the composition difference remain open. [Q4 fixed-price and complete-case checks](../analysis/results/analytical/q4.json) · [Q5 Food channel bridge](../analysis/results/analytical/q5.json)

## Prioritized management actions

Suggested owners are decision-making roles. Assign them according to the team's staffing and access.

| Priority and owner | Next step | Dependencies and success check | Evidence and confidence |
| --- | --- | --- | --- |
| **1 · Sales operations lead and category lead** | In the next sales review, reconcile the December and matched January bridges. Start with the leading Milk Products items by channel and log the December declines in Electric household essentials and Food. | Use existing transaction evidence. Request supporting operating records only if a repeated change warrants investigation. Check that the signed category contributions reconcile to the overall change and record the item-channel drivers and spend completeness for both windows. | High confidence in the recorded movements. [Q1](../analysis/results/analytical/q1.json) · [Q2](../analysis/results/analytical/q2.json) · [Q3](../analysis/results/analytical/q3.json) |
| **2 · Transaction data owner** | Trace missing spend and Unknown discount status by channel and category, then sample records with the team responsible for transaction capture. | The diagnostic can start with current data. Root-cause checks need access to the originating records. Track spend completeness and Unknown status share for comparable windows, investigate shifts, and agree on a baseline before setting targets. | High confidence in the reported gaps. Their source is unresolved. [Independent spend verification](../tests/analysis/verification.json) · [Q8](../analysis/results/analytical/q8.json) |
| **3 · Merchandising and channel leads** | Add units rank and revenue rank to the same item review. Use the Food channel gap as the first check of whether product mix differs across comparable windows. | Current data support a diagnostic review. Use item definitions and complete-case coverage to verify the rankings and bridge, then check if flagged differences recur. Stock or margin decisions require the corresponding operating data. | High confidence in observed ranks and bridge components. Persistence is unverified. [Q4](../analysis/results/analytical/q4.json) · [Q5](../analysis/results/analytical/q5.json) · [Q6](../analysis/results/analytical/q6.json) |
| **4 · Customer analytics lead** | Review the leading observed customers by both purchase frequency and spend per transaction. | Current data support a retrospective check. Use the same customer cohort and comparable periods, show all and spend-bearing frequency, and check whether each leading spender's frequency and AOV ranks persist. | High confidence within this cohort. The 25 customers do not establish a broader customer pattern. [Q7](../analysis/results/analytical/q7.json) |
| **5 · Promotions lead** | If a promotion decision is pending, confirm that eligibility, assignment, discount depth and timing can be captured. Define the comparison or controlled test before evaluating it. | Requires reliable capture and authority to run the chosen design. Assess completeness of assignment and outcomes before comparing pre-specified units and recorded spend outcomes. A profitability decision also requires cost and margin inputs. | High confidence in the descriptive differences alone. Effectiveness remains open. [Q8](../analysis/results/analytical/q8.json) |
