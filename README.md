# Nepal Election 2026 Data Visualization Suite
## CESIF (Centre for Social Innovation and Foreign Relations)

---

## 🌐 Live Interactive Dashboard
**https://3jpmssnmuqy4s.ok.kimi.link**

---

## 📊 Project Overview

This comprehensive data visualization suite analyzes 3,405 candidates across 165 constituencies in Nepal's 2026 Federal Parliament elections. The project includes:

- **20 Interactive Charts** (PNG + SVG formats)
- **4 Chart Categories:** Standard Suite, Innovative Suite, Discovery Charts, Expansion Charts
- **Complete Writeup Documentation** explaining each visualization
- **Interactive Web Application** for exploring the data

---

## 📁 Deliverables

### 1. Interactive Web Application
- **Location:** `/mnt/okcomputer/output/app/`
- **Features:**
  - 6 tabbed sections: Overview, Standard Suite, Innovative Suite, Discovery, Expansion, Writeup, Data
  - Interactive chart cards with insight modals
  - Key statistics hero section
  - Mobile-responsive design
  - CESIF brand colors throughout

### 2. Static Chart Exports (40 files)
**Location:** `/mnt/okcomputer/output/charts/`

| Category | Charts | Files |
|----------|--------|-------|
| Standard Suite | 4 | 8 (PNG+SVG) |
| Innovative Suite | 4 | 8 (PNG+SVG) |
| Discovery Charts | 3 | 6 (PNG+SVG) |
| Expansion Charts | 9 | 18 (PNG+SVG) |
| **Total** | **20** | **40** |

### 3. Documentation
- **README.md** - Project overview (this file)
- **CHART_WRITEUPS.md** - Detailed explanation of each chart

### 4. Processed Data
- **Location:** `/mnt/okcomputer/output/data/processed_election_data.csv`
- **Features:**
  - 3,405 candidate records
  - Standardized ethnicity categories
  - Region type classification (Terai/Hill/Mountain)
  - Calculated fields (Diversity_Score, Party_Strength_Index, etc.)
  - Merged supplementary data (2022 results, elevation)

---

## 📊 Chart Inventory

### Tier 1: Standard Suite
| # | Chart | Key Finding |
|---|-------|-------------|
| 01 | Gender Donut | 11.4% female candidates vs 33% constitutional mandate |
| 02 | Party Bar | 1,143 independent candidates (33.6%) - largest group |
| 03 | Provincial Grid | Madhesh dominates with 1,027 candidates |
| 04 | Key Stats Hero | 31 all-male tickets; Lumbini highest diversity |

### Tier 2: Innovative Suite
| # | Chart | Key Finding |
|---|-------|-------------|
| 05 | Intersectionality Matrix | Dalit women virtually absent from candidate pool |
| 06 | Federalism Flow | Province→Party→Gender flow visualization |
| 07 | Vertical Politics | Madhesi in Terai (40%), Khas Arya in Hills (54%) |
| 08 | Competitiveness Map | Dhanusha 3 most crowded with 45 candidates |

### Tier 3: Discovery Charts
| # | Chart | Key Finding |
|---|-------|-------------|
| 09 | Ticket Density Anomaly | Correlation -0.171: Crowded races don't follow close elections |
| 10 | Incumbency Gender Gap | 96.6% marginal seats have women vs 75% safe seats |
| 11 | Demographic Fidelity | Khas Arya +11% over-represented in Mountains |

### Part 2: Expansion
| # | Chart | Key Finding |
|---|-------|-------------|
| 12 | Gender by Province | Bagmati leads (14.8%), Karnali trails (8.4%) |
| 13 | Ethnicity Distribution | National and provincial pie charts |
| 14 | Top 20 Competitive | 16 of top 20 are in Madhesh Province |
| 15 | Party Gender Breakdown | Nepal Workers Party leads with 45% women |
| 16 | Diversity Boxplot | Lumbini highest diversity, Karnali lowest |
| 17 | Gender by Region | Terai 11.8%, Mountain 9.1% |
| 18 | Candidate Distribution | Mean 20.6 candidates per constituency |
| 19 | Incumbent Analysis | Incumbents attract MORE challengers |
| 20 | Summary Infographic | All key metrics in one visualization |

