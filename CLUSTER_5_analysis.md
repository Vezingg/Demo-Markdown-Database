# CLUSTER_5 Analysis

### 1. Significance of the Common Columns and Their Values  

| Column | Why it matters for the cluster | Observed value in the cluster | Interpretation |
|--------|--------------------------------|------------------------------|----------------|
| **first_enrollment_number** | Primary identifier that ties a lead to a specific student/parent. When this column is common, the cluster is centred on a set of very specific enrolments rather than a broad product or branch. | “others” (i.e., many distinct IDs) | The cluster does **not** share a single enrolment; instead it aggregates many different enrolments that nonetheless share the other six attributes. |
| **first_lsq_class_board** | Indicates the board (CBSE, ICSE, GSEB…) the student is targeting. Board choice drives curriculum, fee structure, and marketing funnel. | “10 (CBSE)” | All records in the cluster belong to the **10‑level CBSE** board, suggesting a homogeneous academic stream. |
| **first_lsq_name** | The lead’s name (or concatenated identifier). If constant, the cluster would be a single person; if “others” it means the name is not a discriminating factor. | “others” | Names vary widely, confirming the cluster groups many different students/parents. |
| **first_mo_no** | Mobile number – a strong de‑duplication field. A single value would point to one contact; “others” signals many contacts. | “others” | No single phone number dominates; the cluster captures many distinct phone contacts. |
| **lsq_link** | URL to the LeadSquared record, unique per lead. Shared URLs would indicate duplicate rows. | “others” | Each record points to a different LeadSquared page, reinforcing that the cluster is a collection of distinct leads. |
| **lsq_unique_series_name** | Numeric series that often maps to a campaign, batch, or intake identifier. | “others” | The series IDs differ, meaning the leads come from many different campaigns or batches. |
| **net_hc** | “Net Head Count” – the final number of students counted for a lead (often used for revenue forecasting). | **1.0** | Every record in the cluster has a net head‑count of **one**, implying each lead represents a single student rather than a group or family enrollment. |

**Take‑away:**  
The cluster is defined primarily by the **board type (10 CBSE)** and a **single‑student head‑count**, while every other identifier (enrollment ID, name, phone, LeadSquared link, series) is unique. This pattern points to a **cohort of individual CBSE leads** that are not otherwise linked by campaign, branch, product, or batch.

---

### 2. Detailed Analysis of Each Itemset  

Only **one** itemset is present (ID 945).  

| Itemset ID | Columns & Values (the “pattern”) | Matching rows | % of rows in the dataset (relative) | Interpretation |
|------------|-----------------------------------|----------------|-------------------------------------|----------------|
| **945** | • **first_lsq_class_board** = “10 (CBSE)”  <br>• **first_mo_no** = “others”  <br>• **lsq_unique_series_name** = “others”  <br>• **net_hc** = **1.0**  <br>• **first_enrollment_number** = “others”  <br>• **lsq_link** = “others”  <br>• **first_lsq_name** = “others” | **1 093** rows (note: exceeds the cluster’s row coverage because the itemset is derived from the whole data‑set, not only the cluster) | **215.58 %** of the *overall* data (the percentage is calculated against the full table, not the cluster) | The pattern captures **all leads that are CBSE and represent a single student**, irrespective of who the student is, which phone they use, which campaign they came through, or which enrollment number they have. Because the “others” placeholder is used for the remaining columns, the itemset is intentionally *broad*—it groups everything that shares only the two core attributes (board = CBSE, net_hc = 1). |

**Why this itemset surfaces as the only one in the cluster:**  

* The clustering algorithm (likely an association‑rule or frequent‑itemset miner) treats the 7 columns as the *complete* attribute space for this cluster.  
* The only *repeating* value across the 507 rows is the board‑code “10 (CBSE)” and the net head‑count “1.0”.  
* All other fields are highly cardinal (many distinct values), so they cannot form a frequent pattern. Hence the algorithm collapses them into the generic “others” token.  

**Implications of the high matching‑row count (1 093):**  

* The rule “CBSE + single‑student” is **very common** in the whole dataset, appearing in more rows than the cluster itself.  
* The cluster captures a *slice* of that rule—perhaps the rows that also satisfy additional hidden constraints (e.g., a specific time window, a certain fee‑range) that are not reflected in the 7‑column view.  

---

### 3. Unique Aspects that Distinguish This Cluster  

| Aspect | How it sets the cluster apart |
|--------|------------------------------|
| **Board‑only homogeneity** | The only non‑unique attribute is the board (10 CBSE). No other categorical field (product, branch, batch, course) repeats, making the cluster *board‑centric* rather than product‑ or location‑centric. |
| **Strict single‑student head‑count** | Every lead represents exactly one student (net_hc = 1). Clusters that involve families or group enrollments (net_hc > 1) are completely separate. |
| **Maximum cardinality on identifiers** | Enrollment numbers, names, phone numbers, LeadSquared URLs, and series IDs are all distinct, indicating the cluster is **not** a duplicate‑deduplication artefact but a true aggregation of many independent leads. |
| **High external prevalence** | The underlying rule (CBSE + net_hc = 1) appears in >2× the rows of the cluster, suggesting the cluster may be a *filtered* subset (e.g., only those leads that have a certain revenue range, fee‑payment status, or admission date) that the current 7‑column view cannot expose. |
| **Sparse descriptive power** | Because 5 out of 7 columns are “others”, the cluster’s descriptive richness is low; any further differentiation would require additional attributes (e.g., fee columns, admission dates, product types). |

---

#### Summary
- The cluster groups many distinct CBSE leads, each representing a single student (net_hc = 1).  
- Apart from the board, every identifier (name, phone, enrollment ID, URL, series) is unique, indicating a highly heterogeneous set of individuals.  
- The defining pattern “10 (CBSE) + net_hc = 1” is common across the whole dataset, making this cluster a focused slice of a broader CBSE‑single‑student population.