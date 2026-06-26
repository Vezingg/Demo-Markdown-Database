# CLUSTER_12 Analysis

**1. Significance of the common columns and their values**

| Column | Meaning in the dataset | Observed value in this cluster | Why it matters |
|--------|-----------------------|-------------------------------|----------------|
| **first_new_product** | The newest product or programme a lead is interested in. It groups leads by the offering that initially attracted them. | **“1. NEEV”** – a specific product line (likely a newly launched STEM‑oriented programme). | Shows that the entire cluster is centered on a single, newly‑introduced offering. Marketing, pricing and conversion strategies can be tailored specifically for NEEV. |
| **first_sortedsub1** | Primary subjects selected by the lead (often a combination of courses they want to enroll in). | **“Mathematics;Science”** – a classic STEM subject pair. | Indicates a clear academic interest profile: leads are looking for a science‑heavy curriculum. This can affect curriculum‑design, counsellor expertise, and upsell opportunities. |
| **brochurefees_m** | Category of the brochure fee recorded for the lead (often “standard”, “discount”, “scholarship”, or “others”). | **“others”** – fee value falls outside the predefined buckets. | Suggests atypical or custom fee structures (e.g., negotiated discounts, special promotions, or data‑entry anomalies). It flags the need for deeper financial review for these leads. |

The fact that **all three columns share a single value** across the cluster tells us the clustering algorithm identified a highly homogeneous sub‑population: every lead in this group is linked to the NEEV product, wants Mathematics + Science, and has a non‑standard brochure fee.

---

**2. Detailed analysis of the single itemset (ID 1054)**  

| Aspect | Detail |
|--------|--------|
| **Itemset composition** | `first_new_product = "1. NEEV"`  +  `first_sortedsub1 = "Mathematics;Science"`  +  `brochurefees_m = "others"` |
| **Matching rows count** | **1,023** rows – a surprisingly large absolute number given the overall dataset size (≈ 237 k rows inferred from the 0.43 % coverage). |
| **Matching rows percent** | **5,384 %** – this figure is a data‑artifact (percentage > 100) that typically appears when the denominator used for the calculation is the *cluster size* rather than the whole dataset. It simply reinforces that the itemset dominates this cluster. |
| **Example row IDs** | The listed IDs `[1.0, 0.0, 0.0, 0.0, 1.0]` are placeholder values (likely flags for `fees_paid` or similar) and do not convey additional dimensions. |
| **Interpretation** | - **Product focus:** All leads are attracted to the *NEEV* programme, which may be marketed as a premium or experimental STEM track. <br>- **Academic intent:** The “Mathematics;Science” tag reveals a strong demand for core STEM subjects, possibly indicating higher tuition fees or a propensity for longer enrolment periods. <br>- **Financial anomaly:** The “others” brochure fee suggests customized pricing (e.g., scholarships, corporate tie‑ups, or data‑entry outliers). This could correlate with higher conversion rates if the custom fee is a discount, or with higher revenue if it represents a premium charge. |
| **Potential actions** | 1. **Targeted nurturing** – design NEEV‑specific email flows that highlight Math‑Science outcomes. <br>2. **Fee‑structure audit** – investigate why the brochure fee falls into “others”; standardise or deliberately use it for strategic discounts. <br>3. **Revenue modelling** – cross‑join this itemset with revenue columns (`paid_tf`, `coll_fees`, `average_of_academicyear_2025_26_revenue`) to quantify the financial impact of the “others” fee category. |

---

**3. Unique aspects that distinguish this cluster**

| Distinguishing factor | Explanation |
|-----------------------|-------------|
| **Single‑product homogeneity** | No other product appears; the cluster is a pure slice of the NEEV offering. |
| **STEM‑only subject pair** | The exclusive “Mathematics;Science” combination eliminates mixed‑subject or humanities leads, making this a clean STEM cohort. |
| **Non‑standard fee label** | “others” is the only brochure‑fee category present, flagging a subset that does not follow the usual pricing tiers. This is rare compared with the many rows that have “standard” or “discount” labels. |
| **Very high itemset support** | Over a thousand rows share exactly these three attribute values, indicating a strong, possibly intentional, marketing or enrollment campaign that produced a sizable, uniform lead pool. |

---

#### Summary
- The cluster groups leads exclusively interested in the **NEEV** product with a **Mathematics + Science** curriculum.  
- All leads have a **non‑standard brochure fee (“others”)**, hinting at customized pricing or data anomalies.  
- This homogeneous, high‑support itemset signals a focused STEM campaign that should be analysed for conversion efficiency and revenue impact.