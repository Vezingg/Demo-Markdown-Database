# CLUSTER_2 Analysis

**1. Significance of the common columns and their values**

| Column | Why it matters in this context | Observed value in the cluster | Interpretation |
|--------|-------------------------------|------------------------------|----------------|
| **difference** | Captures the gap between two financial metrics (e.g., paid vs pending fees). A constant value signals a homogeneous financial situation for the records. | `0.0` | No discrepancy – paid and pending amounts are perfectly aligned, suggesting either fully settled accounts or a data‑entry placeholder. |
| **first_enrollment_number** | Unique identifier for each prospect/lead. When the distribution shows only “others”, it means the specific IDs are diverse but share no pattern beyond being non‑standard. | `others` | The cluster contains many distinct enrollment numbers, indicating that the grouping is not driven by a single enrollment batch. |
| **first_lsq_name** | The name of the LeadSquared contact. Uniformity (or “others”) can reveal whether the cluster is centered on a particular individual or a broad set of people. | `others` | Names are varied; the cluster is not person‑specific. |
| **first_mo_no** | Mobile number (or a surrogate). A single value or “others” can point to duplicate contact entries or a generic placeholder. | `others` | No single phone number dominates, reducing the chance of a single family or household being the driver. |
| **first_new_product** | The product or program a lead first expressed interest in. This is a key marketing dimension. | `1. NEEV` | All records share the same product interest – the “NEEV” offering – highlighting a product‑centric segment. |
| **first_sortedsub2** | The school or institution associated with the lead (often the “sorted subject 2”). | `English;Social Science` | The leads are tied to a curriculum that includes English and Social Science, possibly indicating a particular academic track. |
| **lsq_link** | URL to the LeadSquared record. Uniformity would mean the same record; “others” means many distinct records. | `others` | Each row points to a different LeadSquared entry, confirming that the cluster is not about a single lead duplicated many times. |
| **lsq_unique_series_name** | Internal series/sequence number for the lead. | `others` | Diverse series numbers further confirm the breadth of the underlying dataset. |
| **net_hc** | Net headcount or a categorical indicator of the size of the contact’s institution (e.g., 1.0 could mean a single‑student entity). | `1.0` | All leads belong to the smallest headcount category, perhaps individual students or very small schools. |

The **commonality** across these columns is that most are “others” (i.e., varied) except for a few categorical anchors: `difference = 0.0`, `first_new_product = 1. NEEV`, `first_sortedsub2 = English;Social Science`, and `net_hc = 1.0`. These anchors define the logical core of the cluster, while the “others” columns provide breadth.

---

**2. Detailed analysis of each itemset in this cluster**

| Itemset ID | Columns & Values (as listed) | Matching rows | What the pattern tells us |
|------------|------------------------------|---------------|---------------------------|
| **847** | - `difference = 0.0`  <br> - `first_sortedsub2 = English;Social Science` <br> - `first_mo_no = others` <br> - `lsq_unique_series_name = others` <br> - `net_hc = 1.0` <br> - `first_enrollment_number = others` <br> - `lsq_link = others` <br> - `first_new_product = 1. NEEV` <br> - `first_lsq_name = others` | **1011 rows** (≈ 2,247 % of the dataset) | This itemset captures a **large, homogeneous financial slice** (zero difference) that is tied to a **specific product (NEEV)** and a **specific curriculum combination (English + Social Science)**. The headcount flag (`net_hc = 1.0`) suggests the leads are **individual‑student level** rather than institutional. All other identifiers (mobile, enrollment number, series name, link, name) vary, indicating the pattern is **not driven by a single entity** but by a **behavioural or marketing segment** that repeats across many unique leads. The high matching‑row count relative to the total size (the dataset apparently has ~44 k rows, given 1.02 % coverage) shows this segment is **substantially prevalent**. |

*Key observations for Itemset 847*  

1. **Zero financial discrepancy** – likely fully paid accounts, or a data‑capture artifact where pending fees are recorded as zero.  
2. **Product focus** – every record is linked to “NEEV”, hinting that the NEEV programme attracts a specific learner type (perhaps a niche curriculum).  
3. **Curriculum tag** – “English;Social Science” may be the default or most‑selected subject bundle for the NEEV product, reinforcing the product‑curriculum coupling.  
4. **Small headcount** – `net_hc = 1.0` aligns with the hypothesis that these are **individual enrolments** rather than batch enrolments from schools.  
5. **High cardinality in personal identifiers** – the “others” distribution tells us that the pattern is **robust across many distinct leads**, which reduces the risk of over‑fitting to a single outlier.

---

**3. Unique aspects that distinguish this cluster**

| Aspect | How it differs from other clusters (by inference) |
|--------|---------------------------------------------------|
| **Financial equilibrium** (`difference = 0.0`) | Many clusters will show a spread of positive/negative differences, reflecting outstanding dues or over‑payments. This cluster’s perfect balance is a standout feature. |
| **Single‑product concentration** (`first_new_product = 1. NEEV`) | Other clusters likely contain mixed product interests (ICSE, Commerce, etc.). The exclusive NEEV focus pinpoints a **product‑specific cohort**. |
| **Curriculum pair** (`first_sortedsub2 = English;Social Science`) | The dual‑subject tag is more granular than broader “Science” or “Arts” clusters, suggesting a **targeted academic pathway**. |
| **Headcount level** (`net_hc = 1.0`) | A headcount of 1 flags **individual learners**, whereas many clusters may be dominated by higher headcount categories (e.g., 3–5) that represent school‑wide contracts. |
| **Broad personal identifier variance** | While many clusters could be built around a handful of repeated phone numbers or enrollment IDs, this cluster’s “others” on personal fields underscores **behavioral homogeneity despite identity heterogeneity**. |

---

#### Summary
- Zero financial discrepancy, all tied to the NEEV product and English + Social Science curriculum.  
- Represents individual‑student leads (net_hc = 1) across > 1 k distinct contacts.  
- Highly prevalent, homogeneous segment distinguished by perfect payment balance and a single product focus.