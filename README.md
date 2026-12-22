# Skin-cancer-type-classification

MLP \& CNN used for Skin Cancer Classification



**Overview**



This project explores the application of deep learning techniques to classify skin lesions into different categories. It focuses on evaluating the performance of Multilayer Perceptrons (MLPs) and Convolutional Neural Networks (CNNs) in identifying various types of skin lesions from medical images. The primary objective is to investigate how these models can support the early detection and classification of skin cancer.



**Dataset**



The project uses the DermaMNIST dataset, which consists of preprocessed images of skin lesions stored in .npz format.



The dataset has the following characteristics:



* Classes: Seven distinct categories of skin lesions.
Image dimensions: Each image has a resolution of 28 × 28 pixels with three RGB color channels.
* Class distribution: The dataset exhibits significant class imbalance. Class 5 accounts for approximately 70% of the images, whereas classes 3 and 6 have considerably fewer samples.
This imbalance presents a challenge for model training, as models may become biased toward the majority class.



**Methodology**



1. Data Preprocessing: Several preprocessing techniques were implemented to prepare the dataset and improve model performance.
* Dimensionality Reduction: For the MLP models, images were converted into one-dimensional feature vectors. Additionally, Principal Component Analysis (PCA) was applied to reduce the number of input features while preserving relevant information. Different configurations were examined, including 10, 15, 20, and 100 principal components.
* Handling Class Imbalance: Different strategies were adopted depending on the model architecture:

a) MLP: Class weights were calculated using compute\_class\_weight from scikit-learn, assigning greater importance to underrepresented classes during training.
b) CNN: A combination of oversampling and undersampling was implemented to create a more balanced training dataset. Minority classes were oversampled, while the number of samples from majority classes was reduced.

* Data Augmentation: For the CNN model, data augmentation was performed using Keras ImageDataGenerator. This technique introduced variations in the training images to increase data diversity, limit overfitting, and improve the model's ability to generalize to unseen data.



2. Model Development and Evaluation

Three main approaches were investigated.

a) Multilayer Perceptron (MLP): Multiple MLP architectures were developed and evaluated, ranging from one to seven fully connected layers. Techniques such as Dropout and Batch Normalization were incorporated to improve training stability and reduce overfitting.

b) MLP with Principal Component Analysis (PCA): The MLP architectures were also trained using PCA-transformed data. The objective was to assess whether reducing input dimensionality could improve classification accuracy while decreasing computational complexity.

c) Convolutional Neural Network (CNN): A CNN architecture was designed to extract spatial features directly from the images.



**The network consisted of:**

Four convolutional blocks with 32, 64, 128, and 256 filters.
Three fully connected layers containing 256, 128, and 64 neurons.


A ReduceLROnPlateau learning rate scheduler to dynamically adjust the learning rate during training.
This approach aimed to improve feature extraction, optimize the training process, and enhance classification performance.



**Key Results**



The experiments demonstrated differences in classification performance and computational efficiency across the evaluated architectures.
Standard MLP: The conventional MLP architectures achieved a testing accuracy of approximately 66.88%, with limited improvements observed when increasing network complexity.

MLP with PCA: The best-performing configuration was Trial 11, which combined a three-layer MLP with 100 principal components.



This model achieved:
Testing accuracy: 73.37%
Number of parameters: Approximately 217,000
Architecture: Three fully connected layers
Input representation: 100 PCA components


These findings suggest that PCA can effectively reduce input dimensionality while maintaining useful information for classification. The resulting model offered a favorable balance between predictive performance and computational efficiency.



Convolutional Neural Network: The CNN achieved a maximum testing accuracy of 71.52% using a dynamically adjusted learning rate.
Although its accuracy was slightly lower than that of the best PCA-based MLP, the CNN demonstrated the potential of convolutional architectures to learn relevant visual features directly from medical images.



**Technologies and Libraries**

The project was implemented in Python using several libraries for data processing, machine learning, deep learning, and visualization:


NumPy: Numerical computations and array manipulation.
Pandas: Data organization and analysis.
TensorFlow / Keras: Development and training of neural network models.
Scikit-learn: Data preprocessing, PCA, and class-weight computation.
Matplotlib / Seaborn: Data visualization and performance analysis.
Imbalanced-learn: Oversampling and undersampling techniques for addressing class imbalance.



**Conclusion**

This project demonstrates the application of different deep learning approaches to the classification of skin lesion images.
Among the evaluated models, the MLP combined with PCA achieved the highest testing accuracy of 73.37%, outperforming both the standard MLP and the CNN architectures.
The results highlight the importance of appropriate preprocessing, dimensionality reduction, and class imbalance management when developing machine learning models for medical image classification.
Furthermore, the findings indicate that increasing model complexity does not necessarily lead to better classification performance. In this case, a relatively compact MLP architecture achieved the strongest results.
However, because the dataset is highly imbalanced, overall accuracy alone is insufficient to establish reliable performance across all seven lesion categories. Additional evaluation using class-specific precision, recall, F1-scores, and confusion matrices would provide a more comprehensive assessment.



**Disclaimer**

This project was developed exclusively for educational and research purposes. The models are not clinically validated and should not be used for medical diagnosis or clinical decision-making.

