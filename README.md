# Corn Leaf Disease Classification Using CNN and VGG16 Transfer Learning

## Overview

This project focuses on the automated classification of corn leaf diseases using deep learning techniques.

Three deep learning models are implemented and compared:

- Small Convolutional Neural Network (CNN)
- VGG16 Transfer Learning
- VGG16 with Data Augmentation

The objective is to evaluate the effectiveness of a custom CNN and pretrained VGG16 architecture for classifying corn leaf images.

## Dataset

The project uses the [PlantVillage Dataset](https://github.com/spMohanty/PlantVillage-Dataset).

Four corn leaf categories are considered:

1. Cercospora Leaf Spot (Gray Leaf Spot)
2. Common Rust
3. Northern Leaf Blight
4. Healthy

### Data Preprocessing

- Images resized to 224 × 224 pixels.
- RGB image format.
- Stratified training, validation, and testing split (70:15:15).
- Class weighting to address class imbalance.
- Image augmentation applied to the augmented VGG16 model.

## Models Implemented

### 1. Small CNN

A custom convolutional neural network trained from scratch using convolutional layers, max pooling, dropout, and dense layers.

### 2. VGG16 Transfer Learning

A pretrained VGG16 model using ImageNet weights. The convolutional base is frozen, and a custom classification head is added.

### 3. VGG16 with Data Augmentation

VGG16 transfer learning combined with image augmentation techniques such as random flipping, rotation, zoom, and contrast adjustment.

## Experimental Results

The three models were evaluated using accuracy, precision, recall, and F1-score.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Small CNN | 93.25% | 90.82% | 92.19% | 91.08% |
| VGG16 | **96.54%** | **94.85%** | **96.15%** | **95.31%** |
| VGG16 + Augmentation | 95.85% | 93.95% | 95.37% | 94.43% |

### Best Performing Model

VGG16 achieved the best overall performance, with:

- Accuracy: **96.54%**
- Precision: **94.85%**
- Recall: **96.15%**
- F1-score: **95.31%**

The results indicate that transfer learning improved classification performance compared with the custom CNN in this experiment.

## Repository Structure

```text
corn-leaf-disease-classification/
│
├── notebooks/
│   └── corn_leaf_disease_classification.ipynb
│
├── paper/
│   ├── main.tex
│   ├── references.bib
│   └── research_paper.pdf
│
├── results/
│   └── Experimental result graphs and images
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Technologies Used

- Python
- TensorFlow
- Keras
- VGG16
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/aakashgarware-hub/corn-leaf-disease-classification.git
   ```

2. Navigate to the project directory:

   ```bash
   cd corn-leaf-disease-classification
   ```

3. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook in Google Colab or Jupyter Notebook.

5. Download or clone the PlantVillage dataset and configure the dataset path in the notebook.

6. Run the notebook cells in sequence.

## Limitations and Future Work

- Evaluate the models on real-world corn leaf images captured under field conditions.
- Investigate leaf-level data splitting to reduce potential data leakage.
- Explore fine-tuning of pretrained VGG16 layers.
- Experiment with additional deep learning architectures.
- Develop a practical application for corn leaf disease prediction.

## Research Paper

The research paper associated with this project is available in the `paper/` directory.

## References

1. S. P. Mohanty, D. P. Hughes, and M. Salathé, "Using Deep Learning for Image-Based Plant Disease Detection," *Frontiers in Plant Science*, vol. 7, p. 1419, 2016.
2. K. Simonyan and A. Zisserman, "Very Deep Convolutional Networks for Large-Scale Image Recognition," International Conference on Learning Representations, 2015.
3. PlantVillage Dataset: https://github.com/spMohanty/PlantVillage-Dataset.
