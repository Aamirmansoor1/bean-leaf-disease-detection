# Bean Leaf Disease Detection

An end-to-end Machine Learning pipeline that classifies bean leaf images into three distinct categories: **Angular Leaf Spot**, **Bean Rust**, or **Healthy**. This repository features a trained Convolutional Neural Network (CNN) and an interactive, native Jupyter Notebook widget for real-time inference.

---

 # Features

* **Robust Data Pipeline:** Preprocessed and augmented bean leaf images to train a resilient deep learning model.
* **High Accuracy:** Achieved a strong **90% overall accuracy** on the test dataset.
* **Interactive UI Widget:** Includes a live, native notebook testing widget built with `ipywidgets`. Users can instantly upload and classify local leaf images directly inside the notebook.

---

##  Project Structure

* `Binary Image Classification.ipynb` — The core Jupyter Notebook containing data preprocessing, model training, and the interactive testing interface.
* `bean_leaf_model.h5` — The saved Keras/TensorFlow model weights ready for inference.

---

##  Installation & Setup

 1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/bean-leaf-disease-detection.git
   cd bean-leaf-disease-detection
   ```
---

## 🔮 Future Scope

To bridge the gap between development and real-world utility for farmers in the field, the upcoming phases of this project include:
* Migrating the local notebook inference code into a production-ready web application using **Streamlit**.
* Building a lightweight REST API backend using **FastAPI** to support future mobile app integrations.