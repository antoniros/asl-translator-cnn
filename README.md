# Final Project Report – Antoni Rosiecki

## 1. How to run

- Place the `final_project.ipynb` notebook in the same directory as the ASL signs dataset.
- Each ASL sign should be stored in its own folder, named after the corresponding class (sign label).
- Code was written in `PyCharm`, so that is the option I recommend.

## Required libraries 

The following libraries were used (latest versions as of **June 10, 2025**):

- Python Standard Library: `io`, `random`
- Third-party Libraries:
  - `matplotlib`
  - `numpy`
  - `pandas`
  - `tensorflow`
  - `sklearn`
  - `itertools`

## 2. Input characteristice

- The dataset includes images representing American Sign Language (ASL) letters and numbers.
- Each class contains **70 grayscale images**, resized to **128×128 pixels**.

## Data Splitting

- **Training/Test Split:** 75% / 25%
- **Validation Set:** 10% of the training data

## Preprocessing

- Resize all images to **128×128 pixels**
- Convert images to **grayscale**

## 3. Training process

- `Architecture`: One **convolutional** and one **poling** layer. **Softmax** for classification. 
- **GridSearch** was used to tune hyperparameters.
- Best-performing configuration (although most Adam setups performed >94% accuracy):
  - **Learning Rate:** `0.003`
  - **Epochs:** `20`
  - **Optimizer:** `Adam`
  - **Kernels:** Three kernels of size 3×3
  - **Pooling:** Pooling layer of size 3x3

## 4. Final results

| Metric                  | Value   |
|-------------------------|---------|
| **Mean Accuracy**       | 0.961   |
| **Standard Deviation**  | 0.014   |
| **Max Accuracy**        | 0.976   |

- Detailed results are coded in the notebook.