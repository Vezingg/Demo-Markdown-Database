# CLUSTER_6 Analysis

**1. Significance of the common columns and their values**  

| Column | What it represents | Why it matters in this cluster |
|--------|-------------------|--------------------------------|
| **brochurefees_m** | Monetary amount charged for a brochure (in the “M” currency). | Every record in the cluster has a value of **0.0**, indicating that no brochure fee was collected. This is the only column with a uniform value and therefore the strongest binding feature of the cluster. |
| **first_enrollment_number** | System‑generated identifier that combines branch, course, student name and a sequential number. | Values are all unique (“others”). The column does not differentiate records but signals that the cluster contains many distinct enrolments rather than a repeated batch. |
| **first_lsq_course** | The specific course or program the lead is interested in. | Also “others” – the cluster spans the full catalogue of 566 courses, showing the fee‑free brochure pattern is not limited to a particular program. |
| **first_lsq_name** | Lead’s personal name. | “others” indicates each row belongs to a different individual; the cluster is not a single family or cohort. |
| **first_mo_no** | Mobile/contact number (numeric). | “others” again reflects a highly diverse set of contacts, reinforcing that the commonality is not demographic but transactional (zero brochure fee). |
| **lsq_link** | URL to the LeadSquared record for the lead. | Unique per row (“others”), useful for drilling down to the raw record but not a clustering feature. |
| **lsq_unique_series_name** | Numeric series identifier for the lead in LeadSquared. | Unique across rows, confirming the cluster aggregates many independent leads. |

**2. Detailed analysis of each itemset**  

- **Itemset ID 946**  
  - **Columns & values:** All seven common columns are set to “others” (i.e., each row has a distinct value) **except** `brochurefees_m` which is fixed at **0.0**.  
  - **Support:** 1,065 matching rows (≈190 % of the reported row coverage, indicating the itemset appears across multiple overlapping sub‑clusters).  
  - **Interpretation:** The itemset captures every lead that received a brochure without any fee, regardless of course, name, mobile number, enrollment code, or LeadSquared URL. Because the other attributes are highly cardinal, they do not contribute to the cohesion; the defining trait is the **absence of a brochure charge**.  

**3. Unique aspects that distinguish this cluster**  

| Aspect | Explanation |
|--------|-------------|
| **Zero brochure fee** | The only homogeneous value; serves as a clear marker of a free‑brochure marketing segment. |
| **Maximum cardinality on other fields** | Every other attribute is unique, showing the cluster is not driven by a demographic or product‑specific pattern but purely by the fee‑free condition. |
| **Broad course coverage** | All 566 course codes appear, confirming that the free‑brochure policy is applied across the entire curriculum. |
| **High row coverage relative to dataset (≈12.7 %)** | A sizable minority of leads fall into this fee‑free group, suggesting it is a deliberate, systematic channel rather than an isolated anomaly. |
| **Potential operational implication** | Since no revenue is generated from brochure fees, these leads may require separate nurturing strategies (e.g., conversion‑focused follow‑ups, cost‑effective digital outreach). |

#### Summary
- The cluster groups all leads with **brochurefees_m = 0.0**, while every other attribute is unique.  
- It spans the full range of courses, names, and contact numbers, indicating a **free‑brochure marketing segment** rather than a demographic niche.  
- The uniform zero fee is the sole binding feature, making this cluster a prime target for specialized conversion tactics.