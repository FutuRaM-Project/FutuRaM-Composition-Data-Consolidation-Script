# FutuRaM-Composition-Data-Consolidation-Python-Script Version A: Mass Fraction
## Adaptation for batteries

Example with:
- Raw dataset (cf. https://doi.org/10.5281/zenodo.21259059)
- Additional input files
- Adapted generic script with specifications for batteries (Version A: Mass Fraction – Batteries)
- Consolidated dataset (cf. https://doi.org/10.5281/zenodo.19957674)

Note: The user is two times prompted on runtime:
1) Confirm data check and screening: yes/no
2) Decide which rowIDs to remove in data reconciliation step: here 107,207,209,214,215,580,600,615,624,31,32,34,312

### Further presentation and interpretation of the datasets in Maisel et al. (2026): A consolidated analysis of present and future battery material composition - https://doi.org/10.1016/j.est.2026.123429 

### (Value) differences between the consolidated dataset created with the Python script and the consolidated dataset on zenodo (The differences are mainly the result of further validation and extension of the consolidated dataset on zenodo.)

General differences:
  - graphite as m-c not e-c (C)
  - e/m-c data gaps were always filled with 100% undefinedElements (in the file on zenodo, a specific element or material was added if known)

Battery type specific differences:
- battLiFP_subsub: batteryCellCasing: not 50/50, but 1/3 and 2/3 for AlAndAlAlloys and ferrousMetals
- battNaMMt: batteryCellCasing: not only mixedMaterials, but 50/50 for ferrousMetals and mixedMaterials
- battLiCO_subsub: anodeActiveMaterial composition 50% C and 50% LTO
- battLiMO_subsub: anodeActiveMaterial composition 50% C and 50% LTO
- battLiNMC955: a c-p value for cathodeAdditive was added as filledDataGap (all Li rechargeable batteries have it)
- battNaMMO: a c-p value for cathodeAdditive was added as filledDataGap (all Na rechargeable batteries have it)
- battZnO2: a c-p value for cathodeActiveMaterial was added as filledDataGap
- battNiMH_subsub:
  - slight differences in c-p values as the c-p value for batteryCellElectrolyte is slightly wrong in the file on zenodo
  - batteryCellElectrolyte composition is different (in the file on zenodo, the battNiCd_subsub composition was taken)
- battNiCd_subsub: no data gap filling, data gap filling in the file on zenodo was done based on NiMH battery
- battNaNiCl2:
  - slight difference in c-p values as the c-p values are slightly wrong in the file on zenodo
  - difference in cathodeActiveMaterial e-c values as the Cl value is wrong in the file on zenodo
  - slight difference for c and additives in cathodeAdditive because one value with three decimal places was rounded to two
- battLiMnO2: slight difference in c-p values as the c-p value for cathodeActiveMaterial is slightly wrong in the file on zenodo
- further harmonisation was applied to all Li rechargeable batteries in the file on zenodo:
  - batteryCellCasing: same c-p and m-c values for all Li rechargeable batteries
  - batteryCellElectrolyte: salt and solvent to all Li rechargeable batteries based on the composition of the electrolyte in battLiCO_subsub 
  - NMC batteries with Si in anodeActiveMaterial were added manually through adjustment of the anodeActiveMaterial composition by replacing C with 10-20% Si </font size>
