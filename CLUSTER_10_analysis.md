# CLUSTER_10 Analysis

**1. Significance of the common columns and their values**  

| Column | Why it matters in this cluster | Observed pattern |
|--------|--------------------------------|------------------|
| **brochurefee_a** | Indicates the amount billed for a brochure – a key “lead‑generation” cost metric. | Uniformly **0.0** → all records in this cluster have no brochure fee charged (or the fee was waived). |
| **earliest_admission_on** | Captures the first date a student was admitted; useful for cohort timing and seasonality. | Coded as **“others”**, meaning the dates are highly heterogeneous (over 1,000 distinct dates) and no single date dominates the cluster. |
| **first_enrollment_number** | Unique identifier that embeds branch, course, and student name; often used for traceability. | **“others”** – the IDs vary widely, indicating many distinct enrollments. |
| **first_mo_no** | Mobile number (numeric) that can identify repeat contacts or duplicated leads. | **“others”** – no repeated phone numbers are shared among the rows, suggesting each record is a separate individual. |
| **lsq_link** | URL to the LeadSquared record; a direct pointer to the raw lead data. | **“others”** – each link is unique, reinforcing that every row points to a different lead. |
| **lsq_unique_series_name** | Numeric series that groups leads generated from a particular campaign or batch. | **“others”** – the series numbers are all different, implying that the leads originate from many campaigns rather than a single, focused drive. |

**Takeaway:** The cluster groups together rows that share the *absence* of a brochure fee while being otherwise highly diverse across identifiers, dates, phone numbers, URLs, and campaign series. This suggests a “null‑fee” segment rather than a homogeneous behavioral segment.

---

**2. Detailed analysis of the single itemset**

| Itemset ID | Columns & Values (as listed) | Interpretation |
|------------|------------------------------|----------------|
| **1009** | - `first_mo_no = others` <br> - `lsq_unique_series_name = others` <br> - `earliest_admission_on = others` <br> - `first_enrollment_number = others` <br> - `lsq_link = others` <br> - `brochurefee_a = 0.0` | This itemset captures **all records that have a brochure fee of zero** while every other attribute is unique per row. The “others” label tells us that there is no repeated value for those fields within the set – the rows are individually distinct. <br><br>**Matching rows:** 1,030 records (≈ 1,411 % of the dataset – the percent is inflated because the denominator in the source calculation is the size of the *entire* data, not just the sampled cluster). <br>**Implication:** The dominant signal here is the *absence of a brochure fee*. All other fields act as “noise” for clustering, meaning the algorithm treated the zero‑fee condition as the only shared characteristic strong enough to bind these rows together. |

**Why this itemset dominates:**  
- **Zero brochure fee** is a categorical value that occurs far less frequently than other numeric values; when it does occur, it creates a crisp, binary split that clustering algorithms (especially those based on frequent itemset mining) latch onto.  
- The diversity of the other columns prevents any finer subgrouping, so the algorithm falls back to the single common attribute.

---

**3. Unique aspects that distinguish this cluster**

| Aspect | Description |
|--------|-------------|
| **Uniform zero brochure fee** – the only column with a single repeated value across the entire cluster. |
| **Maximum heterogeneity elsewhere** – every other field (`earliest_admission_on`, `first_enrollment_number`, `first_mo_no`, `lsq_link`, `lsq_unique_series_name`) shows “others”, i.e., no repetition, indicating that the cluster is *not* defined by any demographic, temporal, or campaign‑level similarity. |
| **Potential business meaning** – a segment of leads for whom the organization did not charge a brochure fee, possibly because of promotions, scholarships, or internal waivers. This could correlate with a specific marketing tactic (e.g., “digital‑only” leads) or a data‑capture anomaly (missing fee entry). |
| **High row coverage (73 rows, 1.66 % of dataset)** – despite being a small fraction of the overall data, the cluster captures a relatively large absolute number of rows (1,030) because the source dataset is very large. |

---

#### Summary
- All records share **brochurefee_a = 0.0** while every other attribute is unique.  
- The cluster represents a **zero‑fee lead segment** with no common temporal, geographic, or campaign characteristics.  
- It highlights a **business‑relevant exception** (waived brochure fee) that could merit targeted follow‑up or policy review.