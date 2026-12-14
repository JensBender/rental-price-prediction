<!-- anchor tag for back-to-top links -->
<a name="readme-top"></a>

<!-- HEADER IMAGE  -->
<img src="images/header_image.png">

<!-- SHORT SUMMARY  -->
Built a rental price prediction model by scraping property listings and engineering location-based features via the Google Maps API. Evaluated multiple ML models and deployed the top-performing XGBoost model (RMSE=995, R²=0.90) as a web application.

---

<!-- TABLE OF CONTENTS -->
## Table of Contents
<ol>
  <li>
    <a href="#summary">Summary</a>
  </li>
  <li>
    <a href="#motivation">Motivation</a>
  </li>
  <li>
    <a href="#data-collection">Data Collection</a>
  </li>
  <li>
    <a href="#exploratory-data-analysis">Exploratory Data Analysis</a>
  </li>
  <li>
    <a href="#data-preprocessing">Data Preprocessing</a>
  </li>
  <li>
    <a href="#model-training">Model Training</a>
    <ul>
      <li><a href="#baseline-models">Baseline Models</a></li>
      <li><a href="#hyperparameter-tuning">Hyperparameter Tuning</a></li>
      <li><a href="#model-selection">Model Selection</a></li>
    </ul>
  </li>
  <li>
    <a href="#model-deployment">Model Deployment</a>
  </li>
  <li>
    <a href="#limitations-and-future-work">Limitations and Future Work</a>
  </li>
  <li>
    <a href="#getting-started">Getting Started</a>
    <ul>
      <li><a href="#prerequisites">Prerequisites</a></li>
    </ul>
  </li>
  <li>
    <a href="#appendix">Appendix</a>
    <ul>
      <li><a href="#random-forest-hyperparameter-tuning">Random Forest: Hyperparameter Tuning</a></li>
      <li><a href="#xgboost-hyperparameter-tuning">XGBoost: Hyperparameter Tuning</a></li>
    </ul>
  </li>
</ol>


<!-- SUMMARY -->
## Summary
+ **Motivation**: Estimate monthly rents for Singapore rental listings with machine learning, so renters can compare an asking price with an estimate.
+ **Data Collection**: Scraped 1680 property listings from an online property portal, including information on price, size, address, bedrooms, bathrooms and more.
+ **Exploratory Data Analysis**: Visualized property locations on an interactive map, generated a word cloud of property agent descriptions to find features worth extracting, and examined descriptive statistics, distributions, and correlations.  
+ **Data Preprocessing**: Handled missing address data and engineered location-related features using the Google Maps API, extracted property features from agent descriptions, and excluded high-end listings (the top 12% of rents) from the model's scope.
+ **Model Training**: Trained five machine learning models with baseline configurations, selected an XGBoost regression model with optimized hyperparameters, and achieved a test dataset performance with an RMSE of 995, a MAPE of 0.13, and an R² of 0.90.
+ **Model Deployment**: Created a web application for serving the XGBoost model using the Flask framework. Containerized this application using Docker and deployed the Docker container on render.com.

<br>