---

## 🔍 Key Findings Summary

### Gender Representation
- **11.4%** female candidates (388 out of 3,405)
- Falls significantly short of constitutional **33% mandate**
- **31** all-male constituencies (18.8%)
- Bagmati Province leads in female representation (14.8%)

### Party Dynamics
- **1,143** independent candidates (33.6%) - largest group
- Nepali Congress: 165 candidates
- Rastriya Swatantra Party: 164 candidates
- Nepal Communist Party: 164 candidates
- Top 5 parties nearly tied

### Regional Patterns
- **Madhesh Province:** Highest candidate count (1,027)
- **Lumbini Province:** Highest diversity index (1.66)
- **Karnali Province:** Lowest candidate count (131)
- Terai region: 57% of all candidates

### Exploratory Discoveries

#### 1. The Incumbency Gender Gap
Women are disproportionately fielded in marginal (unwinnable) seats:
- **96.6%** of marginal seats have female candidates
- **75.0%** of safe seats have female candidates
- This suggests tokenism rather than genuine empowerment

#### 2. The Ticket Density Anomaly
- Correlation between 2022 margin and 2026 candidates: **-0.171**
- Crowded races do NOT necessarily follow close elections
- "Bloodbath districts" appear across both safe and marginal seats

#### 3. The Demographic Fidelity Index
- Khas Arya over-represented in Mountain regions (+11%)
- Madhesi under-represented in Terai (-5%)
- Structural barriers to political participation evident

---

## 🎨 Brand Colors

| Color | Hex | Usage |
|-------|-----|-------|
| Coral Red | #F37C7A | Female candidates, highlights, alerts |
| Nepal Blue | #1E3A8A | Primary brand, male candidates |
| Warm Gold | #F2A65A | Accents, Janajati ethnicity |
| Teal | #1F9E9B | Other gender, Dalit ethnicity |
| Cool Gray | #6B7280 | Secondary text, Others category |
| Light Coral | #FFE0DC | Background highlights |

---

## 🔧 Technical Stack

- **Frontend:** React + TypeScript + Vite
- **Styling:** Tailwind CSS + shadcn/ui components
- **Charts:** Matplotlib (Python) for static exports
- **Deployment:** Static site hosting

---

## 📄 Methodology

### Data Sources
- **Primary:** Candidate nomination lists, Election Commission Nepal
- **Supplementary:** 2022 election results, Census 2021, elevation data

### Ethnicity Standardization
```
Original Categories → Ethnicity_Broad
- Brahmin/Bahun, Chhetri → Khas Arya
- Janajati, Newar → Janajati
- Madhesi → Madhesi
- Dalit, Madhesi Dalit → Dalit
- Muslim → Muslim
- Others → Others
```

### Region Type Classification
- **Terai:** 0-500m elevation
- **Hill:** 500-2000m elevation
- **Mountain:** 2000m+ elevation

### Calculated Fields
- `Candidates_per_Constituency`: Count per constituency
- `Party_Strength_Index`: Normalized candidates per province
- `Diversity_Score`: Shannon entropy index (higher = more diverse)
- `Female_Pct`: Percentage female candidates per constituency

---

## ⚠️ Narrative Guardrails Observed

✅ **Did:**
- Use CESIF brand colors consistently
- Include methodology notes
- Contextualize ethnicity data
- Highlight anomalies

❌ **Did Not:**
- Use party colors (UML red, Congress green)
- Frame data as ethnic conflict
- Use 3D pie charts
- Display representation as empowerment

---

## 📞 Contact

**CESIF**  
Centre for Social Innovation and Foreign Relations

---

*Generated: February 24, 2026*  
*Version: 2.0 - Complete Suite with 20 Charts*
