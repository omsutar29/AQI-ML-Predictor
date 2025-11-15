# AQI ML Predictor

A data science project that combines multiple air quality and meteorological datasets to analyze and predict Air Quality Index (AQI) using machine learning techniques.

## Project Overview

This project integrates three main data sources:
- **CPCB AQI Data**: Air Quality Index measurements from monitoring stations
- **INSAT AOD Data**: Aerosol Optical Depth measurements from satellite imagery
- **MERRA2 Data**: Meteorological reanalysis data (temperature, humidity, wind speed)

The project performs data preprocessing, merging, and fuzzy matching to create a unified dataset, then trains a Random Forest model to predict AQI based on environmental factors.

## Project Structure

```
aqi-ml-predictor/
├── data/                  # Raw data files (not tracked in git)
│   ├── cpcb/             # CPCB AQI Excel files
│   ├── insat_aod/        # INSAT AOD H5 files
│   └── merra2/          # MERRA2 NetCDF files
├── notebooks/            # Jupyter notebooks for analysis
│   ├── 01_preprocessing.ipynb
│   ├── 02_merging.ipynb
│   ├── 03_Fuzz_merge.ipynb
│   └── 04_Training.ipynb
├── output/               # Processed data files (not tracked in git)
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## How to Use This Project - Step by Step Guide

Follow these detailed steps to set up and run the AQI ML Predictor project on your machine.

### Step 1: Prerequisites

Before starting, ensure you have the following installed:
- **Python 3.9 or higher** (check with `python --version`)
- **Git** (for cloning the repository)
- **Anaconda or Miniconda** (recommended) OR **Python venv** (alternative)

### Step 2: Clone the Repository

1. Open your terminal (Command Prompt on Windows, Terminal on Mac/Linux)
2. Navigate to the directory where you want to store the project:
   ```bash
   cd /path/to/your/projects
   ```
3. Clone the repository:
   ```bash
   git clone https://github.com/omsutar29/AQI-ML-Predictor.git
   ```
4. Navigate into the project directory:
   ```bash
   cd AQI-ML-Predictor
   ```

### Step 3: Set Up Python Environment

#### Option A: Using Conda (Recommended)

1. Create a new conda environment:
   ```bash
   conda create -n aqi-ml python=3.9
   ```
2. Activate the environment:
   ```bash
   conda activate aqi-ml
   ```
   (You should see `(aqi-ml)` in your terminal prompt)

#### Option B: Using Python venv

1. Create a virtual environment:
   ```bash
   # On Windows
   python -m venv venv
   
   # On Mac/Linux
   python3 -m venv venv
   ```
2. Activate the virtual environment:
   ```bash
   # On Windows
   venv\Scripts\activate
   
   # On Mac/Linux
   source venv/bin/activate
   ```
   (You should see `(venv)` in your terminal prompt)

### Step 4: Install Dependencies

1. Make sure your environment is activated (you should see the environment name in your prompt)
2. Upgrade pip (recommended):
   ```bash
   pip install --upgrade pip
   ```
3. Install all required packages:
   ```bash
   pip install -r requirements.txt
   ```
4. Wait for the installation to complete. This may take a few minutes.

### Step 5: Prepare Your Data

The raw data files are not included in this repository due to their large size. You need to obtain and organize the data:

1. **Create the data directory structure** (if it doesn't exist):
   ```bash
   # On Windows
   mkdir data\cpcb data\insat_aod data\merra2
   
   # On Mac/Linux
   mkdir -p data/cpcb data/insat_aod data/merra2
   ```

2. **Download and place your data files**:
   - **CPCB AQI Data**: Download Excel files (`.xlsx`) and place them in `data/cpcb/`
     - Example: `AQI_all_station2024_10_01T0_00_00Z.xlsx`
   - **INSAT AOD Data**: Download H5 files (`.h5`) and place them in `data/insat_aod/`
     - Example: `3SIMG_01OCT2024_0530_L2G_AOD_V01R00.h5`
   - **MERRA2 Data**: Download NetCDF files (`.nc4`) and place them in `data/merra2/`
     - Example: `MERRA2_400.inst1_2d_asm_Nx.20241001.nc4`

3. **Verify your data structure**:
   ```
   data/
   ├── cpcb/
   │   └── (your .xlsx files here)
   ├── insat_aod/
   │   └── (your .h5 files here)
   └── merra2/
       └── (your .nc4 files here)
   ```

   > **Note**: See `data/README.md` for detailed information on where to obtain these datasets.

### Step 6: Launch Jupyter Notebook

1. Make sure your environment is still activated
2. Navigate to the project root directory (if not already there):
   ```bash
   cd AQI-ML-Predictor
   ```
3. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
   This will open Jupyter in your default web browser.

### Step 7: Run the Notebooks in Order

**Important**: Run the notebooks sequentially as each depends on outputs from the previous one.

#### Notebook 1: Preprocessing (`01_preprocessing.ipynb`)

1. In Jupyter, navigate to the `notebooks/` folder
2. Open `01_preprocessing.ipynb`
3. **What it does**: 
   - Reads raw data from all three sources (CPCB, INSAT, MERRA2)
   - Cleans and preprocesses the data
   - Extracts relevant features
   - Saves cleaned data to the `output/` directory
4. **How to run**:
   - Click on the first cell
   - Press `Shift + Enter` to run the cell
   - Continue running cells sequentially, or use `Cell > Run All` from the menu
5. **Expected output**: 
   - Cleaned CSV files in the `output/` directory:
     - `cpcb_aqi_cleaned_with_coords.csv`
     - `insat_aod_cleaned_fixed.csv`
     - `merra2_cleaned_20241001_05010.csv`
     - `station_metadata.csv`

#### Notebook 2: Merging (`02_merging.ipynb`)

1. Open `02_merging.ipynb` in Jupyter
2. **What it does**:
   - Loads the cleaned data from Notebook 1
   - Merges CPCB, INSAT, and MERRA2 datasets
   - Aligns data by latitude, longitude, and time
   - Creates a combined dataset
3. **How to run**:
   - Run all cells sequentially
   - Check for any merge warnings or errors
4. **Expected output**: 
   - A merged dataset combining all three data sources

#### Notebook 3: Fuzzy Merge (`03_Fuzz_merge.ipynb`)

1. Open `03_Fuzz_merge.ipynb` in Jupyter
2. **What it does**:
   - Performs fuzzy matching to improve data alignment
   - Handles slight discrepancies in coordinates or timestamps
   - Creates a final master dataset with better matching
3. **How to run**:
   - Run all cells
   - Review the matching statistics
4. **Expected output**: 
   - `master_dataset_fuzzy_merged.csv` in the `notebooks/` directory

#### Notebook 4: Training (`04_Training.ipynb`)

1. Open `04_Training.ipynb` in Jupyter
2. **What it does**:
   - Loads the fuzzy-merged master dataset
   - Splits data into training and testing sets
   - Trains a Random Forest regression model
   - Generates visualizations:
     - Feature importance plot
     - AQI vs AOD scatter plot
     - Geographic AQI distribution map
     - Predicted vs Actual AQI comparison
3. **How to run**:
   - Run all cells sequentially
   - Review the model performance metrics
   - Check the generated visualizations
4. **Expected output**: 
   - Trained model
   - Visualization images (PNG files) in the `notebooks/` directory:
     - `enhanced_feature_importance.png`
     - `enhanced_aqi_vs_aod_scatter.png`
     - `enhanced_geo_aqi_bubble.png`
     - `enhanced_pred_vs_actual.png`

### Step 8: Review Results

After running all notebooks:

1. **Check the output directory** (`output/`) for processed CSV files
2. **Check the notebooks directory** for:
   - The master dataset CSV file
   - Generated visualization images
3. **Review the model performance** in Notebook 4:
   - Feature importance scores
   - Prediction accuracy metrics
   - Visualization plots

### Troubleshooting Common Issues

**Issue**: "ModuleNotFoundError" when running notebooks
- **Solution**: Make sure your environment is activated and all dependencies are installed (`pip install -r requirements.txt`)

**Issue**: "FileNotFoundError" for data files
- **Solution**: Verify that your data files are in the correct directories (`data/cpcb/`, `data/insat_aod/`, `data/merra2/`)

**Issue**: Jupyter Notebook not opening
- **Solution**: Try `jupyter lab` instead, or check if Jupyter is installed: `pip install jupyter`

**Issue**: Memory errors when processing large datasets
- **Solution**: Process data in smaller batches or increase your system's available memory

**Issue**: Path errors in notebooks
- **Solution**: Make sure you're running notebooks from the `notebooks/` directory, or adjust the relative paths in the code

### Next Steps

Once you've successfully run the project:

1. **Experiment with different models**: Try other ML algorithms (XGBoost, Neural Networks, etc.)
2. **Tune hyperparameters**: Optimize the Random Forest model parameters
3. **Add more features**: Include additional meteorological or satellite data
4. **Deploy the model**: Create a web application or API to serve predictions
5. **Extend the analysis**: Add time series forecasting or spatial analysis

### Getting Help

If you encounter issues:
1. Check the error messages carefully
2. Verify all prerequisites are installed
3. Ensure data files are in the correct format and location
4. Review the notebook outputs for any warnings
5. Check the `data/README.md` for data source information

## Features

- Data preprocessing and cleaning
- Multi-source data integration
- Fuzzy matching for spatial-temporal alignment
- Random Forest regression for AQI prediction
- Feature importance analysis
- Visualization of AQI patterns and model performance

## Technologies

- Python 3.9+
- Pandas (data manipulation)
- NumPy (numerical computing)
- Matplotlib & Seaborn (visualization)
- Scikit-learn (machine learning)
- H5py (HDF5 file handling)
- NetCDF4 (NetCDF file handling)
- Jupyter Notebooks

## Results

The project generates:
- Cleaned and merged datasets
- Feature importance plots
- AQI vs AOD scatter plots
- Geographic AQI distribution maps
- Model performance visualizations

## Acknowledgments

- CPCB for AQI data
- ISRO for INSAT satellite data
- NASA for MERRA2 reanalysis data

