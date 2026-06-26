# CLUSTER_4 Analysis

**1. Significance of the common columns**

| Column | Why it matters for this cluster | Typical value(s) in the cluster |
|--------|--------------------------------|---------------------------------|
| **average_of_jodo_student_id** | Acts as a proxy for the original student identifier that has been anonymised. Its presence in every record ties the group to a specific cohort of students rather than a random sample. | “others” – the identifier does not fall into any of the pre‑defined buckets, indicating a highly heterogeneous ID distribution. |
| **brochurefees_m** | Represents the amount of brochure‑related fees collected in the “M” (perhaps “monthly” or “marketing”) bucket. A value of **0.0** for every row signals that none of the students in this cluster incurred any brochure fee, suggesting a fee‑free acquisition channel (e.g., direct referral, scholarship). |
| **coll_till_date** | Cumulative collection amount received from a student up to the snapshot date. The “others” flag shows that the amounts are widely dispersed and do not belong to any standard tier, implying varied payment histories. |
| **first_enrollment_number** | The unique enrollment code generated at the time of admission. Its “others” label again points to a lack of pattern in the coding scheme, reinforcing that the cluster is not defined by a particular batch or program code. |
| **first_lsq_name** | The lead‑source name (often a person’s name). “others” indicates that the names are unique per record, confirming that the cluster is not built around a single school, agency, or recruiter. |
| **first_mo_no** | Mobile number (or another contact number). The “others” status signals that phone numbers are unique across rows, again supporting the view that the cluster is not grouped by a single contact source. |
| **lsq_link** | Direct URL to the LeadSquared record. “others” means each record points to a distinct LeadSquared entry, confirming that the clustering algorithm is not simply aggregating duplicate leads. |
| **lsq_unique_series_name** | Numeric series identifier for the LeadSquared record. “others” shows that the series numbers are not clustered into a narrow range, further underscoring the heterogeneity of the underlying leads. |

Together, these columns form the **core signature** of the cluster: a set of records that share *absence* of brochure fees while otherwise being highly individualized across identifiers, contact details, and financial collections.

---

**2. Detailed analysis of the single itemset (ID 878)**  

| Aspect | Observation | Interpretation |
|--------|-------------|----------------|
| **Itemset composition** | All eight common columns appear, with the same categorical token (“others”) for every column except `brochurefees_m` which is exactly `0.0`. | The algorithm identified a pattern where the *only* shared, non‑null attribute is the zero brochure fee; everything else is too diverse to form tighter sub‑clusters. |
| **Matching rows count** | 1 036 rows match this pattern. | Despite the “others” labels, a sizable number of records share the *absence* of brochure fees, indicating a meaningful business segment (e.g., students admitted without any brochure cost). |
| **Matching rows percent** | Reported as 3047 % (likely a data‑issue), but the absolute count is the key metric. | The inflated percentage suggests a bug in the reporting script; focus on the raw count instead. |
| **Example row IDs** | Listed as five `0.0` placeholders – likely a placeholder artifact. | No concrete row identifiers are provided, but the uniformity of the pattern is clear. |
| **Potential business meaning** | Zero brochure fees could correspond to: <br>• Direct walk‑ins or referrals where no promotional material was billed. <br>• Scholarship or fee‑waiver cases. <br>• Digital‑only enrollment (online portal) where brochure distribution is irrelevant. | Understanding why brochure fees are zero can help the institution tailor marketing spend, focusing on channels that do not rely on physical brochures. |
| **Financial implications** | Since `coll_till_date`, `paid_*`, `pending_*`, etc., are all “others”, the cluster does not display a consistent payment behavior. Some students may have paid large amounts, others none, making it a financially mixed group. | Any revenue‑focused analysis must look beyond the brochure‑fee dimension; other financial columns should be examined separately for sub‑segmentation. |
| **Demographic/academic linkage** | No commonality in `first_new_product`, `first_branch_code`, `first_lsq_course`, or `earliest_admission_on` is present in this itemset, meaning the zero‑brochure‑fee group spans multiple programs, branches, and admission dates. | The cluster is *cross‑product* and *cross‑branch*, reinforcing that brochure‑fee status is the sole binding factor. |

---

**3. Unique aspects that distinguish this cluster**

1. **Zero brochure fee across all members** – the only invariant feature, pointing to a distinct acquisition or financial‑waiver pathway.  
2. **Complete heterogeneity in identifiers and financial totals** – every other column is flagged as “others”, indicating that the cluster is not defined by geography, batch, product, or payment size.  
3. **Large absolute size (≈ 1 000 records)** despite the lack of shared categorical values, suggesting that the *absence* of a fee is a strong enough signal for the clustering algorithm to treat these rows as a coherent group.  
4. **Potential data‑quality signal** – the “others” token may be a catch‑all for missing or unmapped values; the cluster could partly represent records with incomplete categorical mapping, which should be validated before downstream modeling.  

---

#### Summary
- All records have **brochurefees_m = 0.0**, while every other key identifier is unique (“others”).  
- The cluster groups a sizable, cross‑program set of students acquired without brochure charges, likely reflecting referral or fee‑waiver pathways.  
- Apart from the zero brochure fee, the cohort shows no consistent pattern in financial collections, branches, or enrollment dates.