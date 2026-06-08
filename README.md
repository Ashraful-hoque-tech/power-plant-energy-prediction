# Power Plant Energy Prediction ⚡

This project predicts how much power a plant will generate based on things like temperature, humidity, pressure, etc.

### What’s Inside?
I used a simple **Artificial Neural Network (ANN)** built with PyTorch to predict the power output (`PE`).

### Dataset
- File: `power.csv`
- Features: Temperature (AT), Vacuum (V), Pressure (AP), Humidity (RH)
- Target: Power Output (PE)

### What I Did
- Loaded and checked the data
- Split into train & test
- Scaled the features
- Built a small neural network
- Trained the model for 100 epochs
- Saved the best model (`best_model.pt`)
- Compared predictions with actual values

### Technologies Used
- Python
- Pandas & NumPy
- Scikit-learn (for splitting & scaling)
- PyTorch (for the neural network)

### Results
The model is doing pretty well!  
Test MSE is around **17.02** — not bad for a simple ANN.

You can check the predictions in the notebook (`PowerPrediction.ipynb`).

Any suggestions or improvements are welcome! 😊
