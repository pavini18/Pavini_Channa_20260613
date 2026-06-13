# Analytical Diary
## Etraveli Group Case Study

I started out by reviewing the tables separately, and the data seems huge and highly complex. I went through the rows and columns, their names and the data type each column has their entries in. I only understood the gist of the structure of data.
I then created a structure of all the files that I'll need to submit.
All the structures are created. Along with that I also created a repository in GitHub.

---

## PART 1 — DATA PROFILING & EXPLORATORY ANALYSIS

Our first section is EDA.

1. I'll first start by importing the necessary libraries. I'll keep adding the libraries if I miss out on any, according to my requirements.

2. We'll print the basic structure of Orders and Errands to know how many rows and columns each table has.
- Orders have 6.3M rows and 21 columns
- Errands have 2.8M rows and 8 columns

3. We'll walk through the data types of each dimension to understand the data each cell holds. Everything seems fine, I still cannot pull any insights unless I dig a little deeper.

4. I am going to display the first 5 rows to study it further.

5. I ran a length count on order_id and checked if it has the same length or not.

**Analysis from the above details:**

i. At first I noticed that there are no matching columns but then I noticed that order_id from the Orders table is numeric and has int64 datatype whereas order_no from the Errands table has alphanumeric values like a PNR and has object as a data type.
- order_id has a length of exactly 10 numbers in each cell
- order_no has a length of exactly 7 alphanumeric characters in each cell

These values seem encoded to protect the sensitivity of the data. These were the two columns that might help in joining the tables. Because the order numbers were alphanumeric and seemed encoded, I did research and found out about different types of encodings and their separate purposes.

ii. order_created_at from orders and the created column from errands are of the same data type and have similarities in pattern, so we will try to find min and max dates for both of them to check the timeline of data we have been provided. Do these two different data windows align, or do these two tables have separate time windows?

iii. order_amount is in multiple currencies. We'll evaluate within each currency group. Conversion to a single currency is deferred until a downstream step actually needs one pooled figure.

- My approach was right — order_number is in fact base-36 encoding with a 100% match rate to order_id of the orders table.
- But I still needed to confirm if order_id is unique and non-null before declaring it a primary key and moving towards merging.

6. I am now going to check the primary key eligibility of order_id:
It is a primary key — we can proceed towards joining.

7. Before that we also need to check the number of is_test_errands that exist.
To my understanding, test errands are contacts generated for testing purposes. If we kept them, it could impact the numbers in downstream analysis.
- 7.08% (204,404 rows) of the errands data is test data. It is not real. We cannot leave it as it is — it will falsely inflate my contact counts by roughly 7%. So they must be excluded from every real calculation.

8. We'll now join errands_clean to orders. The relationship should be many-to-one as one order can have multiple errands (multiple CS contacts). I'll still check it once for confirmation while joining.
- It counts 21 columns from the orders table + 8 columns from errands_clean = 29, and it is showing 1 extra column = 30.
- m:1 validated — no error raised during the merge, confirming orders['order_id'] has no duplicates on the right side. Multiple errands can reference the same order, but each order_id in the orders table appears exactly once.

9. Checking nulls and duplicates across every column:

**Orders** — no null values found, clean data.

**Errands** — null values found in errand_action and errand_type but in negligible percentages so it won't make much difference.
- errand_action: 2,184 / 2,680,892 values are null, i.e. 0.08%
- errand_type: 3 null values, i.e. 0%. It does not matter whether we drop them or keep them. At the end, these are real customers, so keeping them won't make a big difference.

**Decision:** We keep these null values.

But as per the instructions, in orders it was stated that:
- Partner (Financial Details section): described as null when the booking came through a direct channel.
- cancel_reason (Order Modifications & Cancellations section): null when the order wasn't cancelled.
- change_reason (same section): null when the order wasn't changed.

The output showed that there are no null values in orders.

10. We'll audit these three columns just to be sure:

**Partner** — Every order has a partner. This means the dataset contains only partner-sourced bookings with no direct channel contacts available. These could be hidden nulls — every order seems to have a partner, and there could be a possibility that direct bookings are hidden in a partner name. We'll try to figure this out using client_entry_type.

**cancel_reason** — "Undefined": 6,053,693 rows = not cancelled (structural, so we will keep it as it is). Everything else: 246,513 rows = actual cancel reasons.

