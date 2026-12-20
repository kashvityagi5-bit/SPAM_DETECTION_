SMS Spam Detection Using Machine Learning

Objective:

The main objective of this project is to develop an intelligent SMS Spam Detection System using Machine Learning techniques. The system aims to automatically identify and classify text messages as Spam or Not Spam. It helps users recognize unwanted, promotional and potentially fraudulent messages, reducing the risk of being misled by suspicious SMS content.

Technologies Used:

Python – Main programming language.

Google Colab – Development and execution environment.

Pandas and NumPy – Data handling and numerical operations.

Scikit-learn – Machine learning model development and evaluation.

TF-IDF Vectorization – Converting text messages into numerical features.

Multinomial Naive Bayes – Machine learning classification algorithm.

Matplotlib and Seaborn – Data visualization and performance analysis.

Methodology:

The project begins with collecting an SMS dataset containing both spam and legitimate messages. The dataset is loaded and processed using Python libraries. Missing values are handled, and message labels are converted into numerical categories.

Next, the dataset is divided into training and testing sets. TF-IDF vectorization is applied to convert text messages into numerical features that the machine learning model can understand.

The Multinomial Naive Bayes algorithm is then trained using the training dataset to learn patterns associated with spam and legitimate messages. After training, the model is evaluated using unseen test data.

The system uses accuracy, precision, recall, F1-score and a confusion matrix to measure its performance. Finally, a custom message prediction feature is implemented, allowing users to enter any SMS and check whether it is Spam or Not Spam.

Results:

The developed SMS Spam Detection System successfully demonstrates the application of Machine Learning in text classification. It can automatically distinguish between spam and legitimate SMS messages based on patterns learned from the training dataset.

The system generates model performance reports, accuracy scores and a confusion matrix for evaluating prediction quality. It also provides real-time predictions for user-entered messages.

This project demonstrates practical knowledge of Python programming, data preprocessing, natural language processing, feature extraction and supervised machine learning. It provides a simple and useful approach to identifying unwanted messages and understanding how artificial intelligence can support digital communication security.