🛠️ **Built With**  
[![Python][Python-badge]][Python-url]
[![NumPy][NumPy-badge]][NumPy-url]
[![Pandas][Pandas-badge]][Pandas-url]
[![Matplotlib][Matplotlib-badge]][Matplotlib-url]<br>
[![scikit-learn][scikit-learn-badge]][scikit-learn-url]
[![XGBoost][XGBoost-badge]][XGBoost-url]
[![Flask][Flask-badge]][Flask-url]
[![Docker][Docker-badge]][Docker-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- MOTIVATION -->
## Motivation
+ **Problem**: Rents in Singapore are among the highest in the world. Without a reference price, renters find it hard to tell whether a listing is fairly priced or overpriced.
+ **Project Goal**: Estimate the monthly rent of a Singapore property from its listing details. Renters can compare a listing's asking price with the estimate: an asking price well above the estimate is a sign that the property may be overpriced and worth a closer look.

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- DATA COLLECTION -->
## Data Collection
+ Scraped 1680 property listings in Singapore from an online property portal using cloudscraper and Beautiful Soup.
+ Collected information on property name, price, address, size, bedrooms, bathrooms, property type, furnishing, built year, distance to MRT, and agent description.

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- EXPLORATY DATA ANALYSIS -->
## Exploratory Data Analysis
Visualized property locations on an interactive map of Singapore ([link here](https://jensbender.github.io/rental-price-prediction/map.html)) using Python's Folium library.   
<img src="images/map.png" alt="Property map" width="80%">  

Used a word cloud of property agent descriptions to choose which features to extract.
<img src="images/wordcloud.png" alt="Word cloud" width="80%">

Explored descriptive statistics, distributions and correlations. 
<img src="images/correlation_heatmap.png" alt="Correlation heatmap" width="70%">

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- DATA PREPROCESSING -->
## Data Preprocessing
+ **Data Enrichment**: Used the Google Maps API to fill in missing addresses based on property names.
+ **Feature Engineering**: Used the Google Maps API to obtain (a) latitude and longitude based on the address, (b) distance to the central business district, (c) distance to the closest school, and (d) average rating of nearby restaurants.
+ **Feature Extraction**: Extracted property features (e.g., high floor, new, renovated) from property agent descriptions.
+ **Model Scope**: Excluded high-end listings, defined as rents above S$15,400 per month (1.5 times the interquartile range above the third quartile of the training data; 12.3% of listings). These listings spread over a wide range of rents, up to S$300,000 per month, and are too few in 1,680 listings for the model to learn them. The model, its test metrics, and the web app therefore cover listings up to S$15,400 per month.

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- MODEL TRAINING -->
## Model Training

### Baseline Models 
Implemented five machine learning models with baseline parameter configurations and evaluated model performance on the validation data based on root mean squared error (RMSE), mean absolute percentage error (MAPE), and R-squared (R²).

| Model                  | RMSE  | MAPE | R²             |
|------------------------|-------|------|----------------|
| Linear Regression      | 1369  | 0.21 | 0.83           |
| Support Vector Machine | 2087  | 0.33 | 0.60           |
| Neural Network         | 1370  | 0.19 | 0.83           |
| Random Forest          | 1110  | 0.15 | 0.89           |
| XGBoost                | 1151  | 0.15 | 0.88           |

### Hyperparameter Tuning
+ Identified random forest and XGBoost as the top two performers for hyperparameter tuning.
+ Employed grid search with 5-fold cross-validation to find the best hyperparameter combinations.
  + Random Forest Hyperparameter Tuning: [See details](#random-forest-hyperparameter-tuning)
  + XGBoost Hyperparameter Tuning: [See details](#xgboost-hyperparameter-tuning)

### Model Selection
+ Selected the model that demonstrated the best performance on the validation data. The chosen model was an **XGBoost** regression model with the following hyperparameters: 
  + n_estimators=300
  + max_depth=4
  + subsample=0.8
  + colsample_bytree=0.8
  + learning_rate=0.1
  + min_child_weight=3
  + gamma=0
+ Hyperparameter tuning improved the XGBoost model compared to its baseline configuration, resulting in the following performance metrics: 

  | Data                      | RMSE  | MAPE | R²   |
  |---------------------------|-------|------|------|
  | Training                  | 279   | 0.05 | 0.99 |
  | Validation                | 1040  | 0.14 | 0.90 |
  | Test                      | 995   | 0.13 | 0.90 |

+ The **feature importance plot** shows the top ten predictors. Property size was the most important, followed by three features obtained through the Google Maps API: distance to the central business district, average rating of nearby restaurants, and distance to the closest school.  
![Feature importance](images/feature_importance.png)

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- MODEL DEPLOYMENT -->
## Model Deployment
Integrated the XGBoost model into a web application using Flask, HTML, and CSS. Users can enter property listing details and receive an estimate of the monthly rental price. Containerized the application with Docker, pushed the image to Docker Hub, and deployed it on render.com.

<img src="images/deployment_web_app.gif" alt="Model deployment web app" width="50%">


<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- LIMITATIONS AND FUTURE WORK -->
## Limitations and Future Work
+ **High-end listings**: The web app cannot exclude high-end listings, because their rent is what it predicts. Tree-based models such as XGBoost cannot predict rents far above the highest rent in their training data, so estimates for high-end properties will be too low. A next step would be to model the full price range, for example with a log-transformed rent and error metrics less dominated by extreme rents than RMSE and R², such as MAE or MAPE.
+ **Outlier comparison**: The three outlier handling methods (none, 3 standard deviations, 1.5 interquartile ranges) were compared on differently filtered validation sets, so their scores are not directly comparable. A next step would be to compare all methods on the same validation set.
+ **Data**: The model is based on a single scrape of 1,680 listings from 2023 and reflects the rental market at that time. A next step would be to scrape current listings and retrain.

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- GETTING STARTED -->
## Getting Started

### Prerequisites
This is a list of the Python packages you need.  
+ Data Collection
  + Cloudscraper
  + Beautiful Soup
  + lxml
  + Pandas
+ Data Preprocessing
  + NumPy
  + Pandas
  + Matplotlib
  + Seaborn
  + Requests
  + Dotenv
+ Model Training
  + NumPy
  + Pandas
  + Matplotlib
  + Scikit-learn
  + XGBoost
  + Pickle
+ Model Deployment  
  + Flask
  + WTForms
  + Requests
  + Dotenv
  + NumPy
  + Pandas
  + Scikit-learn
  + XGBoost
  + Pickle
 
<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- APPENDIX -->
## Appendix
### Random Forest: Hyperparameter Tuning
| Hyperparameter | Explanation  | Values |
|----------------|--------------|--------|
| n_estimators   | Number of decision trees in the forest                | [200, 300, 400, 500] |
| max_depth      | Maximum depth of each decision tree            | [20, 30, 40, 50] 
| max_features   | Maximum number of features considered when splitting a node | [0.33, 0.5, 0.66, 1] |

### XGBoost: Hyperparameter Tuning
| Hyperparameter   | Explanation                                    | Values                   |
|------------------|------------------------------------------------|--------------------------| 
| n_estimators     | Number of trees                                | [100, 200, 300, 400, 500] |
| max_depth        | Maximum depth of each tree                     | [3, 4, 5] 
| subsample        | Fraction of samples used for fitting each tree | [0.8, 0.9, 1.0] |
| colsample_bytree | Fraction of features used for fitting each tree| [0.8, 0.9, 1.0] |
| learning_rate    | Rate at which the model adapts during training             | [0.01, 0.1] |
| min_child_weight | Minimum sum of instance weight (hessian) needed in a child | [1, 2, 3] |
| gamma            | Minimum loss reduction required when splitting a node      | [0, 0.1, 0.2] |

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- MARKDOWN LINKS -->
[Python-badge]: https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54
[Python-url]: https://www.python.org/
[NumPy-badge]: https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white
[NumPy-url]: https://numpy.org/
[Pandas-badge]: https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white
[Pandas-url]: https://pandas.pydata.org/
[Matplotlib-badge]: https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black
[Matplotlib-url]: https://matplotlib.org/
[scikit-learn-badge]: https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white
[scikit-learn-url]: https://scikit-learn.org/stable/
[XGBoost-badge]: https://img.shields.io/badge/XGBoost-0068C7?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACoAAAAqCAYAAADFw8lbAAAACXBIWXMAAAsTAAALEwEAmpwYAAAEM0lEQVRYw+1YaUhUURTWmiZbbbGFfgSFLZARFITRYtFCIdFCFlESQQX9aYHoRwsGCQWBVBCtf5LCaLESTWkxzSwlC8KK9iKhjTZatNXXd+C7cHq8mXkz82b6Mxc+Zt659573vXPPPefcm5SUaIkW+2ZZVndgLrAXqAGeAz+BT8AH4DZQCKwGOv0PguOBMuvf9h14AFQC14FbwEfVvyaeBAcDperlLfwViyYHmJPBMYXxIrkC+MaXngNGAX2Au5TlBZkrlr0da4JtgN0k8waYaesPSRbym8DrWBO9RhLysr4BxgQlC1kt8DmWJDfy5U1AlxBjA5JlRGiOFckcoBV4CvR2OceRLP4/Ap54Qaqn+B6wGTgI1AF/gPey0znGDywFjgMXgSPAPPHhYGTp4z+A6kjJteWLzgO/Lee2mGMHAHeUvFX9vwKkBSG7j797IiE5FbhHBWK5BiAfmC1LRCLLObYTA7nIDgDpgI/x8TR11DhYth9wX33QnHAItpcvUwRl+Qaxrx1wiX1b1Jx1lO0MoNOQnefQ108lhe5uSXZlerNowQzVlwwcZt8xnWVoLfmo1AB6hwfKPJCNZl+pW5J+Za2j8mzrz1P+1t7WJ67QFES3jx9S6dBXQb1j3RI9yAnH7TkZzwvof4+BXg5z64FfQIcAugeZlbDJZ1Fe4pZktsosHW1941j1vDNhyGH+Fs7fFMIIS2y++Rb4avaAG6IXVRlWzRdnAcNIsCXY0qCvB/CSdeYmY1nxWdlgXI1G2YyUd2GJJ21ZODt9KEPPVb7MssXDhS50jCRZi27QRL+0GIIGqsTxgvJd0WSgzsB0FVKk7Qijms9jUSwbrApYa9yJvvqQOq/b42qkhA1Rk22KotQ3gz7ZqmNwtCR70F/raaX3JHsoQn2LOF/S8CIvq6JcKpYD10Ra4QtlBWHoSaYrmLxf4XX5tp6Kc7gRpLIZw/Al7bzLBFLI8c9N8eE10UlU/Iy/+XxxudpgBSFcp4rjqvnB0jZ4TVSW7CyVy5KnAWf4fEFZ9pDD3HRWUhYtKkXONj7P8JJgqqqiTAlm4mMJLZupfLZIzc/k4U58crtJxfwwic/dvCCZwguDZnNjQVJ1JPSKwXorfdZS0aCABXYz+3KV3iEkXuEFST/P4dJOOJR+DcoNLBYn0+gS91UGE+ITbPOL2D/bC6JTqKyYxbGf+T5TWfuR2mDzgVWMs7pl2PSOYBpt9CoL+XhX5CPJEocqXo4bp2zEfjCDmSyWZVuJe7T0ZK93u1/t7nOmQJb8r8aMlcssKVTEZymbrj+Mm/Jk1IWHW5J0gxO8T0oNUcj8ZMxM4TlL2mX7aSBWJM1SlwW6ibNdyUh9cINz5FjTNR4ki01+Fiu50JOvfHe//czlBdFjOphTtpKycjckVfEtWSs7VvdHtYx1fiXrz8opJSnREi3+7S9WHEb0a9y71gAAAABJRU5ErkJggg==
[XGBoost-url]: https://xgboost.readthedocs.io/
[Flask-badge]: https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white
[Flask-url]: https://flask.palletsprojects.com/en/3.0.x/
[Docker-badge]: https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white
[Docker-url]: https://www.docker.com/
