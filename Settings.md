## Import
![2024-06-03 11_42_59-Chanalyze - Ion Channel Kinetic Analyzer](https://github.com/christianhermann/chAnalyze/assets/89738195/328a8f2e-db26-4e9b-8a70-4024a5f0a63d)

* File specifications
    * File Seperator: Specify how the data is seperated in the .asc file.
    * First Column Name: Select the name of the first column in the .asc file.
* Current specifications
    * Current: Which currents are stored in the .asc file, which currents are to be anaylized.
    * Columns: Select the index of the column where the current values are stored.
    * Column Time: Select the index of the column where the time values are stored.

## Manipulation
![2024-06-03 11_43_19-Chanalyze - Ion Channel Kinetic Analyzer](https://github.com/christianhermann/chAnalyze/assets/89738195/0069e0f4-7b28-4858-b71d-a4e1501c3bd1)
* Smoothing Algorithm
    * Smoothing Spline: Fits a smoothing spline to the data, allowing for flexible, non-linear fits with automatic selection of the smoothing parameter.
    * Gaussian: Applies Gaussian smoothing using a Gaussian kernel to produce a smooth estimate of the data.
    * Gaussian Kernel: Performs kernel smoothing using a kernel function to create a smoothed estimate of the relationship between variables.
    * LOESS: Fits a local polynomial regression to the data, providing a smooth curve that can handle complex, non-linear relationships.
    * LOWESS: Similar to loess, performs locally weighted regression to smooth data points.
    * Fourier: Uses the Fast Fourier Transform to smooth data by transforming it to the frequency domain, filtering, and then transforming it back to the time domain.
* Up/Downsampling
    * Factor Upsampling: Increasing the resolution of the dataset by adding new data points through interpolation to create a smoother or more detailed representation but at the cost of larger data and slower calculations
    * Factor Downsampling: Reducing the resolution of the dataset by removing data points to reduce computational load, while retaining the overall structure and important information.
    * Type: Select if upsampling and downsampling will be used.
* Kinetic Stacking
    * Stackpoint: At which value will the data be stacked on top of each other. (If set to 10, all kinetics will be stacked at the first time the normalized smoothed current is 10)
    * Stacktime: At which time will the stacking occur. (If set to 1, the stacked kinetics will be shiften so that the stackpoint will occur at 1 second)
    * Time Until Stacking: A correction value (for time-to statistic) representing the time from the start of activation to the stackpoint. 
    * Duration Photoswitch: A correction value (for time-to statistic) representing the time where a pharmacon stays in the active form.    
* Norming
    * Norm data between: Determines between which values the kinetics are normalized
## Other
![2024-06-03 11_43_36-Chanalyze - Ion Channel Kinetic Analyzer](https://github.com/christianhermann/chAnalyze/assets/89738195/2701e57d-1d64-40af-a595-d27c6995e8be)

* Kinetic has: Select if the calculation takes into account that the kinetic has no in/deactivation
* Kinetic is: Select if the calculation takes into account that there is a very sharp and steep peak which normalliy would not get recognized due to the smoothing 