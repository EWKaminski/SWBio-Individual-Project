# Exploring Lake Chlorophyll in Northern Wisconsin Lakes

## Data Source

Data from **North Temperate Lakes Long-Term Ecological Research** https://portal.edirepository.org/nis/mapbrowse?packageid=knb-lter-ntl.35.33

# Abbreviations in Data 

### Variables

| Abbreviation | Lake |
|--------------|------|
| AL | Allequash Lake |
| BM | Big Muskellunge Lake |
| CB | Crystal Bog |
| CR | Crystal Lake |
| SP | Sparkling Lake |
| TB | Trout Bog |
| TR | Trout Lake |

| Abbreviation | Meaning                   |
| ------------ | ------------------------- |
| chlor      | Chlorophyll concentration |
| phaeo      | Phaeophytin concentration |
| depth      | Sampling depth (m)        |
| year4     | Sampling year (4 digit)   |
| daynum     | Day of year of sampling   |
| lakeid     | Lake identity             |

# What The Code Does #

1) The beginning of the code loads in the data designed to be in the same directory as the jupyterlab book script and filters it
2) The data is explored visually through series of plots 
3) Random Forest Machine Learning is applied to find best predictors of Chlorophyll

Code is annotated to guide the reader through it and with basic result intrepretations and justifications 

# What is in the Repository #

Python Code intended for JupyterLab Notebook: IndividualProjectCode_ab26554_2998068.ipynb <br>
Data for the code: ntl35_v6.csv <br>

## Limitations ##

The variables are highly confouded and its hard to get a full story with just the limited number of variables

## Dependencies

pandas <br>
numpy <br>
matplotlib.pyplot <br>
seaborn<br> 
sklearn.model_selection - train_test_split, cross_val_score <br>
sklearn.tree - DecisionTreeRegressor <br>
sklearn.ensemble - RandomForestRegressor <br>
sklearn.metrics - mean_absolute_error, r2_score <br>

Install the required dependencies using pip:

pip install pandas numpy matplotlib seaborn scikit-learn



