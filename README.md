# Improving CNN Performance Using Regularization, Fine-Tuning, and Advanced Evaluation

## Project Notebook and Implementation

The complete implementation of this study, including data preprocessing, model optimization techniques, regularization methods, performance evaluation, and Grad-CAM visualization, can be accessed through the Google Colab notebook below:

🔗 **Google Colab Notebook:**  
https://colab.research.google.com/drive/1awWW6IHrGEbR3wNcjsdRfWnKk0h0UWW6?usp=sharing

This notebook includes:

- Dataset preprocessing and preparation
- Data augmentation implementation
- CNN model optimization techniques
- Batch Normalization and Dropout regularization
- Fine-tuning procedures
- Early Stopping implementation
- Performance evaluation metrics
- Confusion Matrix analysis
- ROC and AUC analysis
- Grad-CAM explainability visualization

---

# GUIDE QUESTIONS (Student Explanation & Reflection)

## A. Model Evaluation Analysis

### 1. What were the weakest-performing classes based on the confusion matrix?

The confusion matrix revealed that several fruit classes showed weak classification performance. Classes such as **custard apple, lychee, avocado, breadfruit, dragon fruit, mangosteen, passion fruit, pomegranate, rambutan, sapodilla, and soursop** demonstrated poor results, with very few or almost no correctly classified predictions. These results indicate that the model had difficulty learning distinctive features for these categories.

### 2. How did Precision, Recall, and F1-score vary across classes?

The values of **Precision, Recall, and F1-score** varied considerably across different fruit classes. The initial CNN model produced scores close to **0.00**, indicating weak classification capability and poor feature extraction performance. After applying improvement techniques, the enhanced model showed noticeable performance gains for classes such as **pineapple, coconut, and durian**. However, several classes continued to exhibit relatively low scores, indicating that challenges in classification still remained.

A low Recall value suggests that the model failed to identify many true instances belonging to a specific class.

### 3. What does a low recall indicate in your model?

Low Recall indicates that the model missed a significant number of actual samples belonging to a class. In other words, many true examples were incorrectly classified into other categories. This suggests limitations in the model's ability to recognize important class-specific features.

### 4. How does AUC score reflect model performance compared to accuracy?

Accuracy measures the overall percentage of correctly predicted samples, while **AUC (Area Under the Curve)** evaluates the model's ability to distinguish between classes. The improved model achieved an **AUC score of 0.84**, compared to **0.59** for the initial model, demonstrating significantly stronger class separation capability and improved predictive performance.

---

## B. Model Improvement

### 5. How did data augmentation affect validation accuracy?

Data augmentation improved validation accuracy by introducing more diverse training examples. Through image transformations and variations, the model was exposed to a wider range of visual patterns, allowing it to generalize better when encountering unseen data.

### 6. Why is Batch Normalization important in CNNs?

Batch Normalization plays an important role in CNNs because it stabilizes and accelerates the training process by normalizing layer inputs. It also helps reduce overfitting and improves learning efficiency, allowing the network to converge more effectively.

### 7. What role did Dropout play in improving your model?

Dropout contributed to model improvement by reducing overfitting. During training, neurons are randomly disabled, preventing the network from relying excessively on specific features and forcing it to learn stronger and more generalized representations.

### 8. How did Early Stopping prevent overfitting?

Early Stopping prevented overfitting by monitoring validation performance and stopping training when improvements no longer occurred. This ensured that the best-performing model was preserved and prevented unnecessary training beyond the optimal point.

---

## C. Performance Comparison

### 9. What improvements were observed after modifying the model?

Several significant improvements were observed after modifying the CNN model. Classification **accuracy increased from approximately 17% to 49%**, while **AUC improved from approximately 0.59 to 0.84**. Additionally, some fruit categories such as **pineapple, coconut, and durian** showed improved classification performance.

### 10. Which enhancement contributed the most to performance improvement? Why?

The most significant contribution to performance improvement came from the **enhanced CNN architecture and data augmentation techniques**. The improved architecture strengthened feature learning capabilities, while data augmentation increased dataset diversity, resulting in stronger generalization performance.

### 11. Did the gap between training and validation accuracy decrease? Explain.

Yes. The gap between training and validation accuracy decreased around **Epoch 4**, indicating improved model generalization. A smaller gap suggests that the model became less prone to overfitting and performed more consistently on unseen data. Early Stopping identified this point as the optimal training stage.

---

## D. Explainability (Grad-CAM Integration)

### 12. How did Grad-CAM help in understanding model predictions?

Grad-CAM assisted in understanding the model's predictions by generating heatmaps that highlighted the image regions receiving the highest attention during classification. These visualizations helped explain how the model arrived at its predictions.

### 13. Did the improved model focus on more relevant regions? Provide evidence.

Yes. The improved model focused more effectively on relevant regions of the image, particularly the fruit object itself. The generated heatmaps showed strong activation around the target object, demonstrating improved feature extraction and more accurate decision-making.

### 14. Why is explainability important in real-world AI applications?

Explainability is essential in real-world AI systems because it increases transparency and trust in model decisions. It also helps identify errors and biases, supports system improvement, ensures regulatory compliance, and provides deeper insights into model behavior.
