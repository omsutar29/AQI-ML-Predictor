# Data Directory

This directory contains raw data files for the Air Pollution Project. Due to file size limitations, the actual data files are not tracked in git.

## Data Sources

### CPCB AQI Data (`cpcb/`)
- **Format**: Excel files (`.xlsx`)
- **Source**: Central Pollution Control Board (CPCB)
- **Content**: Air Quality Index measurements from monitoring stations
- **Naming Convention**: `AQI_all_stationYYYY_MM_DDTHH_MM_SSZ.xlsx`

### INSAT AOD Data (`insat_aod/`)
- **Format**: HDF5 files (`.h5`)
- **Source**: ISRO INSAT-3D satellite
- **Content**: Aerosol Optical Depth (AOD) measurements
- **Naming Convention**: `3SIMG_DDMMMYYYY_HHMM_L2G_AOD_V01R00.h5`
- **Structure**: Contains AOD arrays with latitude/longitude coordinates

### MERRA2 Data (`merra2/`)
- **Format**: NetCDF4 files (`.nc4`)
- **Source**: NASA MERRA-2 reanalysis dataset
- **Content**: Meteorological data (temperature, humidity, wind speed)
- **Naming Convention**: `MERRA2_400.inst1_2d_asm_Nx.YYYYMMDD.nc4`

## How to Obtain Data

### CPCB AQI Data
1. Visit the CPCB website or data portal
2. Download AQI data for your desired date range
3. Place the Excel files in `data/cpcb/`

### INSAT AOD Data
1. Access ISRO's data portal or satellite data archives
2. Download INSAT-3D AOD Level 2G products
3. Place the H5 files in `data/insat_aod/`

### MERRA2 Data
1. Visit NASA's GES DISC (Goddard Earth Sciences Data and Information Services Center)
2. Navigate to MERRA-2 dataset
3. Download `inst1_2d_asm_Nx` (instantaneous 2D atmospheric diagnostics) files
4. Place the NetCDF4 files in `data/merra2/`

## Data Requirements

To run the notebooks successfully, ensure you have:
- At least one day of data from each source
- Matching date ranges across all three datasets
- Proper file naming conventions as shown above

## Notes

- Data files are typically large (several MB to GB)
- Ensure sufficient disk space before downloading
- Some data sources may require registration or API access
- Data processing may take time depending on file sizes

