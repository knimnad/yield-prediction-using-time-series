## Crop Yield Prediction Project

Machine learning project for predicting crop yield based on environmental and soil factors.

### Environment Setup (Windows / PowerShell)

From the project folder:

```powershell
.\setup_conda.ps1
```

This will:
- Create/update the Conda environment `yield_prediction`
- Install all required dependencies
- Register a Jupyter kernel named `Python (yield_prediction)`

After setup, activate the environment anytime with:

```powershell
conda activate yield_prediction
```

### Running the Notebook

1. Activate the environment:
   ```powershell
   conda activate yield_prediction
   ```

2. Start Jupyter Notebook:
   ```powershell
   jupyter notebook
   ```

3. Open `notebooks/basic.ipynb` and select the kernel `Python (yield_prediction)`

4. Run all cells to:
   - Explore and visualize the dataset
   - Preprocess the data
   - Train multiple ML models (Linear Regression, Random Forest, Gradient Boosting)
   - Evaluate model performance
   - Perform hyperparameter tuning
   - Save the trained model

### Project Structure

```
yield_prediction/
├── crop_yield_dataset.csv    # Dataset
├── notebooks/
│   └── basic.ipynb           # Main analysis notebook
├── models/                   # Saved models (created after training)
├── environment.yml           # Conda environment specification
├── requirements.txt          # Pip requirements (alternative)
├── setup_conda.ps1          # Setup script
└── README.md                # This file
```

### Dependencies

All dependencies are specified in `environment.yml`:
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- jupyter, notebook, ipykernel
- joblib

### Notes
- **Dataset**: `crop_yield_dataset.csv` (36,522 rows)
- **Jupyter kernel name**: `Python (yield_prediction)`
- **Target variable**: Crop_Yield
- **Features**: Date, Crop_Type, Soil_Type, Soil_pH, Temperature, Humidity, Wind_Speed, N, P, K, Soil_Quality
