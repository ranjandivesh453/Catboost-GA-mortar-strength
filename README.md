Project Title:
Compressive Strength Prediction of Metakaolin Mortar Using CATBoost Enhanced with Genetic Algorithm and Particle Swarm Optimization

Authors:
Poomporn Thamsatitdej
Assistant Professor, Research Unit in Data Science and Digital Transformation, College of Innovation, Thammasat University, Bangkok 10200, Thailand

Divesh Ranjan Kumar
Postdoctoral Researcher, Research Unit in Data Science and Digital Transformation, Department of Civil Engineering, Faculty of Engineering, Thammasat School of Engineering, Thammasat University, Pathumthani, Thailand
Email: [ranjandivesh453@gmail.com](mailto:ranjandivesh453@gmail.com)

Warit Wipulanusat (Corresponding Author)
Associate Professor, Research Unit in Data Science and Digital Transformation, Department of Civil Engineering, Faculty of Engineering, Thammasat School of Engineering, Thammasat University, Pathumthani, Thailand

Project Description:
This repository presents a hybrid machine learning framework for predicting the compressive strength of metakaolin mortar using CATBoost, optimized with Genetic Algorithm (GA) and Particle Swarm Optimization (PSO).

The developed model is integrated into a Graphical User Interface (GUI) that enables:

* Single prediction of compressive strength
* Validation on unseen datasets (Excel-based input)
* Automatic computation of performance metrics (MAE, RMSE, R², etc.)
* Export of prediction results and evaluation metrics

Requirements:

Software Requirements:

* Python 3.8 or higher
* Operating System: Windows / macOS / Linux

Python Libraries:
Install required libraries using:
pip install -r requirements.txt

Or install manually:
pip install pandas numpy scikit-learn catboost tkinter openpyxl

Required Packages:

* pandas – Data handling and preprocessing
* numpy – Numerical computations
* scikit-learn – Performance metrics (MAE, RMSE, R²)
* catboost – Machine learning model
* tkinter – GUI development
* openpyxl – Excel file handling

Required Files:

* catboost_ga_model.pkl (trained model file)
* Input dataset in Excel format (.xlsx)

How to Run:

1. Clone the repository:
   git clone <your-repo-link>

2. Navigate to the project folder:
   cd your-folder

3. Run the GUI:
   python your_gui_file.py

GUI Features:

* Input-based prediction system
* Flexible validation panel for unseen datasets
* User-defined sample size or full dataset validation
* Performance metrics:

  * Mean Absolute Error (MAE)
  * Root Mean Square Error (RMSE)
  * Coefficient of Determination (R²)
  * Correlation Coefficient
  * Bias and MAPE

Notes:

* Ensure the input dataset contains required features:
  CP, CG, MK/B, W/B, SP, B/S
* The compressive strength column is automatically detected

License:
NA
