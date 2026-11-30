# Machine Learning Prediction of Cleavage Energy
## Project Objective 
This project develops a random-forest regression model to predict crystallographic cleavage energy from material composition and Miller-plane orientation for applications in controlled spalling. 

Controlled spalling is a mechanical exfoliation technique used to separate thin layers from a bulk substrate. Predicting energetically favorable cleavage planes may help identify potential fracture directions and understand crack propagation and faceting. 

The goal of this project is to use supervised machine learning to predict DFT-calculated cleavage energies based on material composition and crystallographic orientation. 
## Motivation
Cleavage-plane competition affects crack deflection and faceting during controlled spalling. The model is applied to GaAs as a preliminary test using known cleavage behavior. 
## Dataset
Cleavage-energy dataset: https://doi.org/10.5281/zenodo.16970768

The model uses the Cleavage Energy Benchmarking Dataset for surface Stability Modeling, containing, bulk crystal structures, Miller indices, and DFT-calculated cleavage energies The raw dataset contains approximately 36,718 surface structures. 
## Workflow
1. Load and inspect the cleavage-energy dataset.
2. Extract chemical compositions from the stored bulk structures.
3. Generate Magpie composition features using Matminer.
4. Separate Miller indices into h, k, and l inputs.
5. Train a random-forest regression model.
6. Evaluate the model on held-out test data.
7. Predict cleavage energies for GaAs (100), (110), and (111).

## Model Inputs
- Magpie composition features.
- Miller indices h, k, and l.

## Model Output
- Predicted cleavage energy in eV/Å².

## Results
- R² = 0.844.
- MAE = 0.0098 eV/Å².
- RMSE = 0.0181 eV/Å².
<img width="324" height="174" alt="image" src="https://github.com/user-attachments/assets/9b4b90f6-4b37-4eb2-aa5a-fec1c04b6f3e" />

## Main Conclusion
The model successfully identified GaAs (110) as the lowest-energy cleavage plane, closely matching the literature value. Although the predicted energies for (100) and (111) differed from literature values, the model demonstrated promise in identifying favorable cleavage planes for controlled spalling. 

## Limitations
The current model does not explicitly include crystal bonding, surface termination, crystallographic symmetry, fracture toughness, or stressor-layer mechanics. 

## Software
- Gogle Colab
- Python
- pandas
- NumPy
- pymatgen
- Matminer
- scikit-learn
- Matplotlib

## Authors
Julia Hand and Lonnie Calhoun

MASC 520 - Fall 2026

University of Southern California
