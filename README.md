**Image Classification of Fruits360 Dataset Using Pre-Trained CNNs & Grad-CAM**


Project Overview

Fine-tuned pre-trained Convolutional Neural Network (CNN) architectures (ResNet / EfficientNet) in PyTorch to classify fruit and vegetable images from the Fruits 360 dataset, integrating Gradient-weighted Class Activation Mapping (Grad-CAM) for model interpretability.

Technical Implementation

• Transfer Learning & Augmentation: Applied data augmentation and hyperparameter tuning to improve generalization across multi-class image categories.
• Model Interpretability (Grad-CAM): Implemented gradient hooks on the final convolutional layer to generate visual attention heatmaps, verifying which image features drove model predictions.
• Performance Evaluation: Benchmarked models using accuracy, precision, recall, F1-score, and confusion matrices.

Tools & Libraries

• Python, PyTorch, torchvision, NumPy, Matplotlib, Jupyter Notebook
