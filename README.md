# Health Misinformation Detection

This project explores whether machine learning can detect health misinformation from online claims.

## Problem
Health and fitness content online is everywhere, but not all of it is accurate.  
This project attempts to classify whether a health claim is **credible or misinformation**.

## Dataset
- Monant Medical Misinformation Dataset  
- ~396,000 article-claim pairs (raw)  
- ~124,000 samples after balancing  

## Approach
- Data cleaning and preprocessing  
- Merging multiple relational tables  
- Creating binary labels  
- Handling missing values and duplicates  
- Balancing the dataset  

## Models Used
- Passive Aggressive Classifier  
- Logistic Regression  

## Results
| Metric | Logistic Regression |
|--------|--------------------|
| Accuracy | ~83.78% |
| F1 (Misinformation) | ~0.84 |
| Recall (Misinformation) | ~0.87 |

## Key Insight
Model performance depended more on **data quality and preprocessing** than the model itself.

## Files
- `health_misinformation_project.ipynb` → full pipeline (data → model → evaluation)

## Next Steps
- Try SVM and transformer-based models
## Visualizations

### Model Comparison
![Model Comparison](accuracy_comparison.png)

### Confusion Matrix
![Confusion Matrix](Confusion_matrix.png)
- Improve feature engineering  
- Expand dataset sources  
