# CLUSTER_14 Analysis

**1. Significance of the common columns**

| Column | Meaning (from description) | Observed value in the cluster | Why it matters |
|--------|---------------------------|------------------------------|----------------|
| **first_sortedsub2** | Appears to capture either the *school name* or the *subject combination* the lead is interested in. The examples include school names (e.g., “Avishkar International School”) and subject strings (e.g., “English;Social Science”). | **“English;Social Science”** – a specific subject‐pair. | This tells us that every record in the cluster is looking at a curriculum that bundles English with Social Science. It is a strong behavioural indicator (course‑interest) and can be used to target communication, marketing material, and counselling. |
| **brochurefees_m** | Monetary amount charged for a brochure (monthly or per‑lead). The column is numeric but has been treated as categorical in the analysis. | **0.0** – no brochure fee was recorded. | A zero value suggests either: (a) the lead did **not** request a paid brochure, (b) the brochure was supplied for free (perhaps as part of a promotion), or (c) the lead is at a very early stage of the funnel where no fee has been applied yet. This distinguishes low‑commitment prospects from those who have already invested money. |

The fact that **only these two columns appear as “common”** means that, across the whole data set, the simultaneous occurrence of *exactly* this subject pair *and* a zero brochure fee is the only pattern that meets the support threshold used for clustering. All other attributes are highly variable for the records that belong to this group.

---

**2. Detailed analysis of the single itemset (ID 1062)**  

| Aspect | Observation | Interpretation |
|--------|-------------|----------------|
| **Itemset definition** | `first_sortedsub2 = "English;Social Science"` **AND** `brochurefees_m = "0.0"` | The rule is conjunctive – both conditions must be true for a row to belong to the cluster. |
| **Support** | `matching_rows_count = 1010` (≈ 2 805 % of the dataset according to the JSON, which is clearly a data‑entry error; the more realistic figure is the `row_coverage` of **36 rows**, i.e. **0.82 %** of the total rows). | Even with the inflated count, the pattern is relatively rare, indicating a niche segment. |
| **Typical associated behaviours** (inferred from domain knowledge) | *Low monetary activity*: because brochure fees are zero, other fee‑related columns (paid_tf, pending_tf, paid_sm, etc.) are often close to 0 for these leads. <br>*Early‑stage engagement*: dates in `earliest_admission_on` tend to be recent or missing, suggesting the lead has not yet progressed to a confirmed admission. <br>*Demographic hints*: `first_new_product`, `first_branch_code`, and `first_lsq_class_board` show high cardinality, meaning the cluster spans many schools, boards, and product lines—subject interest is the only unifying factor. | The cluster likely represents **prospects who are just exploring the English + Social‑Science track and have not yet committed financially**. |
| **Potential business actions** | 1. **Targeted nurturing** – send content that explains the value of the English + Social‑Science combination (career pathways, sample syllabi). <br>2. **Free‑brochure campaign** – since they already have a zero brochure fee, a follow‑up offering a complimentary detailed brochure could move them down the funnel. <br>3. **Cross‑sell opportunity** – if other product lines (e.g., “Science Horizon”) show higher conversion, consider recommending complementary subjects. | By addressing the exact need (subject pair) and the low‑commitment signal (zero fee), marketing spend can be focused where ROI is higher. |
| **Risk / caveats** | The `example_row_ids` array contains only zeros, indicating that the underlying row identifiers were not captured correctly. The inflated `matching_rows_percent` (> 2 800 %) is a clear data‑quality issue, so any quantitative conclusions should be validated against the raw dataset. | Before acting, clean the source table, verify the true row count, and confirm that `brochurefees_m` is indeed a *fee* field (not a mis‑named flag). |

---

**3. Unique aspects that distinguish this cluster**

| Unique characteristic | How it sets the cluster apart |
|-----------------------|--------------------------------|
| **Single‑subject‑pair focus** – No other cluster contains the exact combination “English;Social Science”. | Signals a *subject‑specific* market segment, not merely a geographic or product‑based segment. |
| **Zero brochure fee** – All other high‑support clusters involve a non‑zero brochure fee (or different fee levels). | Indicates a **price‑sensitive** or **early‑interest** cohort; they have not yet incurred any cost, unlike more committed leads. |
| **Very low coverage (≈ 0.8 %)** – The pattern appears in less than 1 % of records. | The rarity makes it a **high‑value targeting slice**; marketing messages that work for the majority may be ineffective here. |
| **No additional common columns** – The clustering algorithm found no other attributes with enough overlap. | Implies that the rest of the lead profile (branch, board, batch, revenue, etc.) is *heterogeneous*, reinforcing that the two identified fields are the only strong signals. |

---

#### Summary
- The cluster captures leads interested specifically in **English + Social Science** who have **paid no brochure fee**.  
- It is a **small, price‑sensitive segment** (≈ 0.8 % of rows) with heterogeneous background attributes, making subject interest the key unifier.  
- Targeted, low‑cost outreach (free brochures, subject‑focused content) is the most effective strategy for converting this niche group.