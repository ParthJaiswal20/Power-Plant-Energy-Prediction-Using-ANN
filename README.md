# Power Plant Energy Prediction Using Artificial Neural Network (ANN)

## Overview

This project uses a **Deep Learning Artificial Neural Network (ANN)** to predict the electrical energy output of a power plant based on environmental and operational conditions.

The model learns the relationship between four input features — temperature, vacuum, pressure, and humidity — and the corresponding power output.

The project is implemented using **Python and PyTorch**.

## Objective

The main objective is to develop an ANN regression model that can predict power plant energy output using historical operational data.

## Dataset

The dataset used in this project is `powerplant_data.csv`.

It contains the following features:

| Feature | Description |
|---|---|
| AT | Ambient Temperature |
| V | Exhaust Vacuum |
| AP | Ambient Pressure |
| RH | Relative Humidity |
| PE | Electrical Energy Output (Target) |

- **Input features:** 4
- **Target variable:** PE
- **Missing values:** None found

## Data Preprocessing

The following preprocessing steps were performed:

1. Separated the independent variables (`X`) from the target variable (`y`).
2. Divided the dataset into training and testing sets using an 80:20 split.
3. Used `random_state=42` to make the split reproducible.
4. Applied StandardScaler to normalize the input features.
5. Converted the scaled data into PyTorch tensors.
6. Used TensorDataset and DataLoader to prepare the data for batch-based training.

## ANN Model Architecture

A feedforward Artificial Neural Network was developed using PyTorch.

| Layer | Neurons | Activation |
|---|---:|---|
| Input Layer | 4 | — |
| Hidden Layer 1 | 6 | ReLU |
| Hidden Layer 2 | 6 | ReLU |
| Output Layer | 1 | Linear |

### Model Configuration

- **Framework:** PyTorch
- **Optimizer:** Adam
- **Loss Function:** Mean Squared Error (MSE)
- **Epochs:** 100
- **Batch Size:** 32
- **Training Approach:** Forward Propagation and Backpropagation
- **Model Checkpoint:** Saved the model with the lowest monitored validation loss as `best_model.pt`.

## Model Training

The ANN was trained for 100 epochs using mini-batches.

During training:

1. The input batches were passed through the neural network.
2. Predictions were generated using forward propagation.
3. MSE loss was calculated between predicted and actual values.
4. Backpropagation calculated the gradients.
5. The Adam optimizer updated the model parameters.
6. Training and validation losses were recorded for each epoch.

The training and validation loss values were also visualized to observe the model's learning progress.

## Model Evaluation

The best saved model was loaded and evaluated using Mean Squared Error (MSE) and the R² score.

### Evaluation Results

| Metric | Result |
|---|---:|
| Training MSE | 21.0659 |
| Testing MSE | 19.4646 |
| R² Score | 93.20% |

The model achieved an R² score of approximately **93.20%**, indicating that it explains a large proportion of the variation in the target energy output on the test dataset.

The predicted values were also compared with the actual values to examine prediction performance.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- PyTorch
- Scikit-learn

## Key Learning Outcomes

- Understanding Artificial Neural Networks for regression problems.
- Building neural network architectures using PyTorch.
- Understanding forward propagation and backpropagation.
- Working with tensors, TensorDataset, and DataLoader.
- Applying feature scaling using StandardScaler.
- Training neural networks using mini-batches and multiple epochs.
- Using Adam optimizer and MSE loss.
- Saving and loading trained model parameters.
- Evaluating regression models using MSE and R² score.

## Author

**Parth Jaiswal**  
B.Tech CSE — AI/ML & Robotics
