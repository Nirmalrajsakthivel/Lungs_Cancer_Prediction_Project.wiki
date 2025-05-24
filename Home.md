Welcome to the Lungs_Cancer_Prediction_Project wiki!
🔍 Project Overview

The goal of this project is to create a predictive model that identifies the presence of lung cancer using features such as age, gender, smoking habits, fatigue, coughing, etc. The model uses a Random Forest Classifier for high accuracy.

📁 Dataset Description

The dataset consists of 309 entries with 16 input features and 1 target label (LUNG_CANCER: YES/NO).

Key features:

GENDER (M/F)

AGE

SMOKING

YELLOW_FINGERS

ANXIETY, PEER_PRESSURE, FATIGUE, etc.

📊 Data Preprocessing

Missing values checked (none found).

Label encoding applied to categorical variables like GENDER and LUNG_CANCER.

Features and target separated for model training.

🧠 Model

Algorithm Used: Random Forest Classifier

Accuracy: ~99.6%

Precision & Recall: ~98.3%

🖥️ Output Example

The person does not have lung cancer.

📦 Requirements

Make sure to install the following Python packages:

pandas
numpy
scikit-learn

🧪 Running the Code

Clone the repository:

git clone https://github.com/Nirmalrajsakthivel/Lungs_Cancer_Prediction_Project.git

Open and run Lungs_project_2.py.

Modify input values in code to predict for different cases.

🤝 Contribution

Feel free to fork the repo, raise issues, or submit pull requests.
