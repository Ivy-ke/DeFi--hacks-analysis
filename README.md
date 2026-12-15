# DeFi & Crypto Smart Contract Hacks: Analysis

## Project goal
This project analyses historical crypto and DeFi security incidents to understand when attacks happen, which attack types are most common and most costly, which blockchains are hit most, and how often stolen funds are recovered. [Add one sentence on the prediction task once the modelling is done.]

## Dataset
- **Source:** https://www.kaggle.com/datasets/luthfimuthathohirin/crypto-smart-contract-hacks
- **Size:** 1,301 incidents (rows) and 19 columns in the raw data
- **Time span:** June 2011 to October 2026 (2026 is incomplete)
- **One row =** one hack or exploit of a crypto project, exchange, wallet or protocol
- **Main fields:**
  - Incident: `date`, `name`, `chain`, `targetType`, `language`
  - Attack: `classification`, `technique`, `root_cause_category`, `attack_surface`
  - Impact: `amount` (USD lost), `returnedFunds`, `recovery_status`, `loss_severity_tier`, `bridgeHack`

## Task type
[Exploratory analysis and visualisation. Machine learning task: classification / regression, target = ...]

## Repository structure
- `data/raw/`: original dataset (never modified)
- `data/clean/`: cleaned dataset (`hacks_clean.csv`)
- `notebooks/01_data_cleaning.ipynb`: inspection and cleaning
- `notebooks/02_visualization.ipynb`: matplotlib charts
- `notebooks/03_modeling.ipynb`: [add when done]
- `figures/`: saved charts

## Data cleaning summary
- Dropped the empty `source` column
- Converted `date` to a datetime type and added `year`
- [Treated zero-loss incidents as unknown (set to missing)]
- [Checked and fixed returned funds that exceeded the amount stolen]
- [Checked duplicates (none found) and missing values]
- Raw data is kept untouched in `data/raw/`

## Key findings
- Incidents grew strongly from 31 in 2018 to 127 in 2021, and 2026 is the highest year so far (294) despite being incomplete.
- The most frequent attack type is Access Control (227 incidents), but the costliest is Key Compromise (about $8.9 billion in total losses).
- Losses are heavily skewed: the median loss is about $933,000 while the mean is about $16.9 million, driven by a few huge incidents (e.g. LuBian, Bybit).
- Ethereum (507) and BSC (267) have the most incidents.
- Recovery is rare: 1,274 of 1,301 incidents recovered nothing.

## Charts
All charts are in the `figures/` folder, for example `figures/03_attack_types.png`.

## How to run
1. Open a notebook in Google Colab: File, Open notebook, GitHub tab, user `Ivy-ke`, repo `DeFi--hacks-analysis`.
2. Run the cells from top to bottom. The notebooks load the data directly from this repository.
3. Libraries: pandas, numpy, matplotlib [add scikit-learn once modelling is added].

## Limitations
- Some losses are recorded as zero or unknown.
- A few very large incidents dominate total losses.
- 2026 is a partial year.
- `root_cause_category`, `loss_severity_tier` and similar columns look like labels added to the original data.

## Author
Ivy Bett, BSc Computer Security and Forensics, Meru University of Science and Technology
