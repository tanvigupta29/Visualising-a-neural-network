# Peeking Inside a Neural Network (with the Iris Dataset)

## What is this?

This is a small and fun machine learning project that explores **how a neural network makes decisions** using the Iris flower dataset.

Normally, neural networks feel like a **black box**, you give them data and they give predictions. But what’s happening inside?

This project tries to **open that black box a little** by visualizing:

* how confident the model is when making predictions
* how neurons inside the network activate for different inputs

So instead of just training a model and moving on, we actually **look inside the model and see what it's doing.**

---

##  The Dataset

This project uses the famous **Iris dataset**, a classic beginner dataset in machine learning.

It contains measurements from **150 iris flowers** and tries to classify them into three species:

* Setosa
* Versicolor
* Virginica

Each flower has four features:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

The neural network learns patterns in these features to figure out which flower species it’s looking at.

---

##  What the Neural Network Does

We train a small neural network to classify flowers based on their measurements.

Once the model is trained, we don’t stop there. Instead, we explore things like:

* Where in the feature space the model feels **confident**
* How **different neurons react** to a specific flower sample
* How internal layers transform the data

Basically, we try to see **how the model “thinks.”**

---

## Visualizations

### Prediction Confidence Map

This visualization shows how confident the neural network is across different combinations of **petal length** and **petal width**.

We generate thousands of artificial flower measurements, feed them into the model, and plot how confident the predictions are.

The result is a **pastel-colored confidence map** showing where the model feels certain and where it’s unsure.

---

### Neuron Activation Charts

For a single flower sample, we also look at **how neurons inside the network activate**.

For each layer in the neural network:

* we capture the neuron outputs
* then plot them as bar charts

This gives a glimpse of how hidden layers process information before producing the final prediction.

---

##  Tools Used

This project uses a few common machine learning tools:

* Python
* NumPy
* TensorFlow / Keras
* Matplotlib
* Scikit-learn

Nothing too fancy, just enough to train a model and visualize what’s happening inside.

A small experiment in **neural network interpretability and visualization**.
