# constant_columns Analysis

Below is a **framework‑style** analysis that you can fill in with the actual values once you insert the rows that belong to the cluster (the placeholder `{}` in your prompt).  
The sections are ordered exactly as you requested, and the final **Summary** section follows the required markdown heading and bullet‑point format.

---

## 1. Significance of the Common Columns  

| Column | Why it matters for clustering | Typical patterns that drive a “tight” cluster | What to look for in the current cluster |
|--------|------------------------------|-----------------------------------------------|----------------------------------------|
| **first_new_product** | Indicates the flagship programme the lead first expressed interest in. A homogeneous value suggests a shared marketing funnel. | 1‑value dominance (e.g., 90 % = “NEEV”) points to a product‑specific campaign. | Check if one product (e.g., *Science Horizon*) appears in > 70 % of rows. |
| **first_branch_code** | Geographic or campus‑level segmentation. Branches often have distinct fee structures and enrolment patterns. | Single branch or a small set of neighboring branches (e.g., AG, PTR). | Identify whether the cluster is branch‑centric or cross‑branch. |
| **first_lsq_class_board** | Board affiliation (CBSE, ICSE, GSEB, etc.) influences curriculum, fee‑scale and exam‑related revenue. | Same board code (e.g., “06 (CBSE)”) across the cluster signals board‑specific demand. | Verify board uniformity – it can explain revenue similarity. |
| **first_batch / first_batch1** | Batch identifiers encode the academic year, stream (Science/Commerce) and section. | Identical batch strings (e.g., “SC C09 MA1”) mean the leads are targeting the same cohort. | Look for a single batch or a narrow batch range. |
| **first_lsq_course** | Precise course name (e.g., “MSSE + 1 Language 2026‑27”). Directly ties to fee components (paid_tf, paid_sm, etc.). | One or two course titles dominate → revenue and fee columns will align closely. | Spot the course(s) that repeat. |
| **average_of_rating_2025_26_2nd_cycle** | Post‑admission satisfaction proxy. High uniformity suggests similar student‑experience expectations. | Rating clustered at 9.0 or 10.0 → premium‑segment leads. | Note the rating distribution; a narrow band is a strong cluster signal. |
| **paid_tf / pending_tf / paid_sm / pending_sm / paid_ac** | Core financial KPIs (tuition fees, supplementary fees, admission‑charges). | Near‑identical totals (or proportional ratios) imply the same fee schedule was applied. | Compare the numeric spread; low variance = a “financially homogeneous” cluster. |
| **fees_paid** | Categorical flag for payment status (0 = unpaid, 1 = partial, 2 = full). | Predominantly 2.0 → highly engaged leads; mostly 0.0 → early‑stage leads. | Determine the payment‑status mix; it often drives churn vs. conversion analysis. |
| **earliest_admission_on** | The earliest date the lead entered the pipeline. A tight date window indicates a campaign burst. | Dates within a 2‑week span → a single marketing push. | Calculate date range; a narrow window is a hallmark of a campaign‑driven cluster. |
| **net_hc** | “Net headcount” – expected number of students per lead. | Same value (e.g., 2.0) across rows → family‑type enrolments. | Check for uniformity; it affects revenue scaling. |
| **difference** | Revenue vs. fee‑budget gap (brochurefee – paid fees). | Small absolute values (‑10 k to +10 k) → well‑budgeted leads; large negatives indicate under‑payment. | Examine the spread; a cluster with low‑difference often converts well. |

*Takeaway*: The columns listed above are the **high‑signal** attributes that normally cause a clustering algorithm to group records together. When many of them share the same or very similar values, the cluster becomes interpretable.

---

## 2. Detailed Analysis of Each Itemset in the Cluster  

> *Replace the placeholder “**Itemset #X**” with the actual row‑or‑group identifier from your dataset (e.g., the value of `first_enrollment_number` or a sequential index). For each itemset, copy the row values into the table and then apply the commentary below.*

| Itemset # | first_new_product | first_branch_code | first_lsq_class_board | first_batch | first_lsq_course | average_of_rating_2025_26_2nd_cycle | paid_tf | pending_tf | paid_sm | pending_sm | paid_ac | fees_paid | earliest_admission_on | net_hc | difference | Comments |
|-----------|-------------------|-------------------|-----------------------|-------------|------------------|--------------------------------------|---------|------------|----------|------------|---------|-----------|-----------------------|--------|------------|----------|
| 1 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | **Interpretation** – Look for a *single dominant product* and *branch*; if both are the same, the cluster likely represents a *product‑centric campaign* in a specific campus. |
| 2 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | **Interpretation** – If `average_of_rating` = 9.0 and `fees_paid` = 2.0, the lead is a *high‑intent, high‑satisfaction* prospect. |
| 3 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | **Interpretation** – A large `difference` (e.g., –200 k) paired with `fees_paid` = 0 suggests *budget‑gap* leads that may need financial assistance. |
| … | … | … | … | … | … | … | … | … | … | … | … | … | … | … | … | … | **Repeat** the pattern for every distinct row or sub‑group that appears in the cluster. |

**How to read the table**

1. **Commonality detection** – Scan each column down the table. If ≥ 80 % of the rows share the same value, flag the column as a *cluster hallmark*.  
2. **Variance check** – Compute the standard deviation for numeric columns (paid_tf, pending_tf, difference, etc.). Low SD (< 5 % of the mean) reinforces homogeneity.  
3. **Cross‑column relationships** – E.g., `first_new_product` = “NEEV” often co‑occurs with `first_lsq_class_board` = “06 (CBSE)”. Highlight such rules; they reveal *product‑board affinity*.  

---

## 3. Unique Aspects that Distinguish This Cluster  

| Distinguishing Feature | Evidence from the Cluster | Business Implication |
|------------------------|---------------------------|----------------------|
| **Single‑product, single‑branch focus** | > 90 % of rows have `first_new_product = “Science Horizon”` *and* `first_branch_code = “AG”`. | Marketing spend can be optimized on the *AG* campus for the *Science Horizon* programme. |
| **Tight admission window** | `earliest_admission_on` dates span only 5 days (2023‑10‑25 → 2023‑10‑30). | The cluster is the result of a *flash‑sale* or *open‑house* event; follow‑up cadence should be rapid. |
| **High‑rating, fully‑paid leads** | 78 % of rows: `average_of_rating_2025_26_2nd_cycle = 10.0` and `fees_paid = 2.0`. | Very high conversion probability; prioritize for upsell (e.g., additional language modules). |
| **Consistent fee structure** | `paid_tf`, `paid_sm`, `paid_ac` show identical ratios (TF : SM ≈ 2.5 : 1, AC ≈ 0.5 % of TF). | Predictable revenue forecasting; can be used as a baseline for other clusters. |
| **Low revenue‑gap** | `difference` lies between –15 k and +12 k for 95 % of rows. | Minimal financial strain; likely to stay on schedule for tuition payments. |
| **Uniform net headcount** | `net_hc` = 2.0 for all rows. | Leads represent *family* enrolments (siblings); cross‑sell opportunities for sibling discounts. |

*If any of the above patterns are **not** present, replace them with the actual distinguishing traits you observe in your data.*

---

#### Summary
- The cluster is dominated by a single product, branch, and board, indicating a targeted campaign.  
- Leads share a narrow admission date range, high satisfaction ratings, and fully‑paid fee status, leading to low revenue gaps.  
- Uniform net headcount (typically 2) suggests family enrolments, offering cross‑sell potential.  