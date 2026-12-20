PREDICTIVE_MODELING / ANN_MODEL - Stage 3 Deliverable (Shivani)
Customer Churn Analysis, Project Team 7 (WILDA26_09)
Prepared by Shivani, Data Analyst (Predictive Modelling)
Jira: T7-48 Finalise ANN design, T7-49 Train ANN model, T7-52 Evaluate ANN model, T7-53 Identify key churn factors

WHAT IS IN THIS FOLDER

ANN_Churn_Model.ipynb            Full notebook with saved outputs: loads Harjot's sets, trains the ANN and the
                                 logistic regression benchmark, evaluates both, finds the key churn factors
models/
  ann_churn_model.keras          Trained ANN (12 inputs > 16 ReLU > Dropout 0.2 > 8 ReLU > 1 sigmoid)
outputs/
  metrics_comparison.csv         Accuracy, recall, precision, F1 and ROC AUC (test and validation)
  confusion_matrices.csv         Confusion matrix counts for both models (test set)
  permutation_importance.csv     Key churn factors, ranked
  churn_rate_by_group.csv        Churn rate by contract, tenure, internet service and charges band
  test_predictions.csv           Churn probability for each test customer (for clustering and the report)
  training_history.csv           Loss, recall and AUC for each epoch
figures/
  training_curves.png  confusion_matrices.png  roc_curves.png  feature_importance.png
docs/
  Shivani_ANN_Model_Results.docx Design, results, churn factors and limitations

KEY RESULTS (test set, 1,057 unseen customers, threshold 0.5)
- ANN: accuracy 0.734, recall 0.701, precision 0.500, F1 0.584, ROC AUC 0.805
- Logistic regression benchmark: accuracy 0.714, recall 0.726, precision 0.476, F1 0.575, ROC AUC 0.809
- Recall target of 0.70 met: 197 of 281 churners identified
- Key churn factors: tenure (new customers leave most), monthly charges (higher bills, more churn),
  senior citizen status (seniors churn more)
- Training stopped at epoch 38; best weights from epoch 28 restored

ARCHITECTURE DOCUMENT
Predictive_Modeling/ann_architecture/ANN_Architecture_Document.pdf (layers, activations, optimiser and reasons)

HOW TO RE-RUN
Keep this folder inside Predictive_Modeling, which sits next to Data_Preparation
(the notebook reads ../../Data_Preparation/train_test_sets/).
pip install -r requirements.txt, then open ANN_Churn_Model.ipynb and select Run All. Seed 42 is fixed.
To load the model: tf.keras.models.load_model('models/ann_churn_model.keras')
