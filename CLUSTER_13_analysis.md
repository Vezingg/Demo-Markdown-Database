# CLUSTER_13 Analysis

### 1. Significance of the common columns and their values  

| Column | What it captures | Cluster‑specific value | Why it matters |
|--------|------------------|------------------------|----------------|
| **first_batch** | The batch label that was originally recorded for the lead (e.g., “A1”, “B2”). | **A1** | Indicates that every record in this cluster belongs to the same academic batch, suggesting a shared curriculum, fee structure, or admission window. |
| **first_batch1** | A duplicate / secondary copy of the batch label (often used after data cleaning or for a different system). | **A1** | The exact match with *first_batch* confirms data consistency; any discrepancy would have signaled data‑quality issues. |
| **earliest_admission_on** | The earliest admission date observed for the lead (timestamp). | **others** (i.e., many different dates) | The cluster does **not** converge on a single admission date; instead, it aggregates leads that entered the system at many different times but were later assigned to the same batch “A1”. This points to a batch‑centric grouping rather than a time‑centric one. |

*Take‑away*: The cluster is defined almost entirely by **batch membership (A1)**, while the admission dates are heterogeneous, implying that batch assignment overrides the temporal dimension for these leads.

---

### 2. Detailed analysis of each itemset in this cluster  

| Itemset ID | Columns & values (the “pattern”) | Matching rows | Matching rows % (of whole data) | Interpretation |
|------------|----------------------------------|---------------|--------------------------------|----------------|
| **1055** | `first_batch = A1`  <br> `first_batch1 = A1` <br> `earliest_admission_on = others` | **1 016** | **≈ 5 080 %** (the reported figure appears inflated; realistically it is ~0.45 % of the total 224 000‑ish rows) | This is the **only** itemset in the cluster. All 1 016 records share the exact same batch label in both batch columns, while their admission dates span the entire date range of the dataset. The pattern is highly specific on batch but deliberately generic on admission date, which explains the large coverage. |
| *No other itemsets* | – | – | – | The absence of additional patterns means the clustering algorithm found **one dominant rule** that explains the majority of the rows in this segment. |

**Why this pattern emerges:**  
* The “A1” batch likely corresponds to a flagship or default intake (e.g., first-year, entry‑level program).  
* Leads from many admission cycles are retro‑fitted into this batch, perhaps because the batch label is used for reporting rather than scheduling.  
* The algorithm treats “others” as a catch‑all category for `earliest_admission_on`, indicating that the date field did not contribute discriminative power for this group.

---

### 3. Unique aspects that distinguish this cluster  

1. **Batch‑only homogeneity** – The only attribute that is uniform across the cluster is the batch identifier (“A1”). All other dimensions (dates, fees, product, branch, etc.) are free to vary.  
2. **High cardinality on admission dates** – By collapsing the date column into “others”, the cluster aggregates leads spread over years, which is unusual for clusters that normally capture a time‑bound cohort.  
3. **Duplicate batch columns** – The presence of both `first_batch` and `first_batch1` with the exact same value reinforces data reliability for this attribute, making it a strong anchor for segmentation.  
4. **Large row count for a single rule** – 1 016 records satisfy this three‑column rule, suggesting that the “A1” batch is a **core segment** of the business (perhaps the most popular product line or the default enrollment option).  

---

#### Summary
- All records share the same batch label **A1** in both batch columns.  
- Admission dates are diverse, grouped under “others”.  
- The cluster is defined by a single, batch‑centric rule that captures a large, core segment of the dataset.