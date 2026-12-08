# Day 07 – Multi-Objective Molecular Optimization

**Week:** 1  
**Study duration:** 60 minutes  
**Project:** AI-driven drug discovery

## What I Learned

- Drug discovery requires balancing multiple molecular properties rather than optimizing a single quantity.
- Solubility and permeability are important properties influencing oral drug absorption.
- Pareto optimization identifies non-dominated molecular candidates without requiring predefined objective weights.
- Separate machine learning models can predict different molecular properties for a common candidate library.

## Practical Learning

- Experimental ADMET datasets from Therapeutics Data Commons.
- Morgan fingerprint feature engineering using RDKit.
- Random Forest regression for solubility and permeability.
- Scaffold-based dataset splitting.
- Model evaluation using MAE and R².
- QED calculation and Pareto-based molecular screening.

## Key Takeaway

The best molecular candidate is not necessarily the molecule with the highest value for a single property. Multi-objective optimization helps identify balanced molecular profiles.

## Reflection

Today's project introduces the property prediction and candidate screening components of a Chemistry42-inspired AI drug discovery pipeline.

## Results

- Solubility model MAE:
- Solubility model R²:
- Permeability model MAE:
- Permeability model R²:
- Number of Pareto-optimal molecules:
- Quiz score:

## Next Steps

Improve molecular representations, model reliability and chemical data preprocessing before introducing generative molecular design.
