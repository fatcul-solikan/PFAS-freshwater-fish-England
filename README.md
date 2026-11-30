## PFAS in English Freshwater Fish (2022)
An analysis of Environment Agency monitoring data on per- and polyfluoroalkyl substances (PFAS) in freshwater from 11 sites across England, sampled in September-October 2022.

**Tools:** Python, pandas, matplotlib, Jupyter. 

## Key Findings
- 20 of 44 PFAS were detected in at least one fish, while the other 24 were never detected.
- Detection increased with carbon chain length for perfluorinated carboxylic acids: C4-C7 were never detected, PFOA (C8) was found in 9.5% of fish, PFNA (C9) in 47.6%, and C10-C14 in 90-100%.
- 11 of 42 fish had total PFOS above the Environmental Quality Standard (EQS) of 9.1 µg/kg wet weight, with the highest value was 39.92 ng/g, about 4.4 times the EQS.
- PFOS levels differed strongly between sites. All four sites from Eastville Lake Inlet exceeded the EQS. 

## Data
- Source: Environment Agency, Freshwater Fish Per- and polyfluoroalkyl substances (PFAS) analysis 2022, available on data.gov.uk.
- Contents: 42 while-fish samples (28 reach, 9 brown trout and 5 chub) from 11 sites, analysed for 44 PFAS. All concentrations are expressed in ng/g wet weight.
- Attribution: © Environment Agency copyright and/or database right. All rights reserved.

## Methods
- **Cleaning**. Removed the unnamed or empty columns. Corrected name (“Aldermast” to “Aldermaston”). Simplified species name. Removed columns with a single constant value (tissue type: whole; unit: ng/g wet weight)
- **Values below the Limit of Detection (LOD)**. Values reported as “< LOD” were handled in two ways: set to 0 (lower bound) and set to the LOD (upper bound). Conclusions are reported only where they hold under both assumptions. 
- **Detection frequency**. The percentage of samples in which each PFAS was detected above its LOD. 
- **Comparison with EQS**. Total PFOS (Linear + branched isomers) was compared with the biota EQS of 9.1 µg/kg wet weight (= 9.1 ng/g), set in the Water Framework Directive (Standards and Classification) Directions (England and Wales) 2015. 
- **Sites and species**. Total PFOS was summarised by site (media, maximum and number of fish above the EQS) and plotted for every fish.

## Results
**1. Which PFAS are found in fish?**
![Figure1](fig1_detection_frequency.png)
- **Detection frequency**
For the perfluorinated carboxylic acids (PFCAs), the longer the chain, the higher of detection frequency. This is consistent with known bioaccumulation behaviour: longer fluorinated chains are less water-soluble and bind more strongly to proteins in fish blood and liver, so they are eliminated more slowly. Shorter-chain PFAS are more water-soluble and are eliminated quickly from fish body.

The pattern is less clear in other PFAS families. Among the sulfonic acids, PFOS (C8) was detected in all fish and PFHxS (C6) in 62%, but PFHpS (C7) and PFNS (C9) in only 12–14%, which suggests that detection also depends on how much of each compound was released, not only on chain length. The short-chain sulfonamide PFBSA (C4) was detected in every fish, so chain length alone does not predict accumulation across all PFAS families.

Non-detection in fish does not mean absence from the river. Short-chain PFAS are highly water-soluble and may be present in water even though they do not build up in fish.

**2. Total PFOS against the biota EQS**

Total PFOS vs EQS
11 of 42 fish (26%) exceeded the EQS. The median was 5.52 ng/g and the mean 8.42 ng/g: most fish were below the EQS, but a few were far above it. Because both PFOS isomers were detected in every fish, this result does not depend on how values below the LOD were treated. The maximum of about four times the EQS is consistent with the Environment Agency's own reporting.

**3. Differences between sites and species**

**Total PFOS by site**
Eastville Lake Inlet had the highest median (25.14 ng/g), followed by Priors Hold Farm, Wallington (14.15 ng/g) and the River Avon at Tewkesbury (12.59 ng/g). The River Wensum (2.85 ng/g) and the River Severn at Upton (2.32 ng/g) were the lowest. Fish above the EQS came from 5 of the 11 sites. Differences between sites may reflect local PFOS inputs, such as wastewater effluent, urban runoff or historical use of PFOS-containing products; this dataset cannot identify the sources.

## Limitations
- Screening, not compliance. Individual fish were compared with the EQS as a screening indicator. Formal compliance is assessed using averages over time.
- Environmental standard, not food safety. The biota EQS is a legal environmental standard; it is not a food safety limit.
- Species and site are confounded. Each site was sampled for only one species, so differences between species cannot be separated from differences between sites.
- Small sample. 42 fish from 11 sites (3–5 fish per site) cannot represent all English rivers, and site medians are uncertain.

## How to Run
1.	Download the XLSX file from the data source above and place it in the same folder as the notebook.
2.	Install the required packages: pip install pandas matplotlib openpxyl jupyter
3.	Open PFAS project.ipynb and select Run= Run All Cells. 


Fatcul Solikan - www.linkedin.com/in/fatcul-solikan /
