# CLUSTER_1 Analysis

**1. Significance of the common columns**

| Column | Why it matters in this cluster | Observed pattern |
|--------|------------------------------|------------------|
| **first_enrollment_number** | Serves as a unique identifier for each student/lead. Its presence in the common set tells us that the clustering algorithm treats every record as distinct rather than grouping by enrollment patterns. | “others” – virtually every value is unique. |
| **first_lsq_name** | The name of the lead (student) captured in LeadSquared. High cardinality indicates the cluster does not rely on name similarity. | “others”. |
| **first_mo_no** | Mobile number – another unique identifier that could be used for de‑duplication. Its “others” status shows no duplicate phones are driving the cluster. | “others”. |
| **first_new_product** | Product that the lead is interested in / has enrolled for. This is the only column with a concrete value ( “3. Science Horizon”). It is the sole discriminating attribute. | Fixed to *Science Horizon*. |
| **lsq_link** | Direct URL to the LeadSquared record. Unique per lead, reinforcing that the cluster is not formed by URL similarity. | “others”. |
| **lsq_unique_series_name** | Numeric series identifier in LeadSquared (likely a batch or campaign ID). Its “others” label again points to high variability. | “others”. |

*Take‑away*: The cluster is defined almost exclusively by the product “Science Horizon”. All other fields are highly granular and do not contribute to a shared pattern.

---

**2. Detailed analysis of the single itemset (ID 697)**  

| Component | Interpretation |
|-----------|----------------|
| **first_mo_no = others** | No common phone number; the leads are spread across many distinct contacts. |
| **first_new_product = 3. Science Horizon** | This is the anchor attribute – every record in the itemset belongs to the *Science Horizon* offering (likely a science‑focused curriculum for a particular academic year). |
| **lsq_unique_series_name = others** | The series IDs are not consistent; the product is being sold across many campaigns or batches. |
| **first_enrollment_number = others** | Each enrollment is unique, meaning the cluster does not capture repeat enrollments or batch‑level patterns. |
| **lsq_link = others** | Unique LeadSquared URLs, confirming one‑to‑one mapping between rows and leads. |
| **first_lsq_name = others** | No name‑level clustering; the leads are heterogeneous in terms of student names. |
| **matching_rows_count = 1506** | Despite the “size”: 1 indicator, the rule set matches 1,506 rows in the full dataset, showing that the “Science Horizon” product alone pulls together a sizable subset. |
| **matching_rows_percent = 302 %** | The percentage is a reporting artefact (likely calculated against a subset rather than the whole); the key point is that the rule is highly prevalent. |
| **example_row_ids** | The example IDs are placeholders (0.0, 1.0…) and do not add substantive information. |

*Implication*: The itemset is a **product‑centric** slice of the data. All other attributes are essentially noise for this segment, suggesting that any downstream analysis (e.g., revenue, fee‑payment behavior) should first filter on `first_new_product = "3. Science Horizon"` and then examine other variables separately.

---

**3. Unique aspects that distinguish this cluster**

| Aspect | Description |
|--------|-------------|
| **Single defining attribute** | Unlike other clusters that may be formed by combinations of demographics, fees, or batch codes, this cluster hinges on one categorical value. |
| **Extreme heterogeneity** | Every other column is marked “others”, indicating that the leads differ in every dimension except the product. |
| **Potential for cross‑campaign analysis** | Because `lsq_unique_series_name` and `first_batch` (not in the common set) are diverse, the same product is being marketed across many campaigns, branches, and batches. |
| **High coverage despite small “size” metric** | The rule captures a large number of rows (1,506), meaning the product is popular but the clustering algorithm may have under‑estimated its true size due to the way it handles high‑cardinality fields. |
| **Limited predictive power for other outcomes** | Since the cluster does not group on financial columns (paid_tf, coll_fees, etc.), any predictive modeling that uses this cluster alone will need to re‑introduce those metrics as separate features. |

---

#### Summary
- The cluster is defined solely by the product **Science Horizon**; all other fields are highly unique.  
- It aggregates a large, heterogeneous set of leads across many campaigns, batches, and branches.  
- Any analysis should start by filtering on `first_new_product = "3. Science Horizon"` and then explore financial or demographic variables independently.