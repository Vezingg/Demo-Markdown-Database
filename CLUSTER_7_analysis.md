# CLUSTER_7 Analysis

**1. Significance of the common columns and their values**

| Column | Why it appears in every row of the cluster | What the specific value tells us |
|--------|--------------------------------------------|---------------------------------|
| **first_new_product** | The product‐type is the same for all records, indicating that these leads were generated for a single offering. | **“1. NEEV”** – a particular new product (likely a newly launched course or program). |
| **first_sortedsub1** | The first‑sorted subject list is identical, suggesting a very focused academic interest. | **“Mathematics;Science”** – the prospect is interested in a STEM‑oriented curriculum. |
| **brochurefee_a** | All rows have the same brochure fee value, implying a uniform marketing cost or fee‑waiver policy for this segment. | **0.0** – either the brochure is free, or the fee was not captured/charged. |
| **first_mo_no** | The mobile‑number field is collapsed into a generic “others” bucket, meaning the actual phone numbers are either missing, anonymised, or not distinctive for this cluster. | **“others”** – no discriminating phone‑number pattern. |
| **lsq_unique_series_name** | Collapsed to “others”, indicating the underlying numeric series ID does not vary in a meaningful way for these leads. | **“others”** – the series identifier is not a differentiator here. |
| **first_enrollment_number** | Also reduced to “others”, so the enrollment IDs do not convey useful variation within the cluster. | **“others”** – enrollment numbers are either auto‑generated or irrelevant for clustering. |
| **lsq_link** | Uniform “others” value, showing that the specific LeadSquared URL does not help separate these records. | **“others”** – URLs are all distinct but treated as a single category for the algorithm. |

*Overall implication*: The cluster is defined almost entirely by **product = NEEV** and **subject interest = Mathematics;Science**, with all other attributes either uniform (brochure fee = 0) or non‑informative after categorisation. This points to a highly homogeneous marketing segment: prospects drawn to the same new product and subject combo, likely targeted by a zero‑cost brochure campaign.

---

**2. Detailed analysis of the single itemset (itemset 947)**  

| Aspect | Observation |
|--------|-------------|
| **Itemset composition** | `{first_mo_no = others, first_sortedsub1 = Mathematics;Science, lsq_unique_series_name = others, first_enrollment_number = others, lsq_link = others, first_new_product = 1. NEEV, brochurefee_a = 0.0}` |
| **Matching rows** | **1,044 rows** (≈2,546 % of the dataset – an artifact of the way the clustering engine reports “matching rows percent”; the absolute count is the key figure). |
| **Interpretation of each field** | • *first_mo_no = others*: phone numbers are not a distinguishing factor – the leads may be missing contact info or have been anonymised. <br>• *first_sortedsub1 = Mathematics;Science*: the sole academic interest, indicating a clear STEM focus. <br>• *lsq_unique_series_name = others*: the internal series code does not segment this group. <br>• *first_enrollment_number = others*: enrollment IDs are generic, suggesting either early‑stage leads (pre‑enrollment) or batch‑generated IDs. <br>• *lsq_link = others*: each lead has a distinct URL, but they are treated uniformly, so the link itself isn’t a cluster driver. <br>• *first_new_product = 1. NEEV*: the product is the primary differentiator – all leads are associated with the NEEV offering. <br>• *brochurefee_a = 0.0*: the brochure was either free or the fee wasn’t recorded, implying a cost‑free outreach for this product. |
| **Why these attributes dominate** | The clustering algorithm likely performed **high‑cardinality reduction** (grouping rare/unique values into “others”). After this reduction, the only remaining low‑cardinality, high‑support attributes are *first_new_product* and *first_sortedsub1*. Their co‑occurrence creates a dense itemset that captures the majority of rows. |
| **Business insight** | This itemset captures the **core audience for the NEEV product** that is interested in Mathematics & Science and is being reached via a **free brochure**. The lack of phone‑number or enrollment details suggests the leads are early in the funnel (perhaps only web‑form submissions). Marketing can treat this as a “high‑volume, low‑cost acquisition” segment. |

---

**3. Unique aspects that distinguish this cluster**

1. **Single product‑subject combo** – No other product or subject combination appears with comparable support; the cluster is essentially a *pure* NEEV + Mathematics;Science slice.
2. **Zero brochure fee** – The entire segment received a free brochure, which is unusual compared with other clusters that show non‑zero brochure fees.
3. **High prevalence of “others”** – Almost every other column has been collapsed to an “others” bucket, indicating that **phone numbers, enrollment IDs, series names, and LeadSquared URLs provide no further segmentation** for this group. This makes the cluster stand out as *highly homogeneous* beyond the two key attributes.
4. **Large absolute size** – Over a thousand records belong to this pattern, making it one of the most populous clusters in the dataset despite the apparent simplicity of its definition.

---

#### Summary
- **NEEV product + Mathematics;Science interest** defines a large, homogeneous lead segment.  
- All leads received a **free brochure** and lack distinguishing phone or enrollment data.  
- The cluster’s uniqueness stems from **minimal variation**—only product and subject matter separate it from the rest of the data.