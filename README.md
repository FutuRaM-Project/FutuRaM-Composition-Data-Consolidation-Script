# FutuRaM-Composition-Data-Consolidation-Script

The provided Jupyter notebooks consolidate product composition data from multisource datasets to create generic compositions for different product groups.
The script follows a defined sequence of processing steps, including procedures such as data transformation, harmonization of classification detail, statistical aggregation, data gap filling, validation, and mass balance adjustments, to derive average compositions at different layers of product structure, including components, materials and elements. Where relevant, temporal and spatial variations can also be represented. It accounts for differences in data availability, granularity and completeness while preserving the traceability of consolidated values to their underlying observations.
The script is applicable to different product types. Its transfer to other product types requires suitable classifications, input data, and possibly adaption of the sequence to product-specific particularities. An example is provided for batteries.
The consolidated datasets can be used as input for material flow analyses.

The sequence of processing steps is described in detail in the "consolidationMethod_detailedDescription" file.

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

### Citation
Kippert, K. (2026). FutuRaM Composition Data Consolidation Script [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25251029