**change_reason** — "Initial - Not Changed" is the placeholder for "not changed", it is not null. "Initial - Not Changed": 5,944,554 rows = orders were never modified (structural, we'll keep it as it is). Everything else: 355,652 rows = actual change reasons.

---

**Digging Deeper into the Partner Column using client_entry_type**

The instructions said that when a customer books directly (without going through any partner), the Partner column should be empty (null). But we found zero nulls in Partner — every single order has a partner name on it.

11. Before jumping to the conclusion that "there are no direct bookings in this dataset," I want to verify it. There's another column called client_entry_type which tells us how a customer actually reached the booking page — for example, through a metasearch engine, a B2B API, or organically (by typing the website directly).

If organic shows up in client_entry_type, that means direct/organic customers DO exist — they just weren't nulled out in Partner as the instructions described. Instead, they may have been assigned a partner name. That would be a mismatch between the instructions and the actual data.

Insights:

1. client_entry_type has 12 unique values. The majority of orders came through metasearch (64.3%) and b2bapi (31.4%) — together that's 95.6% of all orders. But the important part is — organic is present in the data with 25,224 rows (0.40%).

2. This directly contradicts the instructions. The instructions said Partner would be null for direct/organic bookings, but Partner has zero nulls and organic customers clearly exist. So direct bookings are not missing — they are just labelled differently than expected.

3. The next question was — which Partner do these organic rows belong to? From the cross-tab I can see that every channel is almost entirely tied to specific partners:
- b2bapi — 99.9% Partner A
- metasearch — Partners B, C, D and around 50 smaller ones
- organic — Partner T owns 90.6% of it (22,852 out of 25,224 rows)
- undefined — Partner F owns ~100% of it (47,597 out of 47,599 rows)

So Partner T is not a real third-party partner — it is just the label the system assigned to customers who came in organically/directly. Instead of leaving Partner null for these orders (as the instructions described), the system gave them a name. Partner F is the same story — it's a bucket for orders where the source simply couldn't be identified.

This also revealed something bigger about the Partner column itself — each of the 95 partners is tied to exactly one acquisition channel. It is less of a "who referred this customer" field and more of a channel ownership tag. For any downstream analysis comparing partners, Partner T should be kept separate from real intermediary partners like Partner A, B, C or D — they represent completely different types of demand and mixing them would distort the numbers.

[I used AI assistance for the code in the above cell. The investigation approach, the questions being asked, and the interpretation are entirely mine.]

---

12. Checking order_created_at and created:

The orders table covers 90 days: 7 May 2024 — 6 August 2024.
errands_clean covers 353 days: 6 May 2024 — 25 April 2025.
The overlap window is 90 days.

**Suspicious finding:** When I looked at both the min values of errands_clean and orders, I noticed:
- orders — order_created_at Min: 2024-05-07 00:00:01
- errands_clean — created Min: 2024-05-06 08:59:49

This says that customer service is receiving contacts for an order that hasn't been created yet. How can this be possible? This could be marked as an implausible value. I needed to investigate further.

- Errands created before order: 2,646. I thought it was going to be a large number but it is only 0.0987% — not a major issue but still a minor data quality concern.
- There are gaps of 2-3 days, which could suggest a scenario where the customer is contacting repeatedly because the payment is stuck.

**Decision:** We will keep these 2,646 rows. They are real customer contacts. The label "implausible" can be dropped — we will replace it with "pre-confirmation contacts (0.1% of errands)."

---

## Section 1.2

We calculated the overall contact rate and found:

- 16.26% of orders contacted at least once (1,024,728)
- From these 1,024,728 contacted orders:
  - i. 488,225 (47.6%) orders created 488,225 contacts (single contact)
  - ii. 536,503 (52.4%) orders created 2,192,667 contacts (repeated contacts from a single order)
- 81.79% of all contact volume comes from orders that contacted more than once. It is a huge number — could be one of the spots where we are losing money.

I now need to pick 5 dimensions and decompose the overall rate into these dimensions. I need to pick the metrics that can be used to understand whether my hypotheses can be explored using these dimensions.

Dimensions chosen:
- i. is_canceled — to check if the contacts are due to cancelled bookings or not
- ii. client_entry_type — to analyse which channel brings more contacts
- iii. Customer_Group_Type — to understand the contact rates across different group types; directly tests H2 — whether group bookings generate more contacts than solo travellers
- iv. Journey_Type_ID — to understand journey complexity
- v. Brand — to understand which market is bleeding, having the worst contact rates

**Analysis:**

1. **is_canceled:**
   - i. 71.34% of cancelled orders contact support vs 14.02% of non-cancelled. That is a huge gap. Cancelled orders represent only 3.9% of total orders but their repeat contact behaviour (14.6% hit 5+ contacts) makes them operationally expensive out of proportion to their volume.
   - ii. 14.6% of cancelled orders make 5+ contacts vs 1.7% of non-cancelled. Customer service is not able to solve the customer's issue in one or at most 2 contacts, leading them to call again and again — making it operationally expensive.
   - iii. The 28.7% zero-contact cancelled orders is interesting — nearly 1 in 3 cancellations never contacts support at all. Self-service? Airline-initiated?

2. **customer_group_type:** Hypothesis 2 is confirmed here but not with a very strong number. Family: 21.86% and Single: 14.59%.

3. **Surprising Discovery — Journey_Type_ID:** MultiStop, which is usually complex, has a higher contact rate of 28.89% than Family (21.86%). The question becomes: more people = more contacts, OR more complex trip = more contacts? Family has 3.5% hitting 5+ contacts whereas MultiStop has 6.5% hitting 5+. This means if something goes wrong with a multi-stop trip, the customer won't stop calling until their issue is resolved. This does not fail my hypothesis but makes it more complex.

4. **Brand I** should be flagged as an outlier — it has a 32.55% rate but only 255 orders, which is too small to be reliable.

I also ran a Pareto table check with AI assistance for the code.
- Top 10% of orders generate 85% of all contacts.
- Heavily right-skewed — a small repeat-contact segment drives the majority of operational load.

---

## Section 1.3 — Temporal Analysis

We checked two questions:
- Q1: When did each contact happen — floored to month?
- Q2: What types of contacts happened each month?

**Analysis:**
- May 2024 looks low (244k) and June-July peaked (503k, 638k), then drops steadily all the way to April 2025 (17k). We have order data of only 3 months — orders stop at August 6. The rest of the contacts appear to be follow-up calls on existing issues.
- My theory is these 3 months represent peak summer travel season.
- Schedule change contacts grew sharply from 6.2% in May to 22.7% by September — the biggest compositional shift. Likely because airlines issue schedule changes weeks or months after booking, so contacts accumulate as travel dates approach.
- Rebooking contacts fell from 23.6% in May to ~16% by January 2025 — as the order cohort aged, the urgent rebooking window passed.
- The drop in total volume after August is not a real decline — it is the order window closing on August 6. No new orders means no new contact triggers.

---

## Section 1.4 — Channel & Category Decomposition

We ran a code to find contacts by channel and a channel × category cross-tab.

**Insights:**
- i. Chat dominates at 43.7%, which was surprising to me as I thought customers prefer calls for most of their issues. But customers prefer self-service text over phone.
- ii. SC channels are almost entirely Schedule Change: SC Chat: 67.2% schedule change, SC Phone: 69.2%. SC almost certainly means the Schedule Change handling team.
- iii. Mail In has the highest Cancellation/refund at 37.1% — customers chasing refunds are emailing, not calling. Makes sense — refunds require documentation and people prefer to keep a paper trail.
- iv. Phone In has the highest Rebooking at 29.8% — complex rebooking needs a human conversation, a better understanding of the situation which a bot cannot provide.

---

## Section 1.5 — Linkage Analysis

- After decoding order_number from base-36, 100% of errands matched to a valid order.
- No unmatched records exist — missingness question does not apply. 100% referential integrity from the errands side.
- 83.7% of orders have zero contacts — these are the "silent majority" and form the baseline for all contact rate calculations.

---

## SECTION 2 — Statistical Analysis

We'll start this section by testing categorical variables:
- Is_Canceled — do cancelled orders contact more?
- Customer_Group_Type — do families contact more?
- Journey_Type_ID — do complex trips contact more?
- client_entry_type — does acquisition channel matter?

We used Chi-square because we're comparing contact rates across groups — it is designed exactly for this. All variables are categorical, expected cell frequencies are well above 5, and observations are independent.

**Findings:** All p-values = 0.000000. All variables are statistically significant — every factor is connected with contact rate and none are random.

**Insights:**
- is_canceled: 71.34% vs 14.02% — a 57 percentage point gap. Strongest factor found.
- Customer_Group_Type: FAMILY 21.86% vs SINGLE 14.59% — 7 point gap. Statistically significant but not as practically significant as is_canceled.
- Journey_Type_ID: MultiStop 28.89% vs One-way 14.30% — 14.6 point gap. Stronger than group size. Complexity beats headcount.
- client_entry_type: Email 21.34% vs Metasearch 15.28% — 6 point gap. Statistically significant but practically weak. Flagged competition/coupon/internal as too small to trust (n<100).

---

## Section 2.2

I am now trying to figure out: how quickly do customers contact CS support?

- H1 partially wrong: only 27.5% contact within 48 hours. Late contacts (30+ days) represent 38.6% — driven by refund chasing and schedule changes, not customer reconsideration.

I ran a manual Kaplan-Meier to understand what % still haven't contacted by hour X. (lifelines not available in the environment — implemented manually using cumulative distribution of hours_to_contact. Same result, no external dependency.)

**Insights:**
- Contact risk doesn't peak early and drop — it stays elevated for weeks. At 30 days, 38.6% of eventual contacts still haven't happened yet. At 90 days, still 15.9% outstanding.

---

## Section 2.3 — Repeat Contact Behaviour

I tried to find out whether the type of first contact predicts if a customer will call back again.

**Insights:**
- Call disconnected and no response are real operational failure drivers.
- Customers whose call was disconnected have an 81.4% repeat contact rate.
- No response: 73%. Another operational failure — customers call again when their first contact goes unanswered.
- Hypothesis 3 is partially wrong. I predicted cancellation/refund would have the highest repeat rate. It is actually 49.4% — not even top 5. The real drivers are operational failures (dropped calls, no response). I had the right direction but the wrong mechanism.

---

## Section 2.4 — Analyst Defined Hypothesis Test

**Hypothesis:** Orders with higher booking value are more likely to generate a CS contact.

I used Mann-Whitney test as Order_Amount is heavily skewed — it does not assume normality, unlike a t-test.

**Insight:** Median 803 vs 504 — that's a 59% higher booking value for contacted orders. It means expensive bookings are genuinely more likely to need support — probably because they are more complex trips.

**Caveat:** Order_Amount is in mixed currencies. The model may be partly picking up currency differences, not just value. The direction is reliable; the exact magnitude is not.

Hypothesis confirmed. Higher value = more contacts.

---

## Section 3 — Machine Learning

### Task A — Contact Prediction Model

I started this section by choosing the columns to feed into the model. I excluded post-booking fields such as Is_Canceled and Revenue — using them would cause data leakage as they are not available at booking time.

I split the data into training (80%) and test sets (20%).

**Results:**
- Logistic Regression: AUC 0.416 — below random chance (0.5). Failed. Features available at booking time don't predict contact well enough for this model.
- Random Forest: AUC 0.520 — barely above random. Chosen as the final model.

**Feature importance:** Order_Amount dominates at 98.6%. The model was supposed to learn from 5 features but ignored 4 of them and made almost all its decisions based on Order_Amount alone. The model isn't really smart — it is just saying expensive booking = more likely to contact. We already knew that from our test in Section 2.4.

**Decision:** I would not recommend deployment. AUC 0.52 is not actionable. The model is unreliable due to mixed currencies and the weak feature set. Better to focus on post-booking triggers (schedule change detected → proactive outreach) than pre-booking prediction.

---

### Task B — Unsupervised Pattern Discovery

I chose KMeans because I wanted to group orders into distinct segments based on their behaviour. KMeans is simple, fast, and results are easy to explain to a business audience.

**Features used:**
- Order_Amount — booking value
- contact_count — how much support it needed
- Is_Canceled — whether the booking failed

StandardScaler applied so Order_Amount doesn't dominate just because its numbers are larger.

Chose K=4 — enough segments to be meaningful, simple enough to explain to a VP.

**Cluster Profiles:**

**Cluster 0 — 3,819 orders**
- Avg Order_Amount: 52,571 — high value
- Avg contact_count: 1.84
- Is_Canceled: 1.00 — every order cancelled
- These are expensive bookings that got cancelled, which made it obvious for customers to contact support.
- Label: **Cancelled High-Value Orders**

**Cluster 1 — 94,376 orders**
- Avg Order_Amount: 42,142 — medium value
- Avg contact_count: 0.21 — barely contact
- Is_Canceled: 0.00 — none cancelled
- Normal, healthy bookings. Customers booked, flew, and never needed help. This is what every order should look like.
- Label: **Silent Healthy Bookings**

**Cluster 2 — 50 orders**
- Avg Order_Amount: 40,270,228 — impossible number
- This is a currency artifact. 40 million is Vietnamese Dong or Indonesian Rupiah being read as euros. These 50 orders are not real outliers — they are a data artifact. This cluster is excluded from conclusions.
- Label: **Currency Anomaly — excluded**

**Cluster 3 — 1,755 orders**
- Avg Order_Amount: 53,233 — high value
- Avg contact_count: 8.78 — nearly 9 contacts per order
- Is_Canceled: 0.09 — 9% cancelled
- These are high-value bookings where something went badly wrong and the customer kept calling back. Nearly 9 contacts per order means the issue was never properly resolved. This is the most operationally expensive segment.
- Label: **Chronic Repeat Contacts — highest risk**

**Note:** Elbow curve not run due to time constraints. Chose K=4 based on business interpretability — 4 segments are easier to explain than 5.