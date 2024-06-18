![Diagramm Chanalyze drawio](https://github.com/christianhermann/chAnalyze/assets/89738195/887b95f8-dd5e-45d9-a7d5-20dd74695e8f)

## Preparation

HEKA EPC10 Patchmaster current time notebook data need to be exported as _.asc_ files.

## Internal Workflow


1. Data is being imported
2. A smoothed copy of the data is created to minimize the influence of noise.
3. The smoothed data is normalized between the lowest and highest values. The index of these points is stored.
4. The normalized smoothed data are stacked on top of each other at a specified point of the first activation. The index of these points is stored.
5. Using the information from 3., the original data is normalized.
6. Using the information from 4., the normalized original data is stacked.
7. A median is calculated from the stacked data.
8. Various "time to" values are calculated.