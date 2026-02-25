# Nepal Election 2026: Chart Writeups
## CESIF Data Visualization Suite - Complete Documentation

---

## Table of Contents
1. [Tier 1: Standard Suite](#tier-1-standard-suite)
2. [Tier 2: Innovative Suite](#tier-2-innovative-suite)
3. [Tier 3: Discovery Charts](#tier-3-discovery-charts)
4. [Part 2: The Expansion](#part-2-the-expansion)

---

## Tier 1: Standard Suite

### 01. Gender Distribution (Donut Chart)

**What it shows:** The overall gender breakdown of all 3,405 candidates in the 2026 Federal Parliament elections.

**Visual Design:** A donut chart with Nepal Blue (#1E3A8A) representing male candidates (88.6%) and Coral Red (#F37C7A) representing female candidates (11.4%). The center displays the total candidate count (3,405).

**Key Finding:** Only 11.4% (388) of candidates are female, compared to 88.6% (3,017) male candidates. This falls dramatically short of Nepal's constitutional mandate for 33% women's representation.

**Why it matters:** This gap highlights persistent structural barriers to women's political participation in Nepal. Despite constitutional provisions requiring one-third women's representation, political parties are not fielding women candidates at the required rate, undermining democratic representation and gender equality goals.

**Methodology Note:** Gender data sourced from official candidate nomination lists. "Other" category includes candidates identifying as non-binary or with unspecified gender (minimal in this dataset).

---

### 02. Party Distribution (Horizontal Bar Chart)

**What it shows:** Candidate counts by political party using standard abbreviations for clarity.

**Visual Design:** A horizontal bar chart with party abbreviations on the y-axis (IND, NC, RSP, NCP, UML, RPP, etc.) and candidate counts on the x-axis. Bars are color-coded: Nepal Blue for established parties (≥50 candidates), Teal for new entrants (<50 candidates), and Cool Gray for "Others."

**Key Finding:** Independent candidates (IND) form the largest single group at 1,143 candidates (33.6%). Among established parties, the top five are nearly tied: NC (165), RSP (164), NCP (164), UML (163), and RPP (163).

**Why it matters:** The high number of independent candidates suggests significant voter dissatisfaction with established political parties. This fragmentation could impact coalition-building and government formation post-election. The near-equal distribution among major parties indicates a highly competitive, multi-polar political landscape.

**Party Abbreviations:**
- IND = Independent
- NC = Nepali Congress
- RSP = Rastriya Swatantra Party
- NCP = Nepal Communist Party
- UML = Nepal Communist Party (Unified Marxist-Leninist)
- RPP = Rastriya Prajatantra Party

---

### 03. Provincial Grid (Small Multiples)

**What it shows:** Party distribution percentages across all seven provinces of Nepal in a 2×4 grid format.

**Visual Design:** Seven small bar charts arranged in a grid, one per province. Each chart shows the percentage distribution of the top 6 parties plus "Others." Colors are consistent across all sub-charts for easy comparison.

**Key Finding:** Madhesh Province has the highest number of candidates (1,027), while Karnali has the fewest (131). Independent candidates dominate in Madhesh (54%), while established parties have more even distribution in Hill provinces. Karnali shows the most fragmented distribution with all parties at 9% each.

**Why it matters:** Regional variations in party strength reflect Nepal's complex federal politics. The Terai region (Madhesh) shows different political dynamics than the Hill and Mountain regions, with higher independent candidate participation possibly reflecting dissatisfaction with Kathmandu-centric parties.

---

### 04. Key Statistics Hero

**What it shows:** An at-a-glance infographic displaying the most important election metrics in a visually striking format.

**Visual Design:** Large typography with Light Coral (#FFE0DC) background boxes containing key statistics. Six metric cards arranged in a grid showing: Total Candidates, Female Candidates, Constituencies, Highest Diversity Province, All-Male Tickets, and Most Competitive Constituency.

**Key Findings:**
- 3,405 total candidates
- 11.4% female candidates (388)
- 165 constituencies
- Lumbini has highest diversity (Score: 1.66)
- 31 all-male tickets (18.8%)
- Dhanusha 3 most competitive (45 candidates)

**Why it matters:** This infographic provides decision-makers and journalists with immediate access to the most important statistics without requiring detailed chart analysis. It serves as an executive summary of the entire dataset.

---

## Tier 2: Innovative Suite

### 05. Intersectionality Matrix (Heatmap)

**What it shows:** The intersection of party affiliation and ethnicity, with white circles sized by female representation within each intersection.

**Visual Design:** A heatmap with parties (IND, NC, RSP, NCP, UML, RPP) on the x-axis and ethnicities (Khas Arya, Janajati, Madhesi, Dalit, Muslim) on the y-axis. Color intensity represents candidate count. White circles overlay the heatmap, with size proportional to female percentage.

**Key Finding:** Khas Arya candidates dominate across all major parties (309 in Independent alone). Dalit representation is minimal across all parties (103 total), and Dalit women are virtually absent from the candidate pool. Female representation is highest among Independent candidates (13.7%).

**Why it matters:** This matrix reveals compounded disadvantages faced by minority women. The intersectional approach shows that gender and ethnic barriers combine to create even greater underrepresentation. The near-invisibility of Dalit women in the candidate pool is a critical finding for inclusion advocates.

**Technical Note:** Shannon diversity index used to calculate constituency-level diversity scores.

---

### 06. Federalism Flow (Sankey-Style Bar Chart)

**What it shows:** The flow of candidates from Province → Party → Gender in a single visualization.

**Visual Design:** Horizontal stacked bar chart with provinces on the y-axis. Each bar is segmented by party (color-coded) and further divided by gender (darker = male, lighter/hatched = female).

**Key Finding:** Madhesh and Bagmati provinces show the most diverse party representation. Female candidates are distributed across all provinces but form a small proportion within each party segment. Independent candidates dominate in Madhesh (54% of the bar).

**Why it matters:** This visualization reveals how Nepal's federal structure interacts with party politics and gender representation. It shows which parties are fielding women in which provinces, potentially revealing strategic decisions about candidate placement.

---

### 07. Vertical Politics (Grouped Bar Chart)

**What it shows:** Ethnicity distribution across Nepal's three ecological zones: Terai (0-500m), Hill (500-2000m), and Mountain (2000m+).

**Visual Design:** Grouped bar chart with ecological zones on the x-axis and percentage of candidates on the y-axis. Each zone shows bars for five ethnic groups with distinct colors.

**Key Finding:** Nepal's "vertical ethnicity" pattern is clearly visible:
- Terai: Madhesi (40%), Khas Arya (24%), Janajati (21%)
- Hill: Khas Arya (54%), Janajati (40%), Dalit (5%)
- Mountain: Khas Arya (51%), Janajati (43%), Dalit (6%)

**Why it matters:** This visualization confirms Nepal's geographic ethnic stratification, a legacy of historical settlement patterns and social structures. The data shows how different ethnic groups are concentrated in specific ecological zones, which has implications for constituency-level politics and representation.

---

### 08. Competitiveness Heatmap

**What it shows:** Candidate density by constituency, organized by province, with female presence indicators.

**Visual Design:** Grid visualization where each cell represents a constituency. Color intensity (from Light Coral to Dark Red) represents the number of candidates. White circles indicate female candidate presence (larger circles = higher female percentage).

**Key Finding:** Madhesh Province shows the highest competitiveness, with Dhanusha 3 leading at 45 candidates. The "bloodbath districts" (35+ candidates) are concentrated in Madhesh. Female candidate presence varies significantly across constituencies.

**Why it matters:** This heatmap identifies the most competitive races where vote-splitting could determine outcomes. It also reveals geographic patterns in female candidate placement, showing where women are being fielded and in what numbers.

---

## Tier 3: Discovery Charts

### 09. Ticket Density Anomaly (Scatter Plot)

**What it shows:** The relationship between 2022 election competitiveness (winner's vote share) and 2026 candidate count.

**Visual Design:** Scatter plot with 2022 winner's vote share on the x-axis and 2026 candidate count on the y-axis. Points are color-coded by incumbent status (Coral = running again, Nepal Blue = not running). Point size represents female candidate percentage. Outlier constituencies are labeled.

**Key Finding:** Correlation is -0.171 (weak negative, p=0.032), meaning crowded races do NOT necessarily follow close elections. The "bloodbath districts" with 35+ candidates appear across both safe and marginal seats. Notable outliers: Dhanusha 3 (45 candidates), Dhanusha 1 (42), Siraha 3 (41).

**Why it matters:** This challenges conventional wisdom that close elections attract more candidates. Other factors - possibly regional political dynamics, local issues, or candidate availability - may be driving competitiveness more than 2022 results. This finding has implications for electoral forecasting.

---

### 10. Incumbency Gender Gap (Stacked Bar Chart)

**What it shows:** Female candidate presence by 2022 election competitiveness (Safe, Competitive, Marginal seats).

**Visual Design:** Stacked bar chart with seat types on the x-axis and percentage of constituencies on the y-axis. Each bar shows the proportion with/without female candidates.

**Key Finding:** 96.6% of marginal seats have female candidates, compared to only 75.0% of safe seats. This suggests women are disproportionately fielded in "suicide missions" against entrenched incumbents.

**Why it matters:** This pattern suggests tokenism rather than genuine empowerment. Parties may be using women candidates as "sacrificial lambs" in unwinnable races while reserving winnable seats for men. This undermines the goal of meaningful women's representation and suggests parties are complying with gender quotas cosmetically rather than substantively.

**Policy Implication:** This finding supports calls for stronger enforcement of gender quotas in winnable seats, not just overall candidate numbers.

---

### 11. Demographic Fidelity Index (Grouped Bar Chart)

**What it shows:** Comparison of candidate ethnicity percentages to Census 2021 population estimates by elevation zone.

**Visual Design:** Grouped bar chart with ecological zones on the x-axis. For each zone, solid bars show actual candidate percentages while hatched bars show expected (Census) percentages. Significant discrepancies are annotated with +/- values.

**Key Finding:**
- Khas Arya over-represented in Mountain regions (+11%)
- Janajati over-represented in Terai (+6%)
- Madhesi under-represented in Terai (-5%)

**Why it matters:** These discrepancies suggest structural barriers to political participation for certain ethnic groups. When candidate pools don't mirror population demographics, it indicates that some communities face systematic exclusion from the political process. This has implications for the legitimacy of representative democracy.

---

## Part 2: The Expansion

### 12. Gender by Province (Stacked Bar Chart)

**What it shows:** Female representation percentages across Nepal's seven provinces.

**Key Finding:** Bagmati leads with 14.8% female candidates, while Karnali trails at 8.4%. Urban provinces generally show higher female participation than remote mountain provinces.

**Why it matters:** Provincial variation in female representation reflects geographic disparities in gender equality, education access, and economic opportunities. This data can guide targeted interventions to increase women's political participation in lagging regions.

---

### 13. Ethnicity Distribution (Pie Charts)

**What it shows:** National and provincial breakdowns of candidate ethnicity.

**Key Finding:** Nationally: Khas Arya (36.2%), Janajati (29.1%), Madhesi (23.8%), Dalit (6.9%), Muslim (4.1%). Provincial variations are significant, with Madhesh Province having 66% Madhesi candidates.

**Why it matters:** Understanding ethnic representation patterns helps identify which communities are underrepresented in the political process. This information is crucial for designing inclusive electoral policies.

---

### 14. Top 20 Most Competitive Constituencies

**What it shows:** Constituencies ranked by number of candidates.

**Key Finding:** Dhanusha 3 leads with 45 candidates. 16 of the top 20 most competitive constituencies are in Madhesh Province.

**Why it matters:** These "bloodbath districts" are where vote-splitting is most likely to determine outcomes. Political analysts and campaign strategists should focus attention on these high-stakes races.

---

### 15. Party Gender Breakdown

**What it shows:** Female representation percentages across major political parties.

**Key Finding:** Nepal Workers and Peasants Party leads with 45% female candidates, while major parties (NC, UML, RPP) hover around 6-10%.

**Why it matters:** Smaller parties show higher female participation, possibly because they have less to lose by fielding women candidates. Established parties with stronger incumbency networks may be more resistant to gender inclusion.

---

### 16. Diversity by Province (Box Plots)

**What it shows:** Distribution of ethnic diversity scores (Shannon entropy) within each province.

**Key Finding:** Lumbini shows highest diversity (median 1.6), Karnali the lowest (median 0.9). Lumbini's position as a transition zone between Terai and Hill regions creates natural diversity.

**Why it matters:** Higher diversity scores indicate more ethnically balanced candidate pools. Provinces with low diversity may face challenges in representing all communities fairly.

---

### 17. Gender by Ecological Zone

**What it shows:** Female representation across Terai, Hill, and Mountain regions.

**Key Finding:** Terai leads with 11.8% female candidates, Mountain trails at 9.1%.

**Why it matters:** Remote Mountain regions face additional barriers to women's political participation, including geographic isolation, lower education levels, and traditional gender norms.

---

### 18. Candidate Count Distribution

**What it shows:** Histogram of candidate counts across all 165 constituencies.

**Key Finding:** Most constituencies (77) have 15-20 candidates. Mean is 20.6, median is 18.0, maximum is 45.

**Why it matters:** This distribution helps identify what constitutes a "normal" level of competition versus an unusually crowded race. It provides context for interpreting individual constituency data.

---

### 19. Incumbent Analysis

**What it shows:** Impact of incumbency on competitiveness and gender representation.

**Key Finding:** Counter-intuitively, constituencies with incumbents running have MORE candidates (20.8 vs 18.5). Female representation remains similar regardless of incumbent status (~11%).

**Why it matters:** This challenges the assumption that incumbents deter challengers. In Nepal's context, incumbency may actually attract more opposition candidates seeking to unseat established politicians.

---

### 20. Summary Infographic

**What it shows:** All key metrics in a single comprehensive visualization.

**Key Findings:** Combines all major statistics into an executive summary format suitable for presentations and reports.

**Why it matters:** Provides a one-page overview for busy decision-makers who need quick access to the most important findings without detailed analysis.

---

## Methodology Notes

### Data Sources
- **Primary:** Candidate nomination lists, Election Commission Nepal
- **Supplementary:** 2022 election results, Census 2021 population estimates, elevation data

### Calculations
- **Diversity Score:** Shannon entropy index (higher = more diverse)
- **Party Strength Index:** Candidates per province normalized by total
- **Region Type:** Based on elevation (Terai: 0-500m, Hill: 500-2000m, Mountain: 2000m+)

### Ethnicity Categories
Based on Nepal Census 2021:
- Khas Arya (Brahmin, Chhetri)
- Janajati (indigenous groups)
- Madhesi (Terai-based communities)
- Dalit (historically marginalized)
- Muslim
- Others

---

## Brand Colors Used

| Color | Hex | Usage |
|-------|-----|-------|
| Coral Red | #F37C7A | Female candidates, highlights, alerts |
| Nepal Blue | #1E3A8A | Primary brand, male candidates |
| Warm Gold | #F2A65A | Accents, Janajati ethnicity |
| Teal | #1F9E9B | Other gender, Dalit ethnicity |
| Cool Gray | #6B7280 | Secondary text, Others category |
| Light Coral | #FFE0DC | Background highlights |

---

*Document Version: 2.0*
*Generated: February 24, 2026*
*Analysis by: CESIF (Centre for Social Innovation and Foreign Relations)*
