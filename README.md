# FutuRaM-Composition-Data-Consolidation-Script

The provided Jupyter notebooks consolidate product composition data from diverse data sources to create generic compositions for different product groups.
The resulting generic product compositions contain information on elements, materials, components, and products and can serve as input parameters for material flow analyses and life cycle assessments.
They also support resource assessment by providing improved information on stocks, flows, recoverability, and secondary raw material availability.
The consolidation method is described in detail in the "consolidationMethod_detailedDescription" file.
The presented consolidation method is standardized and automated through usage of the Python script and therefore easily reproducible.
It is applicable to different product types and the resulting waste streams. An example is provided for batteries.

## Instructions
1. Read the "consolidationMethod_detailedDescription" file.
2. Check the battery example with:
   - Raw dataset (cf. https://doi.org/10.5281/zenodo.21259059)
   - Additional input files
   - Adapted generic script with specifications for batteries (Version A: Mass Fraction – Batteries)
   - Consolidated dataset (cf. https://doi.org/10.5281/zenodo.19957674)
4. Download the FutuRaM Composition Data Collection Template – Product-centric Approach: https://doi.org/10.5281/zenodo.17176540
5. Download the FutuRaM Code List Repository: https://doi.org/10.5281/zenodo.18697399
6. Create your raw dataset in the Composition Data Collection Template
7. Create additional input files for the data reconciliation steps
8. Check which type of unit of measurement (UoM) you use in your dataset and choose the respective Jupyter notebook (all values in the dataset must have the same UoM):
  	- Generic Script Version A: Mass Fraction to be used when the unit of measurement (UoM) in the raw dataset is a mass fraction like wt%, mg/kg, etc. (related to different parent layers)
   - Generic Script Version B: Mass Content to be used when the unit of measurement (UoM) in the raw dataset is a “density/ intensity” or mass content like kg/m², kg/MW, kg/kWh, kg/unit etc. (related to the product as parent layer)
9. Adapt the script if necessary for your product type.
10. Run the script step by step
