# Welcome to Classically Punk
***

## Task
The goal of this project is to automatically classify music into different genres using machine learning. Audio files contain complex sound signals, and the challenge is to transform these signals into numerical features that a machine learning model can understand.

The main difficulty lies in extracting meaningful audio features from raw sound files and using those features to train a model that can accurately predict the genre of a given music snippet.

## Description
This project builds a music genre classification system using Python. Audio files from the dataset are processed to extract important sound features such as spectral centroid, spectral bandwidth, zero crossing rate, chroma features, and MFCCs.

After feature extraction, the dataset is cleaned and prepared for machine learning. The features are scaled and the genre labels are encoded into numerical values. The data is then split into training and testing sets.

A multi-variable Linear Regression model is trained using the training data, and the model is evaluated using metrics such as Mean Squared Error (MSE) and R² Score to measure prediction performance.

The project follows the typical data science workflow:
- Data collection and cleaning
- Data exploration
- Data visualization
- Machine learning model training
- Model evaluation and communication of results

## Installation
To run this project locally, you need Python installed along with the required libraries.

1. Clone the repository:

2. Navigate into the project folder:

3. Install the required Python libraries:

4. Download the GTZAN Music Genre Dataset and place the `genres` folder inside the project directory.

## Usage
1. Launch Jupyter Notebook:
```
jupyter notebook
```

2. Open the notebook file:
```
music_genre_classification.ipynb
```

3. Run all the cells in the notebook to:
- Load the dataset
- Extract audio features
- Explore and visualize the data
- Train the machine learning model
- Evaluate the model performance

The notebook will output predictions and evaluation metrics showing how well the model classifies music genres.
```

### The Core Team


<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
