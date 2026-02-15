# LivaNova VNS Opportunity Conversion Analysis
## Data Scientist Intern Case Study Submission

**Candidate:** Haiya Niraj Shah  
**Date:** February 2026  
**Assignment Time:** 6 hours

---

## Submission Package Contents

This submission includes:

### 1. **Jupyter Notebook** (Primary Deliverable)
**File:** `livanova_case_study_analysis.ipynb`

Complete analysis with:
- Data cleaning & preparation code
- Exploratory data analysis with visualizations
- Predictive modeling (Gradient Boosting)
- Model evaluation & interpretation
- Feature importance analysis
- Strategic recommendations
- Additional data needs

**How to use:**
```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# Launch Jupyter
jupyter notebook livanova_case_study_analysis.ipynb

# Run all cells or step through sequentially
```

### 2. **PowerPoint Presentation** (For Interview Round)
**File:** `LivaNova_Case_Study_Presentation.pptx`

12-slide executive summary covering:
- Executive summary with key metrics
- Data overview & cleaning
- Conversion drivers analysis
- The PIQ paradox (critical finding)
- Model performance
- Feature importance rankings
- Strategic recommendations
- Data needs & deployment roadmap

**Use this for:** Presenting findings in next round interview

### 3. **README** (This File)
**File:** `README.md`

Instructions and overview of submission

---

## Assignment Requirements Met

**1. Exploratory Data Analysis**
- Data cleaning steps documented (Section 2 in notebook)
- Factors associated with conversion identified (Section 3)
- Variable interactions analyzed (PIQ paradox discovery)

**2. Predictive Modeling** (Required for Data Scientist role)
- Built Gradient Boosting model (Section 4)
- Achieved 96.8% precision, 97.8% AUC-ROC
- Interpreted results with feature importance
- Justified approach: GBM optimal for structured data with mixed features
- Minimized false positives per business objective

**3. Summary**
- Additional data recommendations (Tier 1-3 priorities)
- Conclusions aligned between EDA and model
- Strategic recommendations for commercial team

---

## Key Findings

### Overall Metrics
- **22,876 opportunities** analyzed (2019-2021)
- **75.5% overall conversion rate**
- **1,053 accounts** across multiple regions

### Top Conversion Drivers
1. **Consultation Scheduling** (46% model importance)
   - 98.3% with consultation vs 47.9% without
   - 2.05x lift - single biggest lever

2. **Patient Experience** (32% model importance)
   - 99.9% conversion for replacements
   - 59.6% conversion for first-time patients
   - 1.67x lift

3. **CEC Status** (7.4% model importance)
   - 83.5% at CECs vs 67.2% at non-CECs
   - +16 percentage point lift

### Critical Discovery: The PIQ Paradox
**PIQ documentation WITHOUT consultation = 31.7% conversion**  
vs. 56.1% for having neither PIQ nor consultation

**Hypothesis:** PIQ represents early-stage qualification, not commitment  
**Implication:** Treat PIQ-only as red flag requiring intensive nurturing

