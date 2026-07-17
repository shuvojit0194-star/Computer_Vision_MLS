# Computer Vision & Machine Learning Systems

Notebooks covering computer vision fundamentals through applied CNN classification — from pixel theory and edge detection to species classification with transfer learning.

## Notebooks

| Notebook | Topic |
|---|---|
| `Color Pixel Theory and Image Representation.ipynb` | RGB channels, pixel arrays, image normalization |
| `Edge Detection and Kernels.ipynb` | Sobel, Canny, convolution kernels, feature maps |
| `OpenCV for Images.ipynb` | OpenCV fundamentals — read, transform, filter images |
| `MLS_1_Monkey_Species_Classification-1.ipynb` | CNN classification: 10 monkey species |
| `MLS_Apple_HBR_Notebook.ipynb` | Apple/HBR case study analysis |
| `MLS3_session_notebook.ipynb` | Advanced CV session exercises |

## Tech Stack

- **Computer Vision:** OpenCV, PIL/Pillow
- **Deep Learning:** TensorFlow/Keras
- **CNN Architectures:** Custom CNN, transfer learning concepts
- **Libraries:** NumPy, Matplotlib, scikit-learn

## Monkey Species Classification

10-class image classification using CNN trained on the [10 Monkey Species dataset](https://www.kaggle.com/datasets/slothkong/10-monkey-species):
- Data augmentation (flip, rotate, zoom, brightness)
- Conv2D → BatchNorm → MaxPool blocks
- Softmax output over 10 classes
- Validation accuracy tracked per epoch

## Skills Demonstrated

Image preprocessing, convolution operations, edge detection, CNN design, multi-class classification, data augmentation, transfer learning
