# CNN-based Plant Seedling Classification

## Project Summary

This project addresses the need for modernization in agriculture by developing a deep learning model to automate the classification of plant seedlings. By building and optimizing a Convolutional Neural Network (CNN), this project aims to reduce the manual labor required for plant identification, leading to better crop yields and more sustainable farming practices. The analysis progresses from building a base CNN to leveraging advanced techniques like Data Augmentation and Transfer Learning to achieve high classification accuracy.

## Business Problem

The core business problem is the extensive time and manual effort required in agriculture to distinguish between different plant seedlings and weeds. The objective is to build an automated system using a CNN that can accurately classify a plant seedling from an image into one of 12 species, thereby increasing efficiency and allowing for more strategic agricultural decision-making.

## Dataset

The dataset, provided by Aarhus University, consists of 4,750 color images of plant seedlings. 

- **Images:** Stored in `images.npy`, with each image having a resolution of 128x128 pixels and 3 color channels (RGB).
- **Labels:** Stored in `Labels.csv`, corresponding to the 12 different plant species.

## Key Analysis Steps

### 1. Exploratory Data Analysis (EDA)

**Significance:** To understand the visual characteristics of the data and check for class distribution.
- **Visual Inspection:** Revealed that key distinguishing features among species include the shape of the leaves (e.g., broad vs. narrow).
- **Class Balance:** A bar plot showed that the dataset is reasonably balanced, without significant class imbalance that would heavily skew the model's performance.

### 2. Data Preprocessing

**Significance:** To prepare the data for consumption by the neural network.
- All images were resized to a consistent shape of (128, 128).
- The categorical target labels (plant species) were One-Hot Encoded.
- The dataset was split into training and validation sets to evaluate the model's performance on unseen data.

### 3. Base CNN Model Development

**Significance:** To establish a performance baseline with a custom CNN architecture.
- Three models with increasing complexity (2, 3, and 4 convolutional layers) were built. 
- The 4-layer CNN (Model 3) performed the best, achieving a validation accuracy of 83.1%, and was selected for further improvement.

### 4. Model Performance Improvements

**Significance:** To enhance the model's accuracy and generalization capabilities using various techniques and hyperparameters.

- **Dropout (Rate: 0.5):** Added to Model 3. While it did not improve validation accuracy, it reduced the gap between training and validation accuracy, indicating better generalization and less overfitting.
- **Batch Normalization:** Added to Model 3. This stabilized and accelerated training, resulting in an increased validation accuracy of 84.8%.
- **Data Augmentation:** Applied to the model with Batch Normalization. Techniques like random rotations, shifts, and flips were used to artificially expand the training dataset. This made the model more robust and improved validation accuracy to 83.9% while further improving generalization.

### 5. Transfer Learning

**Significance:** To leverage the power of a pre-trained model to achieve state-of-the-art performance.

- **Base Model:** A `VGG19` model, pre-trained on the ImageNet dataset, was implemented. The final 4 layers were made trainable to adapt the model to the specific task of seedling classification. This approach yielded a significantly improved validation accuracy of 91.1%.
- **Hyperparameter Tuning:** The `VGG19` model was fine-tuned by experimenting with different optimizers and learning rates:
    - **Optimizers Tested:** Adam, SGD, RMSprop
    - **Learning Rates Tested:** 0.001, 0.01

## Final Conclusion

After a systematic evaluation of multiple architectures and optimization techniques, the final and best-performing model was the **fine-tuned VGG19 network**.

- **Optimal Configuration:** Using the **Adam optimizer** with a **learning rate of 0.001**.
- **Final Performance:** The model achieved a **training accuracy of 95.1%** and a **validation accuracy of 91.1%**.

This result demonstrates the effectiveness of transfer learning for computer vision tasks, providing a robust and accurate model for automated plant seedling classification.
