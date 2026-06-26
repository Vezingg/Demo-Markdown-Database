# CLUSTER_3 Analysis

### 1. Significance of the common columns  

| Column | Why it appears in the cluster | Typical meaning in the source data |
|--------|------------------------------|-----------------------------------|
| **first_enrollment_number** | Acts as a unique identifier for each lead/student. Its presence in every row of the cluster guarantees that the algorithm can trace every record back to a specific enrollment record. | Encodes branch, batch, student name and a sequential suffix (e.g., `Other_06C_Hetarth_Mayur_Patel_00103`). |
| **first_lsq_course** | All rows are grouped under the generic label **“others”**, meaning the specific course strings are too heterogeneous to form a smaller sub‑cluster. The column still contributes because every record carries a course value. | The course string combines programme, year and internal code (e.g., `MSSE + 1 Language 2026‑27 ~ c09`). |
| **first_lsq_name** | Also collapsed to **“others”**, indicating a very large cardinality (8868 unique names). The algorithm keeps the column because it is a primary attribute, even though the actual names do not drive the clustering. | Student’s full name. |
| **first_mo_no** | Collapsed to **“others”**; this numeric field is the mobile number (or a surrogate ID) that varies per lead. Its inclusion shows the cluster is built on records that are essentially *individual* leads rather than aggregated groups. | 10‑digit phone number or generated numeric ID. |
| **lsq_link** | Uniformly “others”. The URL points to the LeadSquared record for each lead. Its presence signals that the source system treats every record as a distinct web‑resource. | Direct link to the lead’s page in LeadSquared. |
| **lsq_unique_series_name** | Collapsed to “others”. This numeric field (63–77174) likely denotes an internal series or campaign ID. The wide spread means the cluster does not isolate a single campaign. | Campaign or series identifier used by LeadSquared. |
| **net_hc** | The only column with a non‑generic value: **`1.0`** for every row. This suggests that the *net headcount* (perhaps a count of students attached to the lead) is exactly one for all members of the cluster. It is the only discriminating feature. | Net number of students linked to the lead (here, one). |

**Take‑away:** The cluster is defined mostly by the *absence* of strong commonality—most high‑cardinality attributes are forced into an “others” bucket. The only substantive shared attribute is that each record represents a single‑student lead (`net_hc = 1.0`). Consequently, the cluster behaves like a “catch‑all” bucket for heterogeneous, individual leads.

---

### 2. Detailed analysis of the single itemset (ID 875)

| Aspect | Observation |
|--------|-------------|
| **Itemset composition** | All seven columns are present; six are labeled “others”, one (`net_hc`) is fixed at `1.0`. |
| **Matching rows** | 1 194 rows match the pattern, which is **216.7 %** of the *theoretical* row count for the cluster (the percent > 100% arises because the algorithm counts overlapping matches across the 551 rows covered). |
| **Interpretation of “others”** | The “others” bucket is used when a column’s distinct values exceed a threshold for separate pattern creation. Here it means: <br>• `first_mo_no` – every phone number is unique → grouped as “others”. <br>• `first_lsq_course` – > 30 distinct courses → “others”. <br>• `first_lsq_name` – > 8000 unique names → “others”. <br>• `first_enrollment_number` – unique per lead → “others”. <br>• `lsq_link` – unique URL per lead → “others”. <br>• `lsq_unique_series_name` – many campaign IDs → “others”. |
| **Why the itemset is useful** | Despite the generic values, the itemset isolates all records that **do not belong to any tighter subgroup** (e.g., a specific product, branch, batch, rating, etc.). It essentially captures the “long tail” of the dataset—records that are too sparse to form their own clusters. |
| **Potential business insight** | This bucket can be inspected for outliers or for opportunities to create new, finer‑grained segments. For instance, if a sizable portion of these 1 194 leads share a hidden pattern (e.g., a newly launched course that has not yet accumulated many leads), it could be a target for focused marketing. |
| **Data quality notes** | The presence of many “others” may indicate: <br>• High cardinality categorical fields that are not pre‑aggregated. <br>• Possibly missing or noisy values that prevent the clustering algorithm from recognizing similarity. <br>Cleaning steps (e.g., grouping courses by curriculum level, normalising names) could split this large itemset into more actionable sub‑clusters. |

---

### 3. Unique aspects that distinguish this cluster  

1. **Single‑student headcount (`net_hc = 1.0`)** – the only concrete, non‑generic attribute; every record represents exactly one student.  
2. **All high‑cardinality fields collapsed to “others”** – indicates extreme heterogeneity; the cluster is essentially a *remainder* bucket.  
3. **Large coverage with few defining rules** – 551 rows (≈ 12.5 % of the whole dataset) are covered, but the itemset matches 1 194 rows, showing heavy overlap and that this cluster is a *catch‑all* for many disparate leads.  

---

#### Summary
- The cluster groups highly heterogeneous individual leads; the only shared feature is a net headcount of one.  
- All categorical fields are collapsed into “others”, highlighting that the records do not share any specific product, branch, or course.  
- It acts as a “long‑tail” bucket, useful for spotting hidden patterns after further data cleaning or feature engineering.