### Model Performance
- **Precision:** 96.8% (when we predict implant, we're right 97% of time)
- **Recall:** 94.2% (we catch 94% of actual implants)
- **AUC-ROC:** 97.8% (excellent discriminatory power)
- **False Positive Rate:** 9.5% (successfully minimized per requirement)
- **Cross-Validation:** 97.6% ± 0.3% (stable, generalizable)

---

## Strategic Recommendations

### Priority 1: Consultation Acceleration
- Make "time to consultation scheduled" the #1 KPI
- Provide tools/scripts to accelerate scheduling
- Remove barriers preventing consultations
- **Why:** 46% of model importance, 2.05x lift

### Priority 2: Segment by Patient Experience
- **Replacements:** Low-touch, streamlined process (99.9% conversion)
- **First-time:** High-touch education and support (59.6% conversion)
- Report metrics separately
- **Why:** 32% of model importance, different patient journeys

### Priority 3: Rethink PIQ Strategy
- Don't celebrate PIQ completion alone
- Treat PIQ-only as red flag needing intensive nurturing
- Focus on moving PIQ → Consultation (the real commitment)
- **Why:** PIQ-only shows 31.7% conversion (24 points LOWER than neither)

### Priority 4: Invest in High-Performing Account Types
- Prioritize CEC accounts (+16 points)
- Target accounts with 6-15 active referrers
- Study North Central/Northwest regions for best practices

### Priority 5: Close Pediatric Gap
- 29-point gap between pediatric (52.5%) and adult (81.6%)
- Develop pediatric-specific materials
- Address unique barriers

---

## Model Deployment Use Cases

1. **Real-Time Opportunity Scoring**
   - Integrate via Salesforce API
   - Output: 0-100% conversion probability
   - Use: Prioritize sales rep time

2. **Risk Stratification**
   - High risk (<50%): Intensive intervention
   - Medium risk (50-80%): Standard support
   - Low risk (>80%): Minimal touch

3. **Intervention Triggers**
   - Auto-trigger when PIQ but no consultation within 30 days
   - Move from 31.7% to 98.1% conversion

4. **Performance Monitoring**
   - Flag accounts >2 SD below prediction
   - Identify systematic issues

5. **Sales Coaching**
   - Show predicted vs. actual conversion
   - Targeted coaching on consultation skills

---

## Additional Data Recommendations

### Tier 1 - Highest Priority
1. **Patient Journey Timing:** Timestamps for Opp → PIQ → Consult → Implant
2. **Closure Reason Codes:** Why patients closed (cost, fear, alternatives)
3. **Physician-Level Data:** Referrer/surgeon IDs, experience, conversion rates

### Tier 2 - Moderate Priority
4. **Clinical Characteristics:** Seizure severity, prior treatments
5. **Economic Data:** Insurance, pre-auth status, costs
6. **Competitive Intelligence:** Alternative therapies, competitor presence

### Tier 3 - Nice to Have
7. **Sales Rep Characteristics:** Tenure, training, relationships
8. **Account Dynamics:** Market share, growth trajectory
9. **Patient Engagement:** Education completion, questions asked

---

## Technical Details

### Algorithm Choice
**Gradient Boosting Classifier**

**Why:**
- Best-in-class for structured/tabular data
- Handles mixed feature types (binary, categorical, numeric)
- Captures non-linear relationships and interactions
- Provides interpretable feature importance
- Industry standard for conversion prediction

**Configuration:**
- 100 decision trees (n_estimators=100)
- Maximum depth of 5 per tree
- Learning rate of 0.1
- Optimized threshold (0.6) for high precision

### Data Split
- 80% training (18,300 opportunities)
- 20% test (4,576 opportunities)
- Stratified to maintain class balance

### Features Used (20 total)
- Opportunity: have_consult, have_piq, is_replacement, age_adult
- Interactions: consult_piq_both, consult_only, piq_only
- Account: cec, active_referrers, active_surgeons
- Geographic: Regional one-hot encodings

---

## Assumptions Made

1. **Missing physician counts = 0:** Accounts with missing `active_referrers`/`active_surgeons` assumed to be small/new accounts with no established network

2. **Temporal ordering:** Some implants dated before opportunity creation treated as data entry timing artifact

3. **PIQ definition:** Assumed to be Physician Interest Questionnaire based on context

4. **Closure finality:** "Closed" stage assumed to mean permanently non-implanted

5. **Data completeness:** Assumed 22,876 opportunities represent full population for 2019-2021

6. **Independence:** Opportunities treated as independent (could explore hierarchical modeling for multiple opps per account)

7. **Stationarity:** Relationships assumed stable over 2019-2021 period

---

## Model Validation

### Alignment Between EDA and Model
- EDA: Consultation most impactful → Model: 46% importance
- EDA: Replacement 1.67x higher → Model: 32% importance
- EDA: PIQ paradox observed → Model: PIQ-only has negative coefficient
- EDA: CEC +16 points → Model: 7.4% importance
- EDA: Age gap 29 points → Model: 2.6% importance

**Novel insight from model:** Quantified that top 2 factors explain 78% of variance

---

## Contact

For questions about this analysis:

**Haiya Niraj Shah**  
Carnegie Mellon University  
MS AI Engineering (graduating December 2026)

---

## Thank You

Thank you for considering my application for the Data Scientist Intern position at LivaNova. I'm excited about the opportunity to help more epilepsy patients receive life-changing VNS therapy through data-driven insights.

I look forward to discussing these findings in detail during the next round of interviews.

---

**Files in this submission:**
1. `livanova_case_study_analysis.ipynb` - Complete Jupyter notebook
2. `LivaNova_Case_Study_Presentation.pptx` - Executive presentation (12 slides)
3. `README.md` - This file

**Side Note:** The data files (`opportunity_data.csv` and `account_data.csv`) should be placed in the same directory as the notebook to run the analysis.
