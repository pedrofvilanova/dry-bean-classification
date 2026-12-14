# :leaves: Classification of seven dry bean varieties using image-derived data 

Dry bean is one of the most important crops in the world and it has a wide genetic variability. Therefore, the correct classification of varieties is of unparalled importance for marketing and production. Koklu & Özkan (2020) developed a computer vision system to acquire features of seven different varieties in order to obtain an uniform seed classification. As part of the requirements for completion of the SWBio DTP (University of Bristol): Data Science and Machine Learning for the Biosciences (2026) taught module, data from Koklu & Özkan (2020) (doi:10.24432/C50S4B) were collected and used in a machine learning classification pipeline using Python described in this repository. 

## :dart: Motivation and Goals

Because seeds of dry bean are often mixed, and varieties differ in value, producers have a need to sort the seeds. Koklu and Özkan (2020) photographed 13,611 seeds of dry bean. Using the features extracted from these images of seven different dry bean varieties through a computer vision system, is it possible to correctly classify these varieties using machine learning models?

The dataset contains 13,611 observations of seven varieties grown in Turkey: Barbunya, Bombay, Cali, Dermason, Horoz, Seker and Sira. The researchers extracted 16 features from each of the images, 12 of them describe size, and 4 describe shape. Therefore, in this project, there are 16 "X" variables and one "Y" variable, which is the depicted in "Class" column, i.e, the dry bean variety. 

The project in this repository asks:

1. How well can the 16 measurements classify a dry bean to its correct variety?
2. Which of the measurements carry the most information and are decisive for classification?
3. Which varieties are confused with eacher and if so, why?

## :page_facing_up: Repository contents

``dry_bean_analysis.ipynb``: the annotated analysis notebook (steps 1 to 5)

``Dry_Bean_Dataset.xlsx``: the dataset (13,611 beans, 16 measurements plus the variety)

``figure_*.png``: the figures the notebook saves.

``workflow.jpg``: flowchart of the analysis created with Lucidchart (https://lucid.co/lucidchart).

``LICENSE``: MIT licence for the code.

``README.md``: this file.

## :warning: Requirements

1. Python 3
2. pandas, numpy, matplotlib, seaborn, scikit-learn, and openpyxl (pandas needs openpyxl to read .xlsx files)

The current code was tested in Google Colab (December 2026) with:

1. Python 3.13.18
2. pandas 2.2.3
3. numpy 2.4.6
4. matplotlib 3.10.0
5. seaborn 0.13.2
6. sklearn 1.6.1
7. openpyxl 3.1.5

In order to install these packages on a personal computer:

```
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl notebook
```

## :bar_chart: Data

Data analyzed in this repository come from UCI Machine Learning Repository: Dry Bean dataset, doi:10.24432/C50S4B, licensed under CC BY 4.0. The dataset was downloaded from Kaggle and can be publicly accessed [here](https://www.kaggle.com/datasets/muratkokludataset/dry-bean-dataset). Data is in spreadsheet format named ``Dry_Bean_Dataset.xlsx``.

## :running: Running the code 

1. Option 1: Google Colab
   
In Google Drive, create a folder called ``Dry_Bean_Project`` inside the My Drive folder. Put both ``dry_bean_analysis.ipynb``and ``Dry_Bean_Dataset.xlsx``in the same folder. Lastely, open the notebook using Colab and run the cells. A message will prompt to access Google Drive, the access must be allowed.

2. Option 2: Jupyter (recommended)
   
You can set a jupyter notebook by cloning this repository, installing the packages and running the code, as follows:

```
git clone https://github.com/pedrofvilanova/dry-bean-classification.git
cd dry-bean-classification
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl notebook
jupyter notebook dry_bean_analysis.ipynb
```

## Analysis steps

A complete workflow of the analysis can be seen below:

<img src="workflow.jpg" alt="Workflow of the analysis" width="500">

## References

1. Koklu, M. and Özkan, I. A. (2020). Multiclass classification of dry beans using computer vision and machine learning techniques. Computers and Electronics in Agriculture, 174, 105507. doi:10.1016/j.compag.2020.105507

2. Dry Bean [Dataset] (2020). UCI Machine Learning Repository. doi:10.24432/C50S4B
