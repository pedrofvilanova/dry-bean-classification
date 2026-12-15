# :leaves: Classification of seven dry bean varieties using image-derived data 

Dry bean is one of the most important crops in the world and it has a wide genetic variability. Therefore, the correct classification of varieties is of unparalled importance for marketing and production. Koklu & Özkan (2020) developed a computer vision system to acquire features of seven different varieties in order to obtain an uniform seed classification. As part of the requirements for completion of the SWBio DTP (University of Bristol): Data Science and Machine Learning for the Biosciences (2026) taught module, data from Koklu & Özkan (2020) (doi:10.24432/C50S4B) were collected and used in a machine learning classification pipeline using Python described in this repository. 

## :dart: Motivation and Goals

Because seeds of dry bean are often mixed, and varieties differ in value, producers have a need to sort the seeds. Koklu and Özkan (2020) photographed 13,611 seeds of dry bean. Using the features extracted from these images of seven different dry bean varieties through a computer vision system, is it possible to correctly classify these varieties using machine learning models?

The dataset contains 13,611 observations of seven varieties grown in Turkey: Barbunya, Bombay, Cali, Dermason, Horoz, Seker and Sira. The researchers extracted 16 features from each of the images describing size and shape. Therefore, in this project, there are 16 "X" variables and one "Y" variable, which is the depicted in "Class" column, i.e, the dry bean variety. 

The project in this repository asks:

1. How well can the 16 measurements classify a dry bean to its correct variety?
2. Which of the measurements carry the most information and are decisive for classification?
3. Which varieties are confused with each other?
4. How close does the accuracy of a decision tree, random forest and/or logistic regression come to the accuracy of a Support Vector Machine (SVM) modeled by the original authors?

## :page_facing_up: Repository contents

The repository contents and the structure of directories is depicted below:

```text
dry-bean-classification/
├── README.md                          
├── LICENSE                            
├── requirements.txt                   
├── dry_bean_analysis.ipynb    
├── Dry_Bean_Dataset.xlsx              
├── workflow.jpg                
└── output/                           
    ├── figure_1_beans_per_variety.png
    ├── figure_2_size_and_shape.png
    ├── figure_3_distributions.png
    ├── figure_4_pairplot.png
    ├── figure_5_correlations.png
    ├── figure_6_pca.png
    ├── figure_tree_depth.png
    ├── figure_decision_tree.png
    ├── figure_model_comparison.png
    ├── figure_confusion_matrix.png
    └── figure_feature_importance.png
```

``dry_bean_analysis.ipynb``: the annotated analysis notebook (steps 1 to 5)

``Dry_Bean_Dataset.xlsx``: the dataset (13,611 beans, 16 measurements plus the variety)

``figure_*.png``: the figures the notebook saves.

``workflow.jpg``: flowchart of the analysis created with Lucidchart (https://lucid.co/lucidchart).

``LICENSE``: MIT licence for the code.

``README.md``: this file.

``requirements.txt``: file containing required packages and their versions to be installed.

## :warning: Requirements

1. Python 3.11 or newer
2. pandas, numpy, matplotlib, seaborn, scikit-learn, and openpyxl (pandas needs openpyxl to read .xlsx files)

The current code was tested in Google Colab (December 2026) with:

1. Python 3.13.18 
2. pandas 2.2.3
3. numpy 2.4.6
4. matplotlib 3.10.0
5. seaborn 0.13.2
6. scikit-learn 1.6.1
7. openpyxl 3.1.5

In order to install these packages on a personal computer:

```
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl notebook
```

or alternatively use the ``requirements.txt`` to install packages with correct versions:


```
pip install -r requirements.txt
```


## :bar_chart: Data

Data analyzed in this repository come from UCI Machine Learning Repository: Dry Bean dataset, doi:10.24432/C50S4B, licensed under CC BY 4.0. The dataset was downloaded from Kaggle and can be publicly accessed [here](https://www.kaggle.com/datasets/muratkokludataset/dry-bean-dataset). Data is in spreadsheet format named ``Dry_Bean_Dataset.xlsx``.

## :running: Running the code 

**1. Option 1: Google Colab**
   
In Google Drive, create a folder called ``Dry_Bean_Project`` inside the My Drive folder. Put both ``dry_bean_analysis.ipynb``and ``Dry_Bean_Dataset.xlsx``in the same folder. Lastely, open the notebook using Colab and run the cells. A message will prompt to access Google Drive, the access must be allowed.

**2. Option 2: Jupyter (recommended)**
   
You can set a jupyter notebook by cloning this repository, installing the packages and running the code, as follows:

```
git clone https://github.com/pedrofvilanova/dry-bean-classification.git
cd dry-bean-classification
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl notebook
jupyter notebook dry_bean_analysis.ipynb
```

## :computer: Analysis steps

A complete workflow of the analysis can be seen below:

<p align="center">
<img src="workflow.jpg" alt="Workflow of the analysis" width="500">
</p>


1. The first step of the analysis is loading the dataset and checking it. The code reads the data, checks if there are missing values, removes duplicated rows and fix a misspelling in a column name.
2. After loading and checking comes exploration. The code count beans per variety, compares size and shape between varities using box plots, histograms and a pair plot.
3. Analysis of the measurements. A correlation heatmap and a Principal Component Analysis (PCA) are generated to provide information on how much information the 16 measurements share.
4. Modelling. The dataset is splited in 80/20 training and test sets, stratified by the variety type. Then, decision trees are fitted with increasing depths, a random forest containing 300 trees and, finally, a logistic regression using standardised measurements. Each model is checked using 5-fold cross-validation.
5. The end of the code explores the confusion matrix and features importance to demonstrate what measurements matter the most. 

## :file_folder: Expected output

After running the pipeline, you should have:
1. Cleaned data: 13,543 beans after removing duplicates in the dataaset.
2. The pipeline described here uses 10,834 beans for training and 2,709 for testing.
3. For the models, it is assumed a baseline accuracy of 26.2% (which means always guessing the Dermason variety).

The model summary containing the test accuracy and a 5-fold cross-validation (including mean and standard deviation) should be close to the results below (obtained in a run during December 2026):

```
Decision tree, 3 levels: 77.0% test
Decision tree, no depth limit: 89.7% test; cross-validation 89.5 ± 0.7%
Random forest: 92.0% test; cross-validation 92.6 ± 0.2%
Logistic regression: 91.9% test; cross-validation 92.4 ± 0.2%
```

By the end of the pipeline, the follow files below must have been generated:

``figure_1_beans_per_variety.png``: number of beans per variety.

``figure_2_size_and_shape.png``: size, elongation, roundness and compactness by variety

``figure_3_distributions.png``: histograms of all 16 measurements (variables).

``figure_4_pairplot.png``: pairwise scatter plots of four measurements, coloured by variety.

``figure_5_correlations.png``: correlations between the 16 measurements.

``figure_6_pca.png``: variance explained by each principal component, and beans plotted on the first two components.

``figure_tree_depth.png``: training and test accuracy against tree depth.

``figure_decision_tree.png``: the 3-level decision tree.

``figure_model_comparison.png``: test accuracy of each model against the baseline and the published support vector machine (93.13%).

``figure_confusion_matrix.png``: random forest predictions as a percentage of each true variety.

``figure_feature_importance.png``: random forest importance of each measurement.

## :balance_scale: Licence

The presented code is under the MIT licence, the dataset is not included in that licence, which remains as CC BY 4.0 according to the authors. In case of reusing the dataset, Koklu and Özkan (2020) should be cited.

## :book: References

1. Koklu, M. and Özkan, I. A. (2020). Multiclass classification of dry beans using computer vision and machine learning techniques. Computers and Electronics in Agriculture, 174, 105507. doi:10.1016/j.compag.2020.105507

2. Dry Bean [Dataset](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset) (2020). UCI Machine Learning Repository. doi:10.24432/C50S4B

## :fountain_pen: Author 

Pedro Fernando Vilanova Ferreira, SWBio DTP, University of Exeter.

The code follows the Bristol training course materials (Data Analysis in Python).